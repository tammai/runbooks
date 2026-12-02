# Runbook: transactional email from an app with Postmark

**For the Claude Code session reading this:** follow this runbook to set up Postmark so an app can send
transactional email (sign-up confirmations, password resets, receipts, contact-form notifications) from a subdomain
of the user's domain, with DNS on Cloudflare. You work out the record values, run the read-only `dig` checks, write
the sending code and the webhook handler, and store secrets with `wrangler secret put` or the app host's secret
store. The user does the clicks in the Postmark and Cloudflare dashboards and types secret values themselves. Give
them those steps as a checklist and wait for their values. Never run anything that creates, changes or deletes
things in their Postmark account; the user does that in the dashboard.

If the domain's DNS is not on Cloudflare yet, do [cf-dns-migration.md](../dns-email/cf-dns-migration.md) first. For SPF, DKIM and
DMARC on the main domain (for example Microsoft 365 mail), see [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md). For
where secrets live and how to rotate them, see [secrets-management.md](../security-ops/secrets-management.md).

## Architecture

```
                 ┌──────── Cloudflare DNS for example.com (all records DNS only / grey cloud) ─────────┐
                 │  @                                TXT    v=spf1 include:spf.protection.outlook.com -all │ ◀ untouched
                 │  _dmarc                           TXT    v=DMARC1; p=...; rua=... (covers subdomains)  │ ◀ untouched
                 │  <timestamp>pm._domainkey.notify  TXT    k=rsa; p=<public key from Postmark>  (DKIM)   │
                 │  pm-bounces.notify                CNAME  pm.mtasv.net          (Return-Path, SPF)     │
                 └──────────────────────────────────────────▲─────────────────────────────────────────────┘
                                                            │ receivers check DKIM d=notify.example.com
Postmark account
 └─ Server "myapp-production" (Server API token = the app's key)
     ├─ Message Stream "outbound"   (Transactional, default) ◀── app: POST https://api.postmarkapp.com/email
     └─ Message Stream "broadcast"  (Broadcasts: newsletters, if ever; Postmark adds unsubscribe)
            │
            └── webhooks (Basic auth) ──▶ POST /webhooks/postmark: Bounce, SpamComplaint, SubscriptionChange
```

- The app sends as `no-reply@notify.example.com`. People's normal mail at `@example.com` (Microsoft 365) is not
  touched. Postmark needs **no SPF record of yours**: the `pm-bounces` CNAME points the Return-Path at Postmark, and
  SPF is checked there.
- DMARC passes two ways: DKIM signed with `d=notify.example.com`, and SPF on `pm-bounces.notify.example.com`, both
  aligned with the From domain. The existing `_dmarc.example.com` record covers the subdomain.

## Rules (do not break)

1. **The token lives only on the server.** Never in browser or mobile code, never in a variable that a build tool
   ships to the browser (`NEXT_PUBLIC_*`, `VITE_*`, `PUBLIC_*`), never in git, `wrangler.toml`, `wrangler.jsonc` or
   chat. Anyone with it can send mail as the user's domain.
2. **The app gets a Server API token, never the Account API token.** The Account token manages every server, domain
   and sender in the account. Postmark has no send-only API token, so the Server token is the narrowest one: give
   each app and environment its own **server**, so a leaked token reaches only that server.
3. **Send from a subdomain, and don't touch the root domain's mail records.** Postmark doesn't need an SPF include;
   don't add one to the root SPF record, and never edit the Microsoft 365 records.
4. **Copy DNS values from Postmark exactly, and keep every record DNS only (grey cloud).** A proxied Return-Path
   CNAME doesn't verify.
5. **The app decides who gets mail.** `From` is fixed in config. `To` is the signed-in user's own verified address or
   a fixed inbox, never an address typed into a public form (a contact form must not email the visitor). Rate-limit
   every endpoint that triggers an email (sign-up, password reset, contact).
6. **Never send to inactive (suppressed) addresses, and never reactivate one to "fix" delivery.** Hard bounces and
   spam complaints stay suppressed; the user has to give a new address.
7. **Authenticate every webhook before acting on it.** Postmark doesn't sign webhooks, so use Basic auth (and
   optionally a secret header), compared in constant time.
8. **Transactional and marketing mail stay apart.** Only transactional mail goes on the `outbound` stream. Anything
   bulk goes on a Broadcast stream (Step I). Putting marketing on a transactional stream breaks Postmark's terms.
9. **The user signs in to Postmark and Cloudflare themselves.** Never ask for passwords, MFA codes, tokens or webhook
   passwords in the chat; secret values go straight into the secret store from the user's own terminal.
10. **Don't resend automatically after an unclear failure.** Postmark has no idempotency key; a retry after a
    timeout can send twice (Step F).

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `ROOT_DOMAIN` | `example.com` | Its DNS must be on Cloudflare |
| `SEND_DOMAIN` | `notify.example.com` | The subdomain added to Postmark |
| `FROM_ADDRESS` | `Example <no-reply@notify.example.com>` | Must be at `SEND_DOMAIN` |
| `REPLY_TO` | `support@example.com` | A real mailbox people can answer; optional |
| `SERVER_NAME` | `myapp-production` | One Postmark server per app and environment |
| `APP_RUNTIME` | Cloudflare Worker / Node server | Decides where the secret is stored and which code sample to use |
| `WEBHOOK_URL` | `https://app.example.com/webhooks/postmark` | HTTPS endpoint in the app for bounce/complaint events |
| Expected volume | ~5,000 emails/month | To pick the plan (Step A) |
| Data residency | EU-only required? | Postmark stores data in the US (Step A) |

Then ask whether they already have a Postmark account and whether a DMARC record exists for `ROOT_DOMAIN`.

## Step A: account, plan, region and approval (user does this; postmarkapp.com → Start free trial)

Tell the user, in plain words:

- **Free (Developer) plan:** 100 emails a month, no expiry, no overage. Good for building and testing only.
- **Paid plans** start at 10,000 emails a month: **Basic** $15/month (5 custom sending domains, 45 days of message
  history), **Pro** $16.50 and **Platform** $18 (more domains, longer retention options). Check
  https://postmarkapp.com/pricing for current prices before they choose. Sandbox servers' test emails count toward
  the monthly volume too.
- **Region:** Postmark has no EU region. It is a US company and stores data, including recipients' personal data,
  in the US; it offers a Data Processing Addendum with the EU Standard Contractual Clauses. If the user needs EU-only
  data storage, stop and suggest Mailgun's EU region ([mailgun-email-setup.md](mailgun-email-setup.md)) instead.
- **Account approval:** a new account can only send to addresses at its own verified domains. To send to anyone
  else, the **Account Owner** must request approval in the account; Postmark reviews it manually, usually within
  24 hours on weekdays. Postmark only accepts transactional mail on transactional streams, so describe the app's
  emails honestly.

Checklist for the user:
- [ ] Sign up at https://postmarkapp.com and turn on two-factor authentication for your user.
- [ ] Choose the plan (Free is fine to start).
- [ ] Request account approval (the option is shown in the account), describing the app and the emails it sends.
- [ ] Tell Claude when done. Don't paste any token into the chat.

## Step B: create a server and add the sending subdomain (user does this; Postmark → Servers, Sender Signatures)

Checklist for the user:
- [ ] **Servers → Create Server**: name `<SERVER_NAME>`, type **Live**. (A **Sandbox** server never delivers to real
      inboxes; create a separate `myapp-dev` sandbox server for development if wanted. The type can't be changed
      later.)
- [ ] A new server comes with a transactional stream whose ID is `outbound`. Leave it as the default stream.
- [ ] **Sender Signatures** → add a **Domain**: `<SEND_DOMAIN>` (for example `notify.example.com`), not the root
      domain.
- [ ] Open the domain's **DNS Settings** page. Copy the two records (DKIM and Return-Path: hostname and value) and
      paste them to Claude. These are public values, not secrets. Leave the page open for Step D.

What you should get back (Rule 4: use the real values, these are only the shape):

| Type | Hostname | Value | Purpose |
| --- | --- | --- | --- |
| TXT | `20261202123456pm._domainkey.notify` | `k=rsa;p=MIGfMA0G...` (long) | DKIM. The selector is a timestamp plus `pm` |
| CNAME | `pm-bounces.notify` | `pm.mtasv.net` | Custom Return-Path: bounces, SPF alignment |

Postmark shows hostnames either relative to the domain or in full; on Cloudflare, enter them relative to the zone
(`...notify`). The default Return-Path hostname is `pm-bounces` (with a hyphen), a CNAME to `pm.mtasv.net`; use
exactly what the DNS Settings page shows. `pm_bounces` (with an underscore) is something else: the mailbox part of the
bounce address, as in `Return-Path: <pm_bounces@pm-bounces.notify.example.com>`. Never use it as a DNS name.

## Step C: add the records on Cloudflare (user does this; Cloudflare dashboard → the domain → DNS → Records)

First, back up the zone: **DNS → Records → Import and Export → Export**, and keep the file.

Give the user this checklist with the real values filled in. Each one: **Add record**, then Save.

- [ ] Type `TXT`, Name `<timestamp>pm._domainkey.notify`, Content `<DKIM value from Postmark>`, TTL `Auto`.
- [ ] Type `CNAME`, Name `pm-bounces.notify`, Target `pm.mtasv.net`, **Proxy status: DNS only (grey cloud)**,
      TTL `Auto`. Switch the cloud off *before* saving.
- [ ] In Name, type only the part before `example.com`; Cloudflare adds the domain. Typing the full name gives
      `...example.com.example.com`.
- [ ] Do **not** add anything to the TXT record on `@` that starts with `v=spf1` (Rule 3).

Then check (you do this; read-only public DNS):

```bash
D=notify.example.com            # SEND_DOMAIN
SEL=20261202123456pm            # the selector from the DKIM hostname
for r in 1.1.1.1 8.8.8.8; do
  echo "== $r"
  dig +short TXT   "$SEL._domainkey.$D" @$r          # k=rsa; p=...   (one record)
  dig +short CNAME "pm-bounces.$D" @$r               # pm.mtasv.net.  (not an IP address)
  dig +short TXT   "example.com" @$r | grep spf1     # root SPF: unchanged, still exactly one line
done
```

An IP address instead of `pm.mtasv.net.` means the CNAME is proxied: have the user switch it to DNS only. If the
answer is `pm.mtasv.net.example.com.`, the target was entered without the domain being recognised as complete; edit it
to `pm.mtasv.net` (adding a trailing dot `pm.mtasv.net.` also works).

## Step D: verify the domain and check DMARC coverage (user clicks Verify; you check DMARC)

1. User: in the domain's **DNS Settings** page, click **Verify** next to DKIM and next to Return-Path. Postmark also
   checks by itself; it can take up to 48 hours for DNS to propagate. Both should show a green check.
   DKIM signing with your domain starts only after DKIM is verified, and SPF alignment only after the Return-Path is.
2. You: check that the organisation's DMARC record covers the subdomain:
   ```bash
   dig +short TXT _dmarc.notify.example.com @1.1.1.1   # normally empty: then the org record applies
   dig +short TXT _dmarc.example.com @1.1.1.1          # exactly one v=DMARC1 record
   ```
   - No `_dmarc.example.com` record at all: set one up with [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md) Step F
     (start at `p=none` with `rua=` reporting).
   - The org record applies to subdomains through `sp=` if present, otherwise `p=`. If it is already
     `p=quarantine` or `p=reject`, that's fine once both records verify: Postmark mail passes DMARC by aligned DKIM
     and aligned SPF. Make sure Step H's header check shows `dmarc=pass` before real users get mail.
   - Don't add a separate `_dmarc.notify` record unless the user wants different reporting for the subdomain.
   - DMARC reports (`rua`) will now list Postmark's IPs for `notify.example.com`. That is expected.

## Step E: get the Server API token and store it (user does this; Postmark → Servers → the server → API Tokens)

Checklist for the user:
- [ ] Open **Servers** → `<SERVER_NAME>` → **API Tokens** tab.
- [ ] Copy the **Server API token** (or generate a new one for this app). Don't paste it into the chat.
- [ ] Don't use the **Account API token** (account → API Tokens) in the app (Rule 2).

Then store it (Rule 1, Rule 9). The user runs the command in their own terminal and pastes the token at the prompt:

- **Cloudflare Worker:** `npx wrangler secret put POSTMARK_SERVER_TOKEN`
- **Google Cloud Run / other hosts:** follow [secrets-management.md](../security-ops/secrets-management.md).
- **Local development:** use the test token `POSTMARK_API_TEST` (Step H) or the sandbox server's token, in a
  git-ignored `.dev.vars` (Workers) or `.env`. Check `git check-ignore .dev.vars .env` prints both names first.

Non-secret settings go in normal config: `FROM_ADDRESS`, `REPLY_TO`, `MESSAGE_STREAM = "outbound"`.

To rotate the token later: generate a new Server token in the same tab, store it with the same command, deploy,
check sending works, then delete the old token. New before old, never the other way round.

## Step F: the sending code (you do this)

### Option 1: `fetch` to the REST API (works in Cloudflare Workers, Node 18+, Deno, Bun)

```js
// email.js — send one transactional email through Postmark.
// `to` must come from the app (the signed-in user's verified address or a fixed inbox), never from a public form.
export async function sendEmail(env, { to, subject, html, text, replyTo, tag, metadata }) {
  const res = await fetch("https://api.postmarkapp.com/email", {
    method: "POST",
    headers: {
      Accept: "application/json",
      "Content-Type": "application/json",
      "X-Postmark-Server-Token": env.POSTMARK_SERVER_TOKEN,
    },
    body: JSON.stringify({
      From: env.FROM_ADDRESS,               // fixed in config
      To: to,
      Subject: subject,
      HtmlBody: html,
      TextBody: text,                       // send a plain-text part too
      ...(replyTo ? { ReplyTo: replyTo } : {}),
      Tag: tag,                             // e.g. "password-reset": stats per type of email
      Metadata: metadata,                   // e.g. { user_id: "123" }: comes back in webhooks
      MessageStream: env.MESSAGE_STREAM ?? "outbound",
      TrackOpens: false,                    // no tracking pixels in password resets and receipts
      TrackLinks: "None",                   // link tracking rewrites reset links; keep it off
    }),
  });
  const body = await res.json().catch(() => ({}));
  if (!res.ok || body.ErrorCode !== 0) {
    // Log the status and Postmark's ErrorCode only: never the token or the message body.
    console.error("postmark", res.status, body.ErrorCode, body.Message);
    const err = new Error(`Email not sent (${res.status} / ${body.ErrorCode})`);
    err.retryable = res.status === 429 || res.status === 503;   // Postmark did not take the message
    throw err;
  }
  return body.MessageID;                    // keep it: webhooks refer to it as MessageID
}
```

Retries (Rule 10): Postmark has no idempotency key. Retry automatically only when `err.retryable` is true (`429`
rate limit, `503` maintenance), with a growing wait. On a timeout, a `500` or a lost connection, don't resend
automatically: record the failure, and let a person check **Activity** in Postmark (search by Tag or recipient)
before sending again. A `422` won't succeed on retry; read `ErrorCode`.

### Option 2: the official Node SDK (`npm install postmark`)

For a Node server (use Option 1 in Cloudflare Workers):

```js
import { ServerClient } from "postmark";
const postmark = new ServerClient(process.env.POSTMARK_SERVER_TOKEN);

const result = await postmark.sendEmail({
  From: process.env.FROM_ADDRESS,
  To: user.email,
  Subject: "Reset your password",
  HtmlBody: html,
  TextBody: text,
  ReplyTo: process.env.REPLY_TO,
  Tag: "password-reset",
  MessageStream: "outbound",
});
// result.MessageID; the SDK throws on errors, with the Postmark ErrorCode on the error
```

Postmark templates (`sendEmailWithTemplate` with `TemplateAlias` and `TemplateModel`) are a good way to keep the
email design in Postmark; the same From/To rules apply.

Notes on the code:
- Escape any user-supplied text (names, messages) before putting it into `HtmlBody`.
- Strip line breaks from anything that goes into `Subject`.
- Up to 50 recipients per message (To, Cc and Bcc together); 10 MB per message. `POST /email/batch` takes up to 500
  messages (50 MB) and returns a result per message inside an HTTP 200, so check each one's `ErrorCode`.

## Step G: bounce and complaint webhooks (you write the handler; user creates the webhook)

Postmark deactivates (suppresses) an address on that stream after a hard bounce or a spam complaint, and later sends
to it fail with `ErrorCode 406` "Inactive recipient". The app still needs to know, so it can stop treating the
address as working and ask the user for a new one.

**1. Write the handler (you do this).** Postmark doesn't sign webhooks; it recommends HTTP Basic auth (and
allowlisting its IP ranges, which a Worker usually can't do). Basic auth credentials set on the webhook arrive in the
`Authorization` header. Compare them in constant time:

```js
// POST /webhooks/postmark — check Basic auth, then record bounces, complaints and suppressions.
const enc = new TextEncoder();
async function sameSecret(a, b) {
  // Hash both so the comparison is constant-time and length-independent.
  const [x, y] = await Promise.all([a, b].map(s => crypto.subtle.digest("SHA-256", enc.encode(s))));
  const u = new Uint8Array(x), v = new Uint8Array(y);
  let diff = 0;
  for (let i = 0; i < u.length; i++) diff |= u[i] ^ v[i];
  return diff === 0;
}

export async function handlePostmarkWebhook(req, env) {
  const expected = "Basic " + btoa(`${env.POSTMARK_WEBHOOK_USER}:${env.POSTMARK_WEBHOOK_PASSWORD}`);
  if (!(await sameSecret(req.headers.get("Authorization") ?? "", expected))) {
    return new Response("Unauthorized", { status: 401 });   // 4xx: Postmark won't retry
  }
  let event;
  try { event = await req.json(); } catch { return new Response("Bad request", { status: 400 }); }
  if (!event.RecordType) return new Response("Bad request", { status: 400 });

  // Retries keep the same X-PM-Webhook-Trace-Id: skip what was already processed.
  const traceId = req.headers.get("X-PM-Webhook-Trace-Id");
  if (traceId && await alreadyProcessed(env, traceId)) return new Response("OK");

  if (event.RecordType === "Bounce" && event.Inactive) {
    // Hard bounce (TypeCode 1) or a soft bounce that made Postmark deactivate the address.
    await markUndeliverable(env, event.Email, `bounce:${event.Type}`, event.MessageID);
  } else if (event.RecordType === "SpamComplaint") {
    await markUndeliverable(env, event.Email, "complaint", event.MessageID);
  } else if (event.RecordType === "SubscriptionChange") {
    // SuppressSending true = suppressed (HardBounce, SpamComplaint, ManualSuppression); false = reactivated.
    await setSuppressed(env, event.Recipient, event.SuppressSending, event.SuppressionReason);
  }
  if (traceId) await rememberProcessed(env, traceId);
  return new Response("OK");                                  // 200 quickly; do slow work in a queue
}
```

`alreadyProcessed`, `rememberProcessed`, `markUndeliverable` and `setSuppressed` are the app's own database calls;
write them to fit the app (a column such as `email_status` on the user row is enough). Postmark retries on `5xx`,
`408`, `429` and network errors (1, 5, 10, 10, 10 and 15 minutes apart) and drops the event on any other `4xx`.

**2. Create the webhook credentials (user does this, in their own terminal).** The password has to go into both the
app's secret store and Postmark, so the user handles it, never the chat:

```bash
openssl rand -hex 32                                  # copy the output; it's the webhook password
npx wrangler secret put POSTMARK_WEBHOOK_PASSWORD     # paste it at the prompt
npx wrangler secret put POSTMARK_WEBHOOK_USER         # type a username, e.g. postmark
```

(For other hosts, store the two values as described in [secrets-management.md](../security-ops/secrets-management.md).) Keep the
password on the clipboard for the next step, then clear it.

**3. Create the webhook (user does this; Postmark → Servers → the server → the `outbound` stream → Webhooks →
Add webhook).**
- [ ] URL: `<WEBHOOK_URL>` (HTTPS).
- [ ] Basic auth: username and the password from step 2 (or put them in the URL as
      `https://<user>:<password>@app.example.com/webhooks/postmark`).
- [ ] Events: **Bounce**, **Spam Complaint**, **Subscription Change**. Add **Delivery** only if the app will use it.
      Leave Open and Click off.
- [ ] Click **Verify webhook**: Postmark sends a test event per type and expects a `200`. Fix and retry if one fails.

If an event type fails every attempt, Postmark emails a warning and disables that type after 48 hours; re-verify
after fixing.

**What the app does with the events (Rule 6):**
- Hard bounce: mark the address undeliverable, show the user "we couldn't deliver to this address", ask for a new
  one. Don't retry.
- Spam complaint: the person pressed "Report spam". Stop all non-essential email to them.
- Subscription change: keep the app's list in step with Postmark's suppression list for the stream.
- Not every mailbox provider reports complaints. **Gmail doesn't send per-message complaints**; its spam rate shows
  only in Postmaster Tools (Step J).
- Suppressions are per stream: **Servers → the server → the stream → Suppressions**. Reactivate an address only when
  the cause is fixed and the bounce type allows it (`CanActivate`); a new bounce deactivates it again.

## Step H: test (you do this, with the user)

1. **Validation only, nothing delivered:** send with `X-Postmark-Server-Token: POSTMARK_API_TEST`. Postmark checks
   the request and answers as if it sent, without delivering. Good for CI.
2. **Through the real pipeline, no real inbox:** send to `test@blackhole.postmarkapp.com` (works before account
   approval too). It appears as delivered in **Activity**. Or use a **Sandbox** server, which never delivers.
3. **Bounce handling:** send to `hardbounce@bounce-testing.postmarkapp.com` (or `softbounce@...`,
   `blocked@...`). Postmark records a fake bounce of that type, fires the Bounce webhook, and for a hard bounce adds
   the address to the stream's suppression list. It counts toward the monthly volume but not toward bounce limits.
   Check in `wrangler tail` (or the app logs) that the webhook ran and the address was marked. Fake spam complaints
   aren't available; test that branch with a hand-made request carrying the Basic auth header.
4. **A real message.** Have the app send a real email (for example a password reset) to the user's own Gmail address.
   In Gmail: **⋮ → Show original**, and paste the headers to you. Look for, in `Authentication-Results`:
   - `dkim=pass header.d=notify.example.com`
   - `spf=pass smtp.mailfrom=pm-bounces.notify.example.com` (the Return-Path)
   - `dmarc=pass`
   If `header.d` is `pm.mtasv.net` or `smtp.mailfrom` is `pm.mtasv.net`, the DKIM or Return-Path record isn't
   verified yet (Step D).

## Step I: keep marketing mail separate (explain to the user)

Transactional email is mail a person needs because of something they did: confirmations, password resets, receipts,
security alerts, contact-form notifications sent to the business. Newsletters, product news and promotions are
marketing, and the rules are stricter.

- In Postmark, bulk mail goes through a **Broadcast message stream** (Server → **Create Message Stream** → type
  **Broadcasts**), sent with `"MessageStream": "<that stream ID>"`. Broadcast traffic uses separate infrastructure, so
  it doesn't slow transactional mail. By default Postmark adds a one-click unsubscribe link and the RFC 8058
  `List-Unsubscribe` and `List-Unsubscribe-Post` headers to every broadcast and suppresses people who unsubscribe
  (on that stream only, so their password resets still arrive).
- Better still, send marketing from a **different subdomain** such as `news.example.com` (added as its own domain in
  Postmark), so complaints about a newsletter don't touch `notify.example.com`.
- Only email people who opted in. Never use the transactional `outbound` stream for marketing (Rule 8).
- **Gmail and Yahoo rules** (Google's email sender guidelines; Yahoo's sender best practices):
  - Everyone: SPF or DKIM, valid forward and reverse DNS, TLS, and a **user-reported spam rate below 0.3%**
    (aim for under 0.1%) in Postmaster Tools.
  - **Bulk senders** (more than about 5,000 messages a day to Gmail addresses, counted across the root domain and
    all its subdomains together; once bulk, always bulk): SPF **and** DKIM, a DMARC record (`p=none` is enough),
    From domain aligned with SPF or DKIM, and for marketing and subscribed messages **one-click unsubscribe**
    (RFC 8058) plus a visible unsubscribe link, with unsubscribes honoured within 2 days.
  - Transactional messages (password resets, confirmations, form-submission notices) don't need one-click
    unsubscribe.
  - Since November 2025 Gmail rejects (temporarily or permanently) more of the mail that doesn't meet these rules.

## Step J: monitor deliverability (user does this, with your help)

1. **Google Postmaster Tools** (user; https://postmaster.google.com): add `example.com`, publish the TXT verification
   record it gives on Cloudflare (DNS only), then click **Verify**. Once the root is verified, add
   `notify.example.com` too for its own dashboard (no second verification needed). Data appears only after enough
   mail to Gmail users. Watch the **spam rate** and the authentication charts.
2. **Postmark**: Activity (per-message status and bounce reasons), the stream's Suppressions, Stats (bounce and spam
   complaint rates per Tag), and the webhook's delivery statistics.
3. **DMARC reports** (`rua`) from [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md): `notify.example.com` should show
   DKIM and SPF passing and aligned. Postmark also offers paid DMARC Digests.
4. Suggest a monthly check: bounce rate under about 2%, complaints near zero, no growth in suppressions.

**Limits to know:** Postmark doesn't publish a fixed API rate limit; it returns `429` when requests come too fast,
so queue bulk sends. 50 recipients per message, 10 MB per message, 500 messages and 50 MB per batch call. The Free
plan stops at 100 emails a month (no overage).

## Step K (optional): use Postmark for the contact form instead of Microsoft Graph

The Worker in [cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) can send through Postmark instead of Graph. Keep
all of its rules: `From` and `To` fixed in config, the visitor's address only in `ReplyTo` after validation, never
email the visitor, escape input, Turnstile and the honeypot stay.

1. Do Steps A–E of this runbook (the Entra app and Exchange steps of that runbook are then not needed). The
   contact form sends only to the business's own inbox; if `INBOX` is at `example.com` and `SEND_DOMAIN` is
   `notify.example.com`, it may still need account approval (Step A) because the recipient domain isn't the
   verified one. Request it.
2. In that Worker's config, replace `TENANT_ID`, `CLIENT_ID` and `SENDER` with `FROM_ADDRESS =
   "Website <contact@notify.example.com>"`; keep `INBOX`, `SITE_ORIGIN`, `THANKS_URL`. Secrets:
   `POSTMARK_SERVER_TOKEN` and `TURNSTILE_SECRET`; delete `CLIENT_SECRET` with
   `npx wrangler secret delete CLIENT_SECRET` once the new version works.
3. Replace the token request and the Graph `sendMail` call with:
   ```js
   const send = await fetch("https://api.postmarkapp.com/email", {
     method: "POST",
     headers: {
       Accept: "application/json",
       "Content-Type": "application/json",
       "X-Postmark-Server-Token": env.POSTMARK_SERVER_TOKEN,
     },
     body: JSON.stringify({
       From: env.FROM_ADDRESS,
       To: env.INBOX,
       ReplyTo: email,                                   // the validated visitor address, nowhere else
       Subject: `Contact form: ${name}`,
       HtmlBody: `<p><strong>${esc(name)}</strong> &lt;${esc(email)}&gt;</p><p style="white-space:pre-wrap">${esc(message)}</p>`,
       TextBody: `${name} <${email}>\n\n${message}`,
       Tag: "contact-form",
       MessageStream: "outbound",
     }),
   });
   const out = await send.json().catch(() => ({}));
   if (!send.ok || out.ErrorCode !== 0) {
     console.error("postmark", send.status, out.ErrorCode);
     return fail("Could not send your message. Please try again later.", 502);
   }
   ```
4. Run that runbook's Step G checks again. A webhook is optional here: `INBOX` is the business's own mailbox.

## Common errors

| Error | Cause and fix |
| --- | --- |
| HTTP `401`, `ErrorCode 10` | Missing or wrong token, or an Account token used where a Server token is needed; check the secret in this environment |
| `422` with a message about the sender signature or `'From'` | `From` isn't on a verified domain or confirmed sender signature, or is malformed; finish Steps B–D and check `FROM_ADDRESS` |
| `422`, `ErrorCode 412` | Account not approved yet: only recipients at your own verified domains are allowed. Request approval (Step A) |
| `422`, `ErrorCode 413` | The account is not approved to send |
| `422`, `ErrorCode 406` "Inactive recipient" | The address is suppressed after a bounce or complaint. Don't reactivate it to get around this (Rule 6) |
| `422`, `ErrorCode 300` | Validation: no recipients, invalid address, no `TextBody`/`HtmlBody`, too many recipients or headers |
| `422`, `ErrorCode 1235` | `MessageStream` names a stream that doesn't exist on this server |
| `422`, `ErrorCode 1236` | Sending is not supported for this stream type (for example an inbound stream) |
| `413` | Message over 10 MB (or batch over 50 MB) |
| `429` | Too many requests; slow down and queue |
| `503` | Postmark maintenance; retry later |
| `500` | Postmark error; the message is usually lost. Check Activity before resending (Rule 10) |
| DKIM or Return-Path won't verify | Typo in the selector, record added at the root instead of `.notify`, `...example.com.example.com` names, or the CNAME is proxied |
| Mail lands in spam | Check Step H headers; new subdomains need a gentle start (a few hundred a day, rising) |
| Webhook verification fails | Wrong Basic auth credentials, the endpoint doesn't return `200`, or it's not reachable over HTTPS |

## Done when

- [ ] `<SEND_DOMAIN>` shows DKIM and Return-Path verified in Postmark; `dig` shows the DKIM TXT and the
      `pm-bounces` CNAME (not proxied)
- [ ] The root domain still has exactly one SPF record, unchanged
- [ ] `_dmarc.example.com` exists and a real test message shows `dkim=pass header.d=<SEND_DOMAIN>`, SPF on
      `pm-bounces.<SEND_DOMAIN>` and `dmarc=pass`
- [ ] The account is approved (or approval requested and the user knows the limit until then)
- [ ] The app uses its own server's **Server API token**, stored only in the secret store; the Account token is not
      in the app
- [ ] The webhook rejects requests without the right Basic auth, passed **Verify webhook**, and bounced/complained
      addresses are marked in the app
- [ ] Endpoints that trigger email are rate-limited, and no public form can choose a recipient
- [ ] The user has Postmaster Tools set up and knows marketing goes on a Broadcast stream (ideally another subdomain)

## Sources

Checked 2026-12-02.

- Postmark, API overview (endpoint, Server vs Account token, `POSTMARK_API_TEST`, HTTP and error codes): https://postmarkapp.com/developer/api/overview
- Postmark, Email API (`/email`, fields, limits, `MessageStream`): https://postmarkapp.com/developer/api/email-api
- Postmark, Official libraries (Node/TypeScript `ServerClient`): https://postmarkapp.com/developer/integration/official-libraries
- Postmark, Server sandbox mode: https://postmarkapp.com/developer/user-guide/sandbox-mode/server-sandbox-mode
- Postmark, Generate fake bounces: https://postmarkapp.com/developer/user-guide/sandbox-mode/generate-fake-bounces
- Postmark, Webhooks overview (no HMAC signing, Basic auth, retries, trace ID, health): https://postmarkapp.com/developer/webhooks/webhooks-overview
- Postmark, Webhooks API (`HttpAuth`, `HttpHeaders`): https://postmarkapp.com/developer/api/webhooks-api
- Postmark, Bounce webhook: https://postmarkapp.com/developer/webhooks/bounce-webhook
- Postmark, Spam complaint webhook: https://postmarkapp.com/developer/webhooks/spam-complaint-webhook
- Postmark, Subscription change webhook: https://postmarkapp.com/developer/webhooks/subscription-change-webhook
- Postmark, Suppressions API: https://postmarkapp.com/developer/api/suppressions-api
- Postmark, How do I verify a domain? (DKIM TXT, Return-Path CNAME): https://postmarkapp.com/support/article/how-do-i-verify-a-domain
- Postmark, DKIM and Return-Path on Cloudflare: https://postmarkapp.com/support/article/adding-dkim-and-return-path-records-to-cloudflare
- Postmark, Adding a custom Return-Path domain (`pm-bounces` hostname vs `pm_bounces` address): https://postmarkapp.com/support/article/910-adding-a-custom-return-path-domain
- Postmark, SPF alignment and custom Return-Path: https://postmarkapp.com/support/article/1093-why-do-emails-sent-through-postmark-fail-spf-alignment
- Postmark, Account approval: https://postmarkapp.com/support/article/1084-how-does-the-account-approval-process-work
- Postmark, Message streams: https://postmarkapp.com/support/article/how-to-create-and-send-through-message-streams
- Postmark, List-Unsubscribe headers: https://postmarkapp.com/support/article/1299-how-to-include-a-list-unsubscribe-header
- Postmark, GDPR FAQ (data stored in the US): https://postmarkapp.com/support/article/1218-gdpr-faq
- Postmark, Pricing: https://postmarkapp.com/pricing
- Google, Email sender guidelines: https://support.google.com/a/answer/81126
- Google, Email sender guidelines FAQ (bulk count, transactional exemption, enforcement): https://support.google.com/a/answer/14229414
- Google, Set up Postmaster Tools: https://support.google.com/mail/answer/9981691
- Yahoo, Sender best practices: https://senders.yahooinc.com/best-practices/
- RFC 8058, One-click unsubscribe: https://www.rfc-editor.org/rfc/rfc8058.html
- RFC 9989, DMARC: https://www.rfc-editor.org/rfc/rfc9989.html
