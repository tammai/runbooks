# Runbook: deploy a web app from GitHub to Railway, with optional Postgres

**For the Claude Code session reading this:** follow this runbook to deploy a server-side web app (Node, Python,
Go and others, or any app with a `Dockerfile`) from one GitHub repository to Railway. Railway builds and deploys on
every push to the chosen branch. It also covers a Railway Postgres database (or an external Neon one) on the private
network, secrets as sealed variables, health checks for zero-downtime deploys, a custom domain on Cloudflare, cost
limits, rollback and logs. You write the files and run the `railway` CLI with the user's login. The user does the
browser steps (Railway sign-up and plan, GitHub App install, sealing secrets, Cloudflare DNS) and confirms anything
that costs money. Give them those steps as a checklist and wait for their values.

## Architecture

```
git push <branch> ──▶ Railway GitHub App (installed on this one repo only)
                          │
                          ▼
              build: Railpack (auto-detect) or the repo's Dockerfile
                          │
                          ▼
visitor ──▶ https://app.example.com ──▶ Railway edge (TLS) ──▶ service "web" (listens on 0.0.0.0:$PORT)
            (Cloudflare DNS, CNAME + TXT)                         │  health check /health before traffic moves
                                                                  │  sealed variables (secrets)
                                                                  ▼
                                    private network: postgres.railway.internal:5432 (no public port)
                                    service "Postgres" + volume ── scheduled backups / PITR
```

Everything sits in one Railway **project**, in its `production` **environment**. Services in the same project
environment reach each other over an encrypted private network (`<service>.railway.internal`). Nothing in another
project or environment can.

## Rules (do not break)

1. **Secrets never go in the repo, a `Dockerfile`, a `railway.ts`/`railway.json` file, a command line or your chat
   output.** They live only as Railway variables, and the user types them. Seal each one (Step G). See
   [secrets-management.md](../security-ops/secrets-management.md).
2. **Never print variable values.** Don't run `railway variable list` without the names-only filter in Step G, and
   never `railway variable list --kv`, `railway run env` or `railway config plan --show-values`.
3. **Never pass a secret into the Docker build.** Railway exposes variables to the build too, but a `Dockerfile` only
   sees one if it declares `ARG <NAME>`. Don't add `ARG` for secrets: build arguments end up in the image.
4. **The database has no public address.** Don't add Public Access / TCP Proxy to Postgres. The app connects with
   `DATABASE_URL` over the private network. If someone needs outside access for a one-off task, add it, do the task,
   and remove it the same day.
5. **The container runs as a non-root user** and listens on `0.0.0.0:$PORT`. Railway sets `PORT`.
6. **The GitHub App gets access to this one repository only**, never "All repositories".
7. **Set a usage limit before the first deploy** (Step A). Railway bills by usage. A custom email alert only
   notifies. A hard limit stops spending but **takes every service in the workspace offline** when it's reached;
   tell the user this and let them choose.
8. **Don't delete services, volumes, databases, backups, domains or environments**, and don't run
   `railway config apply --confirm-destructive`, `railway down` or `railway delete`, unless the user asks for that
   exact action. A volume deleted is data gone.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `GITHUB_REPO` | `acme/web` | The repo to deploy. Private is fine |
| `BRANCH` | `main` | Every push to it deploys |
| `PROJECT_NAME` | `acme-web` | Railway project name |
| `SERVICE` | `web` | Railway service name; becomes `web.railway.internal` |
| `PLAN` | `Hobby` | `Free`, `Hobby` or `Pro`; see Step A |
| `REGION` | `southeast-asia` | Keep the app and the database in the same region |
| `DATABASE` | `railway`, `neon` or `none` | `neon` = an existing Neon Postgres the user already has |
| `APP_SECRETS` | `SESSION_SECRET`, `STRIPE_KEY` | Names only, never values. Can be empty |
| `HEALTH_PATH` | `/health` | Must return `2xx` when the app is ready |
| `DOMAIN` | `app.example.com` | Optional; DNS on Cloudflare |
| `USAGE_ALERT` / `HARD_LIMIT` | `10` / `25` (USD per month) | Hard limit is optional, minimum $10 |

Tell the user up front: "Never paste a secret into this chat. When a value is needed, I'll tell you where to type
it yourself."

## Step A: account, plan and spending limits (user does this; railway.com)

1. Sign up at railway.com (signing in with GitHub is simplest, because Step C needs a connected GitHub account).
2. Pick a plan. Current reality (check railway.com/pricing if this matters to the user):

   | Plan | Price | What it means here |
   | --- | --- | --- |
   | Trial | free, one-time $5 credit for 30 days | New accounts start here. Afterwards services stop; **Trial volumes (database data) are deleted 30 days after the trial ends** unless they move to a plan |
   | Free | $0, $1 of usage per month, no card | 1 project, up to 3 services, 0.5 GB RAM each, 0.5 GB volume. Services **sleep** after 5–10 minutes without outbound traffic (first request may get a `502`). **No custom domains**, no region choice. Fine for a demo only |
   | Hobby | $5/month, includes $5 of usage | Always-on, region choice, 2 custom domains per service, 5 GB volumes. One person only |
   | Pro | $20/month, includes $20 of usage | Team members (no seat cost), more replicas and storage, 30-day logs |

   Usage on top of the included amount: RAM $10 per GB-month, CPU $20 per vCPU-month (billed on actual use, per
   minute), egress $0.05 per GB, volumes $0.15 per GB-month. Builds are free. Railway takes credit cards only.
   Change plan at Workspace → **Plans** (railway.com/workspace/plans).
3. A company should use a Pro **workspace** (railway.com/new/workspace) so the project isn't tied to one person's
   account. Invite colleagues under the workspace's settings → **People** with the smallest role that works:
   **Deployer** can only deploy through GitHub; **Member** can change variables and settings; only **Admin** can
   delete services, volumes and projects.
4. **Usage limits** (Rule 7): Workspace → **Usage** (railway.com/workspace/usage; switch to the right workspace in
   the top-left first) → **Set Usage Limits** → under **Compute Usage** set **Custom email alert** = `USAGE_ALERT`
   and, if they want it, **Hard limit** = `HARD_LIMIT`. Railway emails at 75%, 90% and 100% of the hard limit. Once
   the limit is raised or removed, Railway redeploys the stopped services. You can check the result later with
   `railway usage limit status`.

## Step B: install the CLI and log in (user does this)

1. Install: `brew install railway` (or `npm i -g @railway/cli`). Check with `railway --version`.
2. Log in. It opens a browser, so the user runs it, typing `! railway login` in Claude Code. Without a browser,
   `railway login --browserless` prints a code to enter on any device.
3. Check: `railway whoami`.

Don't set `RAILWAY_TOKEN` or `RAILWAY_API_TOKEN` on the user's laptop; the browser login is enough.

## Step C: connect GitHub to one repo (user does this; GitHub → Railway App)

1. Open https://github.com/apps/railway-app/installations/new and pick the account or organization that owns
   `GITHUB_REPO`.
2. Under **Repository access**, choose **Only select repositories** and select `GITHUB_REPO` only (Rule 6).
   **Install** (an org owner may have to approve it).
3. If the app was installed before with "All repositories", change it at GitHub → Settings → Applications →
   Installed GitHub Apps → Railway → **Configure**.

Automatic deploys need at least one project member whose connected GitHub account can push to the repo.

## Step D: make the app ready for Railway (you do this)

1. **Port:** the app must read `PORT` and listen on `0.0.0.0`, not `127.0.0.1` or `localhost`. In Node:
   `app.listen(process.env.PORT || 8080, "0.0.0.0")`. For gunicorn: `--bind 0.0.0.0:$PORT`.
2. **Health check:** add `HEALTH_PATH` returning `200` once the app can serve. Keep it cheap. Railway calls it with
   the host name `healthcheck.railway.app`, so frameworks with an allowed-hosts list (Django `ALLOWED_HOSTS`, Rails
   host authorization) must allow that host.
3. **Database URL:** read the connection string from `DATABASE_URL`. Fail at startup with a clear message if a
   required variable is missing, without printing any value.
4. **Builder.** Railway picks it by itself:
   - **No `Dockerfile` at the repo root → Railpack** (Railway's current builder; Nixpacks is no longer the default).
     It detects Node, Python, Go, PHP, Java, Ruby, Deno, Rust, Elixir and static sites, installs dependencies and
     works out the build and start commands. Check the build log for the start command it chose. Override it in
     Step F if it's wrong.
   - **A file named exactly `Dockerfile` at the root → Docker build**, and its `CMD` is the start command. Reuse the
     conventions from [gcp-cloud-run-deploy.md](gcp-cloud-run-deploy.md) Step C:

   ```dockerfile
   FROM node:24-slim
   WORKDIR /app
   ENV NODE_ENV=production
   COPY package*.json ./
   RUN npm ci --omit=dev
   COPY . .
   # The node image ships an unprivileged "node" user. For other images, create one:
   #   RUN useradd --uid 10001 --no-create-home app   then   USER app
   USER node
   CMD ["node", "server.js"]
   ```

   Exec-form `CMD` doesn't expand `$PORT`; read it in code, or use `CMD ["/bin/sh", "-c", "exec gunicorn --bind 0.0.0.0:$PORT app:app"]`.
   No `ARG` for secrets (Rule 3). Add a `.dockerignore`:

   ```
   .git
   node_modules
   .env
   .env.*
   *.pem
   *.key
   ```

   Prefer the `Dockerfile` when you need a non-root user you can see in the repo. Railpack is fine for simple apps.
5. **Migrations:** if the app has database migrations, plan to run them as the **pre-deploy command** (Step F).
   The private network isn't available during the build, so they can't run there.
6. Make sure `.env` files are git-ignored (secrets-management.md Step F). Railway's dashboard offers to import
   variables from `.env*` files it finds in the repo root; a committed `.env` with real values is a leak to fix
   first (secrets-management.md Steps A–C).

Commit these changes on a branch and let the user merge them, or push after they agree.

## Step E: create the project, database and service (you do this)

In the repo folder:

```sh
railway init --name "$PROJECT_NAME"            # creates the project and links this folder
railway add --database postgres                # only if DATABASE=railway; deploys right away
railway add --repo "$GITHUB_REPO"              # service from GitHub; needs Step C
railway status
```

The link is saved in a local `.railway` folder; add it to `.gitignore` unless the repo will use Step F option 1
(whose files also live in `.railway/`; then ignore only what `railway config init` tells you to).

**User does this (Railway dashboard → the project → the new service → Settings):** rename the service to `SERVICE`
if needed, check **Source** shows `GITHUB_REPO` on `BRANCH`, and choose `REGION` in the region settings
(Hobby and Pro), or you run `railway scale <region>=1 --service "$SERVICE"`.
Put the Postgres service in the same region.

**Connect the app to the database.** The value is a reference, not a secret, so you can set it:

```sh
railway variable set 'DATABASE_URL=${{Postgres.DATABASE_URL}}' --service "$SERVICE" --skip-deploys
```

`Postgres` is the database service's name as shown on the canvas; match it exactly. This `DATABASE_URL` points to
`<db>.railway.internal`, the private network. Never use `DATABASE_PUBLIC_URL` (Rule 4); it exists only if someone
turned on Public Access, and it costs egress.

**`DATABASE=neon` instead:** the Neon connection string contains the password, so the user stores it as a sealed
`DATABASE_URL` in Step G. Use Neon's pooled connection string with `sslmode=require`, and pick a Neon region close to
`REGION`. Traffic to Neon goes over the internet and counts as Railway egress.

## Step F: service settings (you and the user)

Railway's old per-service config files (`railway.json` / `railway.toml`, "Config as Code") are **deprecated**: new
services can't use them, and existing services stop reading them at a hard cutoff. Railway's pages disagree on the
date: the Config as Code page says **2026-12-01**, another says 2027-01-01. Assume the cutoff has passed and the file
is ignored. Don't create one. If the repo already has one, migrate it with `railway config migrate` (see the
Infrastructure as Code page in Sources), then check in the dashboard that the service's settings are what you expect.

Settings to make, by either option below:

| Setting | Value |
| --- | --- |
| Healthcheck path | `HEALTH_PATH` |
| Healthcheck timeout | default is 300 s; lower only if the app starts fast |
| Start command | only if Railpack guessed wrong; with a `Dockerfile`, leave empty to use `CMD` |
| Pre-deploy command | the migration command, e.g. `npx prisma migrate deploy`, if there is one |
| Replicas | `1` to start |
| `RAILWAY_DEPLOYMENT_OVERLAP_SECONDS` / `RAILWAY_DEPLOYMENT_DRAINING_SECONDS` | optional variables: how long the old deploy keeps serving after the new one is live, and how long it gets after `SIGTERM` to finish requests |

### Option 1: Infrastructure as Code in the repo (you do this)

Railway's replacement is a TypeScript file, `.railway/railway.ts`, that the CLI compares with the live project and
applies. It needs the `railway` npm package in the repo (`npm install --save-dev railway`), so it suits Node repos
best. Railway doesn't read it during deploys: changes apply only when someone runs `railway config apply`.

**Start by importing what Steps E made**, so names match and nothing gets deleted:

```sh
railway config pull          # writes .railway/railway.ts; existing values appear as preserve()
```

Then edit the service entry. A typical result:

```ts
import { defineRailway, github, postgres, preserve, project, service } from "railway/iac";

export default defineRailway(() => {
  const db = postgres("Postgres");
  const web = service("web", {
    source: github("acme/web", { branch: "main" }),
    healthcheck: "/health",
    healthcheckTimeout: 120,
    preDeploy: "npx prisma migrate deploy",
    replicas: 1,
    env: {
      NODE_ENV: "production",
      DATABASE_URL: db.env.DATABASE_URL,
      SESSION_SECRET: preserve(),   // value lives in Railway only (Step G)
    },
  });

  return project("acme-web", { resources: [web, db] });
});
```

Secrets are always `preserve()`, never a value (Rule 1). **Leaving a resource out of the file means deleting it.**

```sh
railway config plan          # read-only; values show as «hidden»
```

Show the user the plan. Apply only if it has no deletes and only the changes you intended:
`railway config apply` (it asks to confirm). Never add `--confirm-destructive` (Rule 8).

### Option 2: dashboard (user does this; Railway dashboard → the service → Settings)

Give the user the table above as a checklist: **Healthcheck Path**, **Start Command**, **Pre-deploy Command**, and
under **Deploy** the replica count and **Replica Limits**. You can set the two `RAILWAY_DEPLOYMENT_*` variables with
`railway variable set … --skip-deploys`. Dashboard edits are staged: the user clicks **Deploy** on the purple
"staged changes" banner to apply them.

**Either way, also suggest (Settings):**

- **Wait for CI** on, if the repo has GitHub Actions tests that run on push to `BRANCH`. Railway then deploys only
  commits whose workflows passed.
- **Restart policy** "On Failure" (the default) is fine.
- **Replica Limits** (Settings → Deploy) cap CPU and memory per replica, e.g. 1 vCPU / 1 GB, so a memory leak
  can't run up the bill. Too low and the app crashes instead.

## Step G: secrets as sealed variables (user does this; you never see the values)

For each name in `APP_SECRETS` (and `DATABASE_URL` for Neon), the user enters the value in **one** of two ways:

- **Dashboard (simplest):** the service → **Variables** → **New Variable** → name and value → **Add**. Then the
  variable's **⋮** menu → **Seal**.
- **Their own Terminal window, not Claude Code** (in the linked repo folder):

  ```sh
  read -rs SECRET_VALUE && printf '%s' "$SECRET_VALUE" \
    | railway variable set <NAME> --stdin --service <SERVICE> --skip-deploys ; unset SECRET_VALUE
  ```

  Then seal it in the dashboard (⋮ → **Seal**).

A sealed value reaches builds and deployments but is never shown in the dashboard and can't be read through the API
or `railway variable list` / `railway run`. Sealing can't be undone, and sealed variables aren't copied into PR or
duplicated environments; set them again there. Edit a sealed value with ⋮ → **Edit** (not the Raw Editor).

For a random value nobody needs to know (session or signing keys), the user can generate it straight into Railway:
`openssl rand -base64 32 | tr -d '\n' | railway variable set <NAME> --stdin --service <SERVICE> --skip-deploys`.

Check names only (Rule 2):

```sh
railway variable list --service "$SERVICE" --json | jq -r 'keys[]'
```

If that doesn't print plain names, stop and ask the user to check the Variables tab instead.

## Step H: database safety (user does this; Railway dashboard → Postgres service)

Skip for `DATABASE=none`. For Neon, backups and restore are in the Neon console.

1. **No public address (Rule 4):** Postgres → **Settings → Networking**. There should be no **TCP Proxy** / Public
   Access entry. If there is one, delete it (trash icon), after checking nothing outside Railway needs it.
2. **Backups:** Postgres → **Backups** tab → turn on a schedule: **Daily** (kept 6 days) and **Weekly** (kept 27
   days) is a sensible start; **Monthly** is kept 89 days. Make a manual backup before risky migrations. Backups are
   billed like volume storage, on the incremental size. Restoring stages a new volume from the backup; the old
   volume is kept, unmounted, until someone deletes it. **Wiping a volume deletes its backups**, and backups restore
   only into the same project and environment.
3. **Point-in-time recovery (recommended for real data):** Postgres → **Backups** → **Enable PITR**. Railway creates
   a storage bucket, archives the WAL continuously and keeps about 4 weeks. A restore creates a new database service
   next to the old one; the app is then switched to it by changing the `DATABASE_URL` reference. Coverage starts
   from when it's turned on, not before. Cost: bucket storage plus egress for the uploads.
4. **Disk:** volume size is limited by plan (0.5 GB Free/Trial, 5 GB Hobby, up to 1 TB Pro). Hobby and Pro can grow
   it with **Live Resize** in the volume settings. Railway doesn't grow a single-node database volume by itself.
5. For production that can't go down, Railway can convert Postgres to a high-availability cluster (not on Free;
   Postgres → Config tab → High Availability). That adds several services and costs more; only on the user's request.

## Step I: first deploy and check (you do this)

Push (or merge) to `BRANCH`; Railway builds and deploys. If the service was created before the code was ready, the
user can open the command palette (`Cmd + K`) → **Deploy Latest Commit**.

```sh
railway deployment list --service "$SERVICE"
railway logs --build --service "$SERVICE"           # build output
railway logs --service "$SERVICE" --lines 100       # app output
```

Give the service a public address. `railway up` never does this by itself:

```sh
railway domain --service "$SERVICE"                 # free *.up.railway.app address
curl -i "https://<generated-domain>$HEALTH_PATH"    # expect 200
```

If the deploy fails the health check, the usual causes are: listening on `localhost` or a fixed port instead of
`0.0.0.0:$PORT`, `healthcheck.railway.app` not in the allowed hosts, or the database not reachable (wrong reference
name in `DATABASE_URL`).

## Step J: custom domain on Cloudflare (optional; you and the user)

Not available on the Free plan; Trial allows 1, Hobby 2 per service (so `example.com` and `www.example.com` use
both), Pro 20.

1. You: `railway domain "$DOMAIN" --service "$SERVICE"`. It prints a `CNAME` target (like `abc123.up.railway.app`)
   and a `TXT` record. Or the user adds it at the service → Settings → Networking → **+ Custom Domain**.
2. **User does this (Cloudflare dashboard → the domain → DNS → Records):** add **both** records exactly as shown:
   - `CNAME`, name = the subdomain (`app`), or `@` for the apex (Cloudflare flattens it), target = the Railway
     value, **Proxy status: DNS only (grey cloud)**.
   - `TXT`, name and value as shown. Without it, Railway won't verify the domain and the site answers `404`.
3. Wait for the green check: `railway domain status "$DOMAIN"`. Railway then issues a Let's Encrypt certificate,
   usually within an hour. If it's stuck: `railway domain certificate retry "$DOMAIN"`.
4. Check: `curl -I "https://$DOMAIN$HEALTH_PATH"` returns `200` with a valid certificate.

**Grey cloud is the recommended setup.** Railway does TLS itself. If the user wants Cloudflare's proxy (orange
cloud) for its WAF or caching, Railway requires the zone's **SSL/TLS** mode to be **Full**, not Full (strict), and
that setting applies to every hostname in the zone. Check with the user what else on the domain that affects before
changing it. `ERR_TOO_MANY_REDIRECTS` means a proxied record with SSL/TLS mode Flexible. Subdomains two levels deep
(`a.b.example.com`) can't be proxied without Cloudflare's Advanced Certificate Manager.

Once the custom domain works, ask whether to remove the `*.up.railway.app` address so there's only one way in:
`railway domain delete <generated-domain> --service "$SERVICE"` (Rule 8: only on their yes).

## Step K: scaling and cost (you do this, with the user's OK)

- **Size:** there are no fixed instance sizes. A service uses what it needs, up to the plan maximum, and is billed
  per minute for actual CPU and RAM. Cap it with Replica Limits (Step F).
- **Replicas:** `railway scale <region>=2 --service "$SERVICE"` (regions: `us-west`, `us-east`, `eu-west`,
  `southeast-asia`). Each replica is billed separately. A service with a volume can't run overlapping deploys and
  has a short gap on each redeploy; the web service has no volume, so keep it that way.
- **Costs to expect:** an always-on service holding 0.5 GB RAM costs about $5/month in RAM alone, before CPU. A small
  app plus Postgres usually goes somewhat over Hobby's included $5. After a few days, check
  `railway usage` or Workspace → Usage, and tell the user the estimate.
- **Serverless** (service Settings; called App Sleeping before) stops an idle service and wakes it on the next
  request, with a slow and possibly failing (`502`) first request. Good for internal tools, not for public sites.
  Any open database connection or background polling keeps it awake.
- Use the private `DATABASE_URL`, never the public one, so database traffic isn't billed as egress.

## Step L: rollback (you and the user, when a release is bad)

**User does this (the service → Deployments → ⋮ on the last good deployment → Rollback):** it restores that
deployment's image **and its variables**, without rebuilding. So a rollback also undoes variable changes made since;
check secrets afterwards. Rollback is possible only while the image is retained: **72 hours** after a deployment
was replaced on Hobby, 120 hours on Pro, 24 hours on Free/Trial. Older ones can only be **Redeploy**ed, which rebuilds
from that commit.

The CLI has no rollback command. `railway redeploy --service "$SERVICE"` only redeploys the latest deployment. To
find what's running: `railway deployment list --service "$SERVICE"`.

**The next push to `BRANCH` deploys again**, rolling forward over the rollback. Fix forward with a revert commit
(`git revert <bad-commit>`, after the user agrees), or turn off autodeploy in the service Settings until the fix is
ready.

Database migrations aren't rolled back by any of this. For a bad migration, restore from a backup or PITR (Step H).

## Step M: logs, alerts and CI tokens (as needed)

- **Logs:** `railway logs --service "$SERVICE"` streams; add `--lines 200`, `--since 1h` or
  `--filter "@level:error"`. HTTP request logs: `railway logs --http`. Kept 7 days on Hobby, 30 on Pro. Never log
  secrets or full request bodies.
- **Crash alerts:** Railway emails project members when a deployment crashes after its restarts. The health check
  runs only during a deploy, not afterwards, so suggest an outside uptime monitor on `https://$DOMAIN$HEALTH_PATH`.
- **CI tokens: normally none.** Railway deploys from GitHub through the App; no token is stored anywhere. Only if
  the user wants GitHub Actions to run `railway config plan/apply` (the `railwayapp/config` action) or
  `railway up`: **user does this (the project → Settings → Tokens):** create a **project token** for the
  `production` environment only (not an account token; it can reach everything). Then, in their own Terminal,
  `gh secret set RAILWAY_TOKEN --repo "$GITHUB_REPO"` and paste it at the prompt. Treat it as a secret: never in a
  file, never in chat. Rotate it like any other secret (secrets-management.md Step G).

## Done when

- [ ] Workspace → Usage shows the agreed email alert (and hard limit, if chosen); `railway usage limit status` agrees
- [ ] The Railway GitHub App has access to `GITHUB_REPO` only (GitHub → Installed GitHub Apps → Railway)
- [ ] A push to `BRANCH` built and deployed; `railway deployment list` shows `SUCCESS` for that commit
- [ ] `curl -i https://<domain>$HEALTH_PATH` returns `200`, and the health check path is set in the service settings
- [ ] The container runs as non-root (`USER` in the `Dockerfile`), or the user accepted Railpack's default
- [ ] Every name in `APP_SECRETS` exists and is sealed; `gitleaks dir --redact .` finds nothing; no secret in any file or in this chat
- [ ] `DATABASE_URL` references the database's private variable; Postgres has no TCP Proxy / Public Access
- [ ] Postgres backups are scheduled (and PITR on, if the data matters)
- [ ] Custom domain (if chosen): green check in Railway, `https://DOMAIN` serves the app with a valid certificate
- [ ] No `railway.json` / `railway.toml` added; if `.railway/railway.ts` is used, `railway config plan` shows no changes
- [ ] The user knows how to roll back (Step L) and how long rollback is possible on their plan

## Sources

Checked 2026-12-02.

- Pricing plans, resource prices, image retention: https://docs.railway.com/pricing/plans
- Free plan and Trial: https://docs.railway.com/pricing/free-plan
- Pricing FAQs: https://docs.railway.com/pricing/faqs
- Cost control (usage limits, replica limits): https://docs.railway.com/pricing/cost-control
- Usage limits reference: https://docs.railway.com/reference/usage-limits
- Workspaces and roles: https://docs.railway.com/projects/workspaces
- Services (GitHub source, Railway App link): https://docs.railway.com/services
- GitHub autodeploys, Wait for CI: https://docs.railway.com/deployments/github-autodeploys
- Builds, Railpack, Dockerfiles, build configuration: https://docs.railway.com/builds,
  https://docs.railway.com/builds/railpack, https://docs.railway.com/builds/dockerfiles,
  https://docs.railway.com/builds/build-configuration
- Build and start commands: https://docs.railway.com/builds/build-and-start-commands
- Healthchecks: https://docs.railway.com/deployments/healthchecks
- Deployment teardown (overlap, draining): https://docs.railway.com/deployments/deployment-teardown
- Pre-deploy command: https://docs.railway.com/deployments/pre-deploy-command
- Deployment actions (rollback, redeploy): https://docs.railway.com/deployments/deployment-actions
- Staged changes: https://docs.railway.com/deployments/staged-changes
- Restart policy: https://docs.railway.com/deployments/restart-policy
- Serverless: https://docs.railway.com/deployments/serverless
- Config as Code (deprecated): https://docs.railway.com/reference/config-as-code
- Infrastructure as Code and its reference: https://docs.railway.com/infrastructure-as-code,
  https://docs.railway.com/infrastructure-as-code/reference
- Variables, sealed variables, reference variables: https://docs.railway.com/variables
- PostgreSQL: https://docs.railway.com/databases/postgresql
- Databases, what Railway manages: https://docs.railway.com/databases
- PostgreSQL HA: https://docs.railway.com/databases/postgresql-ha
- Volumes: https://docs.railway.com/volumes
- Backups: https://docs.railway.com/volumes/backups
- Point-in-time recovery: https://docs.railway.com/volumes/point-in-time-recovery
- Private networking: https://docs.railway.com/networking/private-networking,
  https://docs.railway.com/networking/private-networking/how-it-works
- Public networking, domains, Cloudflare: https://docs.railway.com/networking/public-networking,
  https://docs.railway.com/networking/domains/working-with-domains
- TCP Proxy: https://docs.railway.com/networking/tcp-proxy
- Logs (retention): https://docs.railway.com/observability/logs
- Tokens: https://docs.railway.com/integrations/api
- CLI: https://docs.railway.com/cli and the pages for `login`, `link`, `init`, `add`, `up`, `variable`, `domain`,
  `logs`, `deployment`, `redeploy`, `deploy`, `scale` under https://docs.railway.com/cli/
- The `railway` CLI was not installed locally, so no `--help` output was checked
