# Runbook: deploy a web app from GitHub to Vercel

**For the Claude Code session reading this:** follow this runbook to deploy a web app (a static site, or a framework
with server rendering such as Next.js) from one GitHub repository to Vercel. It ends up on the user's own domain
with DNS on Cloudflare, over HTTPS, with protected previews, production secrets kept out of previews, security
headers, a spending budget, rollback and logs. You write the files and config and run the `vercel` CLI once the
user has logged in. The user does the Vercel and Cloudflare dashboard clicks, the browser login, anything that costs
money, and types every secret value themselves. Give them those steps as a checklist and wait for their values.

## Architecture

```
git push main ──▶ GitHub ──(Vercel GitHub App, this one repo only)──▶ Vercel build ──▶ Production deployment
     │                                                                                   └─ www.example.com, example.com
     └─ push to any other branch / pull request ──▶ Preview deployment <project>-<hash>-<team>.vercel.app
                                                       └─ Deployment Protection: Vercel login required (Standard Protection)

visitor ──▶ Cloudflare DNS (DNS only, grey cloud) ──▶ Vercel CDN ──▶ static files + Vercel Functions (SSR, API routes)
                                                                       └─ env vars: Production | Preview | Development
                                                                          (Secret type = write-only; different values per environment)
```

## Rules (do not break)

1. **A business site needs the Pro plan.** Vercel's Terms of Service say: "You shall only use the Services under a
   Hobby plan for your personal or non-commercial use." Hobby also has no Spend Management and no team members. Tell
   the user this before they create anything.
2. **The Vercel GitHub App gets access to this one repository only** ("Only select repositories"), never "All
   repositories".
3. **Secrets never go in the code, `vercel.json`, `.env` files in git, build logs or your chat output.** The user
   types each value. Store them as the **Secret** type (write-only after saving). See
   [secrets-management.md](../security-ops/secrets-management.md) for scanning and rotation.
4. **Never put a secret in a client-exposed variable.** Anything named `NEXT_PUBLIC_…` (Next.js) or `VITE_…` (Vite) is
   copied into the JavaScript that every visitor downloads. Only public values (a site key, an analytics ID, a public
   API URL) may use those prefixes.
5. **Production secrets go only in the Production environment.** Preview and Development get separate test keys (or
   nothing). Previews run code from any branch, so a production key there is one bad branch away from leaking.
6. **Previews are protected.** Keep **Standard Protection** with **Vercel Authentication** on, and **Git Fork
   Protection** on. Shareable Links and the Protection Bypass for Automation secret open protected deployments to
   anyone who has them: treat both as secrets.
7. **Cloudflare records for Vercel are DNS only (grey cloud).** Vercel doesn't recommend a proxy in front of it: it
   hides visitor IPs from Vercel's firewall and can break certificate renewal. Don't change or delete existing records
   (old host, mail `MX`/`TXT`) without the user's OK, and agree the cut-over time.
8. **Roll out strict headers carefully.** CSP as `Content-Security-Policy-Report-Only` first; HSTS short
   (`max-age=86400`) and without `preload` until HTTPS has worked everywhere for a few weeks.
9. **A budget only pauses the site if the user chose that.** Spend Management notifies by default. **Pause production
   deployments** takes the live site offline (`503`) when the budget is reached. The user decides which they prefer.
10. **No access tokens unless CI really needs one.** The Git integration needs no token. If CI does, the token is
    project-scoped, has an expiry, and lives only in GitHub repository secrets.
11. **Don't delete projects, domains, deployments or environment variables, or disable protection,** unless the user
    asks for that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `TEAM` | `acme` | Vercel team (Pro) that will own the project |
| `PROJECT` | `acme-web` | Project name; becomes part of the `vercel.app` URLs |
| `GITHUB_REPO` | `acme/acme-web` | The one repo to deploy |
| `ROOT_DIR` | `.` or `apps/web` | Folder with the app, for monorepos |
| `FRAMEWORK` | `Next.js`, `Vite`, `Astro`, plain HTML | Vercel usually detects it |
| `DOMAIN` | `example.com` | Its DNS must be on Cloudflare ([cf-dns-migration.md](../dns-email/cf-dns-migration.md)) |
| `CANONICAL` | `www.example.com` | The real host. Vercel recommends `www` (the bare domain redirects to it); either works |
| `ENV_VARS` | `DATABASE_URL` (secret), `NEXT_PUBLIC_SITE_URL` (public) | **Names only, never values**, and for each: secret or public, and which environments |
| `BUDGET` | `100` | Monthly USD amount for Spend Management alerts |
| `PAUSE_AT_BUDGET` | `no` | `yes` takes the site offline when the budget is reached |
| `CURRENT_HOST` | old host, or none | Where `DOMAIN` points today, to plan the cut-over |
| `THIRD_PARTY` | `Stripe.js, Google Fonts` | External scripts, fonts, images, frames; needed for the CSP |

Then ask which of steps A–K are already done.

## Step A: account, team and plan (user does this; https://vercel.com/dashboard)

1. Sign up or log in. Turn on two-factor authentication: avatar → **Account Settings** → **Authentication** → set
   up an authenticator app (Vercel requires this for all users from January 20, 2027) and save the recovery codes.
2. Create a team for the business (team switcher at the top left → **Create Team**) and choose **Pro** (Rule 1). Pro
   has a monthly platform fee that includes usage credit, plus a fee per developer seat; viewer seats are free. Have
   the user check the current price on https://vercel.com/pricing.
3. Team **Settings** → **Security**: under **Separate Production Secret Values**, turn on **Require Separate Values**
   (owner only). From then on, a Secret can't use the same value in Production as in Preview or Development.
4. Invite only the people who need it, with the lowest role that works (**Viewer** for people who only look at
   previews).

## Step B: get the repo ready (you do this)

1. Build it locally the way Vercel will (`npm ci && npm run build`, or the project's equivalent). Fix errors now.
2. `.gitignore` must contain `.env*` (keep `!.env.example` if the project has one) and `.vercel`. Check with
   `git check-ignore -v .env.local .vercel`.
3. Run the scan in [secrets-management.md](../security-ops/secrets-management.md) Step A. Anything already committed gets rotated
   (that runbook's Step C) before go-live.
4. **Audit client-exposed names (Rule 4):** `git grep -nE "NEXT_PUBLIC_|VITE_|import\.meta\.env\.|process\.env\."`.
   For every `NEXT_PUBLIC_*` / `VITE_*` name, confirm with the user that the value is public. Anything secret moves
   to server-only code (a Route Handler, Server Action, API route or Function) under a name without the prefix.
5. Commit a `.env.example` listing the variable names with dummy values.

## Step C: import the project (user does this; Vercel dashboard → New Project)

1. In the `TEAM` team, click **New Project** (https://vercel.com/new) → **Import Git Repository** → GitHub.
2. When GitHub asks to install the Vercel app, choose **Only select repositories** → `GITHUB_REPO` → **Install**
   (Rule 2). If the app is already installed with **All repositories**, change it at GitHub → **Settings** →
   **Applications** → **Installed GitHub Apps** → Vercel → **Configure** → **Repository access**.
3. Import `GITHUB_REPO`. Check **Framework Preset**, **Root Directory** (`ROOT_DIR`), and the Build Command and Output
   Directory (leave the defaults unless the build in Step B used something else).
4. Don't add secret environment variables on this screen; Step E does that per environment. Public build values the
   first build needs can go in now.
5. **Deploy**. The first deployment of a new project is a production deployment on a `vercel.app` URL. Tell Claude
   that URL.

The production branch is `main` (or `master`, or the repo default). Change it at project **Settings** →
**Environments** → **Production** → **Branch Tracking**. From now on every push to that branch deploys to production,
and every other push or pull request gets a preview deployment with its URL posted on the pull request.

## Step D: protect previews (user does this; project Settings)

1. **Settings** → **Deployment Protection** → **Vercel Authentication**: on, scope **Standard Protection** (protects
   every URL except the production domains) → **Save**. Only logged-in members of the team (and Vercel users given
   access) can open previews. Hobby allows only one outside person; Pro has viewer seats.
2. If outsiders without a Vercel account must see a preview: Pro can add **Password Protection** (an extra monthly
   fee per project), or the user creates a **Shareable Link** for that one deployment and sends it privately.
3. **Settings** → **Security** → **Git Fork Protection**: leave it on. Pull requests from forks then need a team
   member's approval before they build with the project's environment variables.
4. Only for a site that must be fully private (an internal tool): choose **All Deployments** instead, which also
   locks the production domain behind Vercel login.

Standard Protection also locks the generated production URL (`<project>-<hash>.vercel.app`). If the code fetches its
own pages through `VERCEL_URL`, change it to relative paths (`fetch('/api/x')`) or the request's own origin.

## Step E: environment variables per environment (user types values; you run the CLI)

**CLI login.** Install with `npm i -g vercel` if `vercel --version` fails. The login opens a browser, so the user
runs `! vercel login`. Then you run, in the repo:

```bash
vercel whoami
vercel link                       # pick TEAM and PROJECT; creates .vercel/ (git-ignored)
vercel env ls                     # names, environments and types; never values
```

Make a table with the user, one row per name from `ENV_VARS`:

| Name | Production | Preview | Development | Type |
| --- | --- | --- | --- | --- |
| `DATABASE_URL` | production DB | staging/test DB | local or test DB | Secret |
| `STRIPE_SECRET_KEY` | live key | **test** key | test key | Secret |
| `NEXT_PUBLIC_SITE_URL` | `https://www.example.com` | (leave unset) | `http://localhost:3000` | Config |

**Add a secret.** The user does it in the dashboard (project **Settings** → **Environment Variables** → **Type:
Secret**, tick only the one environment, type the value) or runs this **in their own Terminal window**, in the repo
folder, once per environment:

```bash
read -rs V && printf '%s' "$V" | vercel env add STRIPE_SECRET_KEY --environment production --type secret ; unset V
read -rs V && printf '%s' "$V" | vercel env add STRIPE_SECRET_KEY --environment preview --type secret ; unset V
```

They paste the value and press Enter; nothing is shown. The value never appears on a command line or in shell
history. Public values you may add yourself:
`vercel env add NEXT_PUBLIC_SITE_URL --environment production --type config --value "https://www.example.com" --yes`.

Notes:
- **Changes apply only to new deployments.** Redeploy afterwards (push a commit, or **Deployments** → ⋮ →
  **Redeploy**).
- A Secret can't be read back by anyone, and it can't be turned back into Config. Its key can't be renamed.
- `vercel env pull` writes the **Development** values to `.env.local`. Only run it if Development holds test values,
  and check `.env.local` is git-ignored first. Never pull Production values to a laptop.
- Vercel redacts a Secret of 32+ characters if it appears in build logs, but don't rely on that: never print env
  vars in build scripts.
- Total size limit is 64 KB of variables per deployment (5 KB per variable for the `edge` runtime).

## Step F: security headers (you do this)

Build the CSP from `THIRD_PARTY`. Start with `Content-Security-Policy-Report-Only` (Rule 8).

**Next.js:** add `headers()` in `next.config.js` (or `.ts`/`.mjs`, whichever exists):

```js
const securityHeaders = [
  { key: "Content-Security-Policy-Report-Only", value: "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'; object-src 'none'" },
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  { key: "Permissions-Policy", value: "camera=(), microphone=(), geolocation=()" },
  { key: "X-Frame-Options", value: "DENY" },
  { key: "Strict-Transport-Security", value: "max-age=86400" },
];

module.exports = {
  async headers() {
    return [{ source: "/:path*", headers: securityHeaders }];
  },
};
```

Merge into the existing config object; don't replace other settings. Next.js injects inline scripts, so an enforced
CSP for Next.js usually needs nonces set in middleware; until then keep it Report-Only and read the browser console.

**Other frameworks / static sites:** put the same headers in `vercel.json`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "Content-Security-Policy-Report-Only", "value": "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'" },
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
        { "key": "X-Frame-Options", "value": "DENY" },
        { "key": "Strict-Transport-Security", "value": "max-age=86400" }
      ]
    }
  ]
}
```

Push to a branch, check the preview's headers and console, then merge. Switch to the enforcing
`Content-Security-Policy` and raise HSTS to `max-age=31536000` only after the user agrees (Rule 8).

## Step G: custom domain with DNS on Cloudflare (user does this; Vercel and Cloudflare dashboards)

1. Vercel project **Settings** → **Domains** → **Add Existing** → enter `CANONICAL` (for example
   `www.example.com`). Then add the other host (`example.com`) too.
2. Vercel shows the records it needs. **Use the exact values shown for this project** (they are project-specific):
   - apex `example.com`: an **A** record with the IP address Vercel shows
   - `www` (or any subdomain): a **CNAME** with the project's target, like `<hash>.vercel-dns-0<nn>.com`
   - only if the domain was used by another Vercel account: a **TXT** record at `_vercel` to prove ownership
   You can also see them with `vercel domains verify www.example.com --project <PROJECT>`.
3. **Cut-over (Rule 7).** In Cloudflare → the zone → **DNS** → **Records**, note the current `A`/`AAAA`/`CNAME` values
   for `@` and `www` somewhere safe. At the agreed time, edit or replace those records with the values from step 2.
   Delete any leftover `AAAA` record for those names (it would send IPv6 visitors to the old host). Set **Proxy
   status: DNS only** (grey cloud) on each one. Don't touch `MX` or mail `TXT` records.
4. If the zone has `CAA` records, they must allow `letsencrypt.org`, or Vercel can't issue the certificate.
5. Back in Vercel, both domains should show **Valid Configuration** within minutes to hours. Vercel issues the HTTPS
   certificates itself and always redirects `http://` to `https://`.
6. **www/apex redirect:** **Settings** → **Domains** → **Edit** on the non-canonical domain → **Redirect to** →
   `CANONICAL`, permanent (308 if a status choice is offered) → **Save**.

You check, without changing anything:

```bash
dig +short example.com A
dig +short www.example.com CNAME
curl -sI http://example.com/ | head -5           # 308/301 to https
curl -sI "https://example.com/some/path?x=1"     # redirect to https://www.example.com/some/path?x=1
curl -sI https://www.example.com/                # 200, server: Vercel
```

If someone later turns the Cloudflare proxy on anyway, the zone's **SSL/TLS** mode must be **Full (strict)**:
**Flexible** causes an endless redirect loop.

## Step H: spending limits (user does this; team Settings → Billing → Spend Management)

1. **Add Budget** → **Team** → amount `BUDGET` (USD per billing cycle). On Pro, a team budget counts usage beyond the
   plan's included monthly credit. Email and web notifications at 50%, 75% and 100% are on for every budget.
2. Only if `PAUSE_AT_BUDGET` is `yes`: turn on **Pause production deployments** (Rule 9). Pausing also blocks new
   deployments; resume each project by hand afterwards. Vercel checks spend every few minutes, so set the amount a
   little below the real maximum.
3. Optional: **My Notifications** → **SMS** for the 100% alert.

New Pro customers already get notifications at a $200 spend amount by default. Check with `vercel billing budgets`
(read-only).

## Step I: rollback (user or you)

- **Dashboard:** project overview → production deployment tile → **Instant Rollback** → pick the deployment →
  **Confirm Rollback**. It's instant and reuses the old build, including its old environment variable values.
- **CLI:** `vercel rollback` (to the previous production deployment) or `vercel rollback <deployment-url>`.
  `vercel rollback status` shows progress.
- Hobby can only go back one deployment; Pro can pick any deployment that was once in production.
- **After a rollback, new pushes to `main` no longer go live by themselves.** When the fix is merged and its
  deployment is good, undo the rollback: production tile → **Manage** → promote it, or `vercel promote <url>`.
  Tell the user this every time.

## Step J: logs (you do this)

```bash
vercel logs --environment production --since 1h            # runtime logs (functions, SSR)
vercel logs --environment production --query 'level:error' --since 1h
vercel inspect <deployment-url> --logs                     # build log of one deployment
```

Dashboard: project → **Logs**. Runtime logs are kept 1 hour on Hobby and 1 day on Pro (30 days with Observability
Plus). For longer history, the user can set up a Drain on Pro. Never log secrets or full request bodies.

## Step K: CI token (only if the user wants deploys from GitHub Actions instead of the Git integration)

Usually skip this: the Git integration deploys on push with no token. If they need it:

1. User: https://vercel.com/account/tokens → create a token, **Scope**: the team, then the one project
   (project-scoped), with an expiration date. Copy it once.
2. User adds it as a GitHub repository secret `VERCEL_TOKEN` (GitHub → repo → **Settings** → **Secrets and variables**
   → **Actions**). Never in a workflow file or chat.
3. The workflow runs `vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}`,
   `vercel build --prod`, `vercel deploy --prebuilt --prod --token=…`. Set a reminder to replace the token before it
   expires.

## Done when

- [ ] The team is on Pro (or the user confirmed the site is personal and non-commercial)
- [ ] The Vercel GitHub App has access to `GITHUB_REPO` only (user confirmed)
- [ ] A push to `main` deploys to production; a pull request gets a preview URL
- [ ] A preview URL opened in a private browser window asks for a Vercel login
- [ ] `vercel env ls` shows every secret as Secret type, production secrets only in Production, and no secret under a
      `NEXT_PUBLIC_`/`VITE_` name; **Require Separate Values** is on
- [ ] `gitleaks dir --redact .` finds nothing (secrets-management.md Step A)
- [ ] `curl -sI https://<CANONICAL>/` returns `200` with `content-security-policy-report-only` (or the enforcing
      header), `strict-transport-security`, `x-content-type-options`, `referrer-policy`
- [ ] The other host and `http://` redirect to `https://<CANONICAL>` with the path and query kept
- [ ] Cloudflare records for the site are DNS only; mail records unchanged
- [ ] A team budget exists; the user chose whether it pauses production
- [ ] The user knows Instant Rollback and that they must promote again afterwards
- [ ] No access token exists, or it is project-scoped, has an expiry, and lives only in GitHub secrets

## Sources

Checked 2026-12-02:

- Hobby is personal / non-commercial only: https://vercel.com/legal/terms
- Hobby plan limits, Pro comparison: https://vercel.com/docs/plans/hobby
- Pro plan, monthly credit, $200 default spend notification: https://vercel.com/docs/plans/pro-plan
- Two-factor authentication: https://vercel.com/docs/two-factor-authentication
- Git deployments, New Project, production branch: https://vercel.com/docs/git
- Vercel for GitHub (repository access, fork authorization, GitHub Actions with `vercel build`/`deploy --prebuilt`):
  https://vercel.com/docs/git/vercel-for-github
- Build settings (Framework Preset, Root Directory, Build Command): https://vercel.com/docs/builds/configure-a-build
- Environment variables (environments, 64 KB limit, redeploy needed, `NEXT_PUBLIC_` inlined):
  https://vercel.com/docs/environment-variables
- Config and Secret types, build log redaction, Separate Production Secret Values:
  https://vercel.com/docs/environment-variables/sensitive-environment-variables
- `vercel env` (`--type secret`, stdin values, `env pull`): https://vercel.com/docs/cli/env
- Deployment Protection (Standard Protection, All Deployments, Password Protection pricing):
  https://vercel.com/docs/deployment-protection
- Vercel Authentication: https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/vercel-authentication
- Shareable Links: https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/sharable-links
- Protection Bypass for Automation:
  https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/protection-bypass-automation
- Generated URLs are public by default: https://vercel.com/docs/deployments/generated-urls
- Adding a domain (A for apex, project-specific CNAME, `_vercel` TXT):
  https://vercel.com/docs/domains/working-with-domains/add-a-domain
- Domains from the CLI (`vercel domains add`/`verify`): https://vercel.com/docs/domains/set-up-custom-domain
- Redirecting `www` (Redirect to, `www` recommended): https://vercel.com/docs/domains/working-with-domains/deploying-and-redirecting
- Cloudflare with Vercel (DNS only): https://vercel.com/kb/guide/cloudflare-with-vercel
- Reverse proxies not recommended, Flexible SSL loop: https://vercel.com/docs/security/reverse-proxy
- Domain troubleshooting (CAA, Let's Encrypt): https://vercel.com/docs/domains/troubleshooting
- Security headers / CSP: https://vercel.com/docs/headers/security-headers
- `vercel.json` `headers`: https://vercel.com/docs/project-configuration/vercel-json
- Next.js `headers()`: https://nextjs.org/docs/app/api-reference/config/next-config-js/headers
- Next.js `NEXT_PUBLIC_` exposure: https://nextjs.org/docs/app/guides/environment-variables
- Vite `VITE_` exposure: https://vite.dev/guide/env-and-mode
- Spend Management (budgets, pause, CLI `vercel billing budgets`): https://vercel.com/docs/spend-management
- Instant Rollback and undoing it: https://vercel.com/docs/instant-rollback
- `vercel rollback`: https://vercel.com/docs/cli/rollback ; `vercel promote`: https://vercel.com/docs/cli/promote
- `vercel logs` (`--environment`, `--query`, `--since`): https://vercel.com/docs/cli/logs
- `vercel inspect --logs`: https://vercel.com/docs/cli/inspect
- Runtime log retention by plan: https://vercel.com/docs/logs/runtime
- `vercel login`, tokens: https://vercel.com/docs/cli/login and https://vercel.com/docs/accounts/access-tokens
