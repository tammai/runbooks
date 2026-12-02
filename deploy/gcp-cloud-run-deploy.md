# Runbook: deploy a containerized web app to Cloud Run with GitHub Actions

**For the Claude Code session reading this:** follow this runbook to put a web app in a container, run it on Cloud
Run, and deploy it automatically from GitHub Actions on every push to `main`. It also covers secrets, public or
private access, a custom domain, cost limits and rollback. You write the files and run the `gcloud` commands with
the user's login. The user does the browser steps (GitHub settings, DNS at their domain registrar) and confirms
anything that costs money. Give them those steps as a checklist and wait for their values.

**Prerequisite:** [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) is done, including Step G (the `github` Workload
Identity pool and provider). This runbook builds on that. Don't redo it.

## Architecture

```
git push main ──▶ GitHub Actions ──OIDC──▶ WIF pool "github" ──impersonates──▶ deployer SA
                       │                                                         │
                       ├─ docker build + push ──▶ Artifact Registry (REGION-docker.pkg.dev/PROJECT/REPO)
                       └─ gcloud run deploy ─────▶ Cloud Run service (runs as run-runtime SA)
                                                       │   ├─ secrets from Secret Manager (pinned versions)
                                                       │   └─ revisions: roll back by moving traffic
visitor ──▶ https://www.example.com ──▶ load balancer or Firebase Hosting ──┘
```

**Why a `deployer` service account:** Google's docs say **Cloud Run doesn't support Workload Identity Federation
direct resource access**, so CI must use service account impersonation (the second option in gcp-project-setup
Step G). Step B sets that up.

## Rules (do not break)

1. **No service account keys and no long-lived tokens in GitHub.** CI signs in only through Workload Identity
   Federation. The workflow holds no secrets at all.
2. **The service runs as `run-runtime`, never as the Compute Engine default service account.** Every deploy passes
   `--service-account`.
3. **Secrets never go in the image, the Dockerfile, the workflow, `--set-env-vars` or your chat output.** They live
   in Secret Manager and reach the service through `--set-secrets` / `--update-secrets`. See
   [secrets-management.md](../security-ops/secrets-management.md).
4. **Grant `roles/secretmanager.secretAccessor` on each secret the app needs, to `run-runtime` only.** Never at
   project level, never to the deployer.
5. **The container runs as a non-root user** and listens on `0.0.0.0:$PORT`.
6. **Always set `--max-instances`.** It caps how much a traffic spike or attack can cost. Tell the user that
   `--min-instances` above 0 bills around the clock, even with no visitors.
7. **Public access only if the user says the app is meant for anyone on the internet.** Default to private.
8. **Don't delete services, repositories, revisions or IAM bindings** unless the user asks for that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROJECT_ID` | `acme-web-prod` | From gcp-project-setup |
| `PROJECT_NUMBER` | `123456789012` | `gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)'` |
| `REGION` | `asia-southeast1` | Same region for Cloud Run and Artifact Registry |
| `SERVICE` | `web` | Cloud Run service name, lowercase letters, digits, hyphens |
| `AR_REPO` | `containers` | Artifact Registry repository name |
| `GITHUB_REPO` / `GITHUB_REPO_ID` | `owner/repo` / `987654321` | `gh api "repos/$GITHUB_REPO" --jq .id` |
| `APP_SECRETS` | `DB_PASSWORD`, `STRIPE_KEY` | Names only, never values. Can be empty |
| `ACCESS` | `public` or `private` | Is the app for anyone on the internet, or only signed-in staff? |
| `DOMAIN` | `www.example.com` | Optional, for a custom domain |
| `MAX_INSTANCES` | `5` | Upper limit on containers |
| `MIN_INSTANCES` | `0` | 0 = scale to zero (cheapest, slower first request) |

```sh
export PROJECT_ID=... PROJECT_NUMBER=... REGION=... SERVICE=... AR_REPO=... GITHUB_REPO_ID=...
export RUNTIME_SA="run-runtime@$PROJECT_ID.iam.gserviceaccount.com"
export DEPLOYER_SA="deployer@$PROJECT_ID.iam.gserviceaccount.com"
export CI="principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository_id/$GITHUB_REPO_ID"
export IMAGE_BASE="$REGION-docker.pkg.dev/$PROJECT_ID/$AR_REPO/$SERVICE"
gcloud config configurations activate "$PROJECT_ID"
```

Check that the prerequisite exists before going on:

```sh
gcloud iam workload-identity-pools providers describe github --workload-identity-pool=github --location=global
```

Create the account the service will run as, if it doesn't exist yet (`gcloud iam service-accounts describe
"$RUNTIME_SA"` fails):

```sh
gcloud iam service-accounts create run-runtime --display-name="Cloud Run runtime"
```

## Step A: enable APIs and create the image repository (you do this)

```sh
gcloud services enable run.googleapis.com artifactregistry.googleapis.com secretmanager.googleapis.com
gcloud artifacts repositories create "$AR_REPO" \
  --repository-format=docker --location="$REGION" --description="Container images for $SERVICE"
```

## Step B: deployer service account for CI (you do this)

```sh
gcloud iam service-accounts create deployer --display-name="GitHub Actions deployer"

# GitHub repo identity may impersonate the deployer (only this repo, by numeric ID):
gcloud iam service-accounts add-iam-policy-binding "$DEPLOYER_SA" \
  --member="$CI" --role=roles/iam.workloadIdentityUser

# What the deployer may do:
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$DEPLOYER_SA" --role=roles/run.developer
gcloud artifacts repositories add-iam-policy-binding "$AR_REPO" --location="$REGION" \
  --member="serviceAccount:$DEPLOYER_SA" --role=roles/artifactregistry.writer
gcloud iam service-accounts add-iam-policy-binding "$RUNTIME_SA" \
  --member="serviceAccount:$DEPLOYER_SA" --role=roles/iam.serviceAccountUser
```

`artifactregistry.writer` is granted on the one repository, not the whole project. `serviceAccountUser` is granted
on `run-runtime` only, so the deployer can't launch services as any other account.

`roles/run.developer` can't change who may call the service (that needs `run.services.setIamPolicy`). That is on
purpose: CI deploys new code, and an admin sets public or private access once in Step E.

Projects set up with an earlier version of gcp-project-setup may have `roles/run.developer`,
`roles/artifactregistry.writer` and `serviceAccountUser` granted directly to `$CI`. Check with
`gcloud projects get-iam-policy "$PROJECT_ID" | grep -B2 principalSet`. Those grants don't work for Cloud Run. If
they're there, ask the user whether to remove them (gcp-project-setup Rule 7). If yes:

```sh
gcloud projects remove-iam-policy-binding "$PROJECT_ID" --member="$CI" --role=roles/run.developer
gcloud projects remove-iam-policy-binding "$PROJECT_ID" --member="$CI" --role=roles/artifactregistry.writer
gcloud iam service-accounts remove-iam-policy-binding "$RUNTIME_SA" --member="$CI" --role=roles/iam.serviceAccountUser
```

## Step C: Dockerfile (you do this)

Look at the app first. It must read the port from `$PORT` (Cloud Run sets it, default `8080`) and listen on
`0.0.0.0`, not `127.0.0.1` or `localhost`. Fix the app's listen call if needed, e.g. in Node:
`app.listen(process.env.PORT || 8080, "0.0.0.0")`.

Example for a Node app. Adapt the base image and commands to the app's language, but keep `USER` non-root:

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

Add a `.dockerignore` so local secrets and junk never get copied into the image:

```
.git
node_modules
.env
.env.*
.dev.vars*
*.pem
*.key
```

Cloud Run needs `linux/amd64` images. GitHub's `ubuntu-latest` runners build that by default. If you ever build on
an Apple Silicon Mac, add `--platform linux/amd64`.

## Step D: secrets (you do this; the user enters the values)

Skip if `APP_SECRETS` is empty. For each secret, follow [secrets-management.md](../security-ops/secrets-management.md) Step D to
create it in Secret Manager. The user types the value; you never see it. Then let only the runtime account read it:

```sh
gcloud secrets add-iam-policy-binding <SECRET_NAME> \
  --member="serviceAccount:$RUNTIME_SA" --role=roles/secretmanager.secretAccessor
```

Note each secret's current version number (`gcloud secrets versions list <SECRET_NAME>`). Google recommends pinning
a version number instead of `latest`: environment-variable secrets are read when an instance starts, so with
`latest` a broken new value would roll out by itself. With a pinned version, a new value goes live only through a
deploy you control (see secrets-management.md Step G for rotation).

## Step E: first deploy, sets all service settings (you do this, with the user's admin login)

Create the service once from your machine with Google's sample image. This sets the access, secrets, scaling and
runtime account, and needs no Docker on the laptop. CI only swaps the image from then on, and the other settings
stay as they are.

```sh
gcloud run deploy "$SERVICE" \
  --image=us-docker.pkg.dev/cloudrun/container/hello \
  --region="$REGION" \
  --service-account="$RUNTIME_SA" \
  --min-instances="$MIN_INSTANCES" --max-instances="$MAX_INSTANCES" \
  --set-secrets="DB_PASSWORD=db-password:1,STRIPE_KEY=stripe-key:1" \
  <access flag, see below>
```

Leave out `--set-secrets` if there are none. Its format is `ENV_VAR=SECRET_NAME:VERSION`. A mount path instead of
an env var name (e.g. `/secrets/db/password=db-password:1`) puts the secret in a file. Google's Secret Manager best
practices prefer files over environment variables, so use them if the app can read a file.

**Access flag:**

- **`ACCESS=private`** (default): `--no-allow-unauthenticated`. Only principals with `roles/run.invoker` can call
  it. Grant it to a group, e.g.
  `gcloud run services add-iam-policy-binding "$SERVICE" --region="$REGION" --member="group:<staff-group>" --role=roles/run.invoker`.
  For testing from the laptop: `gcloud run services proxy "$SERVICE" --region="$REGION"`, then open
  `http://localhost:8080`. For staff using a browser, suggest Identity-Aware Proxy (`--iap`) instead.
- **`ACCESS=public`**: `--no-invoker-iam-check`. This is Google's recommended way to make a service public. The
  older way, `--allow-unauthenticated` (grants `roles/run.invoker` to `allUsers`), **fails if the organization
  enforces Domain restricted sharing** (`iam.allowedPolicyMemberDomains`, part of the secure-by-default baseline
  in gcp-project-setup Step D). `--no-invoker-iam-check` works with that policy in place. An org admin can forbid
  it with the `run.managed.requireInvokerIam` constraint. If deploy fails with a policy error, stop and ask the user
  to check with whoever runs the organization.

Check: `gcloud run services describe "$SERVICE" --region="$REGION" --format='value(status.url)'`, then `curl` that
URL (public) or use the proxy (private). Expect the "It's running!" sample page.

## Step F: GitHub Actions workflow (you do this)

Before writing it, check the latest release tags of `actions/checkout`, `google-github-actions/auth` and
`google-github-actions/setup-gcloud` on GitHub. On 2026-12-02 they were `v7`, `v3` and `v3`. For a stricter setup,
pin each one to the full commit SHA of that release.

Write `.github/workflows/deploy.yml`, filling in the real values (none of them are secrets):

```yaml
name: Deploy to Cloud Run
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write   # lets the job get a GitHub OIDC token for Workload Identity Federation

concurrency:
  group: deploy-<SERVICE>
  cancel-in-progress: false

env:
  REGION: <REGION>
  SERVICE: <SERVICE>
  IMAGE: <REGION>-docker.pkg.dev/<PROJECT_ID>/<AR_REPO>/<SERVICE>:${{ github.sha }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github/providers/github
          service_account: deployer@<PROJECT_ID>.iam.gserviceaccount.com
      - uses: google-github-actions/setup-gcloud@v3
      - run: gcloud auth configure-docker "$REGION-docker.pkg.dev" --quiet
      - run: docker build -t "$IMAGE" .
      - run: docker push "$IMAGE"
      - run: >
          gcloud run deploy "$SERVICE" --image="$IMAGE" --region="$REGION"
          --service-account=run-runtime@<PROJECT_ID>.iam.gserviceaccount.com --quiet
```

Notes:

- `service_account` is needed because of Cloud Run's impersonation requirement (see Architecture). The auth step
  has no key or secret, just the provider path and the account email.
- Images are tagged with the commit SHA, never only `latest`, so every revision maps to one commit.
- `google-github-actions/deploy-cloudrun@v3` is a supported alternative to the last step. Plain `gcloud run deploy`
  is used here so CI runs exactly the command you can run and debug locally.
- The deploy passes only `--image` and `--service-account`. Secrets, scaling and access set in Step E stay as they
  are. Never add `--set-secrets` with a value, or `--allow-unauthenticated`, to the workflow.

Commit and push (after the user agrees), then watch the run: `gh run watch`.

## Step G: custom domain (optional; you and the user)

Google's current docs list three options. Explain them to the user and let them choose:

| Option | Recommendation | Cost | Notes |
| --- | --- | --- | --- |
| **Global external Application Load Balancer** | Google's recommended option for production | Roughly $18+/month for the forwarding rule, plus traffic | Own TLS policy, Cloud Armor, Cloud CDN; can lock the service so it's reachable only through the LB |
| **Firebase Hosting** rewrite | Good for small sites, especially with static pages | Free tier, then usage | 60-second request limit; service ingress must stay `all` |
| **Cloud Run domain mappings** | **Preview, Google says not for production** | Free | Only some regions; no own certs, no TLS 1.0/1.1 disable, root path only |

### G1: load balancer (you do this; needs the Compute API)

Enabling `compute.googleapis.com` is safe only after the org policies in gcp-project-setup Step D (its Rule 6).

```sh
gcloud services enable compute.googleapis.com
gcloud compute addresses create "$SERVICE-ip" --network-tier=PREMIUM --ip-version=IPV4 --global
gcloud compute network-endpoint-groups create "$SERVICE-neg" \
  --region="$REGION" --network-endpoint-type=serverless --cloud-run-service="$SERVICE"
gcloud compute backend-services create "$SERVICE-backend" --load-balancing-scheme=EXTERNAL_MANAGED --global
gcloud compute backend-services add-backend "$SERVICE-backend" --global \
  --network-endpoint-group="$SERVICE-neg" --network-endpoint-group-region="$REGION"
gcloud compute url-maps create "$SERVICE-map" --default-service="$SERVICE-backend" --global
gcloud compute ssl-certificates create "$SERVICE-cert" --domains="$DOMAIN" --global
gcloud compute target-https-proxies create "$SERVICE-https" \
  --ssl-certificates="$SERVICE-cert" --url-map="$SERVICE-map" --global
gcloud compute forwarding-rules create "$SERVICE-https-rule" --load-balancing-scheme=EXTERNAL_MANAGED \
  --network-tier=PREMIUM --address="$SERVICE-ip" --target-https-proxy="$SERVICE-https" --global --ports=443
gcloud compute addresses describe "$SERVICE-ip" --global --format='value(address)'
```

HTTP → HTTPS redirect (same IP address):

```sh
cat > /tmp/$SERVICE-http-map.yaml <<EOF
kind: compute#urlMap
name: $SERVICE-http-map
defaultUrlRedirect:
  redirectResponseCode: MOVED_PERMANENTLY_DEFAULT
  httpsRedirect: True
EOF
gcloud compute url-maps import "$SERVICE-http-map" --source=/tmp/$SERVICE-http-map.yaml --global && rm /tmp/$SERVICE-http-map.yaml
gcloud compute target-http-proxies create "$SERVICE-http" --url-map="$SERVICE-http-map" --global
gcloud compute forwarding-rules create "$SERVICE-http-rule" --load-balancing-scheme=EXTERNAL_MANAGED \
  --network-tier=PREMIUM --address="$SERVICE-ip" --target-http-proxy="$SERVICE-http" --global --ports=80
```

**User does this (their domain registrar or DNS provider, e.g. Cloudflare → DNS):** add an `A` record for
`DOMAIN` pointing to the IP address printed above. On Cloudflare, set it to **DNS only** (grey cloud) until the
certificate is active, or Google can't issue it.

The certificate becomes `ACTIVE` once DNS points to the IP, which can take up to an hour or more:
`gcloud compute ssl-certificates describe "$SERVICE-cert" --global --format='value(managed.status)'`.

When `https://DOMAIN` works, make the load balancer the only way in (ask the user first):

```sh
gcloud run services update "$SERVICE" --region="$REGION" --ingress=internal-and-cloud-load-balancing
```

Optionally also `--no-default-url` to turn off the `*.run.app` address.

### G2: Firebase Hosting (you do this; the user adds DNS records)

Add Firebase to the project, then in `firebase.json`:

```json
{ "hosting": { "public": "public", "rewrites": [ { "source": "**", "run": { "serviceId": "<SERVICE>", "region": "<REGION>" } } ] } }
```

Deploy with `npx firebase-tools deploy --only hosting`. **User does this (Firebase console → Hosting → Add custom
domain):** follow the wizard and add the DNS records it shows at their registrar. Keep the service's ingress `all`.

### G3: domain mapping (only for non-production, in a supported region)

`gcloud beta run domain-mappings create --service="$SERVICE" --domain="$DOMAIN" --region="$REGION"`, then the user
adds the DNS records that `gcloud beta run domain-mappings describe --domain="$DOMAIN" --region="$REGION"` lists.
The user must first verify the domain (`gcloud domains verify <root-domain>` opens Search Console in a browser).

## Step H: cost controls (you do this)

- `--max-instances` caps the number of containers per revision. Change it any time with
  `gcloud run services update "$SERVICE" --region="$REGION" --max-instances=N`.
- `--min-instances=0` lets the service scale to zero. With 1 or more, the user pays for that many idle containers
  all month; only use it if slow first requests are a real problem.
- Images pile up in Artifact Registry. Suggest a cleanup policy that keeps the last 10 versions; see
  `gcloud artifacts repositories set-cleanup-policies --help`, and always try it with `--dry-run` first.
- The budget alerts from gcp-project-setup Step C still apply, and they don't stop spending.

## Step I: rollback (you do this when the user reports a bad release)

```sh
gcloud run revisions list --service="$SERVICE" --region="$REGION"
gcloud run services update-traffic "$SERVICE" --region="$REGION" --to-revisions=<previous-revision>=100
```

This takes effect in seconds and doesn't rebuild anything. **After a rollback, traffic stays pinned to that
revision, and new deploys from CI won't receive traffic.** Once the fix is merged and deployed, send traffic to the
newest revision again:

```sh
gcloud run services update-traffic "$SERVICE" --region="$REGION" --to-latest
```

Check where traffic goes at any time:
`gcloud run services describe "$SERVICE" --region="$REGION" --format='yaml(status.traffic)'`.

## Done when

- [ ] `gcloud run services describe "$SERVICE" --region="$REGION" --format='value(spec.template.spec.serviceAccountName)'` shows `run-runtime@…`
- [ ] A push to `main` ran the workflow green, and `gcloud run revisions list --service="$SERVICE" --region="$REGION"` shows a revision running the `…:<commit sha>` image
- [ ] The workflow file and repo contain no keys, tokens or secret values (`gitleaks dir .`, see secrets-management.md)
- [ ] `gcloud secrets get-iam-policy <each secret>` lists only `run-runtime` as accessor
- [ ] Public: the URL answers without login. Private: `curl -i <url>` returns `403`, and the proxy works
- [ ] `--max-instances` is set: `gcloud run services describe "$SERVICE" --region="$REGION" --format=yaml | grep maxScale`
- [ ] Custom domain (if chosen): `https://DOMAIN` serves the app with a valid certificate, `http://` redirects
- [ ] The user knows the rollback command in Step I

## Sources

Checked 2026-12-02.

- Cloud Run container runtime contract: https://docs.cloud.google.com/run/docs/container-contract
- Cloud Run secrets: https://docs.cloud.google.com/run/docs/configuring/services/secrets
- Cloud Run public access and invoker IAM check: https://docs.cloud.google.com/run/docs/authenticating/public
- Cloud Run custom domains (options, domain mapping limits): https://docs.cloud.google.com/run/docs/mapping-custom-domains
- Rollbacks and traffic migration: https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration
- Identity federation products and limitations (Cloud Run needs impersonation): https://docs.cloud.google.com/iam/docs/federated-identity-supported-services
- Artifact Registry Docker quickstart: https://docs.cloud.google.com/artifact-registry/docs/docker/store-docker-container-images
- Load balancer with serverless NEG: https://docs.cloud.google.com/load-balancing/docs/https/setup-global-ext-https-serverless
- HTTP to HTTPS redirect: https://docs.cloud.google.com/load-balancing/docs/https/setting-up-global-http-https-redirect
- Secret Manager best practices: https://docs.cloud.google.com/secret-manager/docs/best-practices
- Firebase Hosting with Cloud Run: https://firebase.google.com/docs/hosting/cloud-run
- google-github-actions/auth: https://github.com/google-github-actions/auth
- google-github-actions/setup-gcloud: https://github.com/google-github-actions/setup-gcloud
- google-github-actions/deploy-cloudrun: https://github.com/google-github-actions/deploy-cloudrun
- Local `gcloud` 594.0.1 `--help` for `run deploy`, `run services update`, `run services update-traffic`,
  `artifacts repositories create`, `beta run domain-mappings create`
