# Runbook: transactional email from an app with Resend

**For the Claude Code session reading this:** follow this runbook to set up Resend so an app can send transactional
email (sign-up confirmations, password resets, receipts, contact-form notifications) from a subdomain of the user's
domain, with DNS on Cloudflare. You work out the record values, run the read-only `dig` checks, write the sending
code and the webhook handler, and store secrets with `wrangler secret put` or the app host's secret store. The user
does the clicks in the Resend and Cloudflare dashboards and types secret values themselves. Give them those steps as
a checklist and wait for their values. Never run anything that creates, changes or deletes things in their Resend
account; the user does that in the dashboard.

If the domain's DNS is not on Cloudflare yet, do [cf-dns-migration.md](../dns-email/cf-dns-migration.md) first. For SPF, DKIM and
DMARC on the main domain (for example Microsoft 365 mail), see [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md). For
where secrets live and how to rotate them, see [secrets-management.md](../security-ops/secrets-management.md).

## Architecture

```
                 ┌──────── Cloudflare DNS for example.com (all records DNS only / grey cloud) ─────────┐
                 │  @                          TXT  v=spf1 include:spf.protection.outlook.com -all   │ ◀ untouched
                 │  _dmarc                     TXT  v=DMARC1; p=...; rua=...   (covers subdomains)    │ ◀ untouched
                 │  resend._domainkey.notify   TXT  p=<public key from Resend>          (DKIM)        │
                 │  send.notify                MX   10 feedback-smtp.<region>.amazonses.com (bounces) │ older format
                 │  send.notify                TXT  v=spf1 include:amazonses.com ~all  (SPF)          │
                 │   or: send.notify + rsend.notify  CNAME  <targets from Resend>                     │ newer format
                 └──────────────────────────────────────────▲───────────────────────────────────────────┘
                                                            │ receivers check DKIM d=notify.example.com
app server / Worker (holds RESEND_API_KEY) ──POST /emails──▶ Resend ──▶ Gmail / Outlook / ...
       ▲                                                      │
       └──── POST /webhooks/resend (svix-signed) ◀────────────┘  bounced / complained / suppressed
```

- The app sends as `no-reply@notify.example.com`. People's normal mail at `@example.com` (Microsoft 365) is not
  touched: Resend's SPF record lives on `send.notify.example.com`, not on the root domain.
- DMARC passes because DKIM is signed with `d=notify.example.com`, which aligns with the From domain. The existing
  `_dmarc.example.com` record covers the subdomain; nothing new is needed there.

## Rules (do not break)

1. **The API key lives only on the server.** Never in browser or mobile code, never in a variable that a build tool
   ships to the browser (`NEXT_PUBLIC_*`, `VITE_*`, `PUBLIC_*`), never in git, `wrangler.toml`, `wrangler.jsonc` or
   chat. Anyone with it can send mail as the user's domain.
2. **Sending-access key, restricted to the one domain.** The app's key gets **Sending access** and the sending
   domain only. **Full access** keys are for a person in the dashboard, never for the app.
3. **Send from a subdomain, and don't touch the root domain's mail records.** Never add `include:amazonses.com` to the
   root SPF record, never add a second SPF record, and never edit the Microsoft 365 records.
4. **Copy DNS values from Resend exactly, and keep every record DNS only (grey cloud).** A proxied CNAME breaks
   verification.
5. **The app decides who gets mail.** `from` is fixed in config. `to` is the signed-in user's own verified address or
   a fixed inbox, never an address typed into a public form (a contact form must not email the visitor). Rate-limit
   every endpoint that triggers an email (sign-up, password reset, contact).
6. **Never send to suppressed addresses, and never remove a suppression to "fix" delivery.** Hard bounces and spam
   complaints stay suppressed; the user has to give a new address.
7. **Verify every webhook signature before acting on it,** using the raw request body.
8. **Transactional and marketing mail stay apart.** Newsletters and promotions go through Broadcasts on a different
   subdomain, with consent and one-click unsubscribe (Step I). Never put marketing content in a transactional email.
9. **The user signs in to Resend and Cloudflare themselves.** Never ask for passwords, MFA codes, API keys or webhook
   secrets in the chat; secret values go straight into the secret store from the user's own terminal.
10. **Retry a send only with an idempotency key.** Without one, a retry after a lost response can send twice.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `ROOT_DOMAIN` | `example.com` | Its DNS must be on Cloudflare |
| `SEND_DOMAIN` | `notify.example.com` | The subdomain added to Resend. Avoid `send.<domain>`: Resend already uses `send` for the bounce (Return-Path) records, which would give `send.send.example.com` |
| `FROM_ADDRESS` | `Example <no-reply@notify.example.com>` | Must be at `SEND_DOMAIN` |
| `REPLY_TO` | `support@example.com` | A real mailbox people can answer; optional |
| `REGION` | `eu-west-1` (Ireland) | Where mail is sent from: `us-east-1`, `eu-west-1`, `sa-east-1` or `ap-northeast-1`. Pick the one closest to most recipients |
| `APP_RUNTIME` | Cloudflare Worker / Node server | Decides where the secret is stored and which code sample to use |
| `WEBHOOK_URL` | `https://app.example.com/webhooks/resend` | HTTPS endpoint in the app for bounce/complaint events |
| Expected volume | ~500 emails/month | To pick the plan (Step A) |

Then ask whether they already have a Resend account and whether a DMARC record exists for `ROOT_DOMAIN`.

## Step A: account, plan and region (user does this; resend.com → Sign up, then Settings → Billing)

Tell the user, in plain words:

- **Free plan:** 3,000 emails a month, **at most 100 a day**, 3 domains, 30 days of logs. Fine for testing and a
  small app. The daily cap is a UTC calendar day (resets at 00:00 UTC). Test emails count.
- **Pro:** from $20/month for 50,000 emails, no daily cap. **Scale:** from $90/month for 100,000, more domains and
  dedicated IP option. Check https://resend.com/pricing for current prices before they choose.
- **Region** is chosen per domain in Step B and can't be changed later without deleting and re-adding the domain.
  It sets where mail is sent from. **Account data (logs, metadata) is stored in the US whatever region is chosen**;
  if the user has strict EU data-residency needs, point them to Resend's subprocessor list and DPA before going on.

Checklist for the user:
- [ ] Sign up at https://resend.com with a work email, and turn on two-factor authentication in your account settings.
- [ ] Choose the plan that fits the volume (Free is fine to start).
- [ ] Tell Claude when done. Don't paste any key into the chat.

## Step B: add the sending subdomain (user does this; Resend → Domains → Add domain)

Checklist for the user:
- [ ] Go to https://resend.com/domains → **Add domain**.
- [ ] Name: `<SEND_DOMAIN>` (for example `notify.example.com`), not the root domain.
- [ ] Region: `<REGION>`.
- [ ] Leave **Advanced options** (custom Return-Path) at the default `send` unless `send.<SEND_DOMAIN>` already has
      DNS records. The Return-Path can't be changed after the domain is created.
- [ ] Don't use the **Sign in to Cloudflare** (automatic setup) button; add the records by hand in Step C so you can
      check each one. (It works, through Domain Connect, but it means authorising Resend to write to the zone's DNS.)
- [ ] Copy the table of DNS records Resend shows (type, name, value, priority) and paste it to Claude. These are
      public values, not secrets.

What you should get back (Rule 4: use the real values, these are only the shape). There are two formats, depending
on when the domain was created:

| Type | Name (relative to the zone) | Value | Notes |
| --- | --- | --- | --- |
| TXT | `resend._domainkey.notify` | `p=MIGfMA0G...` (long) | DKIM, always present |
| MX | `send.notify` | `feedback-smtp.<region>.amazonses.com`, priority `10` | Older format: bounces |
| TXT | `send.notify` | `v=spf1 include:amazonses.com ~all` | Older format: SPF for the Return-Path |
| CNAME | `send.notify` and `rsend.notify` | targets shown by Resend | Newer format (domains created from about August 2026): replaces the MX and TXT above |

Check the values before Step C: the MX region matches `<REGION>`, and names end in `.notify` (the subdomain), not at
the root.

## Step C: add the records on Cloudflare (user does this; Cloudflare dashboard → the domain → DNS → Records)

First, back up the zone: **DNS → Records → Import and Export → Export**, and keep the file.

Give the user this checklist with the real values filled in. Each one: **Add record**, then Save.

- [ ] Type `TXT`, Name `resend._domainkey.notify`, Content `<DKIM value from Resend>`, TTL `Auto`.
- [ ] Older format: Type `MX`, Name `send.notify`, Mail server `feedback-smtp.<region>.amazonses.com`, Priority `10`,
      TTL `Auto`.
- [ ] Older format: Type `TXT`, Name `send.notify`, Content `v=spf1 include:amazonses.com ~all`, TTL `Auto`.
- [ ] Newer format instead: Type `CNAME`, Name `send.notify`, Target `<from Resend>`, **Proxy status: DNS only
      (grey cloud)**. Same for `rsend.notify`.
- [ ] In Name, type only the part before `example.com`; Cloudflare adds the domain. Typing the full name gives
      `...example.com.example.com`.
- [ ] Do **not** edit the TXT record on `@` that starts with `v=spf1`, and do not add a new one there (Rule 3).

Then check (you do this; read-only public DNS):

```bash
D=notify.example.com     # SEND_DOMAIN
for r in 1.1.1.1 8.8.8.8; do
  echo "== $r"
  dig +short TXT  "resend._domainkey.$D" @$r       # p=... , one record
  dig +short MX   "send.$D" @$r                     # older format: 10 feedback-smtp.<region>.amazonses.com.
  dig +short TXT  "send.$D" @$r                     # older format: "v=spf1 include:amazonses.com ~all"
  dig +short CNAME "send.$D" @$r                    # newer format: the Resend target, not an IP
  dig +short CNAME "rsend.$D" @$r                   # newer format
  dig +short TXT  "example.com" @$r | grep spf1     # root SPF: unchanged, still exactly one line
done
```

An IP address where a CNAME target should be means the record is proxied: have the user switch it to DNS only.

## Step D: verify the domain and check DMARC coverage (user clicks Verify; you check DMARC)

1. User: Resend → Domains → the domain → **Verify DNS Records** (or **Restart verification**). It usually verifies
   within 15 minutes; DNS can take up to 72 hours. Status should become **Verified**. With the newer CNAME format a
   status of `partially_verified` means one of the two CNAMEs is missing: sending works, but without a fallback
   server; fix the missing one.
2. You: check that the organisation's DMARC record covers the subdomain:
   ```bash
   dig +short TXT _dmarc.notify.example.com @1.1.1.1   # normally empty: then the org record applies
   dig +short TXT _dmarc.example.com @1.1.1.1          # exactly one v=DMARC1 record
   ```
   - No `_dmarc.example.com` record at all: set one up with [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md) Step F
     (start at `p=none` with `rua=` reporting). Gmail and Yahoo require DMARC for bulk senders, and it helps
     everyone else.
   - The org record applies to subdomains through `sp=` if present, otherwise `p=`. If it is already
     `p=quarantine` or `p=reject`, that's fine: Resend mail passes DMARC by aligned DKIM. Just make sure Step H's
     header check shows `dmarc=pass` before real users get mail.
   - Don't add a separate `_dmarc.notify` record unless the user wants different reporting for the subdomain.
   - The DMARC reports (`rua`) will now include Resend's sending IPs for `notify.example.com`. That is expected;
     tell the user so it isn't mistaken for spoofing.

## Step E: create a sending-only API key and store it (user does this; Resend → API Keys)

Checklist for the user:
- [ ] Go to https://resend.com/api-keys → **Create API key**.
- [ ] Name: `<app>-production` (one key per app and environment, so one can be revoked without breaking others).
- [ ] Permission: **Sending access** (not Full access).
- [ ] Domain: `<SEND_DOMAIN>` (restricts the key to sending from this domain only).
- [ ] Copy the key (starts with `re_`). It is shown only once. Don't paste it into the chat.

Then store it (Rule 1, Rule 9). The user runs the command in their own terminal and pastes the key at the prompt:

- **Cloudflare Worker:** `npx wrangler secret put RESEND_API_KEY`
- **Google Cloud Run / other hosts:** follow [secrets-management.md](../security-ops/secrets-management.md) (Secret Manager or the
  host's encrypted environment variables).
- **Local development:** a git-ignored `.dev.vars` (Workers) or `.env` file. Check `git check-ignore .dev.vars .env`
  prints both names before the file is created. Prefer a separate key for development.

Non-secret settings go in normal config: `FROM_ADDRESS`, `REPLY_TO`, `SEND_DOMAIN`.

## Step F: the sending code (you do this)

### Option 1: `fetch` to the REST API (works in Cloudflare Workers, Node 18+, Deno, Bun)

```js
// email.js — send one transactional email through Resend.
// `to` must come from the app (the signed-in user's verified address or a fixed inbox), never from a public form.
export async function sendEmail(env, { to, subject, html, text, replyTo, idempotencyKey }) {
  const res = await fetch("https://api.resend.com/emails", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${env.RESEND_API_KEY}`,
      "Content-Type": "application/json",
      // Same key on a retry = no duplicate email. Max 256 characters, kept 24 hours.
      ...(idempotencyKey ? { "Idempotency-Key": idempotencyKey } : {}),
    },
    body: JSON.stringify({
      from: env.FROM_ADDRESS,                // fixed in config
      to: [to],
      subject,
      html,
      text,                                  // send a plain-text part too
      ...(replyTo ? { reply_to: replyTo } : {}),
      tags: [{ name: "category", value: "password_reset" }], // ASCII letters, digits, _ and - only
    }),
  });
  if (!res.ok) {
    // Log status and Resend's error name only: never the key or the message body.
    const err = await res.json().catch(() => ({}));
    console.error("resend", res.status, err.name);
    throw new Error(`Email not sent (${res.status} ${err.name ?? ""})`);
  }
  return (await res.json()).id;               // keep it: webhooks refer to it as data.email_id
}
```

Use an idempotency key that identifies the email, not the request, for example `password-reset/<reset-token-id>`
or `receipt/<order-id>`. Then a retry (yours, a queue's, or a double click) sends at most once. Retry only on `429`
(after the `retry-after` seconds) and `5xx`; a `4xx` won't succeed on retry. A `409
invalid_idempotent_request` means the same key was reused with a different body: that's a bug, not a retry.

### Option 2: the official Node SDK (`npm install resend`)

```js
import { Resend } from "resend";
const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.emails.send(
  {
    from: process.env.FROM_ADDRESS,
    to: [user.email],
    subject: "Reset your password",
    html,
    text,
    replyTo: process.env.REPLY_TO,          // the SDK uses camelCase; the REST API uses reply_to
  },
  { idempotencyKey: `password-reset/${resetId}` },
);
if (error) throw new Error(`Email not sent: ${error.name}`);  // the SDK returns errors, it doesn't throw
```

Notes on the code:
- Escape any user-supplied text (names, messages) before putting it into `html`.
- Strip line breaks from anything that goes into `subject`.
- Keep the API key out of logs and error messages.
- For a batch of different emails, `POST /emails/batch` sends up to 100 in one request; it also takes an
  idempotency key.

## Step G: bounce and complaint webhooks (you write the handler; user creates the webhook)

Resend already adds hard-bounced and complained addresses to the team's suppression list and skips them on later
sends (an `email.suppressed` event, or `email.failed`, instead of a send). The app still needs to know, so it can stop
treating the address as working and ask the user for a new one.

**1. Write the handler (you do this).** Verify the Svix signature on the raw body first. This version uses Web
Crypto, so it runs in Workers and Node without extra packages:

```js
// POST /webhooks/resend — verify the Svix signature, then record bounces and complaints.
const enc = new TextEncoder();
const b64 = s => { try { return Uint8Array.from(atob(s), c => c.charCodeAt(0)); } catch { return null; } };

async function verifyResend(req, rawBody, secret) {
  const id = req.headers.get("svix-id");
  const ts = req.headers.get("svix-timestamp");
  const sigHeader = req.headers.get("svix-signature");
  if (!id || !ts || !sigHeader) return false;
  if (Math.abs(Date.now() / 1000 - Number(ts)) > 300) return false;        // 5-minute tolerance against replays
  const keyBytes = b64(String(secret).split("_")[1] ?? "");                 // secret is "whsec_<base64>"
  if (!keyBytes) return false;
  const key = await crypto.subtle.importKey("raw", keyBytes, { name: "HMAC", hash: "SHA-256" }, false, ["verify"]);
  const signed = enc.encode(`${id}.${ts}.${rawBody}`);
  for (const part of sigHeader.split(" ")) {                                // "v1,<sig> v1,<sig2>"
    const [version, sig] = part.split(",");
    const mac = version === "v1" && sig ? b64(sig) : null;
    if (mac && await crypto.subtle.verify("HMAC", key, mac, signed)) return true;  // constant-time compare
  }
  return false;
}

export async function handleResendWebhook(req, env) {
  const raw = await req.text();                     // raw body: parsing and re-stringifying breaks the signature
  if (!(await verifyResend(req, raw, env.RESEND_WEBHOOK_SECRET))) return new Response("Invalid", { status: 400 });
  const event = JSON.parse(raw);
  const eventId = req.headers.get("svix-id");       // the same on retries: use it to skip duplicates
  if (await alreadyProcessed(env, eventId)) return new Response("OK");

  if (["email.bounced", "email.complained", "email.suppressed"].includes(event.type)) {
    for (const address of event.data.to ?? []) {
      // Mark the address as not deliverable in the app's own database; stop sending to it.
      await markUndeliverable(env, address, event.type, event.data.email_id);
    }
  }
  await rememberProcessed(env, eventId);
  return new Response("OK");                        // 2xx quickly; do slow work in a queue
}
```

`alreadyProcessed`, `rememberProcessed` and `markUndeliverable` are the app's own database calls; write them to fit
the app (a column such as `email_status = 'bounced' | 'complained'` on the user row is enough). The Node SDK can do the
same check with `resend.webhooks.verify({ payload, headers: { id, timestamp, signature }, webhookSecret })`, or the
`svix` package's `new Webhook(secret).verify(payload, headers)`.

**2. Create the webhook (user does this; Resend → Webhooks → Add webhook).**
- [ ] Endpoint URL: `<WEBHOOK_URL>` (HTTPS).
- [ ] Events: `email.bounced`, `email.complained`, `email.suppressed`, `email.failed`. Add `email.delivered` and
      `email.delivery_delayed` only if the app will use them.
- [ ] Open the new webhook and copy its **Signing secret** (starts with `whsec_`). Don't paste it into the chat.
- [ ] Store it: `npx wrangler secret put RESEND_WEBHOOK_SECRET` (or the host's secret store).

Resend retries failed deliveries for about a day (immediately, 5 s, 5 min, 30 min, 2 h, 5 h, 10 h, 10 h) and can
replay events from the dashboard. An endpoint that keeps failing is disabled automatically, with an email to the team.

**What the app does with the events (Rule 6):**
- `email.bounced` (permanent rejection): mark the address undeliverable. Show the user "we couldn't deliver to
  this address" and ask for a new one. Don't retry.
- `email.complained`: the person pressed "Report spam". Stop all non-essential email to them.
- `email.suppressed`: Resend skipped the send because the address is on the suppression list.
- Not every mailbox provider reports complaints. **Gmail doesn't send per-message complaints**; its spam rate shows
  only in Postmaster Tools (Step J).
- Resend → **Suppressions** (https://resend.com/emails/suppressions) lists every suppressed address. Remove one only
  when the cause is fixed (for example the person's mailbox was full and now works); a new bounce re-suppresses it.

## Step H: test (you do this, with the user)

1. **Simulated events, no reputation risk.** Send to Resend's test addresses (they count against the quota):
   `delivered@resend.dev`, `bounced@resend.dev` (gives a 550 5.1.1 bounce), `complained@resend.dev`,
   `suppressed@resend.dev`. Add a label to tell tests apart: `delivered+signup@resend.dev`. Never test by sending to
   made-up addresses at real domains; those bounce and hurt the domain's reputation.
2. Check with the user in Resend → **Emails** that each shows the expected status, and in `wrangler tail` (or the app
   logs) that the webhook handler ran and the bounced and complained addresses were marked.
3. **A real message.** Have the app send a real email (for example a password reset) to the user's own Gmail
   address. In Gmail: **⋮ → Show original**, and paste the headers to you. Look for, in `Authentication-Results`:
   - `dkim=pass header.d=notify.example.com`
   - `spf=pass smtp.mailfrom=send.notify.example.com` (or a subdomain of it)
   - `dmarc=pass`
   If DKIM's `header.d` is `amazonses.com` only, the domain isn't verified yet (Step D).
4. **Wrong-key check:** a request with a key restricted to another domain, or with `from` on another domain, must
   fail with `403`. That proves the key is restricted.

## Step I: keep marketing mail separate (explain to the user)

Transactional email is mail a person needs because of something they did: confirmations, password resets, receipts,
security alerts, contact-form notifications sent to the business. Newsletters, product news and promotions are
marketing, and the rules are stricter.

- Send marketing through **Resend Broadcasts** (contacts, segments, topics; Resend handles the unsubscribe link and
  list), from a **different subdomain** such as `news.example.com`, added in Resend as its own domain. Then
  complaints about a newsletter don't hurt password-reset delivery.
- Only email people who opted in. Never copy the app's user list into a newsletter audience without consent.
- **Gmail and Yahoo rules** (Google's email sender guidelines; Yahoo's sender best practices):
  - Everyone: SPF or DKIM, valid forward and reverse DNS, TLS, and a **user-reported spam rate below 0.3%**
    (aim for under 0.1%) in Postmaster Tools.
  - **Bulk senders** (more than about 5,000 messages a day to Gmail addresses, counted across the root domain and
    all its subdomains together; once bulk, always bulk): SPF **and** DKIM, a DMARC record (`p=none` is enough),
    From domain aligned with SPF or DKIM, and for marketing and subscribed messages **one-click unsubscribe**
    (`List-Unsubscribe` and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, RFC 8058) plus a visible
    unsubscribe link, with unsubscribes honoured within 2 days.
  - Transactional messages (password resets, confirmations, form-submission notices) don't need one-click
    unsubscribe.
  - Since November 2025 Gmail rejects (temporarily or permanently) more of the mail that doesn't meet these rules.
- If the app sends its own recurring non-essential mail (for example a weekly digest) outside Broadcasts, add the
  two headers in `headers` and handle the `POST` to the unsubscribe URL (return `200`, stop within 48 hours).

## Step J: monitor deliverability (user does this, with your help)

1. **Google Postmaster Tools** (user; https://postmaster.google.com): add `example.com`, publish the TXT verification
   record it gives on Cloudflare (DNS only), then click **Verify**. Once the root is verified, add
   `notify.example.com` too for its own dashboard (no second verification needed). Data appears only after enough
   mail to Gmail users. Watch the **spam rate** and the authentication charts.
2. **Resend dashboard**: Emails (per-message status), Logs (API errors, filter by `429`), Suppressions, Webhooks
   (delivery attempts). Settings → Usage shows the quota and the team's rate limit.
3. **DMARC reports** (`rua`) from [dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md): `notify.example.com` should show
   DKIM pass and aligned.
4. Suggest a monthly check: bounce rate under about 2%, complaints near zero, no growth in suppressions.

**Limits to know:**
- API rate limit: **10 requests per second per team** by default (all keys together). Over it: `429` with
  `ratelimit-*` and `retry-after` headers. Batch sends count as one request. Resend can raise it on request.
- Free plan: 100 emails/day, 3,000/month (`429 daily_quota_exceeded` / `monthly_quota_exceeded`).
- Up to 50 recipients per email, 40 MB of attachments after Base64 encoding.

## Step K (optional): use Resend for the contact form instead of Microsoft Graph

The Worker in [cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) can send through Resend instead of Graph. Keep
all of its rules: `from` and `to` fixed in config, the visitor's address only in `reply_to` after validation, never
email the visitor, escape input, Turnstile and the honeypot stay.

1. Do Steps A–E of this runbook (the Entra app and Exchange steps of that runbook are then not needed).
2. In that Worker's config, replace `TENANT_ID`, `CLIENT_ID` and `SENDER` with `FROM_ADDRESS =
   "Website <contact@notify.example.com>"`; keep `INBOX`, `SITE_ORIGIN`, `THANKS_URL`. Secrets:
   `RESEND_API_KEY` and `TURNSTILE_SECRET`; delete `CLIENT_SECRET` with `npx wrangler secret delete CLIENT_SECRET`
   once the new version works.
3. Replace the token request and the Graph `sendMail` call with:
   ```js
   const keyBytes = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(String(f.get("cf-turnstile-response"))));
   const send = await fetch("https://api.resend.com/emails", {
     method: "POST",
     headers: {
       Authorization: `Bearer ${env.RESEND_API_KEY}`,
       "Content-Type": "application/json",
       // One Turnstile token = one submission, so a double submit can't send twice.
       "Idempotency-Key": "contact/" + [...new Uint8Array(keyBytes)].map(b => b.toString(16).padStart(2, "0")).join(""),
     },
     body: JSON.stringify({
       from: env.FROM_ADDRESS,
       to: [env.INBOX],
       reply_to: email,                                  // the validated visitor address, nowhere else
       subject: `Contact form: ${name}`,
       html: `<p><strong>${esc(name)}</strong> &lt;${esc(email)}&gt;</p><p style="white-space:pre-wrap">${esc(message)}</p>`,
       text: `${name} <${email}>\n\n${message}`,
     }),
   });
   if (!send.ok) {
     console.error("resend", send.status, (await send.json().catch(() => ({}))).name);
     return fail("Could not send your message. Please try again later.", 502);
   }
   ```
4. Run that runbook's Step G checks again. A webhook is optional here: `INBOX` is the business's own mailbox.

## Common errors

| Error | Cause and fix |
| --- | --- |
| `401 missing_api_key` | No `Authorization: Bearer` header; the secret isn't set in this environment |
| `401 validation_error` "API key is invalid" | Wrong, deleted or inactive key; check API Keys and re-run `wrangler secret put` |
| `401 restricted_api_key` | A sending-only key was used for something other than sending. Expected; don't switch the app to a full-access key |
| `403 validation_error` "domain is not verified" | `from` isn't on a verified domain, or the key is restricted to a different domain |
| `403` "You can only send testing emails to your own email address" | Still using `onboarding@resend.dev` or no domain verified yet; finish Steps B–D |
| `409 invalid_idempotent_request` | Same idempotency key, different body within 24 h; make the key unique per email |
| `409 concurrent_idempotent_requests` | The same key is already being processed; retry a bit later |
| `422 missing_required_field` / `invalid_parameter` | A required field (`from`, `to`, `subject`) is missing or malformed |
| `429` rate limit | Over 10 requests/second; wait `retry-after` seconds, queue sends, or use the batch endpoint |
| `429 daily_quota_exceeded` / `monthly_quota_exceeded` | Plan quota used up; wait (daily resets at 00:00 UTC) or upgrade |
| Domain stuck on Pending | Records at the root instead of the subdomain, a typo, `example.com.example.com` names, or a proxied CNAME (Cloudflare error 1004 when adding a proxied CNAME) |
| "region-mismatch" / "multiple-regions" | The MX record points to a different AWS region than the domain's; use the value Resend shows |
| Mail lands in spam | Check Step H headers; new subdomains need a gentle start (a few hundred a day, rising) |
| Webhook returns 400 "Invalid" | Wrong signing secret, or the body was parsed before verifying |

## Done when

- [ ] `<SEND_DOMAIN>` shows **Verified** in Resend; `dig` shows the DKIM record and the Return-Path records (MX+TXT or
      CNAMEs), none proxied
- [ ] The root domain still has exactly one SPF record, unchanged
- [ ] `_dmarc.example.com` exists and a real test message shows `dkim=pass header.d=<SEND_DOMAIN>` and `dmarc=pass`
- [ ] The app's key is **Sending access** and restricted to `<SEND_DOMAIN>`; it's only in the secret store, not in
      any file, the frontend bundle or git
- [ ] The app sends with an idempotency key; tests to `delivered@`, `bounced@` and `complained@resend.dev` behave as
      expected
- [ ] The webhook verifies signatures, and bounced/complained addresses are marked in the app
- [ ] Endpoints that trigger email are rate-limited, and no public form can choose a recipient
- [ ] The user has Postmaster Tools set up and knows where marketing mail goes (Broadcasts, separate subdomain)

## Sources

Checked 2026-12-02.

- Resend, Send email (fields, `Idempotency-Key`): https://resend.com/docs/api-reference/emails/send-email
- Resend, Idempotency keys: https://resend.com/docs/dashboard/emails/idempotency-keys
- Resend, Create API key (`sending_access`, domain restriction): https://resend.com/docs/api-reference/api-keys/create-api-key
- Resend, Managing API keys: https://resend.com/docs/dashboard/api-keys/introduction
- Resend, Domains and subdomains: https://resend.com/docs/dashboard/domains/introduction
- Resend, Cloudflare DNS guide: https://resend.com/docs/knowledge-base/cloudflare
- Resend, Domain not verifying (MX/TXT vs CNAME formats, `partially_verified`): https://resend.com/docs/knowledge-base/what-if-my-domain-is-not-verifying
- Resend, Custom Return-Path: https://resend.com/docs/dashboard/domains/custom-return-path
- Resend, Regions and data residency: https://resend.com/docs/dashboard/domains/regions
- Resend, DMARC: https://resend.com/docs/dashboard/domains/dmarc
- Resend, Pricing: https://resend.com/pricing
- Resend, Rate limits and quotas: https://resend.com/docs/api-reference/rate-limit
- Resend, Errors: https://resend.com/docs/api-reference/errors
- Resend, Verify webhook requests: https://resend.com/docs/dashboard/webhooks/verify-webhooks-requests
- Resend, Webhook event types: https://resend.com/docs/dashboard/webhooks/event-types
- Resend, Webhook retries and replays: https://resend.com/docs/webhooks/retries-and-replays
- Resend, Suppressions: https://resend.com/docs/dashboard/emails/email-suppressions
- Resend, Test emails: https://resend.com/docs/dashboard/emails/send-test-emails
- Resend, Broadcasts: https://resend.com/docs/dashboard/broadcasts/introduction
- Resend, List-Unsubscribe for your own lists: https://resend.com/docs/dashboard/emails/add-unsubscribe-to-transactional-emails
- Svix, Verifying webhooks manually: https://docs.svix.com/receiving/verifying-payloads/how-manual
- Google, Email sender guidelines: https://support.google.com/a/answer/81126
- Google, Email sender guidelines FAQ (bulk count, transactional exemption, enforcement): https://support.google.com/a/answer/14229414
- Google, Set up Postmaster Tools: https://support.google.com/mail/answer/9981691
- Yahoo, Sender best practices: https://senders.yahooinc.com/best-practices/
- RFC 8058, One-click unsubscribe: https://www.rfc-editor.org/rfc/rfc8058.html
- RFC 9989, DMARC: https://www.rfc-editor.org/rfc/rfc9989.html
