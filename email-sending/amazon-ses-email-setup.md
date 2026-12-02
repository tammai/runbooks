# Runbook: send app email with Amazon SES

**For the Claude Code session reading this:** follow this runbook to set up Amazon Simple Email Service (SES) so an
app can send transactional email (sign-up confirmations, password resets, receipts, contact-form notifications) from
a subdomain of the user's domain. It builds on [aws-account-setup.md](../cloud-setup/aws-account-setup.md): the user signs in
through IAM Identity Center, and you run `aws` commands with their SSO profile, never with access keys. You run the
`aws sesv2` / `aws iam` / `dig` commands and write the sending code. The user adds DNS records in Cloudflare, fills
in the production-access request, and confirms each step that changes their account. Give them those steps as a
checklist and wait for their values.

If the domain's DNS isn't on Cloudflare yet, do [cf-dns-migration.md](../dns-email/cf-dns-migration.md) first. The root domain
should already have a DMARC record ([dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md)).

## Architecture

```
app on AWS (Lambda / ECS / App Runner)  ── IAM role (temporary creds) ──┐
app outside AWS (Cloudflare Worker ...) ── scoped IAM user key (secret) ─┤
                                                                         ▼
                              SESv2 SendEmail, region e.g. eu-west-1, configuration set "app-transactional"
                                 │ From: no-reply@notify.example.com   (DKIM d=notify.example.com)
                                 │ MAIL FROM: bounce.notify.example.com (SPF aligned)
                                 ▼
                              recipient inbox
                                 │ bounces / complaints
                                 ├──▶ account-level suppression list (SES stops sending to them)
                                 ├──▶ SNS topic ──▶ ops mailbox (and optionally the app)
                                 └──▶ reputation metrics ──▶ CloudWatch alarms

Cloudflare DNS for example.com (all DNS only):
  <t1>._domainkey.notify  CNAME <t1>.dkim.amazonses.com     ┐ Easy DKIM: 3 CNAMEs,
  <t2>._domainkey.notify  CNAME <t2>.dkim.amazonses.com     │ also verify the identity
  <t3>._domainkey.notify  CNAME <t3>.dkim.amazonses.com     ┘
  bounce.notify  MX  10 feedback-smtp.<region>.amazonses.com  ┐ custom MAIL FROM
  bounce.notify  TXT "v=spf1 include:amazonses.com ~all"      ┘
  _dmarc         TXT existing org record (covers notify.)      root SPF (Microsoft 365) untouched
```

## Rules (do not break)

1. **No long-lived AWS keys where a role works.** Apps running on AWS get an IAM role. Only an app outside AWS that
   can't use a role gets an IAM user access key, scoped to sending only (Step F). People never get access keys.
2. **Least privilege.** The sending policy allows only `ses:SendEmail` on the one domain identity (and the
   configuration set), with `ses:FromAddress` pinned to the sender address. Never `ses:*` or `Resource: "*"`.
3. **Secrets only in a secret store.** Access keys and SMTP passwords go in Secrets Manager / Worker secrets
   ([secrets-management.md](../security-ops/secrets-management.md)), typed by the user. Never in code, git, logs or this chat. An SES
   SMTP password is derived from an access key and is just as powerful.
4. **Send from a subdomain** (`notify.<domain>`), and use a separate custom MAIL FROM subdomain. Don't touch the root
   domain's SPF record.
5. **DNS only (grey cloud)** for every record. A proxied DKIM CNAME returns Cloudflare IPs and DKIM fails.
6. **Fixed sender.** Never take `From`, `Cc`, `Bcc` or extra recipients from a request. A contact-form visitor goes
   only in `ReplyToAddresses`, and you never email the visitor (Step K).
7. **Never re-send to suppressed addresses.** Keep the account-level suppression list on for bounces and complaints,
   and never remove an address from it to get a message through.
8. **Everything in one region.** Identity, production access, suppression list, SNS topic and SMTP credentials are
   per region. Write the region into the config and use it everywhere.
9. **Ask before every command that changes the account** (create, put, attach). Show the command, say what it does,
   wait for "yes". Read-only commands (`get`, `list`, `dig`) can run freely.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROFILE` | `acme-admin` | AWS CLI SSO profile from [aws-account-setup.md](../cloud-setup/aws-account-setup.md) Step C |
| `ACCOUNT_ID` | `111122223333` | 12 digits; `aws sts get-caller-identity` shows it |
| `REGION` | `eu-west-1` | Near the users and the app; must support SES |
| `DOMAIN` | `example.com` | Root domain, DNS on Cloudflare |
| `TX_DOMAIN` | `notify.example.com` | Sending subdomain; must not receive mail |
| `MAIL_FROM` | `bounce.notify.example.com` | Custom MAIL FROM; not used for anything else |
| `TX_FROM` | `no-reply@notify.example.com` | Fixed From address |
| `REPLY_TO` | `support@example.com` | Optional, a mailbox people read |
| `CONFIG_SET` | `app-transactional` | Configuration set name |
| `OPS_EMAIL` | `it@example.com` | Receives bounce/complaint and alarm notifications |
| `WEBSITE_URL` | `https://www.example.com` | For the production access request |
| `APP_RUNTIME` | Lambda / ECS / App Runner / Cloudflare Worker / other host | Decides Step F |
| Expected volume | 200/day | For the production access request |

Log in first: the user runs `! aws sso login --profile <PROFILE>`. Then you check with
`aws sts get-caller-identity --profile <PROFILE>`; the ARN must contain `assumed-role/AWSReservedSSO_`.
Set `export AWS_PROFILE=<PROFILE> AWS_REGION=<REGION>` for the session.

## Step A: costs, sandbox and region (you explain; nothing changes yet)

Tell the user:
- **Price:** $0.10 per 1,000 emails plus $0.12 per GB of attachments (pay as you go). New AWS customers get Free Tier
  credits (up to $200, usable within 12 months) that also cover SES. There's no separate always-free SES allowance
  any more. Check https://aws.amazon.com/ses/pricing/ for current numbers.
- **Sandbox:** every new account starts in the SES sandbox, **separately in each region**. In the sandbox SES only
  sends **to** verified addresses or the mailbox simulator, at most **200 messages per 24 hours** and **1 per
  second**. Real users can't get mail until production access is granted (Step E).
- The region chosen now is where everything lives. Changing later means repeating this runbook in the new region.

## Step B: create the domain identity with Easy DKIM (you do this, after the user says yes)

```bash
aws sesv2 create-email-identity --email-identity "$TX_DOMAIN" \
  --dkim-signing-attributes NextSigningKeyLength=RSA_2048_BIT
aws sesv2 get-email-identity --email-identity "$TX_DOMAIN" \
  --query '{Verified:VerifiedForSendingStatus,Dkim:DkimAttributes.Status,Tokens:DkimAttributes.Tokens,Zone:DkimAttributes.SigningHostedZone}'
```

Each of the three tokens becomes one CNAME. Build them from the returned values only (`SigningHostedZone` is usually
`dkim.amazonses.com`, but use what SES returns):

| Type | Name in Cloudflare | Target | Proxy |
| --- | --- | --- | --- |
| CNAME | `<token1>._domainkey.notify` | `<token1>.<SigningHostedZone>` | **DNS only** |
| CNAME | `<token2>._domainkey.notify` | `<token2>.<SigningHostedZone>` | **DNS only** |
| CNAME | `<token3>._domainkey.notify` | `<token3>.<SigningHostedZone>` | **DNS only** |

(Console alternative: SES console → **Configuration** → **Identities** → **Create identity** → Domain, Easy DKIM,
RSA_2048_BIT. The **Publish DNS records** table shows the same three CNAMEs.)

Verifying these CNAMEs also verifies the identity; no separate TXT record is needed.

## Step C: custom MAIL FROM (you do this, after the user says yes)

Without this, SES uses an `amazonses.com` bounce domain: SPF passes but isn't aligned, so DMARC relies on DKIM alone.
With it, SPF aligns too.

```bash
aws sesv2 put-email-identity-mail-from-attributes --email-identity "$TX_DOMAIN" \
  --mail-from-domain "$MAIL_FROM" --behavior-on-mx-failure USE_DEFAULT_VALUE
```

`USE_DEFAULT_VALUE` keeps mail flowing (with the default bounce domain) if the MX record ever breaks; DKIM still
aligns. `REJECT_MESSAGE` would stop all sending instead.

Records (the MX value names the region):

| Type | Name in Cloudflare | Content | Priority | Proxy |
| --- | --- | --- | --- | --- |
| MX | `bounce.notify` | `feedback-smtp.<REGION>.amazonses.com` | `10` | DNS only (automatic for MX) |
| TXT | `bounce.notify` | `v=spf1 include:amazonses.com ~all` | | DNS only (automatic for TXT) |

Exactly **one** MX record on the MAIL FROM name, or setup fails. The MAIL FROM name must not be the sending name
(`notify.<domain>`) and must not receive mail.

## Step D: publish the records (user does this; Cloudflare → the domain → DNS → Records)

Give the user the five rows from Steps B and C with real values filled in, plus:
- [ ] Name field: only the part before `.<DOMAIN>` (Cloudflare appends the domain).
- [ ] The three CNAMEs are **DNS only (grey cloud)**.
- [ ] Root SPF (`@`), root DMARC (`_dmarc`) and root MX are not changed.
- [ ] DMARC: the root `_dmarc` record covers `notify.` through its `sp=` (or `p=`) tag. Don't add a second record at
      the root. A `_dmarc.notify` record is optional (same staged rollout as the root, `rua` to the same place, no
      `pct=`); see [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md) Steps F and H. If the root DMARC has `aspf=s` or
      `adkim=s` (strict), subdomain mail won't align: tell the user and leave it relaxed (the default).

Check (you do this):

```bash
for t in $(aws sesv2 get-email-identity --email-identity "$TX_DOMAIN" --query 'DkimAttributes.Tokens' --output text); do
  dig +short CNAME "$t._domainkey.$TX_DOMAIN" @1.1.1.1      # must print a hostname, not an IP
done
dig +short MX  "$MAIL_FROM" @1.1.1.1                          # exactly one line
dig +short TXT "$MAIL_FROM" @1.1.1.1
dig +short TXT "_dmarc.$DOMAIN" @1.1.1.1                       # exactly one v=DMARC1
aws sesv2 get-email-identity --email-identity "$TX_DOMAIN" \
  --query '{Verified:VerifiedForSendingStatus,Dkim:DkimAttributes.Status,MailFrom:MailFromAttributes.MailFromDomainStatus}'
```

Usually done within minutes; SES keeps checking for up to 72 hours. Wait for `Verified: true`, `Dkim: SUCCESS`,
`MailFrom: SUCCESS`.

## Step E: request production access (user does this; SES console → Account dashboard → View Get set up page → Request production access)

Only after Step D shows all green, and in the right region (top-right region selector).

1. **Mail type:** Transactional.
2. **Website URL:** `WEBSITE_URL`. It should be live and show what the app is.
3. **Additional contacts:** `OPS_EMAIL` (up to 4).
4. **Preferred contact language.**
5. Tick the acknowledgement (only send to people who asked for it; bounces and complaints are handled).
6. **Submit.** AWS answers within about 96 hours (CLI equivalent, which you may run with the user's OK:
   `aws sesv2 put-account-details --production-access-enabled --mail-type TRANSACTIONAL --website-url <URL>
   --additional-contact-email-addresses <OPS_EMAIL> --contact-language EN`).

The form has no free-text box, but AWS Support often replies asking how the app sends. Help the user prepare a short
reply in advance, in plain words:
- What the app is, and which emails it sends (e.g. "sign-up confirmation, password reset, order receipt; no
  marketing").
- How recipients get on the list (they create an account or place an order themselves; addresses are confirmed by
  the sign-up email).
- Expected volume (per day and peak).
- How bounces and complaints are handled (account-level suppression list on; SNS notifications to `OPS_EMAIL`;
  the app stops sending to suppressed addresses; Step H).
- That there is no purchased or imported list.

While waiting, everything else can be built and tested with verified addresses and the mailbox simulator.

## Step F: credentials with least privilege (you do this; user approves)

The sending policy (save as `ses-send-policy.json`; replace the placeholders):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "SendAsNotifyOnly",
    "Effect": "Allow",
    "Action": "ses:SendEmail",
    "Resource": [
      "arn:aws:ses:<REGION>:<ACCOUNT_ID>:identity/<TX_DOMAIN>",
      "arn:aws:ses:<REGION>:<ACCOUNT_ID>:configuration-set/<CONFIG_SET>"
    ],
    "Condition": { "StringEquals": { "ses:FromAddress": "<TX_FROM>" } }
  }]
}
```

The identity resource is required; the configuration-set resource is needed because the app sends with
`ConfigurationSetName`. If SMTP is used, add `ses:SendRawEmail` (the SMTP interface uses it). If someone later also
verifies the single address `TX_FROM` as its own identity, SES checks that identity instead: add its ARN too.

**F1. App runs on AWS (Lambda, ECS, App Runner, EC2): use its role.** Attach the policy to the workload's execution or
task role; the SDK picks up temporary credentials automatically. Nothing secret to store.

```bash
aws iam put-role-policy --role-name <app-execution-role> --policy-name ses-send-notify \
  --policy-document file://ses-send-policy.json
```

**F2. App runs outside AWS (Cloudflare Workers, Vercel, a VPS).** Be honest with the user about the trade-off:
- These platforms can't assume an AWS role directly, so the app needs **some** long-lived secret.
- The usual choice is an IAM user with only the policy above and one access key, stored as a secret. If it leaks,
  the attacker can send email as `TX_FROM` (until you deactivate the key) and nothing else: no reading data, no
  other identities, no admin actions. That's the reason for the tight policy and the `FromAddress` condition.
- IAM Roles Anywhere swaps an X.509 certificate for short-lived credentials, but the private key is then the
  long-lived secret, it needs a certificate authority, and its credential helper doesn't run on Workers. It adds work
  without removing the secret for this case; mention it only for apps on ordinary servers that already have a PKI.
- A proxy (API Gateway + Lambda with a role) keeps AWS keys off the platform, but needs its own auth token, which is
  again a long-lived secret. Worth it only for many callers.
- Cloudflare Workers egress IPs aren't fixed, so an `aws:SourceIp` condition isn't usable there. On a server with a
  static IP, add `"IpAddress": {"aws:SourceIp": "<ip>/32"}` to the policy condition.

If the user accepts the IAM user option (after approval for each command):

```bash
aws iam create-user --user-name ses-sender-<app> --tags Key=purpose,Value=ses-send-only
aws iam put-user-policy --user-name ses-sender-<app> --policy-name ses-send-notify \
  --policy-document file://ses-send-policy.json
```

The key itself: have the **user** create it so it never passes through you: IAM console → Users →
`ses-sender-<app>` → **Security credentials** → **Create access key** → "Application running outside AWS". They paste
the two values straight into the secret store prompts in their own terminal:

```bash
npx wrangler secret put AWS_ACCESS_KEY_ID
npx wrangler secret put AWS_SECRET_ACCESS_KEY
```

Then: set a calendar reminder to rotate every 90 days (create second key → deploy → check sends work → deactivate
old → delete old; IAM allows two keys per user for exactly this), and note that IAM Access Analyzer / the IAM
credential report will show the key's age. Never give this user console access.

**SMTP** (only if a tool can't use the API): SES console → **SMTP settings** → **Create SMTP credentials** creates
an IAM user with an SMTP password. That console flow attaches a broad `ses:SendRawEmail` on `*`; replace it with the
policy above using `ses:SendRawEmail`. SMTP credentials are per region, can't come from temporary credentials, and
must be rotated like access keys. Endpoint `email-smtp.<REGION>.amazonaws.com`, port 587 (STARTTLS) or 465 (TLS).

## Step G: configuration set and sending code (you do this)

Create a configuration set (lets you see events per app and keeps settings in one place):

```bash
aws sesv2 create-configuration-set --configuration-set-name "$CONFIG_SET" \
  --reputation-options ReputationMetricsEnabled=true --sending-options SendingEnabled=true
```

**On AWS (Node, AWS SDK v3):** `npm i @aws-sdk/client-sesv2`

```js
import { SESv2Client, SendEmailCommand } from "@aws-sdk/client-sesv2";
const ses = new SESv2Client({ region: process.env.SES_REGION });   // credentials come from the role

export async function sendTransactional({ to, subject, html, text }) {
  if (await isSuppressed(to)) return null;                          // your own check, Step H
  const out = await ses.send(new SendEmailCommand({
    FromEmailAddress: `Example App <${process.env.TX_FROM}>`,       // fixed
    Destination: { ToAddresses: [to] },
    ReplyToAddresses: process.env.REPLY_TO ? [process.env.REPLY_TO] : undefined,
    ConfigurationSetName: process.env.CONFIG_SET,
    Content: { Simple: {
      Subject: { Data: subject, Charset: "UTF-8" },
      Body: { Html: { Data: html, Charset: "UTF-8" }, Text: { Data: text, Charset: "UTF-8" } },
    } },
  }));
  return out.MessageId;                                             // store it; complaints may hide the address
}
```

**On Cloudflare Workers:** the full SDK is heavy there; sign the SESv2 REST call with `aws4fetch` (`npm i aws4fetch`):

```js
import { AwsClient } from "aws4fetch";

export async function sendViaSes(env, { to, subject, html, text, replyTo }) {
  const aws = new AwsClient({
    accessKeyId: env.AWS_ACCESS_KEY_ID, secretAccessKey: env.AWS_SECRET_ACCESS_KEY,
    region: env.SES_REGION, service: "ses",
  });
  const res = await aws.fetch(`https://email.${env.SES_REGION}.amazonaws.com/v2/email/outbound-emails`, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      FromEmailAddress: env.TX_FROM,
      Destination: { ToAddresses: [to] },
      ...(replyTo ? { ReplyToAddresses: [replyTo] } : {}),
      ConfigurationSetName: env.CONFIG_SET,
      Content: { Simple: {
        Subject: { Data: subject, Charset: "UTF-8" },
        Body: { Html: { Data: html, Charset: "UTF-8" }, Text: { Data: text, Charset: "UTF-8" } },
      } },
    }),
  });
  if (!res.ok) { console.error("ses", res.status, (await res.text()).slice(0, 300)); throw new Error(`ses ${res.status}`); }
  return (await res.json()).MessageId;
}
```

Notes:
- Escape user-supplied values in HTML. Never log credentials or full message bodies.
- Don't retry automatically after a timeout (no idempotency key; a retry can send twice). Retry on throttling
  (`TooManyRequestsException`, `LimitExceededException`) with backoff.
- **Testing:** in the sandbox, send to the user's verified address (verify one with
  `aws sesv2 create-email-identity --email-identity <their address>`; they click the link) or to the mailbox
  simulator: `success@simulator.amazonses.com`, `bounce@…`, `complaint@…`, `ooto@…`,
  `suppressionlist@simulator.amazonses.com`. Simulator sends don't count toward quota or reputation (they're billed).
  Use them in CI instead of real addresses.

## Step H: bounces, complaints and suppression (you do this; user approves and confirms a subscription)

1. **Account-level suppression list** (default on for accounts since November 2019; make sure):

   ```bash
   aws sesv2 get-account --query 'SuppressionAttributes'
   aws sesv2 put-account-suppression-attributes --suppressed-reasons BOUNCE COMPLAINT   # if not both
   ```

   SES then accepts but doesn't deliver mail to listed addresses, and those don't count against the bounce or
   complaint rate. Only hard bounces are added. Gmail doesn't send complaint feedback to SES, so a Gmail "Report spam"
   click won't add anyone; that's why Postmaster Tools (Step I) matters. Addresses stay until removed: don't remove
   them unless the person confirms the address works again.
2. **Notifications to a person.** Create an SNS topic (Standard type, same region), allow SES to publish to it, and
   point the identity's bounce and complaint notifications at it:

   ```bash
   TOPIC=$(aws sns create-topic --name ses-feedback-notify --query TopicArn --output text)
   aws sns set-topic-attributes --topic-arn "$TOPIC" --attribute-name Policy --attribute-value "{
     \"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"ses.amazonaws.com\"},
     \"Action\":\"sns:Publish\",\"Resource\":\"$TOPIC\",\"Condition\":{\"StringEquals\":{
     \"AWS:SourceAccount\":\"$ACCOUNT_ID\",\"AWS:SourceArn\":\"arn:aws:ses:$AWS_REGION:$ACCOUNT_ID:identity/$TX_DOMAIN\"}}}]}"
   aws sns subscribe --topic-arn "$TOPIC" --protocol email --notification-endpoint "$OPS_EMAIL"
   aws ses set-identity-notification-topic --identity "$TX_DOMAIN" --notification-type Bounce    --sns-topic "$TOPIC"
   aws ses set-identity-notification-topic --identity "$TX_DOMAIN" --notification-type Complaint --sns-topic "$TOPIC"
   ```

   The user must click **Confirm subscription** in the email AWS sends to `OPS_EMAIL`. Once both notification types
   go to SNS, the user may switch off email feedback forwarding (SES console → Identities → the domain →
   **Notifications** → **Email feedback forwarding** → Edit) to avoid duplicates.
3. **Tell the app.** For a growing app, also subscribe an HTTPS endpoint or an SQS queue to the topic (or create an
   EventBridge rule on `source: aws.ses`, `detail-type: Email Bounced` / `Email Complaint Received`, which needs an
   EventBridge event destination on the configuration set) and mark the user's address as undeliverable. If the
   endpoint is HTTPS, verify SNS message signatures before trusting them. Before every send, check that mark
   (`isSuppressed` above), so the app never even tries.

## Step I: monitoring (you set up alarms; user watches dashboards)

SES reviews or pauses an account based on its own reputation metrics:

| Metric | Aim for | Account **under review** at | Sending may be **paused** at |
| --- | --- | --- | --- |
| Bounce rate (hard bounces) | below 2% | 5% | 10% |
| Complaint rate | below 0.1% | 0.1% | 0.5% |

Alarms that warn well before review (after the user says yes):

```bash
ALARM_TOPIC=$TOPIC   # or a separate topic for alarms
aws cloudwatch put-metric-alarm --alarm-name ses-bounce-rate-high --namespace AWS/SES \
  --metric-name Reputation.BounceRate --statistic Maximum --period 3600 --evaluation-periods 1 \
  --threshold 0.025 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions "$ALARM_TOPIC"
aws cloudwatch put-metric-alarm --alarm-name ses-complaint-rate-high --namespace AWS/SES \
  --metric-name Reputation.ComplaintRate --statistic Maximum --period 3600 --evaluation-periods 1 \
  --threshold 0.0008 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
  --alarm-actions "$ALARM_TOPIC"
```

- **SES console → Reputation metrics** (and **Account dashboard** → Account status: Healthy / Under review /
  Paused). Programmatically: `aws sesv2 get-account --query EnforcementStatus`. SES sends no EventBridge event for an
  account-level pause, and notices go to the AWS account's root email, which must be a mailbox someone reads.
- **Google Postmaster Tools** (postmaster.google.com): add `<DOMAIN>`, verify with its TXT record in Cloudflare, then
  add `notify.<DOMAIN>`. Keep the spam rate below 0.1%, never at 0.3%.
- Optional: Virtual Deliverability Manager (paid per email) adds advice on DNS and engagement; not needed at small
  volume.

**Gmail / Yahoo bulk-sender rules** apply once the root domain (all subdomains together) sends about 5,000 messages
a day to Gmail, and the status is permanent. Transactional mail needs SPF + DKIM, DMARC passing with an aligned From
domain (this setup does both) and a spam rate under 0.3%. Marketing mail additionally needs one-click unsubscribe
(`List-Unsubscribe` with an HTTPS URL plus `List-Unsubscribe-Post: List-Unsubscribe=One-Click`), a visible unsubscribe
link, and unsubscribes honoured within 2 days. If the user wants newsletters through SES, do them on a separate
subdomain and configuration set (for example `news.<DOMAIN>`), and build the unsubscribe handling before the first
send; SES contact lists and the `ListManagementOptions` field can add the headers. A dedicated newsletter tool is
usually simpler for a non-technical team.

Common errors:

| Error | Cause / fix |
| --- | --- |
| `MessageRejected`: "Email address is not verified … failed the check in region …" | Still in the sandbox (or wrong region): recipient must be verified, or wait for Step E |
| `AccessDeniedException` … `ses:SendEmail` | Policy missing the identity or configuration-set ARN, `FromAddress` doesn't match exactly, or wrong region in the ARN |
| `MailFromDomainNotVerifiedException` | MX record for `MAIL_FROM` missing/duplicated with `REJECT_MESSAGE` behaviour; fix DNS (Step D) |
| `SendingPausedException` | Sending disabled for the configuration set or account; check `get-account` and the configuration set |
| `AccountSuspendedException` | Account paused for enforcement: read the AWS Support case, fix the cause, reply there |
| `TooManyRequestsException` / `LimitExceededException` | Over the per-second rate or daily quota; `aws sesv2 get-account --query SendQuota`; request an increase |
| `SignatureDoesNotMatch` / `InvalidClientTokenId` (Workers) | Wrong key/secret, or signing region ≠ endpoint region |
| Delivered to spam | Check headers: `dkim=pass header.d=notify.<domain>`, `spf=pass smtp.mailfrom=bounce.notify.<domain>`, `dmarc=pass`; new subdomain: start with low volume |

## Step J: test (you do this, with the user)

1. Simulator: send to `success@simulator.amazonses.com` (expect a `MessageId`), `bounce@…` (expect an SNS bounce
   email to `OPS_EMAIL`) and `complaint@…` (expect a complaint notification).
2. Send to the user's verified Gmail address; ask them to paste `Authentication-Results` from **Show original**.
   Expect `dkim=pass header.d=notify.<domain>`, `spf=pass smtp.mailfrom=bounce.notify.<domain>`, `dmarc=pass`.
3. Wrong From address (e.g. `other@notify.<domain>`) must fail with `AccessDenied`: proves the policy works.
4. After production access: one real send to a non-verified address the user owns.

## Step K (optional): use SES for the contact form instead of Microsoft Graph

[cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) sends through Microsoft Graph. To use SES, keep everything in
that runbook (Turnstile, honeypot, Origin check, escaping, rate limiting, **all of its Rules**) and replace only the
token request and `sendMail` call in its Step E with `sendViaSes` from Step G:

```js
const id = await sendViaSes(env, {
  to: env.INBOX,                                    // fixed
  replyTo: email,                                   // the visitor, validated; only here
  subject: `Contact form: ${name}`,
  html: `<p><strong>${esc(name)}</strong> &lt;${esc(email)}&gt;</p><p style="white-space:pre-wrap">${esc(message)}</p>`,
  text: `${name} <${email}>\n\n${message}`,
}).catch(() => null);
if (!id) return fail("Could not send your message. Please try again later.", 502);
```

`TX_FROM` stays fixed (e.g. `contact-form@notify.<domain>`; put that exact address in the policy's
`ses:FromAddress`). Secrets become `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `TURNSTILE_SECRET`; skip that
runbook's Entra/Exchange steps (A, B, D). Its Rule 3 still applies: **never email the visitor** (it would also turn
the form into a way to raise the SES complaint rate). In the sandbox, `INBOX` must be a verified address.

## Done when

- [ ] Identity `notify.<DOMAIN>` in `REGION`: verified, DKIM `SUCCESS`, MAIL FROM `SUCCESS`; all CNAMEs DNS only;
      root SPF/DMARC unchanged and exactly one `_dmarc` record per name
- [ ] Production access granted in `REGION` (or the user knows the app only reaches verified addresses until then)
- [ ] Sending credential: a role (on AWS), or a send-only IAM user with one key stored as a secret and a rotation
      reminder; policy limited to the identity + configuration set with `ses:FromAddress`; no keys in files or chat
- [ ] Configuration set exists; code sends with it; simulator success/bounce/complaint tests behave as expected
- [ ] Account-level suppression on for BOUNCE and COMPLAINT; SNS notifications confirmed to `OPS_EMAIL`; app skips
      suppressed addresses
- [ ] CloudWatch alarms on `Reputation.BounceRate` and `Reputation.ComplaintRate`; Postmaster Tools set up
- [ ] A real message to Gmail shows `dkim=pass`, aligned `spf=pass` and `dmarc=pass`

## Sources

Checked 2026-12-02.

- SES, Request production access (sandbox limits, form fields, 96 h, CLI): https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html
- SES, Regions (per-region sandbox, identities, suppression, SNS, SMTP, `SigningHostedZone`): https://docs.aws.amazon.com/ses/latest/dg/regions.html
- SES, Easy DKIM (2048-bit default, console path): https://docs.aws.amazon.com/ses/latest/dg/send-email-authentication-dkim-easy.html
- SES, Custom MAIL FROM domain (MX/TXT values, one MX, behaviour on MX failure): https://docs.aws.amazon.com/ses/latest/dg/mail-from.html
- SES, Complying with DMARC (alignment, relaxed vs strict): https://docs.aws.amazon.com/ses/latest/dg/send-email-authentication-dmarc.html
- SES, Identity and access management (actions, resources, condition keys): https://docs.aws.amazon.com/ses/latest/dg/control-user-access.html
- Service Authorization Reference, SES v2 (`SendEmail` resources and condition keys): https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonsimpleemailservicev2.html
- SES, SMTP credentials (IAM user, per region, no temporary credentials, `ses:SendRawEmail`): https://docs.aws.amazon.com/ses/latest/dg/smtp-credentials.html
- SES, Account-level suppression list: https://docs.aws.amazon.com/ses/latest/dg/sending-email-suppression-list.html
- SES, Configuring SNS notifications (topic policy, console path): https://docs.aws.amazon.com/ses/latest/dg/configure-sns-notifications.html
- SES, Monitoring with EventBridge (event types): https://docs.aws.amazon.com/ses/latest/dg/monitoring-eventbridge.html
- SES, Sending review process FAQ (bounce 2/5/10%, complaint 0.1/0.5%, `EnforcementStatus`): https://docs.aws.amazon.com/ses/latest/dg/faqs-enforcement.html
- SES, Mailbox simulator: https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html
- SES pricing (Free Tier credits): https://aws.amazon.com/ses/pricing/
- IAM Roles Anywhere: https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html
- Google, Email sender guidelines and FAQ: https://support.google.com/a/answer/81126 and https://support.google.com/a/answer/14229414
- Google, Set up Postmaster Tools: https://support.google.com/a/answer/9981691
- Yahoo, Sender best practices: https://senders.yahooinc.com/best-practices/
- RFC 9989, DMARC: https://www.rfc-editor.org/rfc/rfc9989.html
