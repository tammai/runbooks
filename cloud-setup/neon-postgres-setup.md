# Runbook: Neon serverless Postgres for an app, with a least-privilege app role

**For the Claude Code session reading this:** follow this runbook to set up a Neon Postgres database for an app: a
project in the right region, a protected production branch, a separate low-privilege role for the app, the right
connection string for each job, the connection string stored as a secret, restore settings, and optional preview
branches from GitHub Actions. You run the `neon` CLI, write the SQL and app config, and pipe connection strings
straight into secret stores. The user does the browser steps (sign-up, plan choice, the Neon CLI login, API keys,
console settings) and types or approves anything that holds a password. Give them those steps as a checklist and
wait for them to confirm. You never see, print or store a database password or API key.

## Architecture

```
Neon project (region fixed at creation, close to the app)
  ├─ branch main  [protected] ── compute (scales to zero when idle)
  │     ├─ role <db>_owner  ── migrations only, DIRECT host   ep-xxx.<region>.aws.neon.tech
  │     └─ role app_user    ── the app, POOLED host           ep-xxx-pooler.<region>.aws.neon.tech
  ├─ branch dev           (child of main: a full copy of production data, new passwords)
  └─ branch preview/pr-N  (optional, created and deleted by GitHub Actions)

connection string ──(piped, never shown)──▶ Secret Manager / wrangler secret / Hyperdrive / Vercel env
history window ──▶ instant restore of any branch to a past moment (backup branch kept automatically)
```

## Rules (do not break)

1. **Never put a connection string, password or Neon API key in chat, a file you write, a command line, logs or a
   commit.** A Neon connection string contains the password. Commands that print one (`neon connection-string`,
   `neon roles create`, `neon roles reset-password`) must be piped into a secret store or sent to `/dev/null`, or
   run by the user in their own Terminal window. See [secrets-management.md](../security-ops/secrets-management.md).
2. **The app never connects as the owner role.** Roles made in the Neon Console, the API or a plain
   `neon roles create` join `neon_superuser` (CREATEDB, CREATEROLE, BYPASSRLS). The app gets its own role with only
   `SELECT, INSERT, UPDATE, DELETE`. The owner role is for migrations and admin work only.
3. **Pooled host for the app, direct host for migrations, `pg_dump` and anything session-based.** The pooler is
   PgBouncer in transaction mode: `SET`, `LISTEN/NOTIFY`, SQL-level `PREPARE`, temp tables and session advisory locks
   don't work through it, and a `SET` can leak to another client.
4. **TLS always.** Keep `sslmode=verify-full` (Neon's recommendation; `require` is the minimum) and keep
   `channel_binding=require` unless a driver rejects it. Never use `sslmode=disable` or strip TLS options.
5. **Branches copy real data.** A child of `main` holds every customer's personal data. Treat dev and preview
   branches as production data: same access controls, short lifetimes, delete them when done. Prefer schema-only or
   anonymized branches for anyone who shouldn't see customer data.
6. **Protect the production branch** (paid plans). It can't then be deleted or reset by accident, and its children get
   new passwords.
7. **Don't delete or reset projects, branches or roles, or run `neon branches restore`,** unless the user confirms
   that exact action. A restore replaces the branch's current data (Neon keeps a backup branch, but the app sees the
   old data at once).
8. **The region can't be changed later.** Moving means a new project and a data migration. Confirm it before Step B.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROJECT_NAME` | `acme-web` | Neon project name |
| `REGION_ID` | `aws-ap-southeast-1` | Closest to where the app runs; **cannot change later**. List in Step B |
| `DB_NAME` | `appdb` | Default is `neondb` |
| `OWNER_ROLE` | `appdb_owner` | Created with the project; Neon's default is `<db>_owner` |
| `APP_ROLE` | `app_user` | The app's low-privilege role |
| `PLAN` | `Free`, `Launch` or `Scale` | Decides protected branches, IP Allow and restore window (see Step G) |
| `APP_HOST` | Cloud Run / Cloudflare Workers / Vercel / other | Where the app runs, for Step F |
| `NEON_ORG_ID` | `org-xxxx-xxxx` | Only if the project goes in a Neon organization |
| `GITHUB_REPO` | `owner/repo` | Optional, only for preview branches (Step I) |
| `PROJECT_ID` / `RUNTIME_SA` | `acme-web-prod` / `run-runtime@…` | Only for Cloud Run; from [gcp-project-setup.md](gcp-project-setup.md) |

Tell the user up front: "Never paste a database password, connection string or Neon API key into this chat. When a
value is needed I'll give you a command to run in your own Terminal window, or I'll pipe it straight into the secret
store without showing it."

## Step A: account, plan and CLI login (user does this; neon.com and Terminal)

1. Sign up or sign in at neon.com. Pick the plan. Free is fine to try it out, but it has no protected branches, a
   6-hour restore window and fixed scale-to-zero. For a real app with customer data, Launch or Scale.
2. Install the CLI (you can do this): `brew install neonctl` or `npm i -g neon@latest`. The command is `neon`;
   `neonctl` is an alias for it. Check with `neon --version`.
3. Log in. This opens a browser, so the user types `! neon auth` in Claude Code. The login is saved in
   `~/.config/neon/credentials.json`. Never print that file.
4. Check: `neon me` shows the right account and `neon projects list` works.

Don't create a Neon API key for local work. The browser login is enough. API keys are only for CI (Step I).

## Step B: create the project (you do this, after the user confirms the region)

Pick the Neon region nearest the app's region. Neon runs on AWS only (Azure regions are deprecated for new
projects):

| Neon `REGION_ID` | Location | Near, for example |
| --- | --- | --- |
| `aws-us-east-1` / `aws-us-east-2` | N. Virginia / Ohio | GCP `us-east4`, Vercel `iad1` |
| `aws-us-west-2` | Oregon | GCP `us-west1` |
| `aws-eu-central-1` | Frankfurt | GCP `europe-west3` |
| `aws-eu-west-2` | London | GCP `europe-west2` |
| `aws-ap-southeast-1` | Singapore | GCP `asia-southeast1` |
| `aws-ap-southeast-2` | Sydney | GCP `australia-southeast1` |
| `aws-sa-east-1` | São Paulo | GCP `southamerica-east1` |

Every query crosses the distance between app and database, so a region far away makes every page slow. If the app
runs at the edge (Workers), choose the region nearest most users or the app's other backends.

```sh
neon projects create --name "$PROJECT_NAME" --region-id "$REGION_ID" \
  --database "$DB_NAME" --role "$OWNER_ROLE" --set-context ${NEON_ORG_ID:+--org-id "$NEON_ORG_ID"} \
  --output json | jq '{id: .project.id, region: .project.region_id, branches: [.branch.name]}'
```

The full output includes the owner's connection string with its password, which is why it goes through `jq`.
Note the project ID. `--set-context` writes a `.neon` context file in the current folder so later commands use this
project; add `.neon` to `.gitignore` if it isn't already there. The default branch is named `main` (in some older
projects `production`); use whatever `neon branches list` shows.

## Step C: protect the production branch (user does this; Neon Console → project → Branches)

Paid plans only (Launch: up to 2 protected branches, Scale: up to 5).

1. **Branches** → select `main` → **Protect** (or ⋮ → **Set as protected**) → confirm.
2. Tell them what changes: it can't be deleted, reset or archived; the project can't be deleted while it exists;
   restores keep a protected backup branch, which counts toward the limit; and every branch created from it gets new
   role passwords, so its connection strings differ from production's.

If the project is on the Free plan, skip this and remind the user of Rule 7 instead.

## Step D: the app role (you do this)

Create the role with scoped access. With `--access`, it is **not** added to `neon_superuser`. Its output includes
the new password once, so discard it; Step E reads it back straight into the secret store:

```sh
neon roles create --name "$APP_ROLE" --access read_write --database "$DB_NAME" --schema public --branch main > /dev/null
neon roles list --branch main
```

Then make sure it can also use tables and sequences that migrations create later. `ALTER DEFAULT PRIVILEGES` only
covers objects created by the role named in `FOR ROLE`, and migrations run as `OWNER_ROLE`. Write this to a file
outside the repo (no passwords in it):

```sql
-- grants.sql: run as OWNER_ROLE on the direct host
GRANT CONNECT ON DATABASE appdb TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;
ALTER DEFAULT PRIVILEGES FOR ROLE appdb_owner IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO app_user;
ALTER DEFAULT PRIVILEGES FOR ROLE appdb_owner IN SCHEMA public
  GRANT USAGE, SELECT ON SEQUENCES TO app_user;
```

(Replace `appdb`, `app_user`, `appdb_owner` with `DB_NAME`, `APP_ROLE`, `OWNER_ROLE`.) Run it through the CLI, which
fills in the password itself:

```sh
neon connection-string main --role-name "$OWNER_ROLE" --database-name "$DB_NAME" --psql -- -v ON_ERROR_STOP=1 -f grants.sql
```

If the CLI prints the connection string before starting `psql`, don't repeat it anywhere. If the user prefers, they
can paste `grants.sql` into the Neon Console **SQL Editor** instead (it contains no password, so that's safe).

Do **not** grant the app role `CREATE` on the schema, `CREATEROLE`, `CREATEDB` or `BYPASSRLS`. Migrations and schema
changes run as `OWNER_ROLE`. If the user wants read-only access for reporting, repeat this with
`--access read_only` and only `SELECT`.

## Step E: connection strings into the secret store (you do this; no value is ever shown)

Two strings, for two jobs (Rule 3):

| Name | Role | Host | Used for |
| --- | --- | --- | --- |
| `DATABASE_URL` | `APP_ROLE` | pooled (`--pooled`, host has `-pooler`) | the running app |
| `DATABASE_URL_UNPOOLED` / `MIGRATION_DATABASE_URL` | `OWNER_ROLE` | direct | migrations, `pg_dump`, `LISTEN/NOTIFY`, Prisma `directUrl` |

Exception: **Cloudflare Hyperdrive does its own pooling and needs the direct host** (Step F).

The migration URL is the most powerful credential in the project. Keep it out of the app's runtime where possible:
give it only to the CI job or person who runs migrations.

Pipe each string straight into the store. For Google Secret Manager (Cloud Run), following
[secrets-management.md](../security-ops/secrets-management.md) Step D:

```sh
neon connection-string main --role-name "$APP_ROLE" --database-name "$DB_NAME" --pooled --ssl verify-full \
  | tr -d '\n' | gcloud secrets create DATABASE_URL --project="$PROJECT_ID" --replication-policy=automatic --data-file=-
gcloud secrets add-iam-policy-binding DATABASE_URL --project="$PROJECT_ID" \
  --member="serviceAccount:$RUNTIME_SA" --role=roles/secretmanager.secretAccessor
```

For a Cloudflare Worker using the serverless driver: `neon connection-string … --pooled --ssl verify-full | tr -d
'\n' | npx wrangler secret put DATABASE_URL`.

For local development, write it to a git-ignored file without showing it. Check `git check-ignore .env.local` first
(Rule 7 of secrets-management), then:

```sh
printf 'DATABASE_URL=%s\n' "$(neon connection-string dev --role-name "$APP_ROLE" --database-name "$DB_NAME" --pooled --ssl verify-full)" >> .env.local
```

Local development uses the `dev` branch from Step H, never `main`.

**About `--ssl verify-full`:** Neon's certificates are signed by a public CA, so most drivers verify them with the
system's CA store. If a driver fails with a certificate error, fall back to `--ssl require` (the CLI's default),
never lower. If the driver rejects `channel_binding=require` (for example Postgres.js 4 locally), remove only that
parameter.

**Rotating a password:** `neon roles reset-password "$APP_ROLE" --branch main > /dev/null`, then re-run the pipe
above as a new secret version (`gcloud secrets versions add DATABASE_URL --data-file=-`) and redeploy. The old
password stops working **immediately**, so do it at a quiet time. Resets are per branch.

## Step F: connect from the app (you do this)

- **Cloud Run** (see [gcp-cloud-run-deploy.md](../deploy/gcp-cloud-run-deploy.md)): a normal Postgres driver with
  `DATABASE_URL` mounted from Secret Manager, pinned to a version (`--update-secrets=DATABASE_URL=DATABASE_URL:1`).
  Keep the app's own pool small (e.g. 5 per instance) because `max-instances × pool size` connections reach the
  pooler. Pick a Cloud Run region next to the Neon region.
- **Cloudflare Workers**, two options:
  - **`@neondatabase/serverless`** with the pooled `DATABASE_URL` from `wrangler secret put`. Use the HTTP `neon()`
    function by default. Use `Pool`/`Client` over WebSockets only for interactive transactions, and create and close
    them inside one request; they can't outlive it.
  - **Hyperdrive** with `pg` or `postgres.js`, using the **direct** (not pooled) string for `APP_ROLE`. Hyperdrive
    pools connections itself. `wrangler hyperdrive create --connection-string=…` would put the password on the
    command line, so the user creates it in the Cloudflare dashboard (**Workers & Pages → Hyperdrive → Create
    configuration**) and pastes the string, which they get by running this in their own terminal:
    `neon connection-string main --role-name <APP_ROLE> --database-name <DB_NAME>`. You then add the Hyperdrive ID
    they give you to `wrangler.jsonc` under `hyperdrive` with `"binding": "HYPERDRIVE"`, and the code reads
    `env.HYPERDRIVE.connectionString`.
- **Vercel:** the Neon integration from the Vercel Marketplace (user does this; Vercel dashboard → Integrations).
  "Vercel-Managed" bills through Vercel; "Neon-Managed" links an existing Neon account. Both can create a Neon branch
  per preview deployment and set the database environment variables for the project. Check which variable names it
  set (Vercel → project → Settings → Environment Variables) and that the app uses the pooled one at runtime. The
  integration connects with the owner role; for production, replace the production variable with the `APP_ROLE`
  string (the user pastes it into Vercel from their own terminal, marked **Sensitive**).

## Step G: restore window, scale to zero and IP Allow (user does this; Neon Console → project → Settings)

**Instant restore** (point-in-time restore) can put a branch back to any moment inside the **history window**:

| Plan | Default | Maximum |
| --- | --- | --- |
| Free | 6 hours | 6 hours (and 1 GB of history) |
| Launch | 1 day | 7 days |
| Scale | 1 day | 30 days |

1. **Settings → Postgres → History window**: set it to the longest the plan allows that the user agrees to pay for
   (retained history is billed per GB-month on paid plans), then **Save**. It applies to all branches. Never set it
   to 0: that turns off instant restore.
2. This is not an off-site backup. If the user needs copies outside Neon, add a scheduled `pg_dump` over the
   **direct** host to a storage bucket (see [gcp-backups.md](../security-ops/gcp-backups.md)).

**How a restore works** (only on the user's go-ahead, Rule 7): Console → select the branch → **Postgres database →
Backup & Restore → Restore from history**, or:

```sh
neon branches restore main ^self@2026-12-01T10:00:00Z --preserve-under-name main_before_restore_2026-12-01
```

Timestamps are RFC 3339 in UTC. Neon keeps the pre-restore state as a backup branch. To look at the past without
changing anything, query a point in time instead: `neon connection-string main@2026-12-01T10:00:00Z --psql`.

**Scale to zero:** compute suspends after 5 minutes idle, and the next query wakes it in a few hundred milliseconds.
Session state (prepared statements, temp tables, `SET`) is gone after a suspend, so the app must reconnect cleanly.
That cold start is fine for most apps. On paid plans the user can turn it off for `main` (branch → **Postgres
database → Computes → Edit**) if the first request after a quiet period must be fast; an always-on compute bills
around the clock. Leave it on for dev and preview branches.

**IP Allow** (Scale plan only; **Settings → Networking**): limits which IP addresses can connect. Cloudflare Workers,
Vercel functions and Cloud Run without Cloud NAT have changing outbound IPs, so an allow list would block the app.
Use it when the app has fixed outbound IPs (for example Cloud Run through Cloud NAT with a reserved address), or set
**Restricted branches → Protected branches only** so it guards `main` while dev branches stay reachable. It covers
Postgres connections only, not the Data API or other Neon services. On other plans, the password and TLS are the
protection, so Rule 1 matters even more.

## Step H: a dev branch (you do this)

```sh
neon branches create --name dev --parent main
neon branches list
```

A child of `main` is an instant copy of **all production data** (Rule 5). Tell the user this. If developers
shouldn't see customers' personal data:
- `neon branches create --name dev --parent main --schema-only` copies tables but no rows; or
- an **anonymized branch** (Neon's data masking, currently Beta): Console → **Branches → New branch → Anonymized
  data**, with masking rules for the personal-data columns. The masking is permanent for that branch.

Branches from a protected parent get new passwords, so the dev branch needs its own `.env.local` string (Step E).
For short-lived branches, set an expiry so they delete themselves:
`neon branches create --name try-migration --parent main --expires-at 2026-12-09T00:00:00Z`.

Run migrations on `dev` first, then on `main` with the direct owner string.

## Step I: preview branches from GitHub Actions (optional; only if `GITHUB_REPO` is set)

1. **API key (user does this).** Least privilege first: a **project-scoped** key (Neon Console → organization →
   **Settings → API keys → Create new → Project-scoped**; needs an organization admin). It is shown once. The user
   stores it straight into GitHub from their own terminal: `gh secret set NEON_API_KEY --repo "$GITHUB_REPO"`
   (it prompts for the value). The project ID isn't secret: `gh variable set NEON_PROJECT_ID --repo "$GITHUB_REPO"
   --body <project-id>` (you can run this one).

   The Neon **GitHub integration** (Neon Console → project → **Integrations → GitHub → Add**) sets both up in one
   click, but the key it creates belongs to the user's account or organization and can run any Neon API call. Prefer
   the project-scoped key if the user can create one.
2. **Workflow (you write it):** `.github/workflows/neon-preview.yml`

```yaml
name: Neon branch per pull request
on:
  pull_request:
    types: [opened, reopened, synchronize, closed]
permissions:
  contents: read
jobs:
  create-branch:
    if: github.event.action != 'closed'
    runs-on: ubuntu-latest
    steps:
      - uses: neondatabase/create-branch-action@v6   # pin to a commit SHA
        id: create-branch
        with:
          project_id: ${{ vars.NEON_PROJECT_ID }}
          branch_name: preview/pr-${{ github.event.number }}
          parent_branch: dev          # not main, if dev is schema-only or anonymized
          api_key: ${{ secrets.NEON_API_KEY }}
      # Use ${{ steps.create-branch.outputs.db_url }} (direct, for migrations) and
      # ${{ steps.create-branch.outputs.db_url_pooled }} (for the app) in later steps. Never echo them.
  delete-branch:
    if: github.event.action == 'closed'
    runs-on: ubuntu-latest
    steps:
      - uses: neondatabase/delete-branch-action@v3   # pin to a commit SHA
        with:
          project_id: ${{ vars.NEON_PROJECT_ID }}
          branch: preview/pr-${{ github.event.number }}
          api_key: ${{ secrets.NEON_API_KEY }}
```

   Branch from `dev` (schema-only or anonymized) rather than `main` unless the user accepts that every pull request
   gets a copy of production data. Pull requests from forks don't receive secrets, which is what you want here. Each
   preview branch has its own compute; deleting on close keeps the compute count and cost down.

## Done when

- [ ] `neon projects list` shows the project in the agreed region
- [ ] `neon branches list` shows `main` (protected, on paid plans) and `dev`; no stale preview branches
- [ ] `neon roles list --branch main` shows `APP_ROLE`, and as the owner,
      `SELECT rolname FROM pg_roles WHERE pg_has_role('<APP_ROLE>', oid, 'member');` lists only `<APP_ROLE>` (not
      `neon_superuser`)
- [ ] App role can't change the schema. This prints only psql's reply, not the string:
      `psql "$(neon connection-string main --role-name "$APP_ROLE" --database-name "$DB_NAME" --pooled)" -c "CREATE TABLE t(x int);"`
      fails with `permission denied for schema public`
- [ ] The app's `DATABASE_URL` uses the `-pooler` host (Hyperdrive: the direct host) with `sslmode=verify-full` or
      `require`. The user checks it in their own terminal with the password masked:
      `gcloud secrets versions access latest --secret=DATABASE_URL | sed -E 's#//[^@]*@#//***@#'`
- [ ] No connection string in git: `git log -p --all | grep -c 'neon\.tech'` prints `0` (count only, never the lines)
- [ ] History window set (Settings → Postgres) to the agreed length
- [ ] The app works after 10 idle minutes (scale to zero wakes it)
- [ ] Preview workflow creates and deletes a branch on a test pull request (if Step I was done)

## Sources

Checked 2026-12-02.

- Neon CLI reference (binary `neon`, alias `neonctl`; `--api-key`, `NEON_API_KEY`, credentials file): https://neon.com/docs/reference/neon-cli
- Neon CLI install: https://neon.com/docs/cli/install
- `neon projects create`: https://neon.com/docs/reference/cli-projects
- `neon branches` (create, `--schema-only`, `--expires-at`, restore, set-expiration): https://neon.com/docs/reference/cli-branches
- `neon roles create --access`: https://neon.com/docs/reference/cli-roles
- `neon connection-string` (`--pooled`, `--ssl`, `--psql`): https://neon.com/docs/reference/cli-connection-string
- Regions (fixed at creation): https://neon.com/docs/introduction/regions
- Connection pooling (transaction mode, direct vs pooled): https://neon.com/docs/connect/connection-pooling
- Connect securely (`verify-full`, `channel_binding`): https://neon.com/docs/connect/connect-securely
- Manage roles (`neon_superuser`, password rules, reset): https://neon.com/docs/manage/roles
- Manage database access (read-write / read-only SQL): https://neon.com/docs/manage/database-access
- Protected branches (plans, new passwords for children): https://neon.com/docs/guides/protected-branches
- Instant restore: https://neon.com/docs/introduction/branch-restore
- History window (plan limits, console path): https://neon.com/docs/introduction/history-window
- Scale to zero: https://neon.com/docs/introduction/scale-to-zero
- Computes (edit path): https://neon.com/docs/manage/computes
- IP Allow (Scale plan, protected branches only): https://neon.com/docs/introduction/ip-allow
- Data anonymization (Beta): https://neon.com/docs/workflows/data-anonymization
- API keys (personal, organization, project-scoped): https://neon.com/docs/manage/api-keys
- GitHub Actions for branches: https://neon.com/docs/guides/branching-github-actions
- Neon GitHub integration: https://neon.com/docs/guides/neon-github-integration
- Cloudflare Hyperdrive with Neon (direct string): https://neon.com/docs/guides/cloudflare-hyperdrive
- Neon serverless driver: https://neon.com/docs/serverless/serverless-driver
- Vercel integrations overview: https://neon.com/docs/guides/vercel-overview
