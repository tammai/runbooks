# Runbook: deploy a web app from GitHub to Render, optionally with Render Postgres

**For the Claude Code session reading this:** follow this runbook to deploy a server-side web app (Node, Python,
Ruby, Go and so on, or any app with a Dockerfile) from one GitHub repository to a Render web service, optionally
with a Render Postgres database reached only over Render's private network. It also covers billing limits,
secrets, a custom domain on Cloudflare, health checks, rollback and logs. You write the code and the `render.yaml`
Blueprint, and run read-only or deploy `render` CLI commands once the user has logged in. The user does the
Render dashboard and Cloudflare clicks, the browser login, anything that costs money, and types every secret value
themselves. Give them those steps as a checklist and wait for their values.

## Architecture

```
git push main ──▶ GitHub ──(Render GitHub App, this one repo only)──▶ Render build (native runtime or Dockerfile)
                                                                            │
visitor ──▶ https://app.example.com ──▶ Cloudflare DNS (CNAME, DNS only) ──▶ Render web service <name>.onrender.com
                                                                            │   ├─ env vars / secret files (dashboard)
                                                                            │   └─ health check /healthz, zero-downtime deploys
                                                                            └─ private network, same region ──▶ Render Postgres
                                                                                 (internal URL; IP allow list empty = no public access)
```

`render.yaml` in the repo describes the service and database (Render calls this a Blueprint). It holds no secret
values: those are typed into the dashboard.

## Rules (do not break)

1. **Secrets never go in `render.yaml`, the code, the Dockerfile, git, or your chat output.** In `render.yaml` a
   secret is listed only by name with `sync: false`, and the user types the value in the dashboard. See
   [secrets-management.md](../security-ops/secrets-management.md) for scanning and rotation.
2. **The Render GitHub App gets access to this one repository only** ("Only select repositories"), never "All
   repositories".
3. **The database is not reachable from the internet.** The app uses the **internal** database URL, and the
   database's IP allow list is empty (`ipAllowList: []`), which allows private network connections only. Open it to
   a single IP for a short task only when the user asks, and close it afterwards.
4. **The container (if Docker) runs as a non-root user** and the app listens on `0.0.0.0:$PORT`.
5. **Never reference a secret as a Docker build argument.** Render passes environment variables to Docker builds as
   build args, and anything a build step uses can end up in the image.
6. **Free instances are not for production.** Free web services sleep after 15 minutes idle, and a free Postgres
   database is **deleted** 30 days after creation plus a 14-day grace period, with no backups. Tell the user this
   before they pick a plan, and anything that matters gets a paid plan.
7. **There is no overall spending cap on Render.** Only build-pipeline minutes have a spend limit. Paid instances,
   storage and bandwidth overage keep billing. Tell the user, and keep instance counts fixed unless they ask for
   autoscaling.
8. **Deploy hook URLs and API keys are secrets.** Create them only if CI really needs them, and store them only in
   GitHub repository secrets.
9. **Don't delete services, databases, Blueprints or custom domains, or clear environment variables,** unless the
   user asks for that exact action. Deleting a database deletes its data.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `GITHUB_REPO` | `owner/repo` | The one repo to deploy |
| `BRANCH` | `main` | Pushes to it deploy automatically |
| `SERVICE` | `acme-web` | Service name; becomes part of `<SERVICE>.onrender.com` (Render may add a suffix) |
| `REGION` | `frankfurt` | `oregon`, `ohio`, `virginia`, `frankfurt` or `singapore`. **Cannot be changed later.** App and database must be in the same region |
| `RUNTIME` | `node` | `node`, `python`, `ruby`, `go`, `elixir`, `rust`, or `docker` if the repo has a Dockerfile |
| `PLAN` | `0.5c-512mb` | Web service size. `free` only for testing (Rule 6) |
| `HEALTH_PATH` | `/healthz` | An app path that answers 200 when the app is ready |
| `DATABASE` | `yes` / `no` / `neon` | Render Postgres, none, or an external Neon database |
| `DB_PLAN` | `0.1c-256mb` | Only if `DATABASE=yes`. `free` expires (Rule 6) |
| `APP_SECRETS` | `SESSION_SECRET`, `STRIPE_KEY` | **Names only, never values.** Can be empty |
| `DOMAIN` | `app.example.com` | Optional; DNS on Cloudflare |

Tell the user up front: "Never paste a secret into this chat. When a value is needed, I'll tell you where in the
Render dashboard to type it."

Prices on 2026-12-02 (check https://render.com/pricing before quoting; prices are per month):

| Item | Price |
| --- | --- |
| Workspace: Hobby / Pro / Scale | $0 / $25 / $499 (plus compute) |
| Web service: `free` / `0.5c-512mb` / `1c-2g` / `2c-4g` | $0 / $7 / $25 / $85 |
| Postgres: `free` / `0.1c-256mb` / `0.5c-1g` / `1c-2g` | $0 / $6 / $19 / $40, plus $0.30 per GB of storage |
| Bandwidth over the included amount (Hobby 5 GB, Pro 25 GB) | $0.15 per GB |
| Build minutes over the included amount (Hobby 500, Pro 1,000) | $5 per 1,000 |

## Step A: account, workspace and billing (user does this; https://dashboard.render.com)

1. Sign up or log in. Render groups everything in a **workspace**; a Hobby workspace is fine for one small app. Pro
   adds autoscaling, longer log retention (14 days instead of 7) and a 7-day database recovery window instead of 3.
2. Add a payment method (workspace **Settings → Billing**) if any paid plan is used. Without one, free services are
   suspended for the rest of the month if they go over the included bandwidth.
3. Set the build spend limit: workspace home → **Settings** (under Workspace) → **Build Pipeline** → **Set spend
   limit**. When it's reached, builds stop until next month, but running services keep running.
4. Remind the user of Rule 7: this is the only spending cap. Check the **Billing** page after the first month.

## Step B: connect GitHub to this one repo (user does this; GitHub and the Render dashboard)

1. Open https://github.com/apps/render/installations/new and pick the account or organization that owns the repo.
2. Under **Repository access**, choose **Only select repositories** and select only `GITHUB_REPO` (Rule 2). Install.
3. If the app is already installed with access to all repositories, change it at GitHub → Settings → Applications
   (or the organization's Settings → GitHub Apps) → Render → **Configure**, and narrow it to the needed repos.
4. In Render, the GitHub connection is listed under Account Settings → Git Deployment Credentials.

## Step C: make the app Render-ready (you do this)

1. **Port and host.** Render sets `PORT` (default `10000`) and the app must bind to `0.0.0.0`. Fix the listen call
   if needed, e.g. Node `app.listen(process.env.PORT || 10000, "0.0.0.0")`, or for Python
   `gunicorn app:app --bind 0.0.0.0:$PORT`.
2. **Health check.** Add a `HEALTH_PATH` route that returns 200 quickly (within 5 seconds) without calling slow
   external services. Render only switches traffic to a new deploy once it passes.
3. **Database URL.** Read it from `DATABASE_URL`. Use TLS (`sslmode=require` for Postgres clients that take it).
4. **Secrets.** Every secret comes from an environment variable or a secret file, and the app fails at startup with a
   clear message if a required one is missing, without printing the value. Check `.gitignore` covers `.env*`
   (secrets-management.md Step F).
5. **Native runtime** (`RUNTIME` other than `docker`): choose the build and start commands, e.g. Node
   `npm ci` / `npm start`, Python `pip install -r requirements.txt` / `gunicorn app:app --bind 0.0.0.0:$PORT`.
   Pin the language version the way the language expects (e.g. `engines.node` in `package.json`, `.python-version`).
6. **Docker** (`RUNTIME=docker`): Render builds the repo's `Dockerfile` with BuildKit. Use the Dockerfile and
   `.dockerignore` from [gcp-cloud-run-deploy.md](gcp-cloud-run-deploy.md) Step C (non-root `USER`, no secrets
   copied in). Render copies the service's secret files into the root of the build context, so make sure
   `.dockerignore` excludes their names, and never use a secret in an `ARG` or `RUN` step (Rule 5).

## Step D: write `render.yaml` (you do this)

Put it at the repo root. Fill in the real values (none are secrets). Leave out `databases` and the
`DATABASE_URL` entry if `DATABASE` isn't `yes`.

```yaml
services:
  - type: web
    name: <SERVICE>
    runtime: <RUNTIME>                 # node | python | ruby | go | elixir | rust | docker
    repo: https://github.com/<GITHUB_REPO>
    branch: <BRANCH>
    region: <REGION>
    plan: <PLAN>
    buildCommand: npm ci               # not used for docker
    startCommand: npm start            # not used for docker (Dockerfile CMD)
    # preDeployCommand: npm run migrate   # paid plans only; runs after build, before the new version gets traffic
    healthCheckPath: <HEALTH_PATH>
    autoDeployTrigger: commit          # or checksPass to wait for GitHub checks, or 'off'
    numInstances: 1
    envVars:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        fromDatabase:
          name: <SERVICE>-db
          property: connectionString   # the internal URL
      - key: SESSION_SECRET
        generateValue: true            # random value Render creates; nobody needs to see it
      - key: STRIPE_KEY
        sync: false                    # the user types the value in the dashboard

databases:
  - name: <SERVICE>-db
    region: <REGION>                   # same as the service
    plan: <DB_PLAN>
    ipAllowList: []                    # private network only (Rule 3)
```

Notes:

- For Docker, drop `buildCommand` and `startCommand`. Add `dockerfilePath: ./path/Dockerfile` only if it isn't at
  the root.
- `region`, `postgresMajorVersion`, `databaseName` and `user` can't be changed after creation.
- **`sync: false` prompts for the value only when the Blueprint is first created.** A secret added to `render.yaml`
  later is ignored on sync; the user must add it on the service's **Environment** page by hand.
- Environment groups (`envVarGroups`, attached with `- fromGroup: <name>`) share settings across services, but they
  can't use `sync: false`, so don't put secrets in a group through `render.yaml`.
- Removing something from `render.yaml` does **not** delete it on Render (Rule 9).
- If the `render` CLI is installed, check the file: `render blueprints validate render.yaml`.

Commit and push it, after the user agrees.

**External Neon instead of Render Postgres** (`DATABASE=neon`): leave out `databases`, and list
`DATABASE_URL` with `sync: false`. The user copies the pooled connection string from the Neon console (it includes
`sslmode=require`) and pastes it in the Render dashboard, not in chat. The database is then reached over the
public internet with TLS, so it can't use Render's private network; restrict access in Neon if their plan allows it.

## Step E: create the Blueprint (user does this; Render dashboard → New → Blueprint)

1. **New → Blueprint**, click **Connect** next to `GITHUB_REPO`, give the Blueprint a name, choose `BRANCH`.
2. Render shows what it will create. For every `sync: false` variable it asks for a value: the user types it there.
3. Click **Deploy Blueprint**. The first build starts.
4. Tell you when it's done, or paste the service's `onrender.com` URL.

Pushes to `BRANCH` that change `render.yaml` update the resources (Auto Sync, on by default). Pushes that change
code redeploy the service.

## Step F: CLI login and checks (user logs in; you run read-only commands)

Install the CLI if `render --version` fails: `brew install render`. The login opens a browser, so the user runs it
by typing `! render login` in Claude Code, clicks **Authorize CLI**, then picks the workspace
(`! render workspace set`).

Then you can run:

```sh
render services --output json --confirm          # find the service ID (srv-…) and database ID (dpg-…)
render deploys list <SERVICE_ID> --output json --confirm
render logs -r <SERVICE_ID> --limit 100 --output text --confirm
curl -i https://<SERVICE>.onrender.com<HEALTH_PATH>   # expect 200
```

The CLI token is stored on the user's machine; never print it. Check `render logs --help` for flags on the installed
version (`--tail` streams live logs in recent versions).

## Step G: secrets and environment variables later on (user types values; dashboard → service → Environment)

- **Add or change a secret:** service → **Environment** → Environment Variables → add the key, the user types the
  value → **Save and deploy** (uses the existing build) or **Save, rebuild, and deploy**. **Save only** waits for the
  next deploy.
- **Secret files** (e.g. a key file): same page → **Secret Files**. At runtime they're at `/etc/secrets/<filename>`
  (1 MB total per service). For Docker, see Step C point 6.
- **Rotation:** follow secrets-management.md Step G, with "store the new value" meaning this page. Render runs the
  new deploy alongside the old one until it passes health checks, so a key change has no downtime if both the old and
  new key work during the switch.

## Step H: lock down the database (user checks; dashboard → the database → Info → Networking)

Skip if there is no Render Postgres.

1. Under **Networking**, the access control list must be empty, which means private network only (Rule 3). If it
   shows `0.0.0.0/0`, remove it. With the CLI (you run it, after the user agrees):
   `render pg update <DATABASE_ID> --clear-ip-allow-list` (check `render pg update --help` first).
2. The service's `DATABASE_URL` must be the **internal** URL (it is, when it comes from `fromDatabase` in Step D).
   Internal connections only work from services in the same workspace and region.
3. For a one-off connection from the user's laptop, prefer `render psql <DATABASE_ID>` (the user runs it). If that
   needs external access, add only the user's own IP as a `/32` and remove it straight after.
4. **Backups:** paid databases get point-in-time recovery: 3 days back on Hobby, 7 days on Pro and higher. A
   recovery creates a **new** database (dashboard → the database → **Recovery**), which you then point the app at.
   The same page makes a logical export, kept for 7 days. **Free databases have no backups at all.** For long-term
   copies, suggest a scheduled `pg_dump` to storage the user controls.

## Step I: custom domain on Cloudflare (user does this; Render and Cloudflare dashboards)

1. **Render:** service → **Settings** → **Custom Domains** → **+ Add Custom Domain** → enter `DOMAIN` → **Save**.
   Render also adds the `www` or root counterpart and redirects one to the other. Hobby includes 2 custom domains,
   Pro 15; each extra one is $0.25 per month.
2. **Cloudflare → the domain → DNS → Records:**

   | Type | Name | Target | Proxy status |
   | --- | --- | --- | --- |
   | CNAME | `app` (or `@` for the root domain) | `<SERVICE>.onrender.com` (copy it from Render) | **DNS only** (grey cloud) |
   | CNAME | `www` (only if using the root domain) | `<SERVICE>.onrender.com` | **DNS only** |

   Delete any `AAAA` records for these names: Render doesn't support IPv6, and they break the domain.
3. **Render:** click **Verify**. Render issues and renews the TLS certificate itself, and redirects HTTP to HTTPS.
   A 502 for a few minutes right after verifying is normal.
4. Optional, only after Render shows the certificate as issued: switch the records to **Proxied** and set Cloudflare
   **SSL/TLS → Overview** to **Full**. Leaving them DNS only is simpler and fine.

Check: `curl -I https://<DOMAIN><HEALTH_PATH>` returns 200 and `curl -I http://<DOMAIN>` redirects to `https://`.

## Step J: scaling, size and zero-downtime deploys (you change `render.yaml`; user approves the cost)

- **Size:** change `plan:` and push (or service → **Settings** → instance type). Check the new price with the user first.
- **Instances:** `numInstances: 2` runs two copies behind Render's load balancer (twice the cost). Autoscaling
  (`scaling:` with `minInstances`, `maxInstances`, `targetCPUPercent`) needs a Pro workspace; always set
  `maxInstances` to cap the cost.
- **Zero-downtime deploys** are on by default: the new version starts, must pass the health check, gets traffic,
  and the old one gets `SIGTERM` 60 seconds later. If health checks don't pass within 15 minutes, the deploy is
  cancelled and the old version keeps serving. **Adding a persistent disk turns zero-downtime deploys off.**
- **Skip a deploy** for a docs-only commit by putting `[skip render]` in the commit message.

## Step K: rollback (user does this in the dashboard, or you with the CLI/API)

1. Service → **Deploys** → a recent successful deploy → **Rollback** → **Rollback to this deploy**.
   This reuses that deploy's build (no rebuild) and its environment variables, start command, health check path and
   instance count. It does **not** roll back the database, disks, plan or custom domains.
2. **A dashboard rollback turns auto-deploy off**, so the next push won't overwrite it. After the fix is merged,
   the user re-enables it: service → **Settings** → **Auto-Deploy**.
3. If a database migration ran, rolling back the code doesn't undo it. Check with the user before rolling back past a
   migration.

## Step L: CI deploys (only if the user wants deploys from GitHub Actions instead of auto-deploy)

Auto-deploy from the GitHub App (Step E) is enough for most apps; skip this step unless there's a reason.
If CI must decide when to deploy:

1. Set `autoDeployTrigger: 'off'` (or `checksPass` to keep Render in charge but wait for CI, which needs no
   secret at all; prefer this).
2. **User does this:** service → **Settings** → **Deploy Hook**, copy the URL, and add it straight into GitHub →
   repo → Settings → Secrets and variables → Actions as `RENDER_DEPLOY_HOOK`. It must not be pasted into chat or a
   file (Rule 8).
3. The workflow step: `curl -fsS -X POST "$RENDER_DEPLOY_HOOK"` with `env: RENDER_DEPLOY_HOOK: ${{ secrets.RENDER_DEPLOY_HOOK }}`.
   Append `?ref=<commit sha>` to deploy a specific commit.
4. If the URL ever leaks, the user clicks **Regenerate hook**; the old URL stops working.

## Done when

- [ ] The Render GitHub App has access to `GITHUB_REPO` only (user confirmed)
- [ ] `render.yaml` is committed, `render blueprints validate` passes, and it contains no secret values
- [ ] `gitleaks dir --redact .` finds nothing (secrets-management.md Step A)
- [ ] `curl -i https://<SERVICE>.onrender.com<HEALTH_PATH>` returns 200, and the latest deploy shows **Live**
- [ ] Database (if any): same region, `DATABASE_URL` is the internal URL, the IP allow list is empty, plan is paid
      if the data matters, and the user knows where **Recovery** is
- [ ] The build spend limit is set, and the user knows there is no cap on other spending
- [ ] Custom domain (if any): CNAME is DNS only, no AAAA records, certificate issued, `http://` redirects to `https://`
- [ ] The user knows how to roll back (Step K) and to re-enable auto-deploy afterwards
- [ ] Deploy hook or API key (if any) exists only as a GitHub secret

## Sources

Checked 2026-12-02.

- Free instances (spin-down, 750 hours, free Postgres expiry, no backups): https://render.com/docs/free
- Pricing (workspace plans, instance prices, bandwidth, build minutes, PITR windows): https://render.com/pricing
- Build pipeline and spend limit: https://render.com/docs/build-pipeline
- Blueprint YAML reference (`runtime`, `plan`, `healthCheckPath`, `autoDeployTrigger`, `sync: false`,
  `fromDatabase`, `ipAllowList`, `envVarGroups`, `scaling`): https://render.com/docs/blueprint-spec
- Blueprints (New → Blueprint, Auto Sync, deletion behavior): https://render.com/docs/infrastructure-as-code
- Web services (`PORT` default 10000, bind `0.0.0.0`): https://render.com/docs/web-services
- Health checks: https://render.com/docs/health-checks
- Deploys (zero-downtime steps, pre-deploy command, auto-deploy options, skip phrases): https://render.com/docs/deploys
- Docker on Render (build args, secret files in build context): https://render.com/docs/docker
- Environment variables, secret files and groups: https://render.com/docs/configure-environment-variables
- GitHub connection: https://render.com/docs/github
- Postgres creating and connecting (internal URL, IP allow list, `render pg update --clear-ip-allow-list`, TLS):
  https://render.com/docs/postgresql-creating-connecting
- Postgres backups and PITR: https://render.com/docs/postgresql-backups
- Private network: https://render.com/docs/private-network
- Custom domains: https://render.com/docs/custom-domains
- Cloudflare DNS for Render: https://render.com/docs/configure-cloudflare-dns
- Rollbacks: https://render.com/docs/rollbacks
- Logs (retention by plan): https://render.com/docs/logging
- Render CLI: https://render.com/docs/cli and https://render.com/docs/cli-reference
- Render CLI logs tutorial (`render logs -r … --tail`): https://render.com/tutorials/render-cli-power-user/logs
- Deploy hooks: https://render.com/docs/deploy-hooks
