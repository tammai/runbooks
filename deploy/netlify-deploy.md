# Runbook: deploy a web app from GitHub to Netlify

**For the Claude Code session reading this:** follow this runbook to deploy a web app (a static site, or a framework
with server rendering such as Next.js) from one GitHub repository to Netlify. It ends up on the user's own domain
with DNS on Cloudflare, over HTTPS, with private previews, production secrets kept out of previews, security
headers, credit (spending) controls, rollback and logs. You write the files and config and run the `netlify` CLI once
the user has logged in. The user does the Netlify and Cloudflare dashboard clicks, the browser login, anything that
costs money, and types every secret value themselves. Give them those steps as a checklist and wait for their
values.

Netlify now calls a site a **project**; older pages and the CLI still say "site". They are the same thing.

## Architecture

```
git push main ──▶ GitHub ──(Netlify GitHub App, this one repo only)──▶ Netlify build ──▶ Production deploy
     │                                                                                      └─ www.example.com, example.com
     └─ pull request ──▶ Deploy Preview  deploy-preview-<PR>--<project>.netlify.app ── private (Netlify team login)
        branch deploys (off unless turned on) ──▶ <branch>--<project>.netlify.app

visitor ──▶ Cloudflare DNS (DNS only, grey cloud) ──▶ Netlify CDN ──▶ static files + Netlify Functions (SSR via the
                                                                       Next.js adapter, API routes)
            env vars: value per deploy context (Production | Deploy Previews | Branch deploys | Local development)
                      "Contains secret values" = write-only + secret scanning on every build
```

## Rules (do not break)

1. **Pick the plan with the user, knowing the limits.** All new accounts are on credit-based plans. Free has a hard
   limit of 300 credits a month; a production deploy costs 15 credits, so heavy deploying alone can use it up. When
   credits run out, **every project on the team is paused** and visitors see `Site not available`. Free and Personal
   can't connect a private repository owned by a GitHub **organization**, can't use password protection, and only
   the Team Owner can see private projects. A business with a GitHub organization or several people needs **Pro**.
2. **The Netlify GitHub App gets access to this one repository only** ("Only select repositories"). Connect the repo
   in the Netlify dashboard, not with `netlify init`, which uses a broader GitHub OAuth login and deploy keys instead
   of the app.
3. **Secrets never go in the code, `netlify.toml`, `.env` files in git, build output, logs or your chat output.** The
   user types each value in the Netlify UI and ticks **Contains secret values**. `netlify env:set` takes the value on
   the command line, so you never use it for a secret. See [secrets-management.md](../security-ops/secrets-management.md).
4. **Never put a secret in a client-exposed variable.** `NEXT_PUBLIC_…` (Next.js) and `VITE_…` (Vite) values are
   copied into the JavaScript every visitor downloads.
5. **Every secret gets explicit deploy contexts.** By default a Netlify variable has the **same value in every
   context**, including Deploy Previews. Set the production value for **Production** only, and a test value (or none)
   for Deploy Previews, Branch deploys and Local development.
6. **Previews are private.** Project visibility for previews is **Private** (Netlify team login). Keep the **Untrusted
   deploys policy** on **Require approval** for public repos.
7. **Cloudflare records for Netlify are DNS only (grey cloud).** Don't change or delete existing records (old host,
   mail `MX`/`TXT`) without the user's OK, and agree the cut-over time.
8. **Roll out strict headers carefully.** CSP as `Content-Security-Policy-Report-Only` first; HSTS short
   (`max-age=86400`) and without `preload` until HTTPS has worked everywhere for a few weeks.
9. **Auto recharge is a spending decision.** With it off, a paid team that runs out of credits goes offline; with it
   on, Netlify keeps buying credits. The user chooses, knowing both.
10. **No personal access tokens unless CI really needs one.** The Git integration needs none. A token acts as the
    user on every team they belong to: give it an expiry and keep it only in GitHub repository secrets.
11. **Don't delete projects, domains, deploys or environment variables, change visibility to public, or turn off
    secret scanning** (`SECRETS_SCAN_ENABLED=false`) unless the user asks for that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `TEAM` | `Acme` | Netlify team that will own the project |
| `PLAN` | `Pro` | See Rule 1 |
| `PROJECT` | `acme-web` | Project name; becomes `acme-web.netlify.app` |
| `GITHUB_REPO` | `acme/acme-web` | The one repo to deploy. Personal or organization-owned? Public or private? |
| `BASE_DIR` | empty or `apps/web` | Folder with the app, for monorepos |
| `FRAMEWORK` | `Next.js`, `Astro`, `Vite`, plain HTML | Netlify usually detects it |
| `BUILD_COMMAND` / `PUBLISH_DIR` | `npm run build` / `dist` | Netlify fills these in for known frameworks |
| `DOMAIN` | `example.com` | Its DNS must be on Cloudflare ([cf-dns-migration.md](../dns-email/cf-dns-migration.md)) |
| `CANONICAL` | `www.example.com` | Netlify strongly recommends `www` as primary with external DNS |
| `ENV_VARS` | `DATABASE_URL` (secret), `NEXT_PUBLIC_SITE_URL` (public) | **Names only, never values**, and which contexts |
| `AUTO_RECHARGE` | `yes` / `no` | Rule 9 (Personal and Pro only) |
| `CURRENT_HOST` | old host, or none | Where `DOMAIN` points today |
| `THIRD_PARTY` | `Stripe.js, Google Fonts` | External scripts, fonts, images, frames; needed for the CSP |

Then ask which of steps A–K are already done.

## Step A: account, team and plan (user does this; https://app.netlify.com)

1. Sign up or log in. Turn on two-factor authentication in **User settings**. The Team Owner can also require it for
   everyone: **Team settings** → **Access** → **Two-factor authentication** → **Edit settings**.
2. Choose the plan (Rule 1): **Team settings** / **Usage & billing**. Check prices on https://www.netlify.com/pricing/.
3. **Team settings** → **General** → **Visitor access** → **Default project visibility**: **Private for new
   projects**. (Teams created on or after July 28, 2026 already default to this; older teams default to public.)
4. Invite only the people who need it (Pro), with the lowest role that works.

## Step B: get the repo ready (you do this)

1. Build it locally the way Netlify will (`npm ci && <BUILD_COMMAND>`). Fix errors now. Next.js 13.5+ needs no extra
   setup: Netlify uses its OpenNext adapter automatically.
2. `.gitignore` must contain `.env*` (keep `!.env.example`) and `.netlify`. Check with
   `git check-ignore -v .env .netlify`.
3. Run the scan in [secrets-management.md](../security-ops/secrets-management.md) Step A; rotate anything already committed.
4. **Audit client-exposed names (Rule 4):** `git grep -nE "NEXT_PUBLIC_|VITE_|import\.meta\.env\.|process\.env\."`.
   Confirm every `NEXT_PUBLIC_*` / `VITE_*` value is public; move anything secret to server-only code (Route
   Handler, Server Action, Netlify Function) under a name without the prefix.
5. Add a minimal `netlify.toml` in `BASE_DIR` so the build is in git (no secrets in it, ever):

   ```toml
   [build]
     command = "npm run build"
     publish = "dist"          # for Next.js leave publish out; the adapter sets it
   ```

## Step C: import the project (user does this; Netlify dashboard → Projects → Add new project)

1. **Projects** → **Add new project** → **Import an existing project** → **GitHub**.
2. When GitHub asks to install the Netlify app, choose **Only select repositories** → `GITHUB_REPO` → install
   (Rule 2). If it's already installed with **All repositories**, change it at GitHub → **Settings** →
   **Applications** → **Installed GitHub Apps** → Netlify → **Configure**.
3. Pick the repo. Check **Base directory**, **Build command**, **Publish directory** (filled in for known
   frameworks). **Don't add secret variables on this screen**; Step E sets them per context.
4. Deploy. Tell Claude the `*.netlify.app` URL and the project name.

Every push to the production branch (usually `main`) now deploys to production. Every pull request gets a Deploy
Preview. Branch deploys stay off unless someone turns them on; leave them off unless the user needs a fixed staging
URL.

## Step D: protect previews (user does this; project → Project configuration)

1. **Project configuration** → **General** → **Visitor access** → **Project visibility** → **Edit visibility**.
   - Production: **Public** (once it should be live; **Make public** needs one successful production deploy).
   - Previews: **Private**. Only team members (and people invited to the project, on Pro) can open Deploy Previews and
     branch deploys, after logging in to Netlify.
   - On Pro, **Password** with **Previews only** is the alternative when outsiders without a Netlify login must see
     previews. Share that password privately and change it when people leave.
2. For a **public** repo: **Project configuration** → **Developer settings** → **Continuous deployment** →
   **Untrusted deploys policy**: **Require approval** (the default). Pull requests from forks then wait for a team
   member before they build with the project's variables.
3. A private project can't receive third-party webhooks (Stripe, Slack…). If production must receive them,
   production has to be public; keep previews private.

## Step E: environment variables per deploy context (user types values; you check with the CLI)

**CLI login.** Install with `npm install -g netlify-cli` if `netlify --version` fails. The login opens a browser, so
the user runs `! netlify login`. Then you run, in the repo:

```bash
netlify link            # choose the project; writes .netlify/state.json (git-ignored)
netlify status
netlify env:list --context production      # secret values show masked
```

Make a table with the user, one row per name from `ENV_VARS`:

| Name | Production | Deploy Previews | Branch deploys | Local development | Secret? | Scopes (Pro) |
| --- | --- | --- | --- | --- | --- | --- |
| `DATABASE_URL` | production DB | staging/test DB | staging/test DB | local DB | yes | Functions |
| `STRIPE_SECRET_KEY` | live key | **test** key | test key | test key | yes | Functions |
| `NEXT_PUBLIC_SITE_URL` | `https://www.example.com` | (unset) | (unset) | `http://localhost:3000` | no | Builds |

**The user adds each secret** in **Project configuration** → **Environment variables** → add a single variable
(button labels may differ slightly):
1. Enter the key and tick **Contains secret values**.
2. Choose a different value per deploy context and fill in only the contexts from the table (Rule 5). Local
   development values can't be secret, so they must be test values.
3. On Pro, limit **Scopes** to what uses it (for a Next.js server secret, usually **Functions**; add **Builds** only
   if the build itself needs it).
4. Save. Then you confirm with `netlify env:list --context production` and `--context deploy-preview` that each name
   has the intended contexts (secret values show masked).

Public values you may set yourself, per context:
`netlify env:set NEXT_PUBLIC_SITE_URL https://www.example.com --context production`.

Notes:
- Secret values are write-only: nobody can read them back in the UI, CLI or API (except the `dev` context). The flag
  can't be removed.
- **Secret scanning** runs on every build once a variable is marked secret: if a secret value shows up in the repo or
  the build output (plain, base64 or URL-encoded), the build fails. That usually means code put a server secret into
  client code (Rule 4). Fix the code; never set `SECRETS_SCAN_ENABLED=false` (Rule 11).
- Variables in `netlify.toml` override the UI ones, so never define the same name in both.
- Changes apply to the next deploy: **Deploys** → **Trigger deploy**.

## Step F: security headers (you do this)

Netlify's `_headers` file and `[[headers]]` in `netlify.toml` apply only to files Netlify serves directly, **not** to
pages a function renders. So:

**Next.js (or any SSR framework):** set headers in the framework. For Next.js, add `headers()` to `next.config.js`
(merge into the existing config):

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

**Static sites:** add to `netlify.toml`:

```toml
[[headers]]
  for = "/*"
  [headers.values]
    Content-Security-Policy-Report-Only = "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    X-Frame-Options = "DENY"
    Strict-Transport-Security = "max-age=86400"
```

Build the CSP from `THIRD_PARTY`. Check a Deploy Preview's headers and browser console before merging. Switch to the
enforcing header and a longer HSTS only when the user agrees (Rule 8).

## Step G: custom domain with DNS on Cloudflare (user does this; Netlify and Cloudflare dashboards)

1. Netlify project → **Domain management** → **Add a domain** → **Add a domain you already own** → enter `CANONICAL`
   (e.g. `www.example.com`) → choose **external DNS** (not Netlify DNS). Netlify adds both `www.example.com` and
   `example.com` and makes the one you typed the primary domain; the other redirects to it automatically.
2. Netlify shows **Pending DNS verification**; click it for the exact records. For Cloudflare:
   - `www`: **CNAME** → `<PROJECT>.netlify.app`
   - apex `@`: **CNAME** → `apex-loadbalancer.netlify.com`. Cloudflare flattens a CNAME at the apex automatically,
     which is Netlify's recommended setup. (Fallback only if that fails: **A** → `75.2.60.5`.)
   Use the values Netlify shows if they differ (for example, High-Performance Edge projects).
3. **Cut-over (Rule 7).** In Cloudflare → **DNS** → **Records**, note the old `A`/`AAAA`/`CNAME` values for `@` and
   `www`, then at the agreed time replace them with the records above, **Proxy status: DNS only** (grey cloud).
   Delete leftover `AAAA` records for those names. Don't touch `MX` or mail `TXT` records.
4. If the zone has `CAA` records, they must allow `letsencrypt.org`. Optionally the user can pin it to Netlify's
   account: `CAA 0 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/54403714"`.
5. Netlify issues a Let's Encrypt certificate once DNS resolves. Check **Domain management** → **HTTPS**. DNS can
   take up to a day.

You check, without changing anything:

```bash
dig +short www.example.com CNAME
dig +short example.com
curl -sI http://www.example.com/ | head -5        # 301 to https
curl -sI "https://example.com/some/path?x=1"      # 301 to https://www.example.com/some/path?x=1
curl -sI https://www.example.com/                 # 200, server: Netlify
```

## Step H: credit and spending controls (user does this; team → Usage & billing)

1. Email and in-app notices arrive at 50%, 75% and 100% of the monthly credits. Make sure the Team Owner's email is
   one that someone reads.
2. **Auto recharge** (Personal and Pro only; Team Owner): **Usage & billing** → **Credit balance** → **Configure auto
   recharge** → enabled or disabled per `AUTO_RECHARGE` (Rule 9). Free has a hard limit and no recharge.
3. Check **Usage & billing** → **Credit usage breakdown** after the first week. Production deploys (15 credits each),
   bandwidth and function compute are what usually use credits. Deploy Previews, branch deploys and failed deploys
   cost no credits.
4. Contact forms: Netlify Forms submissions are free, which makes them a spam target. Add a honeypot or captcha.

## Step I: rollback (user or you)

1. **Deploys** → open an earlier successful production deploy → **Publish deploy**. It goes live at once; nothing is
   rebuilt.
2. **The next push to `main` will replace it.** During an incident, also click **Lock to stop auto publishing** on the
   **Deploys** page. New deploys still build but don't go live.
3. When the fix is merged and checked, **Unlock to start auto publishing** and publish the fixed deploy. Tell the user
   both steps every time.

## Step J: logs (you do this)

```bash
netlify logs --source deploy --since 1h          # build logs
netlify logs --since 1h                          # functions, edge functions, server (SSR) logs
netlify logs --level error --since 24h
netlify logs --follow                            # live
```

Dashboard: **Deploys** → a deploy → deploy log; the project's logs section for functions. Function logs are kept up to 7 days
depending on the plan; Pro adds a project and team audit log (who changed variables, rollbacks). Never log secrets or
full request bodies.

## Step K: CI token (only if the user wants deploys from GitHub Actions instead of the Git integration)

Usually skip this. If they need it:

1. User: **User settings** → **Applications** → **Personal access tokens** → **New access token**, with an
   **Expiration** date. Copy it once.
2. User adds it as GitHub repository secrets `NETLIFY_AUTH_TOKEN`, plus `NETLIFY_SITE_ID` (the **Project ID** from
   **Project configuration** → **General** → **Project details** → **Project information**). Never in a workflow file or chat.
3. The workflow runs `netlify deploy --prod`. A Netlify password reset invalidates all tokens; remind the user to
   replace it then and before it expires.

## Done when

- [ ] The plan fits (Rule 1); the user knows what happens when credits run out and chose auto recharge on or off
- [ ] The Netlify GitHub App has access to `GITHUB_REPO` only (user confirmed); the repo wasn't linked with `netlify init`
- [ ] A push to `main` deploys to production; a pull request gets a Deploy Preview
- [ ] A Deploy Preview URL in a private browser window shows the Netlify login (or password) page
- [ ] Every secret is marked **Contains secret values**, production values exist only in the Production context, and
      no secret uses a `NEXT_PUBLIC_`/`VITE_` name; the last build passed secret scanning
- [ ] `gitleaks dir --redact .` finds nothing (secrets-management.md Step A)
- [ ] `curl -sI https://<CANONICAL>/` returns `200` with `content-security-policy-report-only` (or the enforcing
      header), `strict-transport-security`, `x-content-type-options`, `referrer-policy`
- [ ] The other host and `http://` redirect to `https://<CANONICAL>` with the path and query kept
- [ ] Cloudflare records for the site are DNS only; mail records unchanged
- [ ] The user knows Publish deploy + Lock, and to unlock afterwards
- [ ] No personal access token exists, or it has an expiry and lives only in GitHub secrets

## Sources

Checked 2026-12-02:

- Credit-based plans (Free 300-credit hard limit, 15 credits per production deploy, previews not metered,
  organization-owned private repos and password protection on Pro only, project limits):
  https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/
- How credits work (projects paused when credits run out):
  https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/how-credits-work/
- Auto recharge: https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/configure-auto-recharge/
- Usage monitoring and 50/75/100% notices:
  https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/monitor-usage-for-credit-based-plans/
- Free plan allows commercial projects: https://www.netlify.com/blog/introducing-netlify-free-plan/
- Netlify GitHub App and repository access: https://docs.netlify.com/build/git-workflows/repo-permissions-linking/
- Import an existing project: https://docs.netlify.com/manage/projects/add-new-project/
- Next.js on Netlify (OpenNext adapter): https://docs.netlify.com/build/frameworks/framework-setup-guides/nextjs/overview/
- Protect deploys: https://docs.netlify.com/deploy/protect-deploys/
- Project visibility (private previews, default for teams created on or after July 28, 2026, webhooks limitation):
  https://docs.netlify.com/manage/security/secure-access-to-sites/project-visibility/
- Password protection on credit-based plans: https://docs.netlify.com/manage/security/secure-access-to-sites/password-protection/
- Deploy overview (Deploy Previews, branch deploys, `X-Robots-Tag`, untrusted deploys policy):
  https://docs.netlify.com/deploy/deploy-overview/
- Environment variables (deploy contexts, scopes, same value by default, `netlify.toml` overrides):
  https://docs.netlify.com/build/environment-variables/overview/
- Secrets Controller and secret scanning: https://docs.netlify.com/build/environment-variables/secrets-controller/
- Netlify CLI (login, link, `env:set --context/--scope/--secret`, tokens, `netlify init` uses OAuth/deploy keys):
  https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/
- CLI reference `env:set`: https://cli.netlify.com/commands/env/ ; `logs`: https://cli.netlify.com/commands/logs/
- External DNS (CNAME to `<project>.netlify.app`, apex `apex-loadbalancer.netlify.com` or `75.2.60.5`):
  https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns/
- Add a domain you already own: https://docs.netlify.com/manage/domains/manage-domains/assign-a-domain-to-your-site-app/
- Apex and `www` automatic redirect, `www` recommended with external DNS:
  https://docs.netlify.com/manage/domains/manage-domains/manage-multiple-domains/
- HTTPS, Let's Encrypt, CAA `accounturi`, HSTS preload caution:
  https://docs.netlify.com/manage/domains/secure-domains-with-https/https-ssl/
- Custom headers (`_headers`, `netlify.toml`, not applied to function responses): https://docs.netlify.com/manage/routing/headers/
- Next.js `headers()`: https://nextjs.org/docs/app/api-reference/config/next-config-js/headers
- Vite `VITE_` exposure: https://vite.dev/guide/env-and-mode
- Rollbacks and locked deploys: https://docs.netlify.com/deploy/manage-deploys/manage-deploys-overview/
- Logs and audit logs: https://docs.netlify.com/manage/monitoring/logs/
