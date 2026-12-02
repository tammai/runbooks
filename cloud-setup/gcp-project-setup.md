# Runbook: new Google Cloud project with a secure baseline

**For the Claude Code session reading this:** follow this runbook to create a new GCP project with billing, a
budget, least-privilege IAM, keyless CI access and audit logging. You run the `gcloud` commands. The user does the
interactive login and anything that needs a person with org or billing admin rights. Give them those steps as a
checklist and wait for them to confirm. Run each step in order: some steps must happen before others (see Rule 6).

## Architecture

```
Organization (optional) ── org policies: no SA keys, no public buckets, no auto-Editor grants
   └─ Folder (optional)
        └─ Project ── linked billing account ── budget + alerts
              ├─ IAM: groups only, predefined roles, no Owner/Editor for daily work
              ├─ Workload Identity Federation pool ◀── CI (e.g. GitHub Actions), no keys
              ├─ only the APIs it needs
              └─ audit logs + essential contacts
```

## Rules (do not break)

1. **Never create service account keys** (`gcloud iam service-accounts keys create`). CI uses Workload Identity
   Federation, and people use their own logins. A key file in a repo or laptop gives anyone who finds it full access.
2. **Grant roles to groups, not individual users**, and use predefined roles. Do not hand out `roles/owner` or
   `roles/editor` for everyday work. Keep Owner to one or two break-glass admins.
3. **Never print or commit credentials**, access tokens or `application_default_credentials.json`.
4. **A budget is an alert, not a spending cap.** Tell the user this. GCP keeps charging after the budget is reached.
5. **Enable only the APIs the project needs.** Each one widens what can be misused.
6. **Set the org policies (Step D) before enabling the Compute API (Step E).** Otherwise the default Compute service
   account may get `roles/editor` automatically. Org policy changes can take up to 15 minutes to take effect, so
   check them with `describe --effective` before moving on.
7. **Don't run destructive commands** (`projects delete`, `remove-iam-policy-binding` on admins, `billing projects
   unlink`) unless the user asks for that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROJECT_ID` | `acme-web-prod` | 6–30 chars, lowercase, globally unique, **cannot be changed later** |
| `PROJECT_NAME` | `Acme Web Prod` | Display name, can change later |
| `PARENT` | `--organization=123456789012` or `--folder=...` | Leave empty if there is no organization |
| `BILLING_ACCOUNT` | `0X0X0X-0X0X0X-0X0X0X` | `gcloud billing accounts list` |
| `REGION` | `asia-southeast1` | Default region for resources |
| `BUDGET` | `100USD` or `2500000VND` | Monthly alert amount, **in the billing account's currency** (`gcloud billing accounts describe "$BILLING_ACCOUNT" --format='value(currencyCode)'`); any other currency fails with `INVALID_ARGUMENT` |
| `ADMIN_GROUP` | `gcp-admins@example.com` | Google Group for admins |
| `DEV_GROUP` | `gcp-devs@example.com` | Optional, for developers |
| `SECURITY_CONTACT` | `security@example.com` | Gets security notices from Google |
| `APIS` | `run.googleapis.com artifactregistry.googleapis.com` | What the project will actually use |
| `GITHUB_REPO` | `owner/repo` | Optional, only if CI deploys to the project |

Export them in the shell you'll use for the rest of the steps:

```sh
export PROJECT_ID=... PROJECT_NAME="..." BILLING_ACCOUNT=... REGION=... BUDGET=...
export ADMIN_GROUP=... DEV_GROUP=... SECURITY_CONTACT=... GITHUB_REPO=...
```

If `GITHUB_REPO` is set, also look up its numeric IDs. Google recommends matching on IDs, not names, because a
deleted repo or org name can be re-registered by someone else:

```sh
export GITHUB_REPO_ID=$(gh api "repos/$GITHUB_REPO" --jq .id)
export GITHUB_OWNER_ID=$(gh api "repos/$GITHUB_REPO" --jq .owner.id)
```

## Step A: install and log in (user does this)

1. Install the SDK if `gcloud --version` fails: `brew install --cask google-cloud-sdk`.
2. Log in. These open a browser, so the user runs them, typing `! <command>` in Claude Code:
   ```sh
   gcloud auth login
   gcloud auth application-default login   # only if local code/tools need ADC
   ```
3. Check: `gcloud auth list` shows the right account as active.

## Step B: create the project and a gcloud configuration (you do this)

```sh
gcloud projects create "$PROJECT_ID" --name="$PROJECT_NAME" $PARENT
gcloud config configurations create "$PROJECT_ID"
gcloud config set account "$(gcloud auth list --filter=status:ACTIVE --format='value(account)')"
gcloud config set project "$PROJECT_ID"
gcloud config set compute/region "$REGION"
export PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
```

A separate configuration per project means later commands can't hit the wrong project by accident.

## Step C: billing and budget (you run it; the user may need to grant billing roles first)

Who needs what:

- **Linking billing** needs **Billing Account User** (or Administrator) on the billing account *and* Owner or
  **Project Billing Manager** on the project. Without the first, `link` fails with `IAM_PERMISSION_DENIED` on
  `billing.resourceAssociations.create`.
- **Creating a budget** needs **Billing Account Costs Manager** (or Administrator) on the billing account.

Check first: `gcloud billing accounts get-iam-policy "$BILLING_ACCOUNT"` (works if you can see the account's
policy). If the user's account lacks a role, the billing account's admin either grants it (console → Billing → the
account → **Account management** → **Add principal**), or, if the user is logged in to `gcloud` as that admin too, run
only the `link` command with `--account=<admin account>` after granting that account `roles/billing.projectManager` on
the project. Remove that grant at the end if the user agrees.

Link billing **before** creating the budget. While the project has no billing, `budgets create` fails with a
misleading `USER_PROJECT_DENIED` error asking for `serviceusage.services.use` on the project, even for an Owner.

Budget commands (`create`, `list`, `delete`) are charged to the project `gcloud` currently points at, not to the
budget's project. That project needs billing and the Budget API (`billingbudgets.googleapis.com`) turned on, or every
budget command fails with `SERVICE_DISABLED`. Here it's the new project, set as current in Step B. To manage budgets
later from another project, either turn the API on there (with the user's OK) or use the console: Billing → the
account → **Budgets & alerts**.

```sh
gcloud billing projects link "$PROJECT_ID" --billing-account="$BILLING_ACCOUNT"
gcloud services enable billingbudgets.googleapis.com
gcloud billing budgets create \
  --billing-account="$BILLING_ACCOUNT" \
  --display-name="$PROJECT_ID monthly" \
  --budget-amount="$BUDGET" \
  --filter-projects="projects/$PROJECT_ID" \
  --threshold-rule=percent=0.5 \
  --threshold-rule=percent=0.9 \
  --threshold-rule=percent=1.0 \
  --threshold-rule=percent=1.0,basis=forecasted-spend
```

By default, alerts go to everyone with Billing Account Administrator or Billing Account User on the billing account.
Remind the user of Rule 4.

## Step D: org policies (only with an organization; user needs Organization Policy Administrator)

**No organization?** (`gcloud projects describe "$PROJECT_ID" --format='value(parent.type)'` prints nothing.) Skip to
the last paragraph of this step. Org policies can't be set: the role they need exists only at organization level, so
even the project Owner gets `IAM_PERMISSION_DENIED` on `orgpolicy.policies.create`.

The commands need the Organization Policy API on the project: `gcloud services enable orgpolicy.googleapis.com`
(otherwise they fail with `SERVICE_DISABLED`).

Organizations created on or after May 3, 2024 already enforce Google's
[secure-by-default baseline](https://cloud.google.com/resource-manager/docs/secure-by-default-organizations), which
includes no service account keys, no automatic Editor grants, uniform bucket-level access and domain restricted
sharing. Setting them again on the project is harmless and protects projects in older organizations.

```sh
for c in \
  iam.disableServiceAccountKeyCreation \
  iam.automaticIamGrantsForDefaultServiceAccounts \
  storage.uniformBucketLevelAccess \
  storage.publicAccessPrevention \
  compute.requireOsLogin \
  compute.skipDefaultNetworkCreation
do
  cat > "/tmp/$c.yaml" <<EOF
name: projects/$PROJECT_ID/policies/$c
spec:
  rules:
  - enforce: true
EOF
  gcloud org-policies set-policy "/tmp/$c.yaml" && rm "/tmp/$c.yaml"
done

# Wait a few minutes, then confirm each one shows enforce: true:
gcloud org-policies describe iam.automaticIamGrantsForDefaultServiceAccounts --effective --project="$PROJECT_ID"
```

Also suggest **Domain restricted sharing** (`iam.allowedPolicyMemberDomains`) at the org level, if it isn't already
on. It blocks IAM grants to accounts outside the company's Workspace domain. It needs the Workspace customer ID, so
the user sets it in the console under IAM & Admin → Organization Policies.

Without an organization, these policies aren't available. Instead, follow Rule 1 strictly, and after Step E remove
`roles/editor` from the default Compute service account if it exists.

## Step E: enable the needed APIs (you do this)

```sh
gcloud services enable $APIS
gcloud services list --enabled
```

A new project is **not** empty: creating it turns on about 20 APIs by default (BigQuery and its related APIs,
Datastore, Cloud Storage, Cloud SQL component, Logging, Monitoring, Trace, Dataform, Dataplex and others). Show the
user the list. If they're sure the project won't use some of them (for example BigQuery), offer to turn those off with
`gcloud services disable <api>`, one at a time and only with their OK. Keep `logging`, `monitoring`,
`serviceusage`, `servicemanagement` and `billingbudgets` on.

## Step F: IAM (you do this, the user confirms the groups exist)

```sh
gcloud projects add-iam-policy-binding "$PROJECT_ID" --member="group:$ADMIN_GROUP" --role=roles/owner
# Developers: pick predefined roles that match the work, e.g.
gcloud projects add-iam-policy-binding "$PROJECT_ID" --member="group:$DEV_GROUP" --role=roles/viewer
```

The person who created the project is an Owner as an individual user. Once the admin group works, ask whether to
remove that individual binding (Rule 7: only on their confirmation).

## Step G: keyless CI access with Workload Identity Federation (only if `GITHUB_REPO` is set)

This step creates the federation pool and provider only. What CI may do is granted later, per product, by the
runbook for that product. Google recommends **direct resource access** (roles granted straight to the GitHub repo's
identity) where a product supports it, and service account impersonation where it doesn't. Check Google's
[products and limitations](https://cloud.google.com/iam/docs/federated-identity-supported-services) table before
granting anything. **Cloud Run does not support direct access**, so
[gcp-cloud-run-deploy.md](../deploy/gcp-cloud-run-deploy.md) uses impersonation.

```sh
# CI needs these to swap its GitHub token for a Google one (and to impersonate a service account):
gcloud services enable iam.googleapis.com sts.googleapis.com iamcredentials.googleapis.com
gcloud iam workload-identity-pools create github --location=global --display-name="GitHub Actions"
gcloud iam workload-identity-pools providers create-oidc github \
  --location=global --workload-identity-pool=github \
  --issuer-uri="https://token.actions.githubusercontent.com/" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository_id=assertion.repository_id,attribute.repository_owner_id=assertion.repository_owner_id,attribute.ref=assertion.ref" \
  --attribute-condition="assertion.repository_owner_id=='$GITHUB_OWNER_ID' && assertion.repository_id=='$GITHUB_REPO_ID'"

export CI="principalSet://iam.googleapis.com/projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository_id/$GITHUB_REPO_ID"
```

**The `--attribute-condition` is required.** Google's docs say you must restrict the provider to tokens from your
GitHub organization. Without it, any GitHub repository could get these permissions. To allow deploys only from
`main`, add `&& assertion.ref=='refs/heads/main'`. The member must use the project **number**, not the project ID.

The two ways to grant access, used by the product runbooks:

- **Direct access** (products that support it): grant a narrow role on the specific resource to `--member="$CI"`.
  The workflow's auth step then needs only `workload_identity_provider`.
- **Impersonation** (Cloud Run, HCP Terraform and others in Google's table): create a service account, grant the
  roles to it, and let `$CI` use it with
  `gcloud iam service-accounts add-iam-policy-binding "$SA" --role=roles/iam.workloadIdentityUser --member="$CI"`.
  The auth step then also needs `service_account: $SA`.

Every workflow that uses this needs `permissions: id-token: write` (plus `contents: read`) and the
`google-github-actions/auth` action with:

```
workload_identity_provider: projects/$PROJECT_NUMBER/locations/global/workloadIdentityPools/github/providers/github
```

## Step H: audit logs and contacts (you do this)

1. **Security contacts**, so Google's security notices reach a monitored inbox:
   ```sh
   gcloud services enable essentialcontacts.googleapis.com
   gcloud essential-contacts create --email="$SECURITY_CONTACT" \
     --notification-categories=security,technical,suspension --project="$PROJECT_NUMBER"
   ```
   `--project` takes the project **number** here, not the ID.
2. **Data Access audit logs** are off by default, except for some BigQuery services. Admin Activity logs are always
   on. Turn Data Access logs on for sensitive services. They can be large and cost money, so confirm with the user
   first. Then:
   ```sh
   gcloud projects get-iam-policy "$PROJECT_ID" --format=yaml > /tmp/policy.yaml
   # Add to the file, keeping everything else:
   # auditConfigs:
   # - auditLogConfigs:
   #   - logType: DATA_READ
   #   - logType: DATA_WRITE
   #   service: storage.googleapis.com     # or allServices
   gcloud projects set-iam-policy "$PROJECT_ID" /tmp/policy.yaml && rm /tmp/policy.yaml
   ```
   **This replaces the whole IAM policy.** Keep the `bindings:` and `etag:` sections exactly as they were. Dropping
   bindings removes everyone's access to the project. Show the user the diff before applying. To read these logs,
   people need `roles/logging.privateLogViewer`. Editor does not include it.

## Done when

- [ ] `gcloud projects describe "$PROJECT_ID"` shows `lifecycleState: ACTIVE`, under the right parent
- [ ] `gcloud billing projects describe "$PROJECT_ID"` shows `billingEnabled: true`
- [ ] The budget shows up in `gcloud billing budgets list --billing-account="$BILLING_ACCOUNT"`
- [ ] `gcloud org-policies list --project="$PROJECT_ID"` shows the Step D constraints (only with an organization; needs the Org Policy API on)
- [ ] `gcloud projects get-iam-policy "$PROJECT_ID"` has no `roles/editor` and no individual users except agreed break-glass admins
- [ ] `gcloud iam service-accounts keys list --iam-account=<each service account> --managed-by=user` is empty
- [ ] `gcloud iam workload-identity-pools providers describe github --workload-identity-pool=github --location=global` shows the attribute condition (if Step G was done)
- [ ] `gcloud essential-contacts list --project="$PROJECT_NUMBER"` shows the security contact

## Sources

Checked 2026-12-02, plus local `gcloud` 594.0.1 `--help` for every command's flags.

Run end to end on 2026-12-03 on a test project with no organization (Steps A–C, E and G, plus the Done-when
checks). Step D was confirmed to be unavailable without an organization; Steps F and H were skipped (no groups, no
contact given), and no GitHub Actions run used the provider yet.

- Secure-by-default organizations: https://cloud.google.com/resource-manager/docs/secure-by-default-organizations
- Organization policy constraints: https://cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints
- Using constraints (`gcloud org-policies set-policy`): https://cloud.google.com/resource-manager/docs/organization-policy/using-constraints
- Budgets and alerts: https://cloud.google.com/billing/docs/how-to/budgets
- `gcloud billing budgets create`: https://cloud.google.com/sdk/gcloud/reference/billing/budgets/create
- Essential Contacts: https://cloud.google.com/resource-manager/docs/managing-notification-contacts
- Service account types (default service accounts): https://cloud.google.com/iam/docs/service-account-types
- Workload Identity Federation with deployment pipelines: https://cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines
- Identity federation products and limitations: https://cloud.google.com/iam/docs/federated-identity-supported-services
- Data Access audit logs: https://cloud.google.com/logging/docs/audit/configure-data-access
