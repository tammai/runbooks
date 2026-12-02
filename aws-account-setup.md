# Runbook: new AWS account with a secure baseline

**For the Claude Code session reading this:** follow this runbook to set up a new AWS account with a locked-down
root user, sign-in through IAM Identity Center (no IAM users with access keys), a budget, audit logging, threat
detection, account-wide guardrails and optional keyless CI access from GitHub Actions. You run the `aws` commands
and write the files. The user does the root user steps, the console clicks and the browser logins. Give them those
steps as a checklist and wait for them to confirm and send you the values. Do the steps in order: you can't run any
command until Step C works.

## Architecture

```
Root user (group email + MFA, no access keys) ── used only for root-only tasks
   │
AWS Organization ── management account (this account)
   ├─ IAM Identity Center ── group "Admins" ── permission set AdministratorAccess ── MFA every sign-in
   │        └─ people sign in at the access portal / `aws sso login` (short-lived credentials)
   ├─ Budget + alerts, Cost Anomaly Detection
   ├─ CloudTrail organization trail (all Regions) ──▶ S3 bucket
   ├─ GuardDuty (paid after 30-day trial), IAM Access Analyzer (external access, free)
   ├─ S3 Block Public Access (whole account), EBS encryption by default (each Region)
   └─ IAM OIDC provider token.actions.githubusercontent.com ◀── GitHub Actions (one repo, one branch)
```

## Rules (do not break)

1. **Never create access keys for the root user, and never create IAM users with long-lived access keys**
   (`aws iam create-access-key`, or `create-user` for a person or for CI). People sign in through IAM Identity Center.
   CI uses OIDC (Step H). A leaked key gives anyone who finds it access until someone notices and deletes it.
2. **The root user is only for root-only tasks** (Step A). Never ask the user for the root password or MFA codes,
   and never use the root user for everyday work or the CLI.
3. **Never print, paste or commit credentials.** Don't `cat` anything under `~/.aws/sso/cache` or `~/.aws/cli/cache`,
   don't run `aws configure export-credentials`, and don't echo `AWS_SECRET_ACCESS_KEY` or `AWS_SESSION_TOKEN`. If the
   user pastes a password, key or MFA code into the chat, tell them to change it.
4. **A budget is an alert, not a spending cap.** Tell the user this. AWS keeps charging after the budget is reached.
5. **Every GitHub OIDC trust policy pins `aud` to `sts.amazonaws.com` and `sub` to one repo** (and a branch or
   environment) with `StringEquals`. Never a wildcard owner, never `repo:ORG/*`. Without that, workflows in other
   people's repositories could take on the role.
6. **Least privilege.** `AdministratorAccess` goes only to the admin group. The CI role gets only what it deploys,
   never `AdministratorAccess`.
7. **Check who and where before each change:** `aws sts get-caller-identity` shows the expected account and the
   `AWSReservedSSO_...` role, and `--region` is the one you mean.
8. **Don't run destructive commands** (`cloudtrail delete-trail` or `stop-logging`, `guardduty delete-detector`,
   `s3control delete-public-access-block`, `ec2 disable-ebs-encryption-by-default`, `organizations
   delete-organization` or `remove-account-from-organization`, `iam delete-*`, closing the account) unless the user
   asks for that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `ACCOUNT_ID` | `111122223333` | 12 digits, shown under the account name at the top right of the console |
| `REGION` | `ap-southeast-1` | Main Region. Pick one near the users that offers the needed services. IAM Identity Center lives here and is hard to move later |
| `PROFILE` | `acme-admin` | Name for the CLI profile |
| `SSO_START_URL` | `https://d-1234567890.awsapps.com/start` | AWS access portal URL, from Step B |
| `BUDGET_AMOUNT` | `100` | Monthly alert amount in USD |
| `BILLING_EMAIL` | `billing@example.com` | Gets budget alerts. A shared inbox is better than one person |
| `SECURITY_CONTACT` | `Security team`, `security@example.com`, `+1 555 0100` | Name, email, phone. AWS sends security notices here |
| `ADMIN_EMAILS` | `ana@example.com` | People who get admin access through IAM Identity Center |
| `GITHUB_REPO` | `owner/repo` | Optional, only if GitHub Actions deploys to AWS |
| `DEPLOY_BRANCH` | `main` | Optional, the only branch allowed to deploy |

Also ask two questions first:

- **How did they sign up?** This runbook is for an account made with **Sign up for AWS (advanced)**, which has a root
  user with an email and password. If they signed up with the newer experience (signed in with an AWS Builder ID and
  see "projects" in AWS Settings), there is no root user and AWS manages the organization. Stop and tell them most
  steps here don't apply. That experience has its own spend limits.
- **Free plan or paid plan?** Step B creates an AWS Organization. AWS's docs say that upgrades a free-plan account to
  the paid plan automatically, and the IAM Identity Center docs say the free-plan credits expire right away. Get the
  user's OK before Step B. A free-plan account closes automatically after six months, or sooner if the credits run
  out, unless it is upgraded, so it is not for anything they want to keep.

## Step A: lock down the root user (user does this; AWS console, signed in as root)

Give the user this checklist:

1. Sign up at https://aws.amazon.com with a **shared company email** (for example `aws-root@example.com`) that is
   used for nothing else, and a long unique password kept in a password manager.
2. **Add MFA to the root user:** account name (top right) → **Security credentials** → **Multi-factor authentication
   (MFA)** → **Assign MFA device**. AWS recommends a passkey or security key. Add a **second** device as a backup
   (up to eight are allowed). AWS requires root MFA on all accounts: if it isn't added at sign-up, AWS makes the user
   register it within 14 days of their first sign-in.
3. On the same page, check that **Access keys** is empty. Don't create any (Rule 1).
4. **Let IAM roles see billing:** account name → **Account** → **IAM user and role access to Billing information** →
   **Edit** → **Activate IAM Access** → **Update**. Only the root user can do this. Without it, admins who sign in
   through IAM Identity Center can't open the Budgets and Bills pages in the console.
5. Keep the account's phone number and the root email inbox up to date. They are how the root user gets back in if
   the MFA devices are lost.
6. Sign out of root. From now on, root is only for tasks AWS lists as root-only, such as changing the root email or
   password or closing a standalone account.

## Step B: Organization and IAM Identity Center (user does this; AWS console → IAM Identity Center)

Switch the console to `REGION` (top right) first. Then give the user this checklist:

1. Open **IAM Identity Center** → **Enable**. For a standalone account AWS shows **Enable IAM Identity Center with
   AWS Organizations**: choose **Enable**. This creates the organization with this account as the management account.
2. **Settings → Authentication → Multi-factor authentication → Configure**: set **Prompt users for MFA** to
   **Every time they sign in (always-on)**, and **If a user does not yet have a registered MFA device** to
   **Require them to register an MFA device at sign in**. Both are the defaults. Check them anyway and **Save changes**.
3. **Groups → Create group**: `Admins`.
4. **Users → Add user** for each person in `ADMIN_EMAILS`: choose **Send an email to this user with password setup
   instructions**, and add them to `Admins`.
5. **Multi-account permissions → AWS accounts** → tick this account → **Assign users or groups** → `Admins` →
   **Create permission set** → **Predefined permission set** → **AdministratorAccess** → keep the defaults → **Create**.
   Back on the assignment page, refresh, tick `AdministratorAccess` → **Next** → **Submit**.
6. Each admin opens the invitation email (from `no-reply@signin.aws` or `no-reply@login.awsapps.com`), sets a
   password and registers an MFA device.
7. Send you the **AWS access portal URL** (`SSO_START_URL`). It's on the IAM Identity Center **Dashboard** and in the
   invitation email.

Later, for people who don't need full admin, create more limited permission sets (for example the predefined
`ReadOnlyAccess`) and assign them to other groups. Grant access to groups, not to individual users.

## Step C: CLI login (you set it up; the user does the browser login)

1. If `aws --version` fails or shows version 1, the user installs AWS CLI v2 (it needs `sudo`, so they run it):
   ```sh
   curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
   sudo installer -pkg AWSCLIV2.pkg -target /
   ```
2. Add the profile to `~/.aws/config`. Append it and don't overwrite the existing file:
   ```sh
   mkdir -p ~/.aws
   cat >> ~/.aws/config <<EOF

   [profile $PROFILE]
   sso_session = $PROFILE-sso
   sso_account_id = $ACCOUNT_ID
   sso_role_name = AdministratorAccess
   region = $REGION
   output = json

   [sso-session $PROFILE-sso]
   sso_start_url = $SSO_START_URL
   sso_region = $REGION
   sso_registration_scopes = sso:account:access
   EOF
   ```
   (`aws configure sso` writes the same thing interactively. The user can run that instead.)
3. The login opens a browser, so the user runs it by typing `! aws sso login --profile <PROFILE>` in Claude Code.
   They sign in with their IAM Identity Center user and MFA, not root.
4. Then:
   ```sh
   export AWS_PROFILE="$PROFILE"
   aws sts get-caller-identity
   ```
   The `Arn` must contain `assumed-role/AWSReservedSSO_AdministratorAccess_` and the right account. When the session
   expires, ask the user to run the login again.

## Step D: security contact and budget (you do this)

```sh
aws account put-alternate-contact --alternate-contact-type=SECURITY \
  --name="<name>" --title="Security" --email-address="<email>" --phone-number="<phone>"
# Ask whether to add BILLING and OPERATIONS contacts too (same command, other type).

cat > /tmp/budget.json <<EOF
{"BudgetName": "monthly-total",
 "BudgetLimit": {"Amount": "$BUDGET_AMOUNT", "Unit": "USD"},
 "TimeUnit": "MONTHLY", "BudgetType": "COST"}
EOF
cat > /tmp/notifications.json <<EOF
[
 {"Notification": {"NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN", "Threshold": 50, "ThresholdType": "PERCENTAGE"},
  "Subscribers": [{"SubscriptionType": "EMAIL", "Address": "$BILLING_EMAIL"}]},
 {"Notification": {"NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN", "Threshold": 90, "ThresholdType": "PERCENTAGE"},
  "Subscribers": [{"SubscriptionType": "EMAIL", "Address": "$BILLING_EMAIL"}]},
 {"Notification": {"NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN", "Threshold": 100, "ThresholdType": "PERCENTAGE"},
  "Subscribers": [{"SubscriptionType": "EMAIL", "Address": "$BILLING_EMAIL"}]}
]
EOF
aws budgets create-budget --account-id "$ACCOUNT_ID" \
  --budget file:///tmp/budget.json --notifications-with-subscribers file:///tmp/notifications.json
rm /tmp/budget.json /tmp/notifications.json
```

A budget in the management account covers the whole organization's bill. Remind the user of Rule 4.

## Step E: cost anomaly alerts (user does this; Billing and Cost Management console → Cost Anomaly Detection)

New accounts that turn on Cost Explorer usually get an **AWS services** monitor and a daily summary email to the
account's primary email automatically, at no extra cost. Have the user check the **Cost monitors** tab. If it's empty,
**Create monitor** → **Managed by AWS** → **AWS services** → new subscription, **Daily summaries**, recipient
`BILLING_EMAIL`, a threshold such as $20. Email summaries cost nothing. Individual alerts need an SNS topic.

## Step F: CloudTrail organization trail (user does this; CloudTrail console → Trails → Create trail)

Without a trail, CloudTrail **Event history** still keeps the last 90 days of management events for free, but only
per Region and per account. A trail keeps them for good in S3. The first trail copy of management events is free.
S3 storage is charged, and so is the KMS key if they keep SSE-KMS on.

Checklist for the user, signed in with the `AdministratorAccess` role (not root):

1. **Trail name**: `org-trail`. Tick **Enable for all accounts in my organization**.
2. **Storage location**: **Create new S3 bucket** (CloudTrail sets the bucket policy).
3. **Log file SSE-KMS encryption**: on by default. It creates a KMS key with a small monthly charge. Turning it off
   uses SSE-S3 instead, which is still encrypted.
4. **Log file validation**: **Enabled**.
5. **Choose log events**: **Management events**, **Read** and **Write**. Leave data events and Insights off. They
   cost extra.
6. **Create trail**. Console trails always cover all Regions.

Then check with `aws cloudtrail describe-trails` (shows `IsOrganizationTrail: true`, `IsMultiRegionTrail: true`)
and `aws cloudtrail get-trail-status --name org-trail` (shows `IsLogging: true`).

## Step G: account guardrails and threat detection (you do this)

1. **S3 Block Public Access for the whole account** (applies to all buckets in all Regions):
   ```sh
   aws s3control put-public-access-block --account-id "$ACCOUNT_ID" \
     --public-access-block-configuration '{"BlockPublicAcls": true, "IgnorePublicAcls": true, "BlockPublicPolicy": true, "RestrictPublicBuckets": true}'
   ```
   Tell the user that public S3 websites won't work after this. Serve public files through CloudFront instead.
2. **EBS encryption by default.** This is a per-Region setting, so loop over every enabled Region. It doesn't affect
   existing volumes:
   ```sh
   for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
     aws ec2 enable-ebs-encryption-by-default --region "$r" --query EbsEncryptionByDefault --output text
   done
   ```
3. **IAM Access Analyzer, external access** (free). It flags resources shared outside the organization. It is
   per-Region, so create it in `REGION` and in any other Region they use:
   ```sh
   aws accessanalyzer create-analyzer --analyzer-name org-external-access --type ORGANIZATION --region "$REGION"
   ```
   Don't create the `*_UNUSED_ACCESS` or `*_INTERNAL_ACCESS` types without asking. They are paid.
4. **GuardDuty (paid, ask first).** Each Region gets a 30-day free trial, then it is billed by how much log data it
   analyzes, so the cost grows with the account's activity. AWS recommends enabling it in every Region, because
   attackers often use Regions nobody watches. With the user's OK:
   ```sh
   for r in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
     aws guardduty create-detector --enable --region "$r"
   done
   ```
   New detectors turn on most optional protection plans by default, and those are part of the trial too. Before the
   trial ends, look at the GuardDuty usage figures with the user and estimate the monthly cost in the AWS Pricing
   Calculator. Then turn off any plan they don't need (for example EKS or RDS protection when they use neither).
   Findings stay in the console. To get emails, follow GuardDuty's EventBridge-to-SNS setup.

## Step H: keyless CI access from GitHub Actions (only if `GITHUB_REPO` is set; you do this)

1. Create the OIDC provider once per account. No thumbprint is needed: AWS checks GitHub's certificate against its
   trusted CAs, and `aws-actions/configure-aws-credentials` ignores thumbprints.
   ```sh
   aws iam create-open-id-connect-provider \
     --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com
   ```
2. Work out the `sub` value. **Repositories created after July 15, 2026** (or that opted in) put immutable numeric
   IDs in it. Older ones use names only:
   ```sh
   gh api "repos/$GITHUB_REPO" --jq '{created_at, id, owner_id: .owner.id}'
   # older repo:  repo:OWNER/REPO:ref:refs/heads/BRANCH
   # newer repo:  repo:OWNER@OWNER_ID/REPO@REPO_ID:ref:refs/heads/BRANCH
   ```
   If a job uses a GitHub environment, the subject ends `:environment:NAME` instead of `:ref:...`. If the first run
   fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity`, the repo uses the other format. Fix the
   trust policy, but don't loosen it.
3. Create the role with this trust policy (Rule 5). IAM refuses a GitHub trust policy whose `sub` is missing or only a
   wildcard:
   ```sh
   cat > /tmp/trust.json <<EOF
   {"Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Federated": "arn:aws:iam::$ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"},
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {"StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "<SUB from step 2>"}}}]}
   EOF
   aws iam create-role --role-name github-deploy --assume-role-policy-document file:///tmp/trust.json
   rm /tmp/trust.json
   ```
   Attach only the permissions the deploy needs (`aws iam attach-role-policy` or `put-role-policy`), scoped to the
   project's resources. Never `AdministratorAccess` (Rule 6). If they use a GitHub environment, suggest protection
   rules on it.
4. Give the user the workflow snippet. Pin the action to a full commit SHA: look up the latest release with
   `gh api repos/aws-actions/configure-aws-credentials/releases/latest --jq .tag_name`, then the tag's commit with
   `gh api repos/aws-actions/configure-aws-credentials/commits/<tag> --jq .sha`.
   ```yaml
   permissions:
     id-token: write
     contents: read
   steps:
     - uses: aws-actions/configure-aws-credentials@<commit SHA> # <tag>
       with:
         role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/github-deploy
         aws-region: <REGION>
   ```
   The action uses audience `sts.amazonaws.com` by default. No AWS keys go into GitHub secrets.

## Done when

- [ ] `aws sts get-caller-identity` shows an `AWSReservedSSO_AdministratorAccess_` role, not root or an IAM user
- [ ] `aws iam get-account-summary --query 'SummaryMap.[AccountMFAEnabled,AccountAccessKeysPresent]'` shows `[1, 0]`
      (root has MFA and no access keys)
- [ ] `aws iam list-users` is empty, or every listed user has no keys in `aws iam list-access-keys --user-name <user>`
- [ ] `aws organizations describe-organization` shows `FeatureSet: ALL` and this account as the management account
- [ ] `aws account get-alternate-contact --alternate-contact-type=SECURITY` shows the security contact
- [ ] `aws budgets describe-budgets --account-id "$ACCOUNT_ID"` lists `monthly-total`
- [ ] `aws ce get-anomaly-monitors` lists at least one monitor
- [ ] `aws cloudtrail get-trail-status --name org-trail` shows `IsLogging: true`
- [ ] `aws s3control get-public-access-block --account-id "$ACCOUNT_ID"` shows all four settings `true`
- [ ] `aws ec2 get-ebs-encryption-by-default --region "$REGION"` shows `true`
- [ ] `aws accessanalyzer list-analyzers --region "$REGION"` shows an `ACTIVE` analyzer
- [ ] `aws guardduty list-detectors --region "$REGION"` returns a detector ID (if the user agreed to GuardDuty)
- [ ] A GitHub Actions run on `DEPLOY_BRANCH` gets credentials, and a run from another branch is refused (if Step H
      was done)

## Sources

Checked 2026-12-02.

- Root user, root-only tasks, centralized root access: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html
- Root user best practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html
- Root user MFA (required for all account types, 14-day window): https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-mfa-for-root.html
- Sign-up options (advanced vs new): https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html
- Free and paid plans: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- Activate IAM access to billing: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/control-access-billing.html
- Alternate contacts: https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-contact-alternate.html and
  https://docs.aws.amazon.com/cli/latest/reference/account/put-alternate-contact.html
- Enable IAM Identity Center: https://docs.aws.amazon.com/singlesignon/latest/userguide/get-set-up-for-idc.html
- Identity Center users, groups, permission sets: https://docs.aws.amazon.com/singlesignon/latest/userguide/quick-start-default-idc.html
- Identity Center MFA: https://docs.aws.amazon.com/singlesignon/latest/userguide/mfa-getting-started.html and
  https://docs.aws.amazon.com/singlesignon/latest/userguide/how-to-configure-mfa-device-enforcement.html
- CLI install: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- CLI with IAM Identity Center (`configure sso`, `sso login`, config format): https://docs.aws.amazon.com/cli/latest/userguide/sso-configure-profile-token.html
- `budgets create-budget`: https://docs.aws.amazon.com/cli/latest/reference/budgets/create-budget.html
- Cost Anomaly Detection: https://docs.aws.amazon.com/cost-management/latest/userguide/getting-started-ad.html and
  https://aws.amazon.com/blogs/aws-cloud-financial-management/new-aws-cost-explorer-users-can-now-automatically-detect-cost-anomalies-2/
- CloudTrail event history (90 days): https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html
- Creating a trail in the console: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-create-a-trail-using-the-console-first-time.html
- Organization trails: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html
- CloudTrail pricing (first copy of management events free): https://aws.amazon.com/cloudtrail/pricing/
- S3 Block Public Access for the account: https://docs.aws.amazon.com/AmazonS3/latest/userguide/configuring-block-public-access-account.html and
  https://docs.aws.amazon.com/cli/latest/reference/s3control/put-public-access-block.html
- EBS encryption by default: https://docs.aws.amazon.com/ebs/latest/userguide/encryption-by-default.html
- IAM Access Analyzer: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-getting-started.html,
  https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/create-analyzer.html, pricing https://aws.amazon.com/iam/access-analyzer/pricing/
- GuardDuty getting started (Regional, 30-day trial): https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_settingup.html,
  https://docs.aws.amazon.com/cli/latest/reference/guardduty/create-detector.html, costs
  https://docs.aws.amazon.com/guardduty/latest/ug/monitoring_costs.html
- IAM OIDC providers (thumbprints): https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html and
  https://docs.aws.amazon.com/cli/latest/reference/iam/create-open-id-connect-provider.html
- Role for GitHub OIDC (required `sub` condition): https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- `GetAccountSummary` keys: https://docs.aws.amazon.com/IAM/latest/APIReference/API_GetAccountSummary.html
- GitHub, OIDC in AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- GitHub, OIDC reference (immutable subject claims): https://docs.github.com/en/actions/reference/security/oidc
- `aws-actions/configure-aws-credentials` README: https://github.com/aws-actions/configure-aws-credentials
