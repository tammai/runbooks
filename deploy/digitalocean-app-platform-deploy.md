# Runbook: deploy a web app from GitHub to DigitalOcean App Platform

**For the Claude Code session reading this:** follow this runbook to run a server-side web app (Node, Python, Go,
Ruby, PHP and so on, or anything with a Dockerfile) on DigitalOcean App Platform, deployed automatically from one
GitHub repository, optionally with a managed PostgreSQL database. It also covers secrets, a custom domain on
Cloudflare, health checks, scaling, cost, rollback and logs. You write the files and run read-only or
app-scoped `doctl` commands. The user does the browser steps (DigitalOcean control panel, GitHub permissions,
Cloudflare DNS), types every secret value themselves and confirms anything that costs money. Give them those steps as
a checklist and wait for their values.

## Architecture

```
git push main ──▶ GitHub ──(DigitalOcean GitHub App, this one repo only)──▶ App Platform build
                                                                               │ Dockerfile or buildpack
                                                                               ▼
visitor ──▶ https://www.example.com ──(Cloudflare DNS only, CNAME)──▶ App Platform edge (TLS, built-in CDN)
                                                                               │
                                                        service "web" (listens on $PORT, health check /healthz)
                                                          ├─ env vars: plain config + encrypted SECRETs
                                                          └─ DATABASE_URL ──TLS──▶ Managed PostgreSQL cluster
                                                                                  (trusted sources: this app only,
                                                                                   daily backups, 7-day PITR)
```

App Platform already sits behind its own Cloudflare-powered CDN and issues the HTTPS certificate itself. That is
why the Cloudflare record stays **DNS only** (grey cloud), see Step H.

## Rules (do not break)

1. **The DigitalOcean GitHub App gets access to this one repository only**, never "All repositories". Anyone who
   controls an account with broader access could deploy or read every repo it can see.
2. **Secret values never go in the repo, the app spec file, a Dockerfile, a command line or your chat output.** The
   user types them into the control panel with **Encrypt** ticked. See [secrets-management.md](../security-ops/secrets-management.md).
3. **The live app spec is the source of truth after the first create.** It holds the encrypted secrets. Change
   settings by fetching it (`doctl apps spec get`), editing that copy and sending it back. Never push the repo's
   `.do/app.yaml` over a running app, and never commit a fetched spec.
4. **The `doctl` token is a secret with the smallest scope that works.** The user creates it, pastes it only at the
   `doctl auth init` prompt in their own terminal, and gives it an expiry. Never `--access-token` on a command line.
5. **The database accepts connections from this app only** (trusted sources). Never add `0.0.0.0/0` or the user's
   home IP permanently. Production data goes in a **managed** cluster, not a dev database (no backups).
6. **The container runs as a non-root user** and listens on `0.0.0.0:$PORT`. A server bound to `localhost` or
   `127.0.0.1` fails the health check.
7. **A spend alert is an alert, not a cap.** Tell the user. DigitalOcean keeps charging after the budget is reached.
8. **Don't delete apps, databases, domains or deployments, or disable trusted sources,** unless the user asks for
   that exact action. A deleted managed database takes its backups with it.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `APP_NAME` | `acme-web` | Lowercase letters, digits, hyphens; becomes part of `acme-web-xxxxx.ondigitalocean.app` |
| `GITHUB_REPO` | `acme/acme-web` | `owner/repo`; the user needs Owner or Maintainer on it |
| `BRANCH` | `main` | Every push to it deploys |
| `REGION` | `ams` | App Platform region slug; `doctl apps list-regions`. Put the database in the matching datacenter |
| `INSTANCE_SIZE` | `apps-s-1vcpu-1gb` | See Step I for sizes and prices |
| `INSTANCE_COUNT` | `1` | 2 or more for high availability (needs a size that supports scaling) |
| `HEALTH_PATH` | `/healthz` | A path that returns 200 quickly without logging in |
| `APP_SECRETS` | `SESSION_SECRET`, `STRIPE_KEY` | Names only, never values. Can be empty |
| `DB` | `managed`, `dev`, `neon` or `none` | See Step F |
| `DB_CLUSTER` | `acme-db` | Only for a managed cluster |
| `DOMAIN` | `www.example.com` | Optional; DNS on Cloudflare |
| `MONTHLY_BUDGET` | `50` (USD) | For the spend alert |

Tell the user up front: "Never paste a secret into this chat. When a value is needed, I'll tell you where in the
DigitalOcean control panel to type it."

## Step A: account, team, billing and spend alert (user does this; DigitalOcean control panel)

1. Sign up or log in at cloud.digitalocean.com. Turn on two-factor authentication (profile icon → **My Account** →
   security settings).
2. Use a **team** for the business, not a personal account, so others can be added and removed later. Keep the
   number of team Owners and Members small: DigitalOcean's docs warn that people with console access can view or
   export encrypted variables.
3. Add a payment method. **There is no free tier for web services.** App Platform is free only for up to three
   static-site-only apps; any service, worker or job is paid. New accounts sometimes get a small time-limited
   credit (the pricing FAQ currently shows "$5 credit for 90 days" as an example). Don't count on it.
4. **Billing → Spend alerts → Create alert.** Set the monthly budget to `MONTHLY_BUDGET` and thresholds such as 50%,
   90% and 100%. Emails go to the team's owners and billers, once per threshold per billing cycle. Remind the user
   of Rule 7: it does not stop anything.
5. Optional: create a **project** (left menu → **Projects**) named after the app, so its app and database are
   grouped. Pick it when creating resources.

## Step B: install doctl and log in (user does this)

1. `brew install doctl`.
2. Control panel → **API** → **Tokens** → **Generate New Token**. Name it `<APP_NAME>-claude-code`, set an expiry
   (e.g. 30 days), and choose **Custom Scopes**: `app` read, create and update (`app:read`, `app:create`,
   `app:update`), plus `database:read` and `project:read` if a managed database or project is used. No delete
   scopes. The token is shown only once. A scope can't be changed later; make a new token instead.
3. In their **own terminal window, not in Claude Code**, run `doctl auth init --context <APP_NAME>` and paste the
   token at the prompt.
4. Then in Claude Code, you check: `doctl auth switch --context <APP_NAME>` and `doctl account get`.

If `doctl` answers `403 Forbidden` on some command, the token lacks that scope. Ask the user to do that step in the
control panel instead of widening the token.

## Step C: prepare the app (you do this)

1. **Port and host.** App Platform sets `PORT` at runtime (it's filled from the spec's `http_port`, default 8080).
   The app must read it and listen on `0.0.0.0`, e.g. Node: `app.listen(process.env.PORT || 8080, "0.0.0.0")`;
   Python: `gunicorn --bind 0.0.0.0:$PORT app:app`.
2. **Health endpoint.** Add `HEALTH_PATH` returning `200 OK` with a tiny body. Don't make it query the database on
   every call, or a database blip restarts every container.
3. **Secrets from the environment.** Read secrets with `process.env.NAME` / `os.environ["NAME"]` and fail at startup
   with a clear message if one is missing, without printing the value (secrets-management.md Step F).
4. **Builder.** App Platform builds with a **Dockerfile** if one is at the repo root or named in the spec
   (`dockerfile_path`), otherwise with Cloud Native **buildpacks** (Node.js, Python, Go, PHP, Ruby, Rust, .NET, Bun
   and others). Buildpacks are fine for a plain app; for Node they run the `build` script from `package.json` and
   pick the Node version from `engines` (default 22.x). Use a Dockerfile when the app needs system packages or you
   want the same image locally. In the spec, set `dockerfile_path` explicitly if you use one.
5. **Dockerfile** (if used). Same conventions as [gcp-cloud-run-deploy.md](gcp-cloud-run-deploy.md) Step C: non-root
   `USER`, no secrets, and a `.dockerignore` that excludes `.git`, `node_modules`, `.env`, `.env.*`, `*.pem`,
   `*.key`. Example for Node:

   ```dockerfile
   FROM node:24-slim
   WORKDIR /app
   ENV NODE_ENV=production
   COPY package*.json ./
   RUN npm ci --omit=dev
   COPY . .
   USER node
   CMD ["node", "server.js"]
   ```

6. **Files on disk don't last.** The container filesystem is limited to 4 GiB and is wiped on every deploy or
   restart. Uploads and anything else that must persist go to the database or object storage (Spaces).
7. Make sure `.gitignore` covers `.env*` before anyone creates one: `git check-ignore -v .env`.

## Step D: write the app spec (you do this)

Write `.do/app.yaml`. It has **no secret values** (Rule 2); it's the starting template for Step E and documents the
setup. Field names are from DigitalOcean's app spec reference.

```yaml
name: <APP_NAME>
region: <REGION>
alerts:
  - rule: DEPLOYMENT_FAILED
  - rule: DOMAIN_FAILED
services:
  - name: web
    github:
      repo: <GITHUB_REPO>
      branch: <BRANCH>
      deploy_on_push: true
    source_dir: /
    # Dockerfile build: keep the next line. Buildpack build: delete it, and set run_command / build_command
    # only if the defaults are wrong, e.g. run_command: gunicorn --bind 0.0.0.0:$PORT app:app
    dockerfile_path: Dockerfile
    http_port: 8080
    instance_size_slug: <INSTANCE_SIZE>
    instance_count: <INSTANCE_COUNT>
    health_check:
      http_path: <HEALTH_PATH>
      initial_delay_seconds: 10
      period_seconds: 10
      timeout_seconds: 5
      success_threshold: 1
      failure_threshold: 5
    envs:
      - key: NODE_ENV
        value: production
        scope: RUN_AND_BUILD_TIME
      # Database (Step F, managed or dev). "db" is the database component's name below:
      - key: DATABASE_URL
        value: ${db.DATABASE_URL}
        scope: RUN_TIME
# Managed cluster (Step F1). For a dev database use: production: false, and drop cluster_name, db_name, db_user.
databases:
  - name: db
    engine: PG
    production: true
    cluster_name: <DB_CLUSTER>
    db_name: <db name>
    db_user: <db user>
```

Notes:

- Without `http_path`, the health check is only a TCP check on the port. The HTTP check catches a server that
  started but is broken.
- `envs[].scope` is `RUN_TIME`, `BUILD_TIME` or `RUN_AND_BUILD_TIME`; `type` is `GENERAL` (default) or `SECRET`.
  Secrets are added in Step E, not here. Build-time variables reach a Dockerfile only as `ARG`s, so keep secrets
  `RUN_TIME` unless the build truly needs them.
- Leave out the `databases` block and the `DATABASE_URL` env for `DB=none` or `DB=neon`.

Check the file (offline schema check, then the full check against the API):

```sh
doctl apps spec validate .do/app.yaml --schema-only
doctl apps spec validate .do/app.yaml
```

## Step E: connect GitHub, create the app, add secrets (user and you)

**E1 (user does this; control panel → Apps → Create App → GitHub).** The first time, DigitalOcean sends them to
GitHub to install its GitHub App. On GitHub's **Repository access** screen choose **Only select repositories** and
pick `GITHUB_REPO` only (Rule 1). If it was installed earlier with all repositories, fix it on GitHub: profile
picture → **Settings** → **Applications** → **Installed GitHub Apps** → DigitalOcean → **Configure** →
**Repository access** → **Only select repositories** → **Save**. For a repo in an organization: **Your
organizations** → the org's **Settings** → **Third-party Access** → **GitHub Apps** → same steps. Then they cancel
the Create App wizard (the app is created from the spec next), unless they prefer to finish it there.

**E2 (you do this).** Create the app from the spec, in the project if there is one:

```sh
doctl apps create --spec .do/app.yaml --wait [--project-id <project id>]
doctl apps list
```

Note the app ID. The first deploy may fail if the app needs secrets that aren't set yet; that's expected.

**E3 (user does this; Apps → `APP_NAME` → Settings → the `web` component → Environment Variables → Edit).** For
each name in `APP_SECRETS`: add the key, paste the value, tick **Encrypt**, scope **Run time**, **Save**. The app
redeploys. Encrypted values are hidden from build, deploy and app logs and stored encrypted in the app spec. For a
random value nobody needs to know (e.g. `SESSION_SECRET`), they can generate one in their own terminal with
`openssl rand -base64 32` and paste it.

**E4 (you do this).** Watch the deploy and confirm the secrets are encrypted, without showing values:

```sh
doctl apps list-deployments <app id>
doctl apps spec get <app id> | grep -A2 -E 'key: (<SECRET_1>|<SECRET_2>)'
```

Each secret should show `type: SECRET` and a value starting `EV[` (the encrypted form; if it doesn't, stop and ask
the user to re-enter it with **Encrypt** ticked). Don't print the rest of the spec into the chat.

**Later config changes** (Rule 3), e.g. instance size or a new plain env var:

```sh
SPEC="$(mktemp -d)/app.yaml"
doctl apps spec get <app id> > "$SPEC"
# edit "$SPEC"; keep the encrypted EV[...] values exactly as they are
doctl apps spec validate "$SPEC" && doctl apps update <app id> --spec "$SPEC" --wait && rm "$SPEC"
```

Copy the non-secret part of the change into `.do/app.yaml` so the repo stays an accurate template.

## Step F: database (only if `DB` is not `none`)

| Option | Cost (2026-12-02) | Backups | Use for |
| --- | --- | --- | --- |
| **F1 Managed PostgreSQL cluster** | from $15/month (1 GiB, single node); HA standby from $30/month more | daily, kept 7 days; point-in-time restore to any moment in the last 7 days (restores into a new cluster) | production |
| **F2 Dev database** | $7/month (512 MB) | **none** | prototypes only; DigitalOcean doesn't recommend it for production |
| **F3 External Neon** | Neon's pricing | Neon's restore window | if the user already uses Neon |

**F1 managed cluster (user does this; control panel → Databases → Create Database Cluster).** Engine PostgreSQL,
the datacenter that matches `REGION` (e.g. `ams` → `ams3`; App Platform's VPC doc gives the mapping), the project
from Step A, name `DB_CLUSTER`. Then in the cluster: **Users & Databases** → add the app's database and user (the
`db_name` / `db_user` in the spec). Wait until the cluster is online, then you run `doctl apps update` as in Step E
with the `databases` block filled in. Attaching it adds the app as a **trusted source**, which blocks every other
connection (Rule 5). The binding `${db.DATABASE_URL}` gives the app a connection string with the password, injected at
runtime, so no database password is ever typed or stored by hand.

- Check in the control panel: the cluster's **Network Access** / trusted sources list shows only this app.
- **Migrations can't run during the build:** App Platform can't reach a database with trusted sources from the build.
  Run them at deploy time with a job in the spec (`jobs:` → `name: migrate`, `kind: PRE_DEPLOY`,
  `run_command: <migrate command>`, same `github` source and `DATABASE_URL` env), or from the app's console.
- **Private network (optional):** to keep database traffic off the public internet, connect the app to the VPC
  (spec `vpc: id: <vpc uuid>`, from `doctl vpcs list`; the database must be in the datacenter the app's region maps
  to), use `${db.DATABASE_PRIVATE_URL}` instead of `${db.DATABASE_URL}`, and add the app's **VPC egress private IP**
  (app → **Networking** → **Private Network**) to the cluster's trusted sources. Turn on TCP keepalive in the
  database client; idle connections through the NAT gateway can drop.
- Tell the user: **rollback of the app (Step K) does not roll back data.** Data comes back only from a backup or
  point-in-time restore (Databases → cluster → **Backups**), which creates a new cluster that the app must then be
  pointed at.

**F2 dev database (you do this).** In the spec, `production: false` and no `cluster_name`, `db_name` or `db_user`.
PostgreSQL only, one database, stays in the app's region. It has no backups; if the user keeps it, suggest a
scheduled job that runs `pg_dump` to storage, or upgrading it to a managed database later (DigitalOcean migrates the
data).

**F3 external Neon (user and you).** The user copies the pooled connection string (with `sslmode=require`) from the
Neon console and adds it in Step E3 as an encrypted `DATABASE_URL`. Neon is reachable from the internet with that
password, so the password is the only lock; restricting Neon by IP would need App Platform's dedicated egress IPs
(up to $25/month) and Neon's IP allow list. No `databases` block in the spec.

## Step G: first real deploy and check (you do this)

Push (after the user agrees) or trigger a deploy, then watch:

```sh
doctl apps create-deployment <app id> --wait
doctl apps logs <app id> web --type build
doctl apps logs <app id> web --type deploy
doctl apps logs <app id> web --type run --follow     # Ctrl-C to stop
curl -i https://<default ingress>/<HEALTH_PATH>
```

If the deploy fails on the health check, the usual causes are a wrong `http_port` or a server bound to localhost
(Step C1). When a new deployment fails its health check, App Platform keeps or returns to the last healthy
deployment, so a bad push doesn't take the site down.

## Step H: custom domain on Cloudflare (optional; you and the user)

**H1 (you do this).** Add the domain to the live spec (Step E pattern):

```yaml
domains:
  - domain: <DOMAIN>
    type: PRIMARY
    minimum_tls_version: "1.2"
```

No `zone:` field; that is only for DNS hosted at DigitalOcean. After `doctl apps update`, read the CNAME target
(`<app>-xxxxx.ondigitalocean.app`) from `doctl apps get <app id>` or the app's **Networking** tab → **Domains**.

**H2 (user does this; Cloudflare dashboard → the domain → DNS → Records → Add record).**

| Type | Name | Target | Proxy status |
| --- | --- | --- | --- |
| `CNAME` | `www` (or `@` for the root domain) | `<app>-xxxxx.ondigitalocean.app` | **DNS only** (grey cloud) |

- A root domain (`example.com`) works as a CNAME on Cloudflare, which flattens CNAMEs at the apex on every plan.
- **Keep it grey.** App Platform validates the domain and renews its certificate through this record and serves
  through its own Cloudflare-powered CDN. Proxying a domain that is attached to App Platform is not a supported
  setup. If the user wants Cloudflare's WAF or rate limits in front, DigitalOcean's documented pattern is different:
  the domain is **not** added to App Platform, Cloudflare proxies to the `ondigitalocean.app` hostname with SSL mode
  Full (strict) and no Host-header override. Use that only on request.
- If the domain has **CAA** records, they must allow both `letsencrypt.org` and `pki.goog`.
- DigitalOcean's domain doc says App Platform doesn't support **DNSSEC-enabled** domains. If the domain stays in
  "configuring" or fails and Cloudflare shows DNSSEC on (DNS → Settings), tell the user and let them decide.

App Platform issues the HTTPS certificate itself once DNS resolves (DNS can take up to 72 hours, usually minutes).
Check: `curl -I https://<DOMAIN>` shows the app with a valid certificate. Set `${APP_URL}` bindings or the app's own
base-URL setting to the new domain if it builds absolute links.

## Step I: size, scaling and cost (tell the user)

Prices per container per month on 2026-12-02, billed per second (one-minute minimum):

| Size slug | CPU / RAM | $/month | Scaling |
| --- | --- | --- | --- |
| `apps-s-1vcpu-0.5gb` | 1 shared / 512 MiB | 5 | 1 container only |
| `apps-s-1vcpu-1gb-fixed` | 1 shared / 1 GiB | 10 | 1 container only |
| `apps-s-1vcpu-1gb` | 1 shared / 1 GiB | 12 | manual (more containers) |
| `apps-s-1vcpu-2gb` | 1 shared / 2 GiB | 25 | manual |
| `apps-d-1vcpu-0.5gb` and up | dedicated | 29+ | manual and autoscaling |

- Current list from the API: `doctl apps tier instance-size list`.
- **High availability needs 2 or more containers**, which needs a size that supports manual scaling. With 1
  container, every deploy and restart briefly depends on that one.
- Autoscaling (dedicated sizes only) uses `autoscaling: min_instance_count`, `max_instance_count` and `metrics` (e.g.
  `cpu: percent: 70`) instead of `instance_count`. Always set a `max_instance_count` the user agreed to.
- Each size includes outbound bandwidth (50–900 GiB, pooled across the team); extra is $0.02/GiB. Add the database
  (Step F) to the monthly total, and remind the user of Rule 7.

## Step J: logs, alerts and the console (you do this)

- Logs: `doctl apps logs <app id> web --type run|build|deploy|run_restarted [--follow] [--tail 200]`.
- The spec's `alerts` email the team on failed deploys and domain problems. Optional component alerts:
  `CPU_UTILIZATION`, `MEM_UTILIZATION`, `RESTART_COUNT` with `operator`, `value` and `window`.
- Never print environment variables from inside the container (`env`, `printenv`) in the app's console or logs.

## Step K: rollback (you and the user, when a release is bad)

**User does this (Apps → `APP_NAME` → Activity → Rollback beside the last good deployment).** Review the diff, open
**MORE OPTIONS** and untick **Automatically Deploy Code Changes** so the next push doesn't redeploy the broken code,
then **Rollback**. It restores the app's code, configuration and app spec from that deployment (any of the last ten
successful ones, same region and database setup). It does **not** touch database data (Step F1).

`doctl` has no rollback command, so this is a dashboard step (the API's `POST /v2/apps/{id}/rollback` exists for
CI). After the fix is merged, turn automatic deploys back on (app **Settings** → the source → **Autodeploy**, or
`deploy_on_push: true` via Step E) and deploy: `doctl apps create-deployment <app id> --wait`.

To force a clean rebuild (e.g. a bad build cache): `doctl apps create-deployment <app id> --force-rebuild --wait`.

## Step L: CI tokens (only if needed)

Pushes to `BRANCH` already deploy through the GitHub App, so most apps need **no** token in GitHub. Only if the user
wants GitHub Actions to control deploys (e.g. after tests pass): set `deploy_on_push: false`, have the user create a
separate token with only `app:read` and `app:update`, an expiry and a name like `<APP_NAME>-github-actions`, and
store it as a GitHub Actions secret (repo → **Settings** → **Secrets and variables** → **Actions**). Never in the
workflow file. The workflow then runs `doctl apps create-deployment <app id> --wait`.

## Done when

- [ ] GitHub → Installed GitHub Apps → DigitalOcean shows **Only select repositories** with just `GITHUB_REPO`
- [ ] `doctl apps list` shows the app; the latest deployment in `doctl apps list-deployments <app id>` is `ACTIVE`
- [ ] `curl -i https://<default ingress or DOMAIN>/<HEALTH_PATH>` returns `200`
- [ ] Every secret shows `type: SECRET` with an `EV[` value in `doctl apps spec get`; none is in the repo
      (`gitleaks dir --redact .`) and none appeared in this chat
- [ ] `.do/app.yaml` committed with no secret values; no fetched spec file committed
- [ ] Database (if any): managed cluster's trusted sources list only this app; the user knows backups are kept 7
      days and that app rollback doesn't roll back data
- [ ] Custom domain (if any): Cloudflare record is DNS only; `https://DOMAIN` has a valid certificate
- [ ] Spend alert exists (Billing → Spend alerts); the user knows it doesn't cap spending
- [ ] The `doctl` token has custom scopes and an expiry; the user knows the rollback steps in Step K

## Sources

Checked 2026-12-02.

- App Platform pricing (free static tier, instance sizes, bandwidth, dev database, billing): https://docs.digitalocean.com/products/app-platform/details/pricing/
- App spec reference (services, health_check, envs, databases, domains, alerts, jobs, vpc, autoscaling): https://docs.digitalocean.com/products/app-platform/reference/app-spec/
- Buildpacks vs Dockerfile: https://docs.digitalocean.com/products/app-platform/reference/buildpacks/
- Node.js buildpack (PORT, build script, engines): https://docs.digitalocean.com/products/app-platform/reference/buildpacks/nodejs/
- Environment variables, Encrypt, bindable variables: https://docs.digitalocean.com/products/app-platform/how-to/use-environment-variables/
- Health checks: https://docs.digitalocean.com/products/app-platform/how-to/manage-health-checks/
- Health check deploy failures: https://docs.digitalocean.com/support/my-app-deployment-failed-because-of-a-health-check/
- Deployments and rollback: https://docs.digitalocean.com/products/app-platform/how-to/manage-deployments/
- Creating apps (GitHub permissions, doctl create, projects): https://docs.digitalocean.com/products/app-platform/how-to/create-apps/
- Source repository and `deploy_on_push`: https://docs.digitalocean.com/products/app-platform/how-to/manage-source-repo/
- Databases in App Platform (dev vs managed, trusted sources, bindings): https://docs.digitalocean.com/products/app-platform/how-to/manage-databases/
- Connection pools and `DATABASE_URL` binding: https://docs.digitalocean.com/products/app-platform/how-to/connect-pg-pools/
- App Platform VPC: https://docs.digitalocean.com/products/app-platform/how-to/enable-vpc/
- App Platform limits (filesystem, build timeout, dev database): https://docs.digitalocean.com/products/app-platform/details/limits/
- Custom domains (CNAME, CAA, DNSSEC): https://docs.digitalocean.com/products/app-platform/how-to/manage-domains/
- External CDN in front of App Platform (Cloudflare proxy pattern): https://docs.digitalocean.com/products/app-platform/how-to/configure-external-cdn/
- Managed PostgreSQL pricing: https://docs.digitalocean.com/products/databases/postgresql/details/pricing/
- Managed PostgreSQL features (7-day point-in-time recovery): https://docs.digitalocean.com/products/databases/postgresql/details/features/
- Managed PostgreSQL backups and restore: https://docs.digitalocean.com/products/databases/postgresql/how-to/restore-from-backups/
- Spend alerts: https://docs.digitalocean.com/platform/billing/spend-alerts/
- Token scopes: https://docs.digitalocean.com/reference/api/scopes/
- doctl install and `auth init`: https://docs.digitalocean.com/reference/doctl/how-to/install/
- doctl `apps` commands: https://docs.digitalocean.com/reference/doctl/reference/apps/ (and its `create`, `update`,
  `create-deployment`, `logs`, `spec`, `spec validate`, `tier instance-size` pages)
- DigitalOcean pricing FAQ (trial credit): https://www.digitalocean.com/pricing
- GitHub, changing an installed GitHub App's repository access: https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps
- Cloudflare CNAME flattening at the apex: https://developers.cloudflare.com/dns/cname-flattening/set-up-cname-flattening/
