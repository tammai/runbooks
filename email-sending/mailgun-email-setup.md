# Runbook: transactional email from an app with Mailgun

**For the Claude Code session reading this:** follow this runbook to set up Mailgun so an app can send transactional
email (sign-up confirmations, password resets, receipts, contact-form notifications) from a subdomain of the user's
domain, with DNS on Cloudflare. You work out the record values, run the read-only `dig` checks, write the sending
code and the webhook handler, and store secrets with `wrangler secret put` or the app host's secret store. The user
does the clicks in the Mailgun and Cloudflare dashboards and types secret values themselves. Give them those steps
as a checklist and wait for their values. Never run anything that creates, changes or deletes things in their
Mailgun account; the user does that in the dashboard.

If the domain's DNS is not on Cloudflare yet, do [cf-dns-migration.md](../dns-email/cf-dns-migration.md) first. For SPF, DKIM and
DMARC on the main domain (for example Microsoft 365 mail), see [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md). For
where secrets live and how to rotate them, see [secrets-management.md](../security-ops/secrets-management.md).

## Architecture

```
                 ┌──────── Cloudflare DNS for example.com (all records DNS only / grey cloud) ─────────┐
                 │  @                    TXT    v=spf1 include:spf.protection.outlook.com -all  │ ◀ untouched
                 │  _dmarc               TXT    v=DMARC1; p=...; rua=...  (covers subdomains)   │ ◀ untouched
                 │  mg                   TXT    v=spf1 include:mailgun.org ~all  (SPF)          │
                 │  <selector>._domainkey.mg  TXT k=rsa; p=...  (DKIM)                          │
                 │    or: pdk1/pdk2._domainkey.mg  CNAME  ...dkim1.mailgun.com (auto rotation)  │
                 │  mg                   MX     10 mxa.mailgun.org / 10 mxb.mailgun.org         │
                 │  email.mg             CNAME  mailgun.org  (tracking; eu.mailgun.org in EU)   │
                 └─────────────────────────────────▲──────────────────────────────────────────┘
                                                   │ receivers check DKIM d=mg.example.com
app server / Worker (holds the domain sending key)
   ──POST https://api.eu.mailgun.net/v3/mg.example.com/messages──▶ Mailgun (EU) ──▶ Gmail / Outlook / ...
       ▲                                                              │
       └──── POST /webhooks/mailgun (HMAC-signed) ◀───────────────────┘  permanent_fail / complained / unsubscribed
```

- The app sends as `no-reply@mg.example.com`. People's normal mail at `@example.com` (Microsoft 365) is not
  touched: Mailgun's SPF record is on `mg.example.com`, which has its own SPF record and its own 10-lookup budget.
- DMARC passes because DKIM is signed with `d=mg.example.com` and the bounce address (SPF) is at `mg.example.com`,
  both aligned with the From domain. The existing `_dmarc.example.com` record covers the subdomain.

## Rules (do not break)

1. **The key lives only on the server.** Never in browser or mobile code, never in a variable that a build tool ships
   to the browser (`NEXT_PUBLIC_*`, `VITE_*`, `PUBLIC_*`), never in git, `wrangler.toml`, `wrangler.jsonc` or chat.
   Anyone with it can send mail as the user's domain.
2. **The app gets a Domain Sending Key, never an account API key.** An account API key can do everything in the
   account (every domain, webhooks, suppressions, keys). A sending key can only send, and only for its one domain.
3. **Send from a subdomain, and don't touch the root domain's mail records.** Never add `include:mailgun.org` to the
   root SPF record, never add a second SPF record, never edit the Microsoft 365 records, and never put Mailgun's MX
   records on the root domain (that would send all company mail to Mailgun).
4. **Copy DNS values from Mailgun exactly, and keep every record DNS only (grey cloud).** A proxied DKIM or tracking
   CNAME breaks verification and tracking.
5. **The app decides who gets mail.** `from` is fixed in config. `to` is the signed-in user's own verified address or
   a fixed inbox, never an address typed into a public form (a contact form must not email the visitor). Rate-limit
   every endpoint that triggers an email (sign-up, password reset, contact).
6. **Never send to suppressed addresses, and never delete a suppression to "fix" delivery.** Bounces, complaints and
   unsubscribes stay suppressed; the user has to give a new address.
7. **Verify every webhook signature (HMAC with the webhook signing key) before acting on it.**
8. **Transactional and marketing mail stay apart.** Marketing goes from a different Mailgun domain (for example
   `news.example.com`) with consent and one-click unsubscribe (Step I).
9. **The user signs in to Mailgun and Cloudflare themselves.** Never ask for passwords, MFA codes, API keys or the
   webhook signing key in the chat; secret values go straight into the secret store from the user's own terminal.
10. **Don't resend automatically after an unclear failure.** Mailgun has no idempotency key; a retry after a timeout
    can send twice (Step F).

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `ROOT_DOMAIN` | `example.com` | Its DNS must be on Cloudflare |
| `SEND_DOMAIN` | `mg.example.com` | The subdomain added to Mailgun (Mailgun's usual suggestion is `mg.`) |
| `FROM_ADDRESS` | `Example <no-reply@mg.example.com>` | Must be at `SEND_DOMAIN` |
| `REPLY_TO` | `support@example.com` | A real mailbox people can answer; optional |
| `REGION` | EU | US or EU (AU is contract-only). Decides the API host and where message data is kept |
| `APP_RUNTIME` | Cloudflare Worker / Node server | Decides where the secret is stored and which code sample to use |
| `WEBHOOK_URL` | `https://app.example.com/webhooks/mailgun` | HTTPS endpoint (trusted CA certificate) for bounce/complaint events |
| Expected volume | ~2,000 emails/month | To pick the plan (Step A) |

Then ask whether they already have a Mailgun account and whether a DMARC record exists for `ROOT_DOMAIN`.

## Step A: account, plan and region (user does this; mailgun.com → Sign up)

Tell the user, in plain words:

- **Free plan:** 100 emails **a day**, 1 custom sending domain, 1 API key, 1 day of logs. Enough to build and test.
- **Basic:** $15/month for 10,000 emails. **Foundation:** $35/month for 50,000 (first month free). Check
  https://www.mailgun.com/pricing/ for current prices before they choose.
- **Region:** Mailgun has US and EU regions on one account. **Message content, logs, suppressions and webhooks stay
  in the region** of the domain; only account data (users, billing, API keys) is global. For EU users, pick EU.
  The region is chosen per domain when it's added, and decides the API host:
  - US: `https://api.mailgun.net`   · EU: `https://api.eu.mailgun.net`
- Every account also gets a **sandbox domain** (`sandbox<id>.mailgun.org`) that can only send to up to 5 authorized
  recipients. It's for a first test, not for real users. Unverified domains are limited to 300 emails a day.

Checklist for the user:
- [ ] Sign up at https://www.mailgun.com and turn on two-factor authentication for your user.
- [ ] Choose the plan (Free is fine to start).
- [ ] Tell Claude when done. Don't paste any key into the chat.

## Step B: add the sending subdomain (user does this; Mailgun → Send → Sending → Domains → Add new domain)

Checklist for the user:
- [ ] Mailgun Control Panel → **Send** → **Sending** → **Domains** → **Add new domain**.
- [ ] Domain name: `<SEND_DOMAIN>` (for example `mg.example.com`), not the root domain.
- [ ] Domain region: `<REGION>`.
- [ ] IP assignment: leave the default (shared IPs) unless they've bought a dedicated IP.
- [ ] DKIM: if offered, turn on **Automatic Sender Security** (Mailgun then rotates the DKIM key itself, using two
      CNAME records) and choose a **2048-bit** key.
- [ ] Click **Add Domain**. Mailgun may also send an email asking to confirm; answer it.
- [ ] Open the domain's **DNS records** page (Domain settings → DNS records). Copy every record shown (type, name,
      value, priority) and paste it to Claude. These are public values, not secrets.

What you should get back (Rule 4: use the real values, these are only the shape):

| Type | Name (relative to the zone) | Value | Purpose |
| --- | --- | --- | --- |
| TXT | `mg` | `v=spf1 include:mailgun.org ~all` | SPF for the subdomain |
| TXT | `<selector>._domainkey.mg` | `k=rsa; p=MIIBIjAN...` (long) | DKIM, if a TXT key was chosen |
| CNAME | `pdk1._domainkey.mg` and `pdk2._domainkey.mg` | `pdk1._domainkey.<id>.dkim1.mailgun.com` etc. | DKIM with Automatic Sender Security, instead of the TXT |
| MX | `mg` | `mxa.mailgun.org` and `mxb.mailgun.org`, priority `10` (EU: `mxa.eu.mailgun.org`, `mxb.eu.mailgun.org`) | Receiving and bounce routing for the subdomain |
| CNAME | `email.mg` | `mailgun.org` (EU: `eu.mailgun.org`) | Open/click/unsubscribe tracking |

Check the values before Step C: names end in `.mg` (the subdomain), and the MX and tracking values match the region.

## Step C: add the records on Cloudflare (user does this; Cloudflare dashboard → the domain → DNS → Records)

First, back up the zone: **DNS → Records → Import and Export → Export**, and keep the file.

Give the user this checklist with the real values filled in. Each one: **Add record**, then Save.

- [ ] Type `TXT`, Name `mg`, Content `v=spf1 include:mailgun.org ~all`, TTL `Auto`. (If `mg` already has a
      `v=spf1` record, edit it instead of adding a second one.)
- [ ] DKIM, TXT form: Type `TXT`, Name `<selector>._domainkey.mg`, Content `<the full value from Mailgun>`, TTL
      `Auto`. Paste the whole value in one piece; Cloudflare handles long values itself.
- [ ] DKIM, CNAME form instead: Type `CNAME`, Name `pdk1._domainkey.mg`, Target `<from Mailgun>`, **Proxy status: DNS
      only (grey cloud)**. Same for `pdk2._domainkey.mg`.
- [ ] Type `MX`, Name `mg`, Mail server `mxa.mailgun.org` (EU: `mxa.eu.mailgun.org`), Priority `10`. Again for
      `mxb...`.
- [ ] Type `CNAME`, Name `email.mg`, Target `mailgun.org` (EU: `eu.mailgun.org`), **DNS only (grey cloud)**.
- [ ] In Name, type only the part before `example.com`; Cloudflare adds the domain. Typing the full name gives
      `...example.com.example.com`.
- [ ] Do **not** change the TXT record on `@` that starts with `v=spf1`, or the MX records on `@` (Rule 3).

Then check (you do this; read-only public DNS):

```bash
D=mg.example.com                 # SEND_DOMAIN
SEL=pdk1                         # or the TXT selector Mailgun showed
for r in 1.1.1.1 8.8.8.8; do
  echo "== $r"
  dig +short TXT   "$D" @$r | grep spf1          # exactly ONE: v=spf1 include:mailgun.org ~all
  dig +short TXT   "$SEL._domainkey.$D" @$r      # k=rsa; p=...   (follows the CNAME if there is one)
  dig +short CNAME "$SEL._domainkey.$D" @$r      # CNAME form: ...dkim1.mailgun.com. (not an IP)
  dig +short MX    "$D" @$r                      # 10 mxa... and 10 mxb...
  dig +short CNAME "email.$D" @$r                # mailgun.org. or eu.mailgun.org.
  dig +short TXT   "example.com" @$r | grep spf1 # root SPF: unchanged, still exactly one line
  dig +short MX    "example.com" @$r             # root MX: still Microsoft 365
done
```

An IP address where a CNAME target should be means the record is proxied: have the user switch it to DNS only.

## Step D: verify the domain and check DMARC coverage (user clicks Verify; you check DMARC)

1. User: the domain's **DNS records** page → **Verify DNS settings**. Mailgun also checks by itself; DNS can take
   24–48 hours to propagate fully. The domain should show a green **Verified** badge. If several DKIM keys are listed
   and one is unverified, that's fine as long as the key the domain signs with is verified.
2. You: check that the organisation's DMARC record covers the subdomain:
   ```bash
   dig +short TXT _dmarc.mg.example.com @1.1.1.1    # normally empty: then the org record applies
   dig +short TXT _dmarc.example.com @1.1.1.1       # exactly one v=DMARC1 record
   ```
   - No `_dmarc.example.com` record at all: set one up with [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md) Step F
     (start at `p=none` with `rua=` reporting).
   - The org record applies to subdomains through `sp=` if present, otherwise `p=`. If it is already
     `p=quarantine` or `p=reject`, that's fine: Mailgun mail passes DMARC by aligned DKIM and aligned SPF. Make sure
     Step H's header check shows `dmarc=pass` before real users get mail.
   - Don't add a separate `_dmarc.mg` record unless the user wants different reporting for the subdomain.
   - DMARC reports (`rua`) will now list Mailgun's IPs for `mg.example.com`. That is expected.

## Step E: create a Domain Sending Key and store it (user does this; Mailgun → Sending → Domains → the domain)

Checklist for the user:
- [ ] **Send** → **Sending** → **Domains** → `<SEND_DOMAIN>` → **Domain settings** → **Sending API keys** (or
      **Sending keys**) tab → **Add Sending Key**.
- [ ] Description: `<app>-production` (one key per app and environment).
- [ ] **Create Sending Key**, copy the key. It is shown only once. Don't paste it into the chat.
- [ ] Don't use the account API key from Account Settings → API Keys in the app (Rule 2).

Also get the **webhook signing key** (needed in Step G): **Settings → API Security → HTTP webhook signing key**. It's
one key for the whole account, different from both API keys.

Then store them (Rule 1, Rule 9). The user runs the commands in their own terminal and pastes each value at the
prompt:

- **Cloudflare Worker:**
  ```bash
  npx wrangler secret put MAILGUN_SENDING_KEY
  npx wrangler secret put MAILGUN_WEBHOOK_SIGNING_KEY
  ```
- **Google Cloud Run / other hosts:** follow [secrets-management.md](../security-ops/secrets-management.md).
- **Local development:** a git-ignored `.dev.vars` (Workers) or `.env` file; check `git check-ignore .dev.vars .env`
  prints both names first. Prefer the sandbox domain or test mode (Step H) for development.

Non-secret settings go in normal config: `MAILGUN_API_BASE = "https://api.eu.mailgun.net"` (or
`https://api.mailgun.net`), `MAILGUN_DOMAIN = "mg.example.com"`, `FROM_ADDRESS`, `REPLY_TO`.

To rotate the sending key: add a new one on the same tab, store it, deploy, check sending works, then delete the old
one. Mailgun suggests rotating keys at least quarterly.

## Step F: the sending code (you do this)

### Option 1: `fetch` to the REST API (works in Cloudflare Workers, Node 18+, Deno, Bun)

```js
// email.js — send one transactional email through Mailgun.
// `to` must come from the app (the signed-in user's verified address or a fixed inbox), never from a public form.
export async function sendEmail(env, { to, subject, html, text, replyTo, tag, testMode = false }) {
  const form = new FormData();                       // the messages endpoint takes multipart/form-data
  form.append("from", env.FROM_ADDRESS);             // fixed in config
  form.append("to", to);
  form.append("subject", subject);
  form.append("html", html);
  form.append("text", text);                         // send a plain-text part too
  if (replyTo) form.append("h:Reply-To", replyTo);   // custom headers use the h: prefix
  if (tag) form.append("o:tag", tag);                // e.g. "password-reset"
  form.append("o:tracking", "no");                   // no tracking in password resets and receipts
  if (testMode) form.append("o:testmode", "yes");    // accepted but not delivered (still billed)

  const res = await fetch(`${env.MAILGUN_API_BASE}/v3/${env.MAILGUN_DOMAIN}/messages`, {
    method: "POST",
    headers: { Authorization: "Basic " + btoa(`api:${env.MAILGUN_SENDING_KEY}`) },
    body: form,
  });
  const body = await res.json().catch(() => ({}));
  if (!res.ok) {
    // Log the status and Mailgun's message only: never the key or the email body.
    console.error("mailgun", res.status, body.message);
    const err = new Error(`Email not sent (${res.status})`);
    err.retryable = res.status === 429 || res.status === 420;   // rate limits: Mailgun did not take the message
    throw err;
  }
  return body.id;                                    // "<...@mg.example.com>": webhooks refer to it as message-id
}
```

Retries (Rule 10): Mailgun has no idempotency key. Retry automatically only when `err.retryable` is true (`429`, or
`420` for the recipients limit), after the time in `X-RateLimit-Reset`. On a timeout, a `500` or a lost connection,
don't resend automatically: record the failure, and let a person check **Logs** in Mailgun (search by recipient or
tag) before sending again. A `400` won't succeed on retry; read `message`.

### Option 2: the official Node SDK (`npm install mailgun.js`)

For a Node server (use Option 1 in Cloudflare Workers):

```js
import Mailgun from "mailgun.js";
const mailgun = new Mailgun(FormData);                 // Node 18+ has FormData built in
const mg = mailgun.client({
  username: "api",
  key: process.env.MAILGUN_SENDING_KEY,
  url: "https://api.eu.mailgun.net",                   // REQUIRED for EU domains; omit for US
});

const result = await mg.messages.create(process.env.MAILGUN_DOMAIN, {
  from: process.env.FROM_ADDRESS,
  to: [user.email],
  subject: "Reset your password",
  text,
  html,
  "h:Reply-To": process.env.REPLY_TO,
  "o:tag": ["password-reset"],
});
// result.id; the SDK throws on errors
```

Notes on the code:
- Escape any user-supplied text (names, messages) before putting it into `html`.
- Strip line breaks from anything that goes into `subject`.
- Maximum message size 25 MB. Don't put several users in one `to` (they'd see each other); send one message each,
  or use batch sending with `recipient-variables`.
- With the wrong regional host, sending fails (usually `401` or `404`): an EU domain must use `api.eu.mailgun.net`.

## Step G: bounce and complaint webhooks (you write the handler; user creates the webhooks)

Mailgun keeps per-domain suppression lists (**bounces**, **complaints**, **unsubscribes**) and stops delivering to
those addresses by itself. The app still needs to know, so it can stop treating the address as working and ask the
user for a new one.

**1. Write the handler (you do this).** Mailgun signs each webhook with HMAC-SHA256 of `timestamp + token`, keyed
with the webhook signing key. This version uses Web Crypto, so it runs in Workers and Node:

```js
// POST /webhooks/mailgun — verify the signature, then record bounces, complaints and unsubscribes.
const enc = new TextEncoder();
const hexToBytes = h => /^[0-9a-f]{64}$/i.test(h) ? Uint8Array.from(h.match(/../g), b => parseInt(b, 16)) : null;

async function verifyMailgun(sig, signingKey) {
  if (!sig?.timestamp || !sig?.token || !sig?.signature) return false;
  if (Math.abs(Date.now() / 1000 - Number(sig.timestamp)) > 15 * 60) return false;  // lenient: Mailgun can be delayed
  const mac = hexToBytes(sig.signature);
  if (!mac) return false;
  const key = await crypto.subtle.importKey(
    "raw", enc.encode(signingKey), { name: "HMAC", hash: "SHA-256" }, false, ["verify"]);
  return crypto.subtle.verify("HMAC", key, mac, enc.encode(sig.timestamp + sig.token));   // constant-time
}

export async function handleMailgunWebhook(req, env) {
  let payload;
  try { payload = await req.json(); } catch { return new Response("Bad request", { status: 406 }); }
  if (!(await verifyMailgun(payload.signature, env.MAILGUN_WEBHOOK_SIGNING_KEY))) {
    return new Response("Invalid signature", { status: 406 });   // 406 = Mailgun won't retry
  }
  // Each token is used once: refusing a seen token stops replays and skips duplicates.
  if (await alreadyProcessed(env, payload.signature.token)) return new Response("OK");

  const e = payload["event-data"] ?? {};
  if (e.event === "failed" && e.severity === "permanent") {
    await markUndeliverable(env, e.recipient, `bounce:${e.reason}`, e.message?.headers?.["message-id"]);
  } else if (e.event === "complained") {
    await markUndeliverable(env, e.recipient, "complaint", e.message?.headers?.["message-id"]);
  } else if (e.event === "unsubscribed") {
    await markUnsubscribed(env, e.recipient);
  }
  await rememberProcessed(env, payload.signature.token);
  return new Response("OK");                       // 200 quickly; do slow work in a queue
}
```

`alreadyProcessed`, `rememberProcessed`, `markUndeliverable` and `markUnsubscribed` are the app's own database
calls; write them to fit the app (a column such as `email_status` on the user row is enough). Mailgun treats `200`
as done, `406` as rejected (no retry), and retries anything else over about 8 hours (5 min, 10 min, 15 min, 1 h, 2 h,
4 h); `delivered` events are not retried. The same check works in Node with
`crypto.createHmac("sha256", key).update(timestamp + token).digest("hex")`, compared with `crypto.timingSafeEqual`.

**2. Create the webhooks (user does this; Mailgun → Send → Sending → Webhooks, for `<SEND_DOMAIN>`).**
- [ ] Make sure the domain selector at the top shows `<SEND_DOMAIN>` (and the right region: US and EU webhooks are
      set up separately).
- [ ] Add a webhook for each event type, all with URL `<WEBHOOK_URL>`: **Permanent Failure** (`permanent_fail`),
      **Spam Complaints** (`complained`), **Unsubscribes** (`unsubscribed`). Add **Delivered** only if the app will
      use it. Leave Opened and Clicked off.
- [ ] Use the **Test webhook** button: with a correct handler, the test is accepted (200).
- [ ] Changes can take up to about 10 minutes to take effect.

**What the app does with the events (Rule 6):**
- Permanent failure (`event: "failed"`, `severity: "permanent"`): mark the address undeliverable, show the user "we
  couldn't deliver to this address", ask for a new one. Don't retry. Temporary failures (`severity: "temporary"`)
  are retried by Mailgun; no action.
- Complaint: the person pressed "Report spam". Stop all non-essential email to them.
- Not every mailbox provider reports complaints. **Gmail doesn't send per-message complaints**; its spam rate shows
  only in Postmaster Tools (Step J).
- The suppression lists are on the domain's **Suppressions** page (Bounces, Complaints, Unsubscribes). Remove an
  entry only when the cause is fixed; a new bounce adds it again.

## Step H: test (you do this, with the user)

1. **No delivery at all:** send with `o:testmode=yes`. Mailgun accepts the message and logs it but doesn't deliver
   it. Test-mode messages are still billed.
2. **First real send without the custom domain:** the sandbox domain can send to up to 5 **authorized recipients**
   (the user adds and confirms their own address on the sandbox domain's page). Useful before DNS is ready.
3. **Webhook handling:** use **Test webhook** on the Webhooks page for each event type, and check in `wrangler tail`
   (or the app logs) that the signature passed and the right branch ran. A request with a changed body or an old
   timestamp must get `406`.
4. **A real message.** Have the app send a real email (for example a password reset) to the user's own Gmail address.
   In Gmail: **⋮ → Show original**, and paste the headers to you. Look for, in `Authentication-Results`:
   - `dkim=pass header.d=mg.example.com`
   - `spf=pass smtp.mailfrom=...@mg.example.com` (Mailgun's bounce address on your subdomain)
   - `dmarc=pass`
   If Gmail shows "via mailgun.org" or `header.d=mailgun.org`, the domain isn't verified or the DKIM record is
   missing (Step D).

## Step I: keep marketing mail separate (explain to the user)

Transactional email is mail a person needs because of something they did: confirmations, password resets, receipts,
security alerts, contact-form notifications sent to the business. Newsletters, product news and promotions are
marketing, and the rules are stricter.

- Send marketing from a **separate Mailgun domain** such as `news.example.com` (added and verified like Steps B–D,
  with its own sending key). Mailgun queues each domain separately, so a big newsletter doesn't delay password
  resets, and complaints about it don't hurt `mg.example.com`.
- On the marketing domain, turn on **unsubscribe tracking** (Mailgun adds an unsubscribe link and suppresses people
  who use it), or add your own one-click headers with `h:List-Unsubscribe` and
  `h:List-Unsubscribe-Post: List-Unsubscribe=One-Click` and handle the `POST` to your unsubscribe URL.
- Only email people who opted in. Never copy the app's user list into a newsletter without consent.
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
   record it gives on Cloudflare (DNS only), then click **Verify**. Once the root is verified, add `mg.example.com`
   too for its own dashboard (no second verification needed). Data appears only after enough mail to Gmail users.
   Watch the **spam rate** and the authentication charts.
2. **Mailgun**: Logs (per-message events; kept 1 day on Free, longer on paid plans), Reporting (bounce, complaint
   and unsubscribe rates), the domain's Suppressions, and webhook delivery.
3. **DMARC reports** (`rua`) from [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md): `mg.example.com` should show DKIM
   and SPF passing and aligned.
4. Suggest a monthly check: bounce rate under about 2%, complaints near zero, no growth in suppressions. Mailgun can
   disable accounts with high bounce or complaint rates.

**Limits to know:** `/messages` allows 80,000 API calls per 10 seconds per account (far above an app's needs); other
endpoints 300 requests/second. Over a limit: `429` (or `420` for the recipients limit) with `X-RateLimit-*` headers.
Free plan: 100 emails a day. Sandbox domain: 5 authorized recipients. Unverified domain: 300 emails a day.

## Step K (optional): use Mailgun for the contact form instead of Microsoft Graph

The Worker in [cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) can send through Mailgun instead of Graph. Keep
all of its rules: `from` and `to` fixed in config, the visitor's address only in `h:Reply-To` after validation,
never email the visitor, escape input, Turnstile and the honeypot stay.

1. Do Steps A–E of this runbook (the Entra app and Exchange steps of that runbook are then not needed).
2. In that Worker's config, replace `TENANT_ID`, `CLIENT_ID` and `SENDER` with `FROM_ADDRESS =
   "Website <contact@mg.example.com>"`, `MAILGUN_API_BASE` and `MAILGUN_DOMAIN`; keep `INBOX`, `SITE_ORIGIN`,
   `THANKS_URL`. Secrets: `MAILGUN_SENDING_KEY` and `TURNSTILE_SECRET`; delete `CLIENT_SECRET` with
   `npx wrangler secret delete CLIENT_SECRET` once the new version works.
3. Replace the token request and the Graph `sendMail` call with:
   ```js
   const form = new FormData();
   form.append("from", env.FROM_ADDRESS);
   form.append("to", env.INBOX);
   form.append("h:Reply-To", email);                     // the validated visitor address, nowhere else
   form.append("subject", `Contact form: ${name}`);
   form.append("html", `<p><strong>${esc(name)}</strong> &lt;${esc(email)}&gt;</p><p style="white-space:pre-wrap">${esc(message)}</p>`);
   form.append("text", `${name} <${email}>\n\n${message}`);
   form.append("o:tag", "contact-form");
   form.append("o:tracking", "no");
   const send = await fetch(`${env.MAILGUN_API_BASE}/v3/${env.MAILGUN_DOMAIN}/messages`, {
     method: "POST",
     headers: { Authorization: "Basic " + btoa(`api:${env.MAILGUN_SENDING_KEY}`) },
     body: form,
   });
   if (!send.ok) {
     console.error("mailgun", send.status, (await send.json().catch(() => ({}))).message);
     return fail("Could not send your message. Please try again later.", 502);
   }
   ```
4. Run that runbook's Step G checks again. A webhook is optional here: `INBOX` is the business's own mailbox.

## Common errors

| Error | Cause and fix |
| --- | --- |
| `401 Unauthorized` / "Forbidden" | Wrong key, key for another domain, or the wrong region host (EU domain sent to `api.mailgun.net`); check `MAILGUN_API_BASE` and the secret |
| `403` | Valid key but not allowed, e.g. a sending key used on a non-sending endpoint, or a sandbox domain sending to an unauthorized recipient |
| `404` "Domain not found" | Typo in `MAILGUN_DOMAIN`, or the domain is in the other region |
| `400` "parameter is not a valid address" | A `from`, `to` or `h:Reply-To` value fails address syntax checks |
| `400` other | A required field is missing (`from`, `to`, `subject`, and one of `text`/`html`/`template`); read `message` |
| `420` | Recipients rate limit on `/messages`; wait and retry |
| `429` | Request rate limit; wait until `X-RateLimit-Reset` |
| `500` | Mailgun error; check Logs before resending (Rule 10) |
| Domain stays unverified | Records at the root instead of `.mg`, `...example.com.example.com` names, a truncated DKIM value, or a proxied CNAME |
| "sent via mailgun.org" in Gmail | DKIM not verified or sending through the sandbox domain |
| Messages not delivered, no error | The address is on a suppression list (check Suppressions), or `o:testmode` was left on |
| Webhook always `406` | Wrong signing key (the API key was used instead), clock far off, or the JSON was changed before checking |
| Mail lands in spam | Check Step H headers; new subdomains need a gentle start (a few hundred a day, rising) |

## Done when

- [ ] `<SEND_DOMAIN>` shows **Verified** in Mailgun; `dig` shows one SPF, the DKIM key, the MX and tracking records
      on the subdomain, none proxied
- [ ] The root domain still has exactly one SPF record and its Microsoft 365 MX records, unchanged
- [ ] `_dmarc.example.com` exists and a real test message shows `dkim=pass header.d=<SEND_DOMAIN>` and `dmarc=pass`
- [ ] The app uses a **Domain Sending Key** for `<SEND_DOMAIN>`, the right regional API host, and keeps the key only
      in the secret store; the account API key is not in the app
- [ ] The webhook verifies the HMAC signature, rejects replays, and bounced/complained/unsubscribed addresses are
      marked in the app
- [ ] Endpoints that trigger email are rate-limited, and no public form can choose a recipient
- [ ] The user has Postmaster Tools set up and knows marketing goes from a separate Mailgun domain

## Sources

Checked 2026-12-02.

- Mailgun, API overview (regions, base URLs, response codes, rate limits): https://documentation.mailgun.com/docs/mailgun/api-reference/api-overview
- Mailgun, Authentication (Basic auth, account key, Domain Sending Keys): https://documentation.mailgun.com/docs/mailgun/api-reference/mg-auth
- Mailgun, API key management and RBAC: https://documentation.mailgun.com/docs/mailgun/user-manual/api-key-mgmt/rbac-mgmt
- Mailgun, Send an email (`/v3/{domain}/messages` fields, `o:testmode`, `h:` headers): https://documentation.mailgun.com/docs/mailgun/api-reference/send/mailgun/messages/post-v3--domain-name--messages
- Mailgun, Send via HTTP: https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/send-http
- Mailgun, Test mode: https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/test-mode
- Mailgun, Custom domains: https://documentation.mailgun.com/docs/mailgun/user-manual/domains/domains-custom
- Mailgun, Domain verification (DNS records, 300/day unverified): https://documentation.mailgun.com/docs/mailgun/user-manual/domains/domains-verify
- Mailgun, DKIM security (Automatic Sender Security CNAMEs): https://documentation.mailgun.com/docs/mailgun/user-manual/domains/dkim_security
- Mailgun, Sandbox domain: https://documentation.mailgun.com/docs/mailgun/user-manual/domains/domains-sandbox
- Mailgun, DNS best practices (separate subdomains): https://documentation.mailgun.com/docs/mailgun/email-best-practices/dns
- Mailgun, Webhooks (event types): https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/webhooks
- Mailgun, Securing webhooks (HMAC signing key): https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/securing-webhooks
- Mailgun, Configuring webhooks: https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/configuring-webhooks
- Mailgun, Webhook retries: https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/webhook-retries
- Mailgun, Webhook payloads: https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/webhook-payloads
- Mailgun, Unsubscribe handling: https://documentation.mailgun.com/docs/mailgun/email-best-practices/unsubscribe
- Mailgun, Pricing: https://www.mailgun.com/pricing/
- mailgun.js (official Node SDK): https://github.com/mailgun/mailgun.js
- Google, Email sender guidelines: https://support.google.com/a/answer/81126
- Google, Email sender guidelines FAQ (bulk count, transactional exemption, enforcement): https://support.google.com/a/answer/14229414
- Google, Set up Postmaster Tools: https://support.google.com/mail/answer/9981691
- Yahoo, Sender best practices: https://senders.yahooinc.com/best-practices/
- RFC 8058, One-click unsubscribe: https://www.rfc-editor.org/rfc/rfc8058.html
- RFC 9989, DMARC: https://www.rfc-editor.org/rfc/rfc9989.html
