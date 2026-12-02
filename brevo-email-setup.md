# Runbook: send app email with Brevo (transactional, with marketing kept separate)

**For the Claude Code session reading this:** follow this runbook to set up Brevo so that an app can send
transactional email (sign-up confirmations, password resets, receipts, contact-form notifications) from a subdomain
of the user's domain. If they also want newsletters (Brevo "campaigns"), this runbook keeps those on a second
subdomain so a bad campaign can't hurt password-reset delivery. You write the sending code, the webhook receiver, and
run the read-only `dig` checks and `curl` tests. The user does the Brevo and Cloudflare dashboard clicks and types
secrets into their own terminal. Give them those steps as a checklist and wait for their values.

If the domain's DNS isn't on Cloudflare yet, do [cf-dns-migration.md](cf-dns-migration.md) first. If the root domain
has no SPF, DKIM or DMARC yet, do [dns-email-auth-m365.md](dns-email-auth-m365.md) (or at least its DMARC step) first
or alongside: this runbook relies on the root domain's DMARC record.

## Architecture

```
app backend (holds the key) ──POST https://api.brevo.com/v3/smtp/email──▶ Brevo ──▶ recipient inbox
   │  From: no-reply@notify.example.com                                     │
   │                                                                        └─ events ──POST──▶ /brevo-webhook (your app)
   │                                                                              hard_bounce, spam, blocked, unsubscribed
Brevo campaigns (marketing) ── From: hello@news.example.com ─────────────▶ subscribers (with one-click unsubscribe)

Cloudflare DNS for example.com (all DNS only / grey cloud):
  notify  TXT   brevo-code:...                       ← proves ownership of notify.example.com
  brevo1._domainkey.notify  CNAME  b1.<...>.dkim.brevo.com   (or one TXT mail._domainkey.notify; Brevo decides)
  brevo2._domainkey.notify  CNAME  b2.<...>.dkim.brevo.com
  _dmarc  TXT   v=DMARC1; p=...; rua=...             ← existing org record; covers notify. and news.
  @       TXT   v=spf1 include:spf.protection.outlook.com -all   ← root SPF (Microsoft 365) is NOT touched
```

Why a subdomain: mail from `notify.example.com` builds its own reputation, so a spam complaint wave from newsletters
or a bug that mails thousands of people doesn't drag down the staff mailboxes on `example.com`, and nothing has to be
added to the root domain's SPF record (which may already be near its 10-lookup limit with Microsoft 365).

## Rules (do not break)

1. **Send from a subdomain, never the root domain.** Transactional on `notify.<domain>`, marketing on
   `news.<domain>`. Don't edit the root domain's SPF record for Brevo.
2. **The Brevo key lives only on the server.** Never in browser code, a mobile app, git, `wrangler.toml` / `.env`
   committed files, logs, or this chat. Store it with [secrets-management.md](secrets-management.md) (Worker secret
   or Secret Manager). Never print it in your output.
3. **Least privilege.** Prefer a scoped M2M credential with only `transactional.email:write` (Step E). If a classic
   API key is used, it can do everything in the account (export contacts, send campaigns), so lock it to the server's
   IP addresses with **Authorized IPs** and keep one key per app.
4. **Fixed sender, user-controlled values only where safe.** The `sender` address is fixed in config. Never take a
   `from`, `cc`, `bcc` or extra recipients from a request body. For a contact form, the visitor's address goes only
   in `replyTo`, and you never email the visitor (see Step K).
5. **Transactional email contains no marketing.** No promotions in receipts or password resets. Anything promotional
   goes through campaigns on the marketing subdomain, to people who opted in, with one-click unsubscribe.
6. **Never re-send to a suppressed address.** Hard bounces, spam complaints and unsubscribes are stored and checked
   before sending (Step H). Never use the "unblock" endpoint to get around a complaint.
7. **DNS records are DNS only (grey cloud).** A proxied DKIM CNAME returns Cloudflare IPs and DKIM fails.
8. **One DMARC record per name; don't replace the root one.** If Brevo offers to "replace" the DMARC record, decline
   when the root domain already has one (from [dns-email-auth-m365.md](dns-email-auth-m365.md)).
9. **The user signs in to Brevo and Cloudflare themselves.** Never ask for passwords, MFA codes or keys in the chat.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `DOMAIN` | `example.com` | Root domain; DNS must be on Cloudflare |
| `TX_SUBDOMAIN` | `notify.example.com` | Transactional sending subdomain; must not already receive mail (no MX) |
| `TX_FROM` | `no-reply@notify.example.com` | Fixed sender address; a real reply address can go in `replyTo` |
| `TX_FROM_NAME` | `Example App` | Display name |
| `REPLY_TO` | `support@example.com` | Optional; a mailbox people actually read |
| `MKT_SUBDOMAIN` | `news.example.com` | Only if they will send newsletters |
| `APP_RUNTIME` | Cloudflare Worker / Node server on Render / Vercel function | Decides IP restriction options (Step E) |
| `SERVER_IPS` | `203.0.113.10/32` | Fixed outbound IPs of the server, if it has any. Serverless usually doesn't |
| `WEBHOOK_URL` | `https://app.example.com/brevo-webhook` | Where Brevo posts bounce/complaint events |
| `RUA` | `dmarc-reports@example.com` | DMARC report address already used on the root domain |
| Expected volume | 50/day now, 2,000/day in a year | Decides the plan (Step A) |

Then ask whether they already have a Brevo account and whether the root domain already has a DMARC record.

## Step A: account and plan (user does this; brevo.com → Sign up)

1. Sign up at brevo.com with a shared business address (for example `it@<DOMAIN>`), not a personal one, and turn on
   two-factor authentication (profile menu → **Security**).
2. **Plan.** The Free plan allows **300 emails per day** in total (transactional and campaigns share it; unused sends
   don't roll over) and shows Brevo branding in campaigns. If the expected volume is near that, or a password reset
   must never be blocked by a newsletter using up the day's quota, pick a paid plan (Starter or higher, billed by
   monthly volume). Check the current numbers on brevo.com/pricing before deciding; they change.
3. New accounts can be held for a short **account validation** (Brevo asks about the business). API sends fail with
   `account_under_validation` until it's done. Let it finish before Step I.
4. Tell Claude the plan chosen.

## Step B: add the transactional subdomain (user does this; Brevo → Settings → Senders, domains & dedicated IPs → Domains)

Labels move around in Brevo's interface; if they differ, search the settings for "Domains".

1. **Add a domain** → enter `TX_SUBDOMAIN` (for example `notify.example.com`), not the root domain.
2. If Brevo offers to **authenticate automatically** by signing in to Cloudflare, the user may use it, but then
   check the result in Step D: it must not have replaced the root DMARC record (Rule 8) or proxied anything.
   Otherwise choose **manual** setup.
3. Brevo shows a table of records. Ask the user to copy the **Type, Host/Name and Value** of every row and paste them
   to Claude. They hold no secrets. Expect:
   - **Brevo code:** TXT, host is the subdomain itself, value `brevo-code:<hex>`.
   - **DKIM:** either two CNAMEs `brevo1._domainkey` and `brevo2._domainkey` pointing to `b1…dkim.brevo.com` /
     `b2…dkim.brevo.com`, or one TXT `mail._domainkey` with `k=rsa;p=…`. Which one depends on the account; use
     exactly what Brevo shows.
   - **DMARC:** TXT `_dmarc`, typically `v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com`.
   - Brevo does **not** need an SPF include for shared-IP sending: its return-path domain is Brevo's own, and DMARC
     passes through DKIM alignment. Only add an SPF record if Brevo's table explicitly lists one (dedicated IPs).

## Step C: publish the records in Cloudflare (user does this; Cloudflare → the domain → DNS → Records)

Turn Brevo's hostnames into Cloudflare names (Cloudflare appends `<DOMAIN>` itself). For `notify.example.com`:

| Type | Name to type in Cloudflare | Content | Proxy |
| --- | --- | --- | --- |
| TXT | `notify` | `brevo-code:<hex from Brevo>` | DNS only (automatic for TXT) |
| CNAME | `brevo1._domainkey.notify` | `<target from Brevo>` | **DNS only (grey cloud)** |
| CNAME | `brevo2._domainkey.notify` | `<target from Brevo>` | **DNS only (grey cloud)** |
| TXT (instead of the two CNAMEs, if that's what Brevo showed) | `mail._domainkey.notify` | `k=rsa;p=<key from Brevo>` | DNS only |

DMARC: the root record `_dmarc.<DOMAIN>` already covers subdomains (its `sp=` tag, or `p=` if there's no `sp=`). Add
a subdomain record **only if** Brevo keeps flagging DMARC as missing after the others verify, and then only on the
subdomain, never replacing the root record:

| Type | Name | Content |
| --- | --- | --- |
| TXT | `_dmarc.notify` | `v=DMARC1; p=none; rua=mailto:<RUA>` |

Use the same `rua` as the root record so all reports land in one place. Don't add Brevo's `rua@dmarc.brevo.com`
unless the user wants Brevo's DMARC reports too (a record can list two: `rua=mailto:a@x,mailto:b@y`). The policy on
a subdomain record follows the same staged rollout as the root (`p=none` → `quarantine` → `reject`, never jumping;
see [dns-email-auth-m365.md](dns-email-auth-m365.md) Step H). Leave out `pct=` (RFC 9989 made it historic).

Checklist for the user:
- [ ] Add each row above with the real values. Name field: only the part before `.<DOMAIN>`.
- [ ] Every CNAME is **DNS only (grey cloud)**.
- [ ] Nothing at the root (`@`) is changed, and no second `_dmarc` record is created at the root.

## Step D: verify DNS, then authenticate in Brevo (you check; user clicks)

```bash
SUB=notify.example.com
for r in 1.1.1.1 8.8.8.8; do
  echo "== $r"
  dig +short TXT   "$SUB" @$r | grep brevo-code
  dig +short CNAME "brevo1._domainkey.$SUB" @$r
  dig +short CNAME "brevo2._domainkey.$SUB" @$r
  dig +short TXT   "mail._domainkey.$SUB" @$r      # only if Brevo gave the TXT form
  dig +short TXT   "_dmarc.$DOMAIN" @$r            # exactly one v=DMARC1 line
  dig +short TXT   "_dmarc.$SUB" @$r               # empty unless added in Step C
  dig +short MX    "$SUB" @$r                      # should be empty: this subdomain only sends
done
```

An IP address instead of a `…dkim.brevo.com` name means the CNAME is proxied: have the user switch it to DNS only.

Then the user clicks **Authenticate this email domain** (or **Verify**) in Brevo's domain page. All rows should turn
green. You can also check it read-only with the API once a key exists (Step E):
`curl -s -H "api-key: $BREVO_API_KEY" https://api.brevo.com/v3/senders/domains/notify.example.com` → `"verified":true,"authenticated":true`.

Finally, the user adds the sender (Senders tab → **Add a sender**): name `TX_FROM_NAME`, address `TX_FROM`. With the
domain authenticated, no confirmation email is needed for addresses on it.

## Step E: credentials with least privilege (user creates; you wire them in)

Pick one of these. Tell the user up front: "Never paste the key into this chat. When it's needed I'll give you a
command to run in your own terminal."

**Option 1 (preferred where available): scoped M2M credential.** Brevo now offers OAuth 2.0 client-credentials apps
whose tokens carry only the scopes you choose and expire after about an hour. It's created with the Brevo CLI. Ask
the user to run, in their own terminal (`brevo` must be signed in as them):

```bash
brevo app create --name "<app>-transactional" --distribution private --m2m --scopes "transactional.email:write"
```

Check with `brevo app available-scopes` that `transactional.email:write` is the scope that covers
`POST /v3/smtp/email` in their account. The command prints a client ID and secret: the user stores both as secrets
(`BREVO_CLIENT_ID`, `BREVO_CLIENT_SECRET`) with [secrets-management.md](secrets-management.md). The app swaps them
for a token at `https://api.brevo.com/realms/partner/oauth/token` (form fields `grant_type=client_credentials`,
`client_id`, `client_secret`, `scope`) and sends it as `Authorization: Bearer <token>`. Cache the token until shortly
before `expires_in`. This is new (late 2026): if the CLI or scope isn't available to the account, use Option 2.

**Option 2: API key + Authorized IPs.**
1. User: Brevo → profile menu → **SMTP & API** → **API keys** tab → **Generate a new API key**, name it
   `<app>-transactional-<yyyy-mm>`. It's shown once. Don't paste it anywhere except the secret store command:
   - Cloudflare Worker: `npx wrangler secret put BREVO_API_KEY`
   - GCP: `printf '%s' "<paste>" | gcloud secrets create brevo-api-key --data-file=-` typed by the user, or the
     interactive method in [secrets-management.md](secrets-management.md).
2. User: profile menu → **Security** → **Authorized IPs**:
   - If the server has fixed outbound IPs (`SERVER_IPS`), add them (single IPs or CIDR), then turn on blocking of
     unknown IP addresses for **API keys**. Add the IPs first: once blocking is on, other IPs are rejected at once.
   - Serverless platforms (Cloudflare Workers, Vercel, Netlify functions) don't have fixed outbound IPs, so IP
     blocking would break sending. Leave API blocking off there, say so to the user, and compensate: one key used
     only by this app, rotated at least every 6 months and at once if anyone who had access leaves, and Option 1 as
     soon as it's available.
3. SMTP is a separate credential (**SMTP** tab, "SMTP key"), and has its own blocking switch. Only create one if a
   tool can't use the API (for example Supabase Auth's custom SMTP). It is also a secret, and the SMTP login plus key
   can send as any authenticated sender in the account. Never use the account password for SMTP.

## Step F: sending code (you do this)

Node 18+ / Cloudflare Workers (`fetch` is built in). With an API key:

```js
// Transactional send through Brevo. Sender is fixed; only `to`, subject and content vary.
export async function sendTransactional(env, { to, toName, subject, html, text, tag, idempotencyKey }) {
  const res = await fetch("https://api.brevo.com/v3/smtp/email", {
    method: "POST",
    headers: {
      "api-key": env.BREVO_API_KEY,          // or Authorization: `Bearer ${token}` with Option 1
      "content-type": "application/json",
      accept: "application/json",
    },
    body: JSON.stringify({
      sender: { email: env.TX_FROM, name: env.TX_FROM_NAME },
      to: [{ email: to, name: toName }],
      ...(env.REPLY_TO ? { replyTo: { email: env.REPLY_TO } } : {}),
      subject,
      htmlContent: html,
      textContent: text,
      tags: [tag],                           // e.g. "password-reset"; comes back in webhook events
      headers: { idempotencyKey },           // see note below
    }),
  });
  if (res.status !== 201) {
    const err = await res.json().catch(() => ({}));
    console.error("brevo send failed", res.status, err.code);   // never log the key or the body
    throw new Error(`brevo ${res.status} ${err.code ?? ""}`);
  }
  return (await res.json()).messageId;       // store it with the user/order for support lookups
}
```

Notes:
- Success is **201** with `{"messageId": "<…>"}` (202 if `scheduledAt` is used).
- Brevo's reference lists `duplicate_request` / "Request already processed" errors and shows an `idempotencyKey`
  inside `headers`, but doesn't document how it's applied to single sends. Don't rely on it: don't retry a send
  automatically after a timeout. Retry only on `429` and `5xx`, with backoff, at most twice.
- Escape every user-supplied value you put into `htmlContent` (names, order notes). Brevo's `{{params.x}}` template
  variables are another option.
- **Test without sending:** add `"X-Sib-Sandbox": "drop"` to `headers`. Brevo validates the request and returns 201
  with a `messageId` but sends nothing and creates no log. Use it in automated tests and CI.
- Rate limit for this endpoint is far above app needs (1,000 requests/second on all plans); a `429` usually means a
  loop bug, so alert on it.

## Step G: separate marketing from transactional (user does this, only if they send newsletters)

1. Repeat Steps B–D for `MKT_SUBDOMAIN` (`news.<DOMAIN>`), with its own sender, for example
   `hello@news.example.com`. Campaigns use that sender only; the app's transactional code uses only `TX_FROM`.
2. Contacts get into campaign lists only by opting in (a signup form with confirmation is best). Never import app
   users into a marketing list just because they have an account.
3. Gmail and Yahoo bulk-sender rules apply once a domain sends around **5,000 messages a day to Gmail**, counting all
   subdomains of the same root domain together, and the status is permanent once reached. Build for them from the
   start:
   - SPF and DKIM pass, DMARC record exists (`p=none` is enough) and DMARC passes with the From domain aligned.
   - **Marketing** messages carry one-click unsubscribe (`List-Unsubscribe` with an HTTPS URL plus
     `List-Unsubscribe-Post: List-Unsubscribe=One-Click`) and a visible unsubscribe link, and unsubscribes are
     honoured within 2 days. Brevo campaigns add an unsubscribe link; send a test campaign to a Gmail address and
     check **Show original** for both headers before the first real send.
   - Transactional messages (password resets, receipts) don't need an unsubscribe link.
   - Spam complaint rate below **0.3%** in Postmaster Tools, ideally below 0.1%.
4. Brevo's daily quota on the Free plan is shared, so a large campaign can use up the day's 300 and block password
   resets. Another reason to be on a paid plan once campaigns start.

## Step H: bounces, complaints and suppression (you do this; user approves the webhook)

Brevo already stops sending to addresses that hard-bounced, complained or were blocked (Transactional → **Blocked
contacts**, API `GET /v3/smtp/blockedContacts`). The app should also know, so it can show "we couldn't reach your
email address" and stop queueing mail for that user.

1. Write the receiver. Brevo can send a bearer token with each webhook call; the receiver checks it:

```js
// POST /brevo-webhook  — Brevo transactional events
const SUPPRESS = new Set(["hard_bounce", "spam", "blocked", "invalid_email", "unsubscribed"]);

export async function handleBrevoWebhook(req, env, db) {
  const auth = req.headers.get("authorization") ?? "";
  if (!timingSafeEqual(auth, `Bearer ${env.BREVO_WEBHOOK_TOKEN}`)) return new Response("forbidden", { status: 403 });
  const events = [].concat(await req.json());          // one event, or an array if "batched" is on
  for (const e of events) {
    if (SUPPRESS.has(e.event)) await db.suppress(e.email.toLowerCase(), e.event, e["message-id"], e.reason);
  }
  return new Response("ok");                            // answer fast; do heavy work async
}

function timingSafeEqual(a, b) {
  const x = new TextEncoder().encode(a), y = new TextEncoder().encode(b);
  if (x.length !== y.length) return false;
  let d = 0; for (let i = 0; i < x.length; i++) d |= x[i] ^ y[i];
  return d === 0;
}
```

   Before every send, check `db.isSuppressed(to)` and skip (log it) if true. Soft bounces and `deferred` are not
   suppressions; Brevo retries those.
2. The user generates a long random token in their own terminal (`openssl rand -hex 32`), pastes it at the prompt
   of `npx wrangler secret put BREVO_WEBHOOK_TOKEN` (or the app's secret store), and keeps it on the clipboard for
   the webhook setup below. It never goes into this chat.
3. Create the webhook. Either the user does it in Brevo (Transactional → **Settings** → **Webhook** → add a URL, tick
   Hard bounce, Spam, Blocked, Invalid, Unsubscribed, and add the token under authentication), or with the API
   (needs an API key, or an M2M credential with `webhooks:write`; the user runs it so the secrets come from their
   environment):

```bash
curl -s -X POST https://api.brevo.com/v3/webhooks \
  -H "api-key: $BREVO_API_KEY" -H "content-type: application/json" \
  -d "{\"type\":\"transactional\",\"url\":\"$WEBHOOK_URL\",\"description\":\"app suppression\",
       \"events\":[\"hardBounce\",\"spam\",\"blocked\",\"invalid\",\"unsubscribed\"],
       \"auth\":{\"type\":\"bearer\",\"token\":\"$BREVO_WEBHOOK_TOKEN\"}}"
```

   Note the two spellings: the webhook **subscription** uses `hardBounce`, the **payload** says `hard_bounce`.
4. Optionally restrict the endpoint to Brevo's webhook IP ranges (listed in Brevo's help centre) with a Cloudflare WAF
   rule. The token check is the main control.

## Step I: test (you do this, with the user)

1. Sandbox call (nothing is sent): send with `X-Sib-Sandbox: drop` → expect 201.
2. Real send to the user's own Gmail address and an Outlook.com address. Ask them to open **Show original** (Gmail)
   and paste the `Authentication-Results` header. Expect `dkim=pass header.d=notify.example.com` (or `header.i=…`)
   and `dmarc=pass`. `spf=pass` will be for a Brevo domain, which is fine: DMARC passes on DKIM.
3. Webhook: Brevo's webhook page can send a test event; check the app logged it. Then send one real message to a
   non-existent address on a domain the user controls (for example `no-such-user-1234@example.com` if that domain's
   mail server rejects unknown users) and confirm a `hard_bounce` event arrives and the address is suppressed.
   Don't invent addresses at Gmail or other providers for this.
4. Confirm the app refuses to send to that suppressed address next time.

## Step J: monitoring (user sets up; you explain)

- **Brevo:** Transactional → **Statistics** and **Logs** (delivered, bounces, spam complaints per day).
- **Google Postmaster Tools** (postmaster.google.com): add `<DOMAIN>` and verify it with the TXT record it gives
  (Cloudflare, DNS only), then add `notify.<DOMAIN>` (and `news.<DOMAIN>`) to see them separately. Watch the
  **spam rate**; investigate above 0.1%, stop campaigns above 0.3%. Data only appears with enough daily Gmail volume.
- **DMARC reports** (`RUA`): after a week, confirm `notify.<DOMAIN>` shows up as passing.

Common errors:

| Symptom | Cause / fix |
| --- | --- |
| `401` `unauthorized`, "Key not found" | Wrong or deleted key, or an SMTP key used as an API key |
| `401` mentioning an unrecognised IP | Authorized IPs blocking is on and the server's IP isn't listed; add the IP (not "turn off") |
| `400` `account_under_validation` | Account validation not finished (Step A) |
| `400` "DMARC policy requires domain authentication" / "DNS records not properly configured" | Step D not complete; re-run the `dig` checks |
| `400` `invalid_parameter` on sender | `sender.email` isn't a sender on an authenticated domain |
| `400` `not_enough_credits` / `Insufficient credits` | Daily or plan quota used up; check campaigns, upgrade plan |
| `429` | Too many requests: look for a send loop |
| SMTP `525 5.7.1` | SMTP IP blocking on and the client's IP isn't authorized |
| Delivered but in spam | DKIM not aligned (check headers), content looks promotional, or new subdomain with no reputation yet: start with low volume |

## Step K (optional): use Brevo for the contact form instead of Microsoft Graph

[cf-contact-form-graph.md](cf-contact-form-graph.md) sends through Microsoft Graph. To use Brevo instead, keep
everything in that runbook (Turnstile, honeypot, Origin check, escaping, rate limiting, **all of its Rules**) and
replace only the token request and the `sendMail` call in its Step E with:

```js
const send = await fetch("https://api.brevo.com/v3/smtp/email", {
  method: "POST",
  headers: { "api-key": env.BREVO_API_KEY, "content-type": "application/json", accept: "application/json" },
  body: JSON.stringify({
    sender: { email: env.SENDER, name: "Website contact form" },   // fixed, e.g. contact-form@notify.example.com
    to: [{ email: env.INBOX }],                                     // fixed
    replyTo: { email, name },                                       // the visitor, validated; only here
    subject: `Contact form: ${name}`,
    htmlContent: `<p><strong>${esc(name)}</strong> &lt;${esc(email)}&gt;</p>` +
                 `<p style="white-space:pre-wrap">${esc(message)}</p>`,
    tags: ["contact-form"],
  }),
});
if (send.status !== 201) { console.error("brevo", send.status); return fail("Could not send your message. Please try again later.", 502); }
```

Then: secrets are `BREVO_API_KEY` and `TURNSTILE_SECRET` (drop `CLIENT_SECRET`, `TENANT_ID`, `CLIENT_ID`); skip its
Steps A, B and D (Entra and Exchange); its Rule 3 still applies: **never email the visitor**. Don't add Brevo to the
root domain's Microsoft 365 setup; the form sends from `notify.<DOMAIN>`.

## Done when

- [ ] Brevo account on a plan that fits the volume; 2FA on
- [ ] `notify.<DOMAIN>` authenticated in Brevo (all rows green); DKIM records are DNS only; root SPF and root DMARC
      unchanged; exactly one `_dmarc` record per name
- [ ] Sender `TX_FROM` exists; app sends only from it
- [ ] Credential is an M2M app with only `transactional.email:write`, or an API key stored as a secret with Authorized
      IPs blocking on (or a written reason why not, for serverless); no secret in any file, log or chat
- [ ] Sandbox test returns 201; a real message shows `dkim=pass` and `dmarc=pass` in Gmail headers
- [ ] Webhook delivers hard bounces/complaints/unsubscribes with a bearer token; app skips suppressed addresses
- [ ] If newsletters: on `news.<DOMAIN>`, opt-in lists only, one-click unsubscribe headers seen in a test message
- [ ] Postmaster Tools set up for the domain; the user knows the 0.1% / 0.3% spam-rate lines

## Sources

Checked 2026-12-02.

- Brevo, Send a transactional email: https://developers.brevo.com/docs/send-a-transactional-email
- Brevo, API reference, Send a transactional email (fields, 201/202, error codes): https://developers.brevo.com/reference/send-transac-email
- Brevo, Using sandbox mode (`X-Sib-Sandbox: drop`): https://developers.brevo.com/docs/using-sandbox-mode
- Brevo, API key authentication: https://developers.brevo.com/docs/api-key-authentication
- Brevo, IP security & authorization: https://developers.brevo.com/docs/ip-security
- Brevo, Machine-to-machine (M2M) authentication: https://developers.brevo.com/docs/oauth-m2m-authentication
- Brevo, OAuth scopes (`transactional.email:write`, `webhooks:write`): https://developers.brevo.com/docs/oauth-scopes
- Brevo, Rate limits: https://developers.brevo.com/docs/api-limits
- Brevo, SMTP relay (SMTP key, ports): https://developers.brevo.com/docs/smtp-integration
- Brevo, Domain authentication and validation (records, API): https://developers.brevo.com/docs/domain-authentication-and-verification
- Brevo, Transactional webhooks (payload events): https://developers.brevo.com/docs/transactional-webhooks
- Brevo, Create a webhook (subscription events, `auth`): https://developers.brevo.com/reference/create-webhook
- Brevo, Secure webhook calls (bearer token, basic auth, IP ranges): https://developers.brevo.com/docs/secured-webhooks
- Brevo help centre (couldn't be fetched directly; checked through search summaries): Authenticate your domain
  (https://help.brevo.com/hc/en-us/articles/12163873383186), Free plan limits
  (https://help.brevo.com/hc/en-us/articles/208580669), Authorize and block IP addresses
  (https://help.brevo.com/hc/en-us/articles/5740111683858)
- Google, Email sender guidelines: https://support.google.com/a/answer/81126
- Google, Email sender guidelines FAQ (transactional exempt from one-click, 48 h, subdomains count): https://support.google.com/a/answer/14229414
- Google, Set up Postmaster Tools: https://support.google.com/a/answer/9981691
- Yahoo, Sender best practices: https://senders.yahooinc.com/best-practices/
- RFC 9989, DMARC: https://www.rfc-editor.org/rfc/rfc9989.html
