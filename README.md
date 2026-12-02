# Runbooks

A collection of step-by-step runbooks for technical tasks done on behalf of non-technical users. Each runbook is a
single Markdown file. A Claude Code session follows it from start to finish: Claude does the code, files and CLI
commands, and gives the person a plain-language checklist for the dashboard and portal steps only they can do.

Every runbook ends with a **Sources** section listing the official docs it was checked against, and the date. Cloud
platforms change often, so if a runbook is more than a few months old, re-check it before relying on it.

## Runbooks

### Accounts and cloud setup

| Runbook | What it covers |
| --- | --- |
| [aws-account-setup.md](cloud-setup/aws-account-setup.md) | New AWS account with a secure baseline: root MFA, IAM Identity Center, budgets, CloudTrail, GuardDuty, S3 Block Public Access, keyless GitHub Actions with OIDC. |
| [gcp-project-setup.md](cloud-setup/gcp-project-setup.md) | New Google Cloud project with a secure baseline: billing and budget alerts, org policies, group-based IAM, Workload Identity Federation for CI, audit logs. |
| [firebase-project-setup.md](cloud-setup/firebase-project-setup.md) | Firebase project on top of GCP: Auth, Firestore/Storage security rules with tests, App Check, API key restrictions, separate dev and prod, keyless CI deploys. |
| [neon-postgres-setup.md](cloud-setup/neon-postgres-setup.md) | Neon serverless Postgres: protected branches, least-privilege app role, pooled vs direct connections, restore window, preview branches without real personal data. |

### Domain, DNS and email

| Runbook | What it covers |
| --- | --- |
| [cf-dns-migration.md](dns-email/cf-dns-migration.md) | Move a domain's DNS to Cloudflare without breaking email or the website, with DNSSEC handling and a rollback plan. |
| [dns-email-auth-m365.md](dns-email/dns-email-auth-m365.md) | SPF, DKIM and DMARC for a Microsoft 365 domain on Cloudflare DNS, with a staged DMARC rollout to `p=reject`. |

### Email sending services

Each sets up app email (sign-up confirmations, password resets, receipts, form notifications) from a subdomain, with
DNS on Cloudflare, a least-privilege API key, signed webhooks for bounces and complaints, and Gmail/Yahoo sender rules.
Each also shows how to use it for the contact form instead of Microsoft Graph.

| Runbook | What it covers |
| --- | --- |
| [resend-email-setup.md](email-sending/resend-email-setup.md) | Resend: sending-only, domain-restricted API key, idempotency keys, Svix-signed webhooks, broadcasts kept separate. |
| [postmark-email-setup.md](email-sending/postmark-email-setup.md) | Postmark: one server per app and environment, transactional and broadcast message streams, test token, webhook Basic auth. |
| [mailgun-email-setup.md](email-sending/mailgun-email-setup.md) | Mailgun: US/EU region, Domain Sending Key, sandbox domain, HMAC-signed webhooks, suppressions. |
| [brevo-email-setup.md](email-sending/brevo-email-setup.md) | Brevo: transactional and marketing campaigns kept apart, authorised IPs, webhooks, free plan's 300/day limit. |
| [amazon-ses-email-setup.md](email-sending/amazon-ses-email-setup.md) | Amazon SES: sandbox and production access, Easy DKIM, custom MAIL FROM, send-only IAM policy, SNS/EventBridge bounce handling, review thresholds. |

### Deploying web apps

| Runbook | What it covers |
| --- | --- |
| [cf-pages-static-site.md](deploy/cf-pages-static-site.md) | Static site on Cloudflare (Workers static assets, Cloudflare's current recommendation): Git deploys, custom domain, redirects, security headers, previews. |
| [vercel-deploy.md](deploy/vercel-deploy.md) | Web app (static or Next.js) on Vercel: GitHub App on one repo, env vars per environment, protected previews, custom domain on Cloudflare, Spend Management, rollback. |
| [netlify-deploy.md](deploy/netlify-deploy.md) | Web app on Netlify: credit plans, private previews, secret env vars, custom domain on Cloudflare, headers, rollback. |
| [aws-amplify-deploy.md](deploy/aws-amplify-deploy.md) | Web app on AWS Amplify Hosting: GitHub App, branch password protection, secrets in Secrets Manager via a compute role, custom domain, budgets. |
| [gcp-cloud-run-deploy.md](deploy/gcp-cloud-run-deploy.md) | Container app on Cloud Run: Artifact Registry, GitHub Actions through Workload Identity Federation, Secret Manager, custom domain, rollback. |
| [render-deploy.md](deploy/render-deploy.md) | Server app on Render: Blueprint (`render.yaml`), Render Postgres or Neon, private networking, custom domain, rollback. |
| [railway-deploy.md](deploy/railway-deploy.md) | Server app on Railway: Infrastructure as Code (`.railway/railway.ts`), Railway Postgres, usage limits, custom domain, rollback. |
| [flyio-deploy.md](deploy/flyio-deploy.md) | Server app on Fly.io: GitHub Actions with an app-scoped deploy token, `fly.toml`, Managed Postgres, certificates, spend alerts, rollback. |
| [digitalocean-app-platform-deploy.md](deploy/digitalocean-app-platform-deploy.md) | Server app on DigitalOcean App Platform: app spec, encrypted env vars, managed Postgres with trusted sources, custom domain, rollback. |
| [cf-contact-form-graph.md](deploy/cf-contact-form-graph.md) | Contact form for a static site: Cloudflare Worker + Turnstile, sending mail from one Microsoft 365 mailbox through Microsoft Graph `sendMail`. |

### Mobile app releases

| Runbook | What it covers |
| --- | --- |
| [appstore-release.md](mobile/appstore-release.md) | Publish an iOS app: Apple Developer enrollment, signing, App Store Connect API key, TestFlight, privacy and age-rating forms, review, phased release. |
| [playstore-release.md](mobile/playstore-release.md) | Publish an Android app: Play Console account, 12-tester closed test, Play App Signing, target API level, Data safety, tracks, staged rollout, CI. |

### Security and operations

| Runbook | What it covers |
| --- | --- |
| [secrets-management.md](security-ops/secrets-management.md) | Find leaked secrets in code and git history, move them to GCP Secret Manager or Cloudflare Worker secrets, rotate them with no downtime. |
| [cf-contact-form-graph-secret-rotation.md](security-ops/cf-contact-form-graph-secret-rotation.md) | Rotate the contact form's Entra client secret before it expires, and recover if it already has. |
| [cf-access-internal-tool.md](security-ops/cf-access-internal-tool.md) | Put a login in front of an internal tool or staging site with Cloudflare Zero Trust Access, using Microsoft Entra ID or one-time PIN. |
| [gcp-uptime-ssl-monitoring.md](security-ops/gcp-uptime-ssl-monitoring.md) | Uptime checks and SSL certificate expiry alerts with Google Cloud Monitoring. |
| [gcp-backups.md](security-ops/gcp-backups.md) | Automated backups with tested restores for Cloud SQL and Cloud Storage. |

## Using a runbook

- **With Claude Code:** open a session in the target project and ask it to follow the runbook (paste the file or
  point it to the path). Claude does the code, files and CLI steps. You do the portal and admin-console steps it
  gives you as a checklist.
- **With the `runbook` skill:** install it once so any Claude Code session can find the right runbook from a plain
  request like "set up email for my app" or "deploy this to Vercel":
  ```sh
  mkdir -p ~/.claude/skills/runbook
  curl -fsSL https://raw.githubusercontent.com/tammai/runbooks/main/skill/runbook/SKILL.md -o ~/.claude/skills/runbook/SKILL.md
  ```
  It reads runbooks from a clone at `~/runbooks` if you have one, otherwise from GitHub.
- **By hand:** read it from top to bottom. Follow the **Rules** section in each runbook exactly. Those rules exist
  for security reasons.

## Adding a runbook

1. Create one file per task, named `<area>-<task>.md` in kebab-case (for example `cf-contact-form-graph.md`), in the
   topic folder that matches its table below (`cloud-setup/`, `dns-email/`, `email-sending/`, `deploy/`, `mobile/`,
   `security-ops/`). Link other runbooks with relative paths (`../security-ops/secrets-management.md`).
2. Start it with a `# Runbook: …` title and a short paragraph saying what it builds and who does which steps.
3. Include an architecture sketch, a **Rules (do not break)** section, a Step 0 table of values to collect, the
   ordered steps (each saying who does it), a **Done when** checklist, and a **Sources** section with the date you
   checked the official docs.
4. Never put secrets, tenant IDs or real credentials in a runbook. Use placeholders.
5. Add a row to the right table above, linking to `<folder>/<file>.md`.
