# Runbook: deploy a web app from GitHub to AWS Amplify Hosting

**For the Claude Code session reading this:** follow this runbook to deploy a web app (a static site, or a framework
with server rendering such as Next.js) from one GitHub repository to AWS Amplify Hosting. It ends up on the user's own
domain with DNS on Cloudflare, over HTTPS, with password-protected non-production branches, production secrets read
at runtime from AWS Secrets Manager (never baked into the build), security headers, a budget, rollback and logs. You
write the files and run the `aws` CLI with the user's login. The user does the AWS console and Cloudflare clicks, the
browser login, anything that costs money, and types every secret value themselves. Give them those steps as a
checklist and wait for their values.

**Prerequisite:** [aws-account-setup.md](../cloud-setup/aws-account-setup.md) is done: root user locked down, sign-in through IAM
Identity Center, a working CLI profile (its Step C) and a monthly budget (its Step D). Don't redo it.

**Which Amplify:** this runbook covers **Amplify Hosting** (the console's Git-connected hosting, including Gen 2
apps). AWS now also offers a newer product simply called **AWS Amplify** (`aws amplifygen3` CLI, its own pricing and
spend limits, and backend), and the Amplify Hosting docs say AWS recommends it for new web app deployments. If the user is
starting from scratch and is open to the newer product, tell them, and stop if they choose it: this runbook doesn't
cover it. Existing Amplify Hosting apps keep working.

## Architecture

```
git push main ──▶ GitHub ──(AWS Amplify GitHub App, this one repo only)──▶ Amplify build (amplify.yml)
                                                                               │  writes only non-secret vars to .env.production
                                                                               ▼
visitor ──▶ Cloudflare DNS (DNS only) ──▶ CloudFront (Amplify-managed) ──▶ static files + SSR compute (in REGION)
                 └─ ACM validation CNAME (always DNS only)                       │
                                                                                 └─ branch main only: SSR Compute role
                                                                                    └─ secretsmanager:GetSecretValue on
                                                                                       <APP>/production ──▶ Secrets Manager
other branches / PR previews ──▶ https://<branch>.<appid>.amplifyapp.com ── Amplify access control (username + password),
                                                                            no Compute role, no production secrets
service role (app level) ── lets Amplify write SSR logs to CloudWatch Logs
```

## Rules (do not break)

1. **No secrets in Amplify environment variables.** AWS's docs say not to store secrets there: for Next.js SSR they
   must be written into `.env.production` at build time, so anyone who can read the deployment artifacts can read
   them. Secrets live in **AWS Secrets Manager** and the server code reads them at runtime through the **SSR Compute
   role**. Environment variables hold only non-secret config. See [secrets-management.md](../security-ops/secrets-management.md).
2. **Never put a secret in a client-exposed variable.** `NEXT_PUBLIC_…` (Next.js) and `VITE_…` (Vite) values are
   copied into the JavaScript every visitor downloads.
3. **The Compute role is attached to the production branch only**, never as the app-level default, and allows only
   `secretsmanager:GetSecretValue` on that app's production secret. Previews and other branches run code nobody has
   reviewed yet; they must not be able to read production secrets.
4. **The AWS Amplify GitHub App gets access to this one repository only** ("Only select repositories").
5. **Non-production branches are password-protected,** and branch auto-detection stays off. Pull request previews
   only for private repos (Amplify refuses them for public repos with SSR), and they get no Compute role.
6. **Cloudflare records for Amplify are DNS only (grey cloud),** and the ACM validation record stays DNS only
   forever: if it's proxied, changed or deleted, the certificate can't renew and the domain goes down. Don't change
   or delete existing records (old host, mail `MX`/`TXT`) without the user's OK.
7. **A budget is an alert, not a spending cap.** Amplify has no spending cap; AWS keeps charging. Tell the user.
8. **Roll out strict headers carefully.** CSP as `Content-Security-Policy-Report-Only` first; HSTS short
   (`max-age=86400`) and without `preload` until HTTPS has worked everywhere for a few weeks.
9. **No IAM users or access keys, and never print credentials** (aws-account-setup.md Rules 1 and 3). Check
   `aws sts get-caller-identity` before each change.
10. **Don't delete apps, branches, domains, roles or secrets, or remove access control,** unless the user asks for
    that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROFILE` | `acme-admin` | CLI profile from aws-account-setup.md |
| `ACCOUNT_ID` | `111122223333` | |
| `REGION` | `eu-west-1` | Where the app and its SSR code run. Near the users and any database. Use the same Region as the account's main Region unless there's a reason not to |
| `APP_NAME` | `acme-web` | Amplify app name; also used to name the secret and role |
| `GITHUB_REPO` | `acme/acme-web` | The one repo. Public or private? (Rule 5) |
| `PROD_BRANCH` | `main` | |
| `FRAMEWORK` | `Next.js 15`, `Vite`, `Astro`, plain HTML | Amplify Hosting SSR supports Next.js 12 through 15 per its docs; check the docs if the app is newer |
| `DOMAIN` | `example.com` | Its DNS must be on Cloudflare ([cf-dns-migration.md](../dns-email/cf-dns-migration.md)) |
| `CANONICAL` | `www.example.com` | Amplify's default redirects the bare domain to `www`; either works |
| `SECRETS` | `DATABASE_URL`, `STRIPE_SECRET_KEY` | **Names only, never values** |
| `PUBLIC_VARS` | `NEXT_PUBLIC_SITE_URL` | Non-secret config |
| `CURRENT_HOST` | old host, or none | Where `DOMAIN` points today |
| `THIRD_PARTY` | `Stripe.js, Google Fonts` | External scripts, fonts, images, frames; needed for the CSP |

```sh
export AWS_PROFILE=... REGION=... ACCOUNT_ID=... APP_NAME=... PROD_BRANCH=main
aws sts get-caller-identity          # expected account, AWSReservedSSO_... role
```

If the CLI session has expired, the user runs `! aws sso login --profile <PROFILE>`. Then ask which of steps A–K are
already done.

## Step A: get the repo ready (you do this)

1. Build it locally (`npm ci && npm run build`). For Next.js, the output directory must stay `.next` (no `distDir`
   in `next.config.js`). Use Node 20, 22 or 24; Amplify no longer supports Node 18 or older for SSR.
2. `.gitignore` must contain `.env*` (keep `!.env.example`). Check with `git check-ignore -v .env.production`.
3. Run the scan in [secrets-management.md](../security-ops/secrets-management.md) Step A; rotate anything already committed.
4. **Audit client-exposed names (Rule 2):** `git grep -nE "NEXT_PUBLIC_|VITE_|import\.meta\.env\.|process\.env\."`.
   Confirm each `NEXT_PUBLIC_*` / `VITE_*` value is public. Every secret the server code reads from `process.env`
   changes to the Secrets Manager helper in Step E.
5. Add `amplify.yml` in the repo root (Next.js SSR shown; for a static site, set `baseDirectory` to the build output
   folder and drop the `.env.production` line):

   ```yaml
   version: 1
   frontend:
     phases:
       preBuild:
         commands:
           - npm ci
       build:
         commands:
           # only NON-secret values; anything written here ends up in the deployment artifacts (Rule 1)
           - env | grep -e '^SECRET_ID=' -e '^SECRETS_REGION=' -e '^NEXT_PUBLIC_' >> .env.production
           - npm run build
     artifacts:
       baseDirectory: .next
       files:
         - '**/*'
     cache:
       paths:
         - node_modules/**/*
         - .next/cache/**/*
   ```

   Amplify makes console environment variables available to the build, but a Next.js server doesn't see them at
   runtime unless they're written to `.env.production` like this. Never widen the `grep` to all variables.

## Step B: connect GitHub and create the app (user does this; Amplify console in `REGION`)

1. Open the Amplify console, switch to `REGION` (top right), then **Create new app** / **Deploy an app** → **GitHub**
   → **Next**.
2. GitHub asks to authorize AWS Amplify, then to install the **AWS Amplify** GitHub App (one per Region,
   `aws-amplify-<REGION>`). Choose **Only select repositories** → `GITHUB_REPO` → **Install & Authorize** (Rule 4).
   If it's already installed with **All repositories**, change it at GitHub → **Settings** → **Applications** →
   **Installed GitHub Apps** → AWS Amplify → **Configure**.
3. Pick `GITHUB_REPO` and branch `PROD_BRANCH`. On the build settings page, check that Amplify picked up
   `amplify.yml` and the framework. **Service role: Create and use a new service role.** Don't add environment
   variables here.
4. **Save and deploy**. Tell Claude the app ID (in the URL and on **App settings** → **General settings**) and the
   default URL `https://<branch>.<appid>.amplifyapp.com`.

You check, read-only:

```sh
aws amplify list-apps --region "$REGION" --query 'apps[].{name:name,id:appId,platform:platform}'
export APP_ID=<appid>
aws amplify get-app --app-id "$APP_ID" --region "$REGION" \
  --query 'app.{platform:platform,serviceRole:iamServiceRoleArn,computeRole:computeRoleArn,autoBranch:enableAutoBranchCreation}'
aws amplify list-jobs --app-id "$APP_ID" --branch-name "$PROD_BRANCH" --region "$REGION" --max-items 5
```

`platform` should be `WEB_COMPUTE` for an SSR app (`WEB` for static). `computeRole` must be empty (Rule 3).

## Step C: check the service role (you do this, read-only)

The service role lets Amplify write the SSR app's logs to CloudWatch Logs. For a front-end-only app that's all it
needs. Look at what the console created:

```sh
ROLE_NAME=$(aws amplify get-app --app-id "$APP_ID" --region "$REGION" --query 'app.iamServiceRoleArn' --output text | awk -F/ '{print $NF}')
aws iam list-attached-role-policies --role-name "$ROLE_NAME"
aws iam list-role-policies --role-name "$ROLE_NAME"
aws iam get-role --role-name "$ROLE_NAME" --query 'Role.AssumeRolePolicyDocument'
```

- Expected: only CloudWatch Logs permissions (`logs:CreateLogGroup`, `CreateLogStream`, `DescribeLogGroups`,
  `PutLogEvents`), and a trust policy for `amplify.amazonaws.com`.
- If it has **AdministratorAccess-Amplify** (the "Amplify - Backend Deployment" role) and the app has **no** Amplify
  Gen 2 backend (no `amplify/` folder with `backend.ts`), tell the user it's broader than needed and offer a
  logs-only role. Don't change it without their OK (Rule 10).
- If the trust policy has no `aws:SourceAccount` / `aws:SourceArn` condition, suggest adding the confused-deputy
  condition from AWS's service role page (`aws:SourceArn` = `arn:aws:amplify:<REGION>:<ACCOUNT_ID>:apps/*`,
  `aws:SourceAccount` = `<ACCOUNT_ID>`).

## Step D: protect non-production branches and previews (user does this; Amplify console)

1. **App settings** → **Branch settings** → **Edit**: **Branch autodetection** off (otherwise every new Git branch
   gets its own public deployment).
2. **Hosting** → **Access control** → **Manage access**: leave **Manage access for all branches** off. For each
   branch other than `PROD_BRANCH`: **Restricted - password required**, set a username and a long password, **Save**.
   For an SSR app, start a new build of that branch afterwards; Amplify needs it to apply the setting.
3. **Pull request previews** (**Hosting** → **Previews**): only if the repo is private and the user wants them.
   Before turning them on, check that a preview URL asks for the password (open one in a private window). If it
   doesn't, either leave previews off or protect them with **Manage access for all branches** (which also locks
   production, so only before go-live). Each open PR counts toward the 50-branches-per-app quota.
4. The default `amplifyapp.com` URLs stay reachable after the custom domain is added; production's one stays public,
   the others are password-protected.

## Step E: secrets and environment variables (user types values; you write the code and IAM role)

**1. Non-secret config** (user; **Hosting** → **Environment variables** → **Manage variables**). These apply to all
branches unless overridden per branch (**Actions** → **Add variable override**):

| Variable | All branches | Override for `PROD_BRANCH` |
| --- | --- | --- |
| `SECRETS_REGION` | `<REGION>` | |
| `SECRET_ID` | (unset) | `<APP_NAME>/production` |
| `NEXT_PUBLIC_SITE_URL` | `https://<branch>…amplifyapp.com` or unset | `https://www.example.com` |

**2. The production secret** (user; Secrets Manager console in `REGION` → **Store a new secret** → **Other type of
secret**): one key/value pair per name in `SECRETS`, the user types each value. Encryption key: the default
`aws/secretsmanager`. Secret name: `<APP_NAME>/production`. No automatic rotation for now. **Store**. Secrets
Manager charges a small monthly fee per secret plus per API call; one secret holding all the keys keeps it low.

If previews or a staging branch need working server secrets, make a separate `<APP_NAME>/staging` secret with **test**
values and a separate role for that branch. Never point anything but `PROD_BRANCH` at the production secret.

**3. The Compute role** (you, with the user's OK). The trust policy is the one from AWS's Compute role page:

```sh
cat > /tmp/amplify-compute-trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":["amplify.amazonaws.com"]},"Action":"sts:AssumeRole"}]}
EOF
cat > /tmp/amplify-compute-policy.json <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"secretsmanager:GetSecretValue",
  "Resource":"arn:aws:secretsmanager:$REGION:$ACCOUNT_ID:secret:$APP_NAME/production-??????"}]}
EOF
aws iam create-role --role-name "$APP_NAME-ssr-compute-prod" \
  --assume-role-policy-document file:///tmp/amplify-compute-trust.json
aws iam put-role-policy --role-name "$APP_NAME-ssr-compute-prod" --policy-name read-prod-secret \
  --policy-document file:///tmp/amplify-compute-policy.json
rm /tmp/amplify-compute-trust.json /tmp/amplify-compute-policy.json
```

`-??????` matches the 6 random characters AWS adds to every secret ARN, so the role can read this one secret only.

**4. Attach it to the production branch only** (Rule 3). Either the user does it (**App settings** → **IAM roles** →
**Compute role** → **Edit** → leave **Default role** empty → add `PROD_BRANCH` with the role → **Save**), or you run:

```sh
aws amplify update-branch --app-id "$APP_ID" --branch-name "$PROD_BRANCH" --region "$REGION" \
  --compute-role-arn "arn:aws:iam::$ACCOUNT_ID:role/$APP_NAME-ssr-compute-prod"
aws amplify get-app --app-id "$APP_ID" --region "$REGION" --query 'app.computeRoleArn'   # must be empty/None
```

**5. Read the secret at runtime** (you). `npm i @aws-sdk/client-secrets-manager server-only`, then add
`lib/secrets.ts` (adapt the path to the project):

```ts
import "server-only"; // build fails if a client component imports this file
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";

const client = new SecretsManagerClient({ region: process.env.SECRETS_REGION });
let cached: Promise<Record<string, string>> | undefined;

// The Compute role gives the SSR runtime short-lived credentials; no keys in env vars.
export function getSecrets(): Promise<Record<string, string>> {
  if (!process.env.SECRET_ID) return Promise.reject(new Error("SECRET_ID not set for this branch"));
  cached ??= client
    .send(new GetSecretValueCommand({ SecretId: process.env.SECRET_ID }))
    .then((r) => JSON.parse(r.SecretString ?? "{}"))
    .catch((e) => { cached = undefined; throw e; });
  return cached;
}
```

Use it only in server code (Route Handlers, Server Actions, server components):
`const { STRIPE_SECRET_KEY } = await getSecrets();`. Never log the result. Push to `PROD_BRANCH` (or start a build)
so the new `amplify.yml` lines and code are deployed. Rotation follows secrets-management.md Step G, with "store the
new value" meaning a new value in this secret; the app picks it up when its instances restart, or deploy again.

## Step F: security headers (you do this)

For **Next.js**, set headers in `next.config.js` so they're on every server-rendered response (merge into the
existing config):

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

For **static sites** (and as Amplify's own layer), add `customHttp.yml` in the repo root. It overrides headers set in
the console (**Hosting** → **Custom headers**):

```yaml
customHeaders:
  - pattern: '**'
    headers:
      - key: 'Content-Security-Policy-Report-Only'
        value: "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'"
      - key: 'X-Content-Type-Options'
        value: 'nosniff'
      - key: 'Referrer-Policy'
        value: 'strict-origin-when-cross-origin'
      - key: 'X-Frame-Options'
        value: 'DENY'
      - key: 'Strict-Transport-Security'
        value: 'max-age=86400'
```

Build the CSP from `THIRD_PARTY`. Header changes need a new build. Switch to the enforcing header and a longer HSTS
only when the user agrees (Rule 8).

## Step G: custom domain with DNS on Cloudflare (user does this; Amplify and Cloudflare consoles)

1. Amplify → **Hosting** → **Custom domains** → **Add domain** → enter `DOMAIN` (`example.com`) → **Manual
   configuration** (not "Create hosted zone on Route 53") → **Configure domain**.
2. Amplify proposes `example.com` and `www.example.com` on `PROD_BRANCH`, with the bare domain redirecting to `www`.
   If `CANONICAL` is the bare domain, change the redirect later in **Rewrites and redirects** (step 6).
   Certificate: **Amplify managed certificate** → **Add domain**.
3. **Actions** → **View DNS records**. Amplify shows a CloudFront target (like `d111111abcdef8.cloudfront.net`) and an
   ACM validation CNAME (`_<hash>.example.com` → `_<hash>….acm-validations.aws`).
4. **Cut-over (Rule 6).** Cloudflare → the zone → **DNS** → **Records**. Note the old `A`/`AAAA`/`CNAME` values for
   `@` and `www`. At the agreed time:
   - **CNAME** `@` → the CloudFront target (Cloudflare flattens it at the apex), **DNS only**
   - **CNAME** `www` → the CloudFront target, **DNS only**
   - **CNAME** `_<hash>` (only the part before `.example.com`) → the ACM validation value, **DNS only**, and never
     change it later
   Delete leftover `AAAA` records for `@`/`www`. Don't touch `MX` or mail `TXT` records. If the zone has `CAA`
   records, one must allow an Amazon CA (`amazon.com`, `amazontrust.com`, `awstrust.com` or `amazonaws.com`), or ACM
   can't issue the certificate.
5. Wait for Amplify to show the domain as available (up to 48 hours with third-party DNS, usually much less). The
   certificate is valid 13 months and renews by itself as long as the validation record is untouched.
6. **www/apex redirect.** With the default setup nothing more is needed: the bare domain redirects to `www`. Only if
   `CANONICAL` is the bare domain: **Hosting** → **Rewrites and redirects** → edit, remove the default rule that sends
   `https://example.com` to `https://www.example.com`, and put this rule **first** (rules apply top-down):
   ```json
   [{ "source": "https://www.example.com/<*>", "target": "https://example.com/<*>", "status": "301", "condition": null }]
   ```

Leave the Cloudflare proxy off. Amplify already runs behind CloudFront, and while Amplify verifies the domain the
records must be DNS only. If the user later wants it on for the site records anyway, the zone's **SSL/TLS** mode must
be **Full (strict)**, never **Flexible**, and the ACM record stays DNS only.

You check, read-only:

```sh
aws amplify get-domain-association --app-id "$APP_ID" --domain-name example.com --region "$REGION" \
  --query 'domainAssociation.{status:domainStatus,subdomains:subDomains[].{prefix:subDomainSetting.prefix,verified:verified}}'
dig +short www.example.com CNAME
curl -sI http://www.example.com/ | head -5        # redirect to https
curl -sI "https://example.com/some/path?x=1"      # 301/302 to https://www.example.com/...
curl -sI https://www.example.com/                 # 200
```

## Step H: costs (user does this; Billing and Cost Management console)

1. The monthly budget from aws-account-setup.md Step D covers Amplify. Remind the user of Rule 7: it only alerts.
2. Amplify bills build minutes, data transfer, storage and SSR requests/compute. Optional extras with their own
   costs: AWS WAF on the app (**Hosting** → **Firewall**), CloudWatch alarms, Secrets Manager.
3. Optional early warning: Amplify → **Monitoring** → **Metrics** → create a CloudWatch alarm on **Requests** or
   **BytesDownloaded** that emails the billing inbox on a sudden spike.

## Step I: rollback (you, with the user)

Amplify Hosting has no one-click rollback that is reliably documented. Use Git:

```sh
git revert --no-edit <bad-commit-sha>     # or a range; creates a new commit that undoes it
git push origin "$PROD_BRANCH"            # Amplify rebuilds and deploys the reverted code
aws amplify list-jobs --app-id "$APP_ID" --branch-name "$PROD_BRANCH" --region "$REGION" --max-items 3
```

A rebuild takes a few minutes. The console's **Redeploy this version** on an older build has been reported to
rebuild the latest commit instead; if the user tries it, check the commit ID of the new job. Secrets Manager values
aren't rolled back by either method: if the problem was a bad secret value, the user restores the previous value in
Secrets Manager (**Retrieve secret value** → **Edit**, or the previous version).

## Step J: logs (you do this)

- **Build logs:** Amplify console → the branch → the build → **Deploy** / **Build** logs, or
  `aws amplify get-job --app-id "$APP_ID" --branch-name "$PROD_BRANCH" --job-id <id> --region "$REGION"` (the log is
  a link in the step's `logUrl`).
- **SSR runtime logs:** Amplify → **Monitoring** → **Hosting compute logs** → pick the branch's CloudWatch log group.
  From the CLI: `aws logs describe-log-groups --region "$REGION" --log-group-name-prefix /aws/amplify` then
  `aws logs tail <log-group> --since 1h --region "$REGION"`.
- **Access logs:** **Monitoring** → **Access logs** (up to two weeks per request). Never put secrets in URLs: they
  appear in plain text there.

## Step K: CI (only if the user wants deploys from GitHub Actions instead of Git-connected builds)

Usually skip this: the Git connection builds on push with no credentials in GitHub. If they need it, use the GitHub
OIDC role from aws-account-setup.md Step H, scoped to this one repo and branch and allowed only
`amplify:StartJob`/`amplify:GetJob` on this app. Never an access key, and never a GitHub personal access token in a
workflow.

## Done when

- [ ] The user knows this is Amplify Hosting, not the newer AWS Amplify, and agreed
- [ ] The AWS Amplify GitHub App has access to `GITHUB_REPO` only (user confirmed)
- [ ] A push to `PROD_BRANCH` builds and deploys (`aws amplify list-jobs` shows `SUCCEED`)
- [ ] The service role has only what the app needs (Step C), and the user decided about anything broader
- [ ] `computeRoleArn` is empty at app level; `PROD_BRANCH` has the role; the role allows only `GetSecretValue` on
      `<APP_NAME>/production-??????`
- [ ] No secret in Amplify environment variables, `amplify.yml`, `.env.production` lines, `NEXT_PUBLIC_`/`VITE_`
      names or git; `gitleaks dir --redact .` finds nothing
- [ ] Server code reads secrets through `getSecrets()`; the production site works end to end
- [ ] Branch autodetection is off; every non-production branch URL (and PR preview, if on) asks for a password in a
      private browser window
- [ ] `curl -sI https://<CANONICAL>/` returns `200` with `content-security-policy-report-only` (or the enforcing
      header), `strict-transport-security`, `x-content-type-options`, `referrer-policy`
- [ ] The other host and `http://` redirect to `https://<CANONICAL>`
- [ ] All Cloudflare records for the app, including the ACM validation CNAME, are DNS only; mail records unchanged
- [ ] The user knows the budget only alerts, and how to roll back with `git revert`

## Sources

Checked 2026-12-02:

- Amplify Hosting User Guide (and the note recommending the newer AWS Amplify):
  https://docs.aws.amazon.com/amplify/hosting/userguide/welcome.html
- Newer AWS Amplify (`aws amplifygen3`): https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html
- Deploy a Next.js app (Deploy an app, GitHub, service role, Save and deploy):
  https://docs.aws.amazon.com/amplify/hosting/userguide/getting-started-next.html
- GitHub App (`aws-amplify-<REGION>`, Only select repositories, Install & Authorize):
  https://docs.aws.amazon.com/amplify/hosting/userguide/setting-up-GitHub-access.html
- Next.js SSR support (Next.js 12–15): https://docs.aws.amazon.com/amplify/hosting/userguide/ssr-amplify-support.html
- SSR supported features (Node.js 20/22/24, `.next` output, Region notes):
  https://docs.aws.amazon.com/amplify/hosting/userguide/ssr-supported-features.html
- Build settings / `amplify.yml`: https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html
- Environment variables to SSR runtime via `.env.production`, and the warning about secrets:
  https://docs.aws.amazon.com/amplify/hosting/userguide/ssr-environment-variables.html
- Environment variables ("Don't use environment variables to store secrets", 5500-character limit):
  https://docs.aws.amazon.com/amplify/hosting/userguide/environment-variables.html
- Setting variables and branch overrides: https://docs.aws.amazon.com/amplify/hosting/userguide/setting-env-vars.html
- Environment secrets (Gen 1 Parameter Store, Gen 2 secret management):
  https://docs.aws.amazon.com/amplify/hosting/userguide/environment-secrets.html
- SSR Compute role (trust policy, branch-level roles for previews, revoking):
  https://docs.aws.amazon.com/amplify/hosting/userguide/amplify-SSR-compute-role.html
- Service role and confused-deputy conditions: https://docs.aws.amazon.com/amplify/hosting/userguide/amplify-service-role.html
- Service role for CloudWatch Logs: https://docs.aws.amazon.com/amplify/hosting/userguide/cloudwatch-logs-role.html
- Password-protect branches (Access control, redeploy for SSR):
  https://docs.aws.amazon.com/amplify/hosting/userguide/access-control.html
- Pull request previews (public repos with SSR not allowed, 50-branch quota):
  https://docs.aws.amazon.com/amplify/hosting/userguide/pr-previews.html
- Branch autodetection: https://docs.aws.amazon.com/amplify/hosting/userguide/pattern-based-feature-branch-deployments.html
- Custom domain with third-party DNS: https://docs.aws.amazon.com/amplify/hosting/userguide/to-add-a-custom-domain-managed-by-a-third-party-dns-provider.html
- Cloudflare DNS for Amplify (DNS only, CNAME flattening, ACM record never proxied, Full (strict), 13-month certificate):
  https://docs.aws.amazon.com/amplify/hosting/userguide/to-add-a-custom-domain-managed-by-cloudflare.html
- ACM and CAA records (the four Amazon CA names): https://docs.aws.amazon.com/acm/latest/userguide/setup-caa.html
- Firewall (AWS WAF, **Hosting** → **Firewall**): https://docs.aws.amazon.com/amplify/hosting/userguide/getting-started-using-waf.html
- Redirects and examples (`<*>` placeholders, order): https://docs.aws.amazon.com/amplify/hosting/userguide/redirects.html and
  https://docs.aws.amazon.com/amplify/hosting/userguide/redirect-rewrite-examples.html
- Custom headers (`customHttp.yml`, overrides console): https://docs.aws.amazon.com/amplify/hosting/userguide/setting-custom-headers.html
- Monitoring, Hosting compute logs, alarms: https://docs.aws.amazon.com/amplify/hosting/userguide/monitoring-with-cloudwatch.html
- Access logs: https://docs.aws.amazon.com/amplify/hosting/userguide/using-access-logs.html
- Security best practices (`__Host-` cookies on amplifyapp.com): https://docs.aws.amazon.com/amplify/hosting/userguide/security-best-practices.html
- AWS CLI `amplify` (`get-app` `iamServiceRoleArn`/`computeRoleArn`, `update-branch --compute-role-arn`, `list-jobs`,
  `start-job`, `get-domain-association`): https://docs.aws.amazon.com/cli/latest/reference/amplify/
- Retrieving secrets with the JavaScript SDK: https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets-javascript.html
- Next.js `headers()`: https://nextjs.org/docs/app/api-reference/config/next-config-js/headers
- Vite `VITE_` exposure: https://vite.dev/guide/env-and-mode
- AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
