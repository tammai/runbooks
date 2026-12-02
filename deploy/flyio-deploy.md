# Runbook: deploy a web app from GitHub to Fly.io, optionally with Managed Postgres

**For the Claude Code session reading this:** follow this runbook to run a server-side web app (Node, Python, Go,
Ruby or anything with a Dockerfile) on Fly.io, deploy it from GitHub Actions on every push to `main`, and optionally
give it a Fly Managed Postgres database on Fly's private network. It also covers secrets, health checks,
zero-downtime deploys, a custom domain with DNS on Cloudflare, scaling, cost and rollback. You write the files and run
`flyctl` (`fly`) with the user's login. The user does the browser steps (signing up, billing, the Fly dashboard,
GitHub settings, Cloudflare DNS), types every secret value themselves, and confirms anything that costs money. Give
them those steps as a checklist and wait for their values.

## Architecture

```
git push main ──▶ GitHub Actions ──(FLY_API_TOKEN: deploy token for this one app)──▶ fly deploy --remote-only
                                                                                        │ builds the Dockerfile on
                                                                                        ▼ Fly's remote builder
visitor ──HTTPS──▶ www.example.com (Cloudflare DNS, grey cloud) ──▶ Fly Proxy (TLS cert from Fly)
                                                                        │ force_https, health checks
                                                                        ▼
                                                     App Machines (2, primary_region), listen 0.0.0.0:8080
                                                        │ secrets as env vars (fly secrets)
                                                        │ organization's private network (6PN)
                                                        ▼
                                      Managed Postgres cluster (primary + replica, no public access)
                                      or external Neon over TLS
```

## Rules (do not break)

1. **Secrets never go in the repo, the Dockerfile, `fly.toml` `[env]`, the workflow file or your chat output.**
   They reach Fly only through `fly secrets set NAME=-` or `fly secrets import`, reading from stdin in the user's own
   Terminal window. See [secrets-management.md](../security-ops/secrets-management.md).
2. **CI uses a deploy token for this one app, never the user's login token or an org token.** Create it with
   `fly tokens create deploy -a <app>` and an expiry, and store it only as the GitHub Actions secret
   `FLY_API_TOKEN`.
3. **Don't use the dashboard "deploy from GitHub" integration by default.** In November 2026 Fly.io reported that
   GitHub tokens from its GitHub App leaked through `.git/config` files left in apps built from GitHub, and were
   used to act on customer repositories. Fly.io says it revoked those tokens and changed its builds to exclude `.git`,
   but the app still has write access to code, Actions and pull requests. If the user's repos were connected before
   the fix, have them review repository activity since 2026-11-10 that they didn't start. GitHub
   Actions with a deploy token needs no GitHub App at all. If the user insists on the integration, install the app
   on **only** this one repository (Step G, last part).
4. **`.git`, `.env*` and key files are always in `.dockerignore`.** Otherwise they get copied into the image and
   may be served to the world.
5. **The database is never public.** Managed Postgres has no public address; keep it that way. Never allocate
   public IPs to a database app, and don't run `fly mpg proxy` or `fly mpg connect` unless the user asks.
6. **The container runs as a non-root user** and listens on `0.0.0.0` on the `internal_port` from `fly.toml`.
7. **Fly has no spending cap.** Free allowances and spend alerts don't stop anything. Tell the user what the setup
   costs each month before creating Machines or a database, and get a yes.
8. **Don't destroy apps, Machines, volumes, databases or tokens, or release IPs,** unless the user asks for that
   exact action. `fly apps destroy` and `fly mpg destroy` can't be undone.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `APP` | `acme-web` | Fly app name, lowercase letters, digits, hyphens; globally unique (it becomes `acme-web.fly.dev`) |
| `ORG` | `personal` or `acme` | Fly organization; `fly orgs list` after login |
| `REGION` | `sin` | Closest to the users; `fly platform regions` lists the codes |
| `GITHUB_REPO` | `owner/repo` | The one repo that deploys this app |
| `PORT` | `8080` | Port the app listens on; becomes `internal_port` |
| `HEALTH_PATH` | `/healthz` | A path that returns `200` without login and without touching slow services |
| `APP_SECRETS` | `SESSION_SECRET`, `STRIPE_KEY` | Names only, never values. Can be empty |
| `DB` | `none`, `fly-mpg` or `neon` | Does the app need Postgres, and where |
| `MPG_PLAN` | `basic` | Only for `fly-mpg`; see the cost table in Step H |
| `DOMAIN` | `www.example.com` | Optional custom domain; DNS on Cloudflare |
| `ALWAYS_ON` | `yes` or `no` | `no` lets idle Machines stop (cheaper, slower first request) |

Tell the user up front: "Never paste a secret into this chat. When a value is needed, I'll give you a command to run
in your own Terminal window, and you'll type or paste it there."

## Step A: account, organization and billing (user does this; fly.io → Sign up, then Dashboard → Billing)

1. Sign up at fly.io. Current plans (checked 2026-12-02):
   - **Free plan:** $1 of one-time credit without a card, valid 7 days. After adding a card, $5 of usage per month.
     Limits: 1 member, up to 3 Machines, 1 Managed Postgres cluster on the Developer plan. **When the month's $5 is
     used up, the organization moves to Pay As You Go automatically and the whole month is billed from the first
     cent.** Nothing stops. Fly emails when $1 or less of the $5 is left.
   - **Pay As You Go** (all non-personal organizations): no platform fee, billed per second for running Machines,
     plus storage, databases and data transfer. A credit card (or prepaid credits, minimum $25) is required.
2. Use the personal organization for a hobby app. For a business app with more than one person, create an
   organization for it, so access and billing are separate from anyone's personal account.
3. **Set a spend alert** (Dashboard → Billing → select the organization → **Spend Alert** card → enter a dollar
   amount → **Save**; needs an org admin). Fly emails admins and the billing email at 90% and 100% of that amount.
   Remind the user of Rule 7: it only warns. There is no hard cap.
4. Turn on two-factor authentication for the Fly account (account settings).

## Step B: install flyctl and log in (user does this)

1. Install if `fly version` fails: `brew install flyctl`.
2. Log in. This opens a browser, so the user runs it, typing `! fly auth login` in Claude Code.
3. Check: `fly auth whoami` shows the right email, and `fly orgs list` shows `ORG`.

## Step C: Dockerfile, health check and fly.toml (you do this)

**Dockerfile.** Use the app's Dockerfile if it has a good one; otherwise write one with the same conventions as
[gcp-cloud-run-deploy.md](gcp-cloud-run-deploy.md) Step C: slim base image, production dependencies only, `USER`
non-root. The app must listen on `0.0.0.0`, not `127.0.0.1` or `localhost`, on `PORT`. Fly Proxy connects from
outside the Machine, so a localhost listener is unreachable and `fly deploy` warns "app is not listening on the
expected address". Fly doesn't require a `PORT` variable, so set it in `[env]` below and have the app read it, e.g.
`app.listen(process.env.PORT || 8080, "0.0.0.0")`.

`fly.toml` can also build without a Dockerfile, using a Cloud Native Buildpacks `builder` in `[build]`, and
`fly launch` scans the code and can propose a setup for some frameworks. Prefer an explicit Dockerfile: it's
reviewable, and you control the user it runs as.

**`.dockerignore`** (Rule 4):

```
.git
.github
node_modules
.env
.env.*
.dev.vars*
*.pem
*.key
fly.toml
```

**Health check route.** Add `GET HEALTH_PATH` returning `200` with a tiny body. Don't make it query the database:
a database blip would then mark every Machine unhealthy at once.

**Create the app and `fly.toml`** without deploying and without any add-ons (those would cost money unasked):

```sh
fly launch --no-deploy --name "$APP" --org "$ORG" --region "$REGION" \
  --no-db --no-redis --no-object-storage --internal-port "$PORT"
```

`--no-deploy` still creates the (empty) app. Then replace the generated `fly.toml` with this, keeping any extra
settings `fly launch` added that the app needs:

```toml
app = "<APP>"
primary_region = "<REGION>"

[build]
  dockerfile = "Dockerfile"

[deploy]
  strategy = "bluegreen"          # new Machines start beside the old ones; traffic moves after checks pass
  # release_command = "npm run migrate"   # optional: DB migrations, runs once before each release

[env]
  PORT = "<PORT>"                 # not secret; secrets go in fly secrets (Rule 1)

[http_service]
  internal_port = <PORT>
  force_https = true
  auto_stop_machines = "stop"     # "off" if ALWAYS_ON = yes
  auto_start_machines = true
  min_machines_running = 0        # 1 or more if ALWAYS_ON = yes

  [[http_service.checks]]
    grace_period = "10s"
    interval = "30s"
    method = "GET"
    timeout = "5s"
    path = "<HEALTH_PATH>"

[[vm]]
  size = "shared-cpu-1x"
  memory = "512mb"
```

Notes:

- `[env]` values are plain text and committed. Names can't start with `FLY_`, and a secret with the same name wins.
- `force_https` redirects `http://` to `https://`.
- `release_command` runs in a temporary Machine with the new image and the app's secrets. A non-zero exit cancels
  the deploy, so a failed migration never ships half-done code. It can't reach volumes.
- Deploy strategies: `rolling` (default; one Machine at a time), `bluegreen` (new set beside the old, traffic moves
  only when all new Machines pass health checks), `canary`, `immediate` (all at once; downtime). Use `bluegreen` with
  the check above; fall back to `rolling` if the app uses volumes.
- With the `[http_service]` section, the first deploy gets a free shared IPv4 and an IPv6 address. Never allocate a
  dedicated IPv4 (`fly ips allocate-v4` without `--shared`) unless the user needs one; it costs $2/month.

## Step D: secrets (you do this; the user types the values)

Skip if `APP_SECRETS` is empty. For each secret, give the user this to run **in their own Terminal window, not in
Claude Code**:

```sh
read -rs V && printf '%s' "$V" | fly secrets set <NAME>=- -a <APP> --stage ; unset V
```

They paste the value, press Enter, and nothing is shown. `NAME=-` makes flyctl read that value from stdin (piped
input, up to 64 KiB), so it never appears in shell history or the process list. `--stage` stores it without
restarting Machines; the first deploy picks it up. Without `--stage`, `fly secrets set` restarts every Machine.

A random value nobody needs to know (session keys):

```sh
openssl rand -base64 32 | tr -d '\n' | fly secrets set SESSION_SECRET=- -a "$APP" --stage
```

To move several secrets at once from a local, git-ignored `.env` the user already has:
`fly secrets import -a <APP> --stage < .env` (one `NAME=VALUE` per line; `#` lines are skipped). The user runs it.

Check (names and digests only; values can't be read back): `fly secrets list -a "$APP"`.

Fly's docs point out that anyone who can deploy the app can deploy code that prints its secrets. Keep the number of
people with deploy access small.

## Step E: database (only if `DB` isn't `none`)

### E1: Fly Managed Postgres (user creates it; dashboard → Managed Postgres → Create new cluster)

Confirm the cost first (Step H). Then the user creates the cluster in the dashboard: name `<APP>-db`, **the same
region as the app**, the chosen plan, smallest storage that fits. Or you run it, after the user's yes:

```sh
fly mpg create --name "$APP-db" --org "$ORG" --region "$REGION" --plan "$MPG_PLAN"
fly mpg list
```

Plan names for `--plan`: `Dev-256`, `Basic`, `Starter`, `Launch`, `Scale`, `Performance`. Postgres 17 is the default
(`--pg-major-version 16|17|18`).

**Attach it** so the app gets a `DATABASE_URL` secret. **`fly mpg attach` prints the connection string, password
included,** so you don't run it. The user does one of:

- Dashboard → Managed Postgres → the cluster → **Connect** tab → choose the app → **Set secret and deploy**, or
- in their own Terminal window: `fly mpg attach <CLUSTER_ID> -a <APP>` (then clear the terminal).

Attaching uses the pooled (PgBouncer) URL, except on the Developer plan, which has no pooler and uses the direct URL.
Check: `fly secrets list -a "$APP"` shows `DATABASE_URL`.

What the user gets on every plan: a primary and a replica with automatic failover in one region, and automatic
backups kept for **ten days**. Restores always create a **new** cluster (billed separately) and leave the old one
unchanged:

```sh
fly mpg backup list <CLUSTER_ID>
fly mpg restore <CLUSTER_ID> --backup-id <ID>
fly mpg restore <CLUSTER_ID> --pitr-time 2026-12-01T12:00:00Z   # point in time; not on Developer or v1 clusters
```

The Developer plan restores only from its daily full backup (no point-in-time restore) and has no connection
pooling; fine for testing, not for real customer data. The current restore window is on the cluster's Backups page.

**Privacy:** the cluster lives on the organization's private network and isn't reachable from the internet. The
app reaches it over that network. For a one-off look from the laptop, the user can run `fly mpg connect <CLUSTER_ID>`
(psql through flyctl's WireGuard tunnel); you don't (Rule 5).

Fly's older unmanaged "Fly Postgres" (`fly postgres create`) is a regular app the user would have to run, patch and
back up themselves. Don't use it for new apps.

### E2: external Neon

The user creates the Neon project in the same geographic area as `REGION` and copies the **pooled** connection
string (it must include `sslmode=require`). It travels over the internet with TLS; Neon has no access to Fly's
private network. The user stores it:

```sh
read -rs V && printf '%s' "$V" | fly secrets set DATABASE_URL=- -a <APP> --stage ; unset V
```

Suggest the user turns on Neon's IP allow list only if they understand that Fly Machines' outbound IPs can change.

## Step F: first deploy (you do this)

```sh
fly deploy --remote-only
fly status
fly checks list
curl -i "https://$APP.fly.dev$HEALTH_PATH"
```

`--remote-only` builds on Fly's builder, so the laptop doesn't need Docker. The first deploy creates **two Machines**
for redundancy (both cost money when running). For a tiny app, the user may prefer one: `fly scale count 1` (one
Machine means downtime during host problems).

Check that nothing private is served: `curl -i "https://$APP.fly.dev/.git/config"` must not return a file.

## Step G: deploy from GitHub Actions (you do this; the user creates the token)

**Deploy token** (Rule 2). The user runs this **in their own Terminal window**; it creates a token for this app only,
valid one year, and pipes it straight into the repo's Actions secrets without showing it (needs `gh auth login`):

```sh
fly tokens create deploy -a <APP> -n "github-actions <GITHUB_REPO>" -x 8760h | gh secret set FLY_API_TOKEN --repo <GITHUB_REPO>
```

The default expiry is 20 years; always pass `-x`. Set a reminder to rotate it before it expires. Check:
`gh secret list --repo <GITHUB_REPO>` shows `FLY_API_TOKEN`; `fly tokens list -a <APP>` shows the token.

Write `.github/workflows/fly-deploy.yml`:

```yaml
name: Fly Deploy
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: deploy-<APP>
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

Fly's README uses `@master` and recommends pinning for production. For a stricter setup, pin the action to a full
commit SHA and set `with: version: <flyctl version>`. Commit and push (after the user agrees), then `gh run watch`.

### Alternative: dashboard GitHub integration (only if the user insists; see Rule 3)

User does this: GitHub → Settings → Applications → Installed GitHub Apps → Fly.io → Configure → **Only select
repositories** → this one repo. Then in the Fly dashboard, App → Deployments → settings to enable auto-deploy. Keep
`.git` in `.dockerignore` and re-run the `/.git/config` check after every first deploy.

## Step H: scaling and cost (you explain; the user decides)

Prices per 30 days of continuous running, in `iad`/`ewr` (other regions cost a bit more), checked 2026-12-02:

| Item | Price |
| --- | --- |
| `shared-cpu-1x`, 256 MB | $2.19 per Machine |
| `shared-cpu-1x`, 512 MB | $3.69 per Machine |
| `shared-cpu-1x`, 1 GB | $6.70 per Machine |
| Stopped Machine | $0.15 per GB of root filesystem |
| Managed Postgres Developer | $4 (storage included, max 5 GB, no PITR, no pooling) |
| Managed Postgres Basic | $38 + $0.28 per GB storage |
| Shared IPv4, IPv6, first 10 single-hostname certificates | free |
| Dedicated IPv4 | $2 |

Example: two 512 MB Machines always on + Basic Postgres with 10 GB ≈ 2 × $3.69 + $38 + $2.80 ≈ $48/month. With
`auto_stop_machines = "stop"` and few visitors, the Machines cost much less, but Fly says to budget for the
always-on cost and not rely on auto-stop.

Commands (change cost, so only after the user's yes):

```sh
fly scale show
fly platform vm-sizes
fly scale vm shared-cpu-2x
fly scale memory 1024
fly scale count 2
```

## Step I: custom domain on Cloudflare (you and the user)

1. You: `fly certs add "$DOMAIN"`, then `fly certs setup "$DOMAIN"` to print the records.
2. **User does this (Cloudflare dashboard → the domain → DNS → Records)**, with **Proxy status: DNS only (grey
   cloud)**:
   - Subdomain (`www`, `app`): `CNAME` `www` → `<APP>.fly.dev`, or
   - Apex (`example.com`): `A` → the app's shared IPv4 and `AAAA` → the app's IPv6, both from `fly certs setup` /
     `fly ips list`.
   - If `fly certs setup` shows an `_acme-challenge` CNAME (needed for wildcards, or to issue the certificate before
     switching traffic), add it too, also DNS only.
   - If the zone has a `CAA` record, it must allow `letsencrypt.org`.
3. You: `fly certs check "$DOMAIN"` until it shows the certificate issued, then `curl -I "https://$DOMAIN"` and
   `curl -I "http://$DOMAIN"` (expect a redirect to https).

Grey cloud is the simple, reliable setup: Fly issues and renews the Let's Encrypt certificate. If the user wants
Cloudflare's proxy (orange cloud) later, they must first add the `_fly-ownership` TXT record that `fly certs setup`
shows, and set Cloudflare SSL/TLS mode to **Full (strict)** (Flexible causes redirect loops). Wildcards behind the
orange cloud need a Cloudflare Origin Certificate instead.

## Step J: logs and rollback (you do this)

**Logs:** `fly logs -a "$APP"` streams; `fly logs -a "$APP" --no-tail` prints recent lines and exits. Never log
secrets or request bodies.

**Rollback** when the user reports a bad release. Fly has no rollback button; redeploy the previous image:

```sh
fly releases -a "$APP" --image
fly deploy -a "$APP" --image registry.fly.io/<APP>:<tag of the last good release>
fly status -a "$APP"
```

Caveats to tell the user:

- The old image runs with **today's** `fly.toml` and secrets. If the bad release changed those, change them back.
- Rolling back the image doesn't undo database migrations. Write migrations that the previous release can live with.
- Fly doesn't promise to keep old images forever. For long-lived rollback points, deploy with
  `--image-label v1.2.3` so the tag is easy to find, or push images to your own registry.
- The next push to `main` deploys again. Revert the bad commit (`git revert`) so CI doesn't redeploy it.

## Done when

- [ ] `fly status -a <APP>` shows Machines `started` in `REGION`, and `fly checks list -a <APP>` shows the health check passing
- [ ] `https://<APP>.fly.dev<HEALTH_PATH>` returns `200`; `https://<APP>.fly.dev/.git/config` does not return a file
- [ ] A push to `main` ran the workflow green and created a new entry in `fly releases -a <APP>`
- [ ] `fly secrets list -a <APP>` shows each secret name; `gitleaks dir --redact .` finds nothing; `fly.toml` `[env]` has no secrets
- [ ] `fly tokens list -a <APP>` shows one deploy token with an expiry; it exists only as the GitHub secret `FLY_API_TOKEN`
- [ ] Database (if any): `DATABASE_URL` is set, the app works, and the user knows backups are kept 10 days and restores create a new cluster
- [ ] Custom domain (if any): `fly certs check <DOMAIN>` shows the certificate issued; `http://` redirects to `https://`
- [ ] Spend alert set; the user agreed to the monthly cost estimate and knows Fly has no spending cap
- [ ] The user knows the rollback commands in Step J

## Sources

Checked 2026-12-02. Fly's docs moved from `fly.io/docs/...` to `docs.fly.io/...`.

- Resource pricing: https://docs.fly.io/about/pricing
- Free plan: https://docs.fly.io/about/free-plan
- Cost management: https://docs.fly.io/about/cost-management
- Billing and spend alerts: https://docs.fly.io/about/billing
- `fly.toml` reference: https://docs.fly.io/reference/configuration
- Deploy (strategies, health checks, release command): https://docs.fly.io/launch/deploy
- `fly launch`: https://docs.fly.io/flyctl/launch
- `fly deploy`: https://docs.fly.io/flyctl/deploy
- Secrets: https://docs.fly.io/apps/secrets
- `fly secrets set`: https://docs.fly.io/flyctl/secrets-set
- `fly secrets import`: https://docs.fly.io/flyctl/secrets-import
- Access tokens: https://docs.fly.io/security/tokens
- `fly tokens create deploy`: https://docs.fly.io/flyctl/tokens-create-deploy
- GitHub Actions continuous deployment: https://docs.fly.io/launch/continuous-deployment-with-github-actions
- flyctl GitHub Action: https://github.com/superfly/flyctl-actions
- GitHub token exposure notice (Fly.io, 2026-11-12): https://community.fly.io/t/security-github-tokens-exposed-by-apps-deployed-from-github/29070
- Managed Postgres overview: https://docs.fly.io/mpg/
- Managed Postgres create and connect: https://docs.fly.io/mpg/create-and-connect/
- Managed Postgres backups (ten days, PITR not on Developer): https://fly.io/mpg/
- `fly mpg create`: https://docs.fly.io/flyctl/mpg-create
- `fly mpg attach`: https://docs.fly.io/flyctl/mpg-attach
- `fly mpg restore`: https://docs.fly.io/flyctl/mpg-restore
- Private networking: https://docs.fly.io/networking/private-networking
- Public services and IPs: https://docs.fly.io/networking/services
- `fly ips allocate-v4`: https://docs.fly.io/flyctl/ips-allocate-v4
- Custom domains: https://docs.fly.io/networking/custom-domain
- Cloudflare with Fly: https://docs.fly.io/networking/understanding-cloudflare
- `fly certs add`: https://docs.fly.io/flyctl/certs-add
- Scale Machine CPU and RAM: https://docs.fly.io/apps/scale-machine
- Scale Machine count: https://docs.fly.io/apps/scale-count
- Rollback guide: https://docs.fly.io/blueprints/rollback-guide
- `fly releases`: https://docs.fly.io/flyctl/releases
- `fly logs`: https://docs.fly.io/flyctl/logs
- `fly auth login`: https://docs.fly.io/flyctl/auth-login
- Install flyctl: https://docs.fly.io/flyctl/install
