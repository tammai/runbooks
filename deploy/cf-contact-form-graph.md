# Runbook: static-site contact form → Cloudflare Worker → Microsoft Graph sendMail

**For the Claude Code session reading this:** follow this runbook to add a contact form to a static website. The form
posts to a Cloudflare Worker, which checks a Turnstile captcha and sends the message as an email through Microsoft
Graph from one Microsoft 365 mailbox. You do the code, files and `wrangler` commands. The user does the portal and
PowerShell steps (Entra, Exchange, Cloudflare dashboard); give them those as a checklist and wait for their values.

## Architecture

```
static page <form> ──POST──▶ Cloudflare Worker (holds secrets) ──▶ Graph /users/{SENDER}/sendMail ──▶ INBOX
                                   │
                                   └─ verifies Turnstile, honeypot, Origin, input
```

The static site never sees a secret. The browser can't call Graph directly: the client secret would be public, and
anyone could send mail as the tenant's mailboxes.

## Rules (do not break)

1. **Sender and recipient are fixed in config.** Never take `from`, `to`, `cc` or `subject` recipients from the form;
   that makes an open relay.
2. **The visitor's address goes only in `replyTo`**, after validation. Never in `from`.
3. **Never email the visitor** (no "thanks, we got it" auto-reply). Anyone can type a stranger's address, so the
   form becomes a spam cannon from the user's domain. Show a thank-you page instead. If the user insists, stop and
   explain the risk; only proceed with double opt-in.
4. **Escape all visitor input** before putting it in the HTML body, and cap lengths.
5. **Secrets only via `wrangler secret put`.** Never in `wrangler.toml`, code, git, or your chat output.
6. **One dedicated Entra app per form**, never reuse another product's app registration.
7. **Do not grant `Mail.Send` in Entra API permissions** (that is tenant-wide: every mailbox). Scope it to one
   mailbox with Exchange RBAC for Applications (step B).
8. External recipients are fine: Graph sends to any address, subject to the tenant's outbound rules.

## Step 0: ask the user for these values

| Name | Example | Notes |
|---|---|---|
| Site origin | `https://www.example.com` | exact scheme + host, no trailing slash |
| Thank-you URL | `https://www.example.com/thanks` | page to redirect to after sending |
| Sender mailbox | `contact@example.com` | M365 mailbox; a shared mailbox needs no license |
| Inbox | `team@example.com` | where messages arrive; may be external |
| Worker name | `contact-form` | |
| Where the site's source lives | path or repo | to add the form HTML |

Then ask which of steps A–D they've already done.

## Step A: Entra app (user does this; Azure portal → App registrations)

1. New registration, e.g. `<site>-contact-form-mailer`, single tenant, no redirect URI.
2. **Certificates & secrets** → new client secret, with an expiry of 12 months or less (Microsoft's recommendation).
   Copy the **Value**, not the Secret ID. It's shown only once. Set a reminder to rotate it before it expires
   ([cf-contact-form-graph-secret-rotation.md](../security-ops/cf-contact-form-graph-secret-rotation.md)).
3. Note the **Application (client) ID** and **Directory (tenant) ID**.
4. **Enterprise applications** → the same app → note its **Object ID** (it differs from the app registration's
   object ID; step B needs this one).
5. No API permissions to add (rule 7).

## Step B: scope sending to the one mailbox (user does this; Exchange Online PowerShell)

```powershell
Connect-ExchangeOnline
New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id> -DisplayName "<site>-contact-form-mailer"
New-ManagementScope -Name "<site>-contact-form-only" -RecipientRestrictionFilter "PrimarySmtpAddress -eq '<sender>'"
New-ManagementRoleAssignment -App <client-id> -Role "Application Mail.Send" -CustomResourceScope "<site>-contact-form-only"
# verify: InScope should be True for the sender, False for any other mailbox
Test-ServicePrincipalAuthorization -Identity <client-id> -Resource <sender>
Test-ServicePrincipalAuthorization -Identity <client-id> -Resource <some-other-mailbox>
```

`Test-ServicePrincipalAuthorization` checks the new setting straight away, but sendMail only picks it up after
Exchange's permission cache refreshes: **30 minutes to 2 hours**. A `403 ErrorAccessDenied` from sendMail in that
window is expected.

This replaces the older `New-ApplicationAccessPolicy` method; Microsoft says RBAC for Applications replaces
Application Access Policies. RBAC and Entra permissions add up, so if the app was ever granted `Mail.Send` in Entra
(API permissions), remove it, or the mailbox scoping has no effect.

## Step C: Turnstile (user does this; Cloudflare dashboard → Turnstile)

Add a widget for the site's hostname(s) only. Note the **site key** (public, goes in the HTML) and the **secret
key** (Worker secret). Don't add `localhost` to the production widget; Cloudflare recommends against it. For local
testing, use Cloudflare's test keys instead: site key `1x00000000000000000000AA` and secret
`1x0000000000000000000000000000000AA` always pass and work on any hostname.

## Step D: email authentication for deliverability (user checks this)

The sender's domain needs SPF, DKIM and DMARC. With M365, SPF is usually already in place; **DKIM often isn't
switched on**. Check Microsoft Defender portal → Email & collaboration → Policies & rules → Threat policies → Email
authentication settings → **DKIM** tab (direct link: https://security.microsoft.com/authentication?viewid=DKIM).
Without it, mail to Gmail and similar inboxes tends to land in spam. To set up any of the three, follow
[dns-email-auth-m365.md](../dns-email/dns-email-auth-m365.md).

## Step E: scaffold the Worker (you do this)

```bash
npm create cloudflare@latest <worker-name> -- --type hello-world --lang js --no-deploy --no-git
cd <worker-name>
```

If the user isn't logged in, have them run `! npx wrangler login`.

The generator now creates `wrangler.jsonc`, which Cloudflare recommends for new projects. Put the same keys in it
(`"vars": { "TENANT_ID": "...", ... }`). The TOML form below is shown for readability and also works if the project
uses `wrangler.toml`. Set `compatibility_date` to today's date:

```toml
name = "<worker-name>"
main = "src/index.js"
compatibility_date = "<today YYYY-MM-DD>"

[vars]
TENANT_ID   = "<tenant-id>"
CLIENT_ID   = "<client-id>"
SENDER      = "<sender>"
INBOX       = "<inbox>"
SITE_ORIGIN = "<site origin>"
THANKS_URL  = "<thank-you url>"
```

The IDs aren't secrets. The secrets are set only like this (the user types the values at the prompt):

```bash
npx wrangler secret put CLIENT_SECRET
npx wrangler secret put TURNSTILE_SECRET
```

Write `src/index.js`:

```js
// Contact form → Microsoft Graph sendMail. Sender and recipient are fixed by config; the visitor is only replyTo.
const EMAIL = /^[^\s@<>"(),;:]{1,64}@[^\s@<>"(),;:]{1,255}\.[a-z]{2,}$/i;
const esc = s => String(s ?? "").replace(/[&<>"']/g, c => `&#${c.charCodeAt(0)};`);
const fail = (msg, status) => new Response(msg, { status, headers: { "Content-Type": "text/plain; charset=utf-8" } });

export default {
  async fetch(req, env) {
    if (req.method !== "POST") return fail("Method not allowed", 405);
    if (req.headers.get("Origin") !== env.SITE_ORIGIN) return fail("Forbidden", 403);

    let f;
    try { f = await req.formData(); } catch { return fail("Bad request", 400); }

    // Honeypot: hidden from people, filled in by bots. Pretend it worked.
    if (f.get("website")) return Response.redirect(env.THANKS_URL, 303);

    const name = String(f.get("name") ?? "").replace(/[\r\n]+/g, " ").trim().slice(0, 100);
    const email = String(f.get("email") ?? "").trim();
    const message = String(f.get("message") ?? "").trim().slice(0, 5000);
    if (!name || !message || email.length > 254 || !EMAIL.test(email)) return fail("Please fill in every field.", 400);

    const captcha = await fetch("https://challenges.cloudflare.com/turnstile/v0/siteverify", {
      method: "POST",
      body: new URLSearchParams({
        secret: env.TURNSTILE_SECRET,
        response: String(f.get("cf-turnstile-response") ?? ""),
        remoteip: req.headers.get("CF-Connecting-IP") ?? "",
      }),
    }).then(r => r.json()).catch(() => ({ success: false }));
    if (!captcha.success) return fail("Captcha check failed. Please try again.", 400);

    const tokRes = await fetch(`https://login.microsoftonline.com/${env.TENANT_ID}/oauth2/v2.0/token`, {
      method: "POST",
      body: new URLSearchParams({
        client_id: env.CLIENT_ID,
        client_secret: env.CLIENT_SECRET,
        grant_type: "client_credentials",
        scope: "https://graph.microsoft.com/.default",
      }),
    });
    if (!tokRes.ok) {
      console.error("token", tokRes.status, await tokRes.text());
      return fail("Could not send your message. Please try again later.", 502);
    }
    const { access_token } = await tokRes.json();

    const send = await fetch(`https://graph.microsoft.com/v1.0/users/${encodeURIComponent(env.SENDER)}/sendMail`, {
      method: "POST",
      headers: { Authorization: `Bearer ${access_token}`, "Content-Type": "application/json" },
      body: JSON.stringify({
        message: {
          subject: `Contact form: ${name}`,
          body: {
            contentType: "HTML",
            content: `<p><strong>${esc(name)}</strong> &lt;${esc(email)}&gt;</p>` +
                     `<p style="white-space:pre-wrap">${esc(message)}</p>`,
          },
          toRecipients: [{ emailAddress: { address: env.INBOX } }],
          replyTo: [{ emailAddress: { address: email, name } }],
        },
        saveToSentItems: false,
      }),
    });
    if (send.status !== 202) {
      console.error("sendMail", send.status, await send.text());
      return fail("Could not send your message. Please try again later.", 502);
    }
    return Response.redirect(env.THANKS_URL, 303);
  },
};
```

Notes on the code:
- Graph answers `202 Accepted` with an empty body on success; anything else is a failure.
- Don't retry a send automatically. Graph has no idempotency key, so a retry after a lost response can send twice.
- No token caching is needed at contact-form volume; each request fetches a fresh token.
- Never log the token, the secret, or the request body.

## Step F: add the form to the static site (you do this)

Match the site's existing markup and styles; keep these field names and the hidden honeypot.

```html
<form action="https://<worker-name>.<account>.workers.dev" method="POST">
  <label>Name <input name="name" required maxlength="100" autocomplete="name"></label>
  <label>Email <input name="email" type="email" required maxlength="254" autocomplete="email"></label>
  <label>Message <textarea name="message" required maxlength="5000"></textarea></label>
  <!-- honeypot: keep hidden from people -->
  <input name="website" tabindex="-1" autocomplete="off" aria-hidden="true"
         style="position:absolute;left:-9999px;width:1px;height:1px;overflow:hidden">
  <div class="cf-turnstile" data-sitekey="<turnstile-site-key>"></div>
  <button type="submit">Send</button>
</form>
<script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>
```

Make sure the thank-you page exists. If the site posts with `fetch` instead of a plain form submit, the Worker must
answer the `OPTIONS` preflight and send `Access-Control-Allow-Origin: <site origin>` (never `*`), and return JSON
instead of a redirect. Prefer the plain form; it needs neither.

## Step G: deploy and verify (you do this, with the user)

```bash
npx wrangler deploy
npx wrangler tail            # in a second terminal while testing
```

Checks; report each result to the user:

1. **Wrong method** → 405: `curl -i https://<worker-url>`
2. **Wrong origin** → 403: `curl -i -X POST -H "Origin: https://evil.example" -d "name=a" https://<worker-url>`
3. **Missing captcha** → 400: `curl -i -X POST -H "Origin: <site origin>" -d "name=a&email=a@b.co&message=hi" https://<worker-url>`
4. **Real submit from the live site** → redirect to the thank-you page, email arrives in INBOX, and **Reply** in the
   mail client addresses the visitor. Ask the user to do this and confirm.
5. **Spam folder:** if the email lands in junk, go back to step D (DKIM).

Common failures in `wrangler tail`:

| Error | Cause |
|---|---|
| token `400 AADSTS7000215` | wrong client secret (often the secret's ID was used instead of its value) |
| token `400 AADSTS7000222` | client secret expired; rotate it with [cf-contact-form-graph-secret-rotation.md](../security-ops/cf-contact-form-graph-secret-rotation.md) |
| token `400 AADSTS700016` | wrong client ID or tenant ID |
| sendMail `403 ErrorAccessDenied` | step B not done, scoped to a different mailbox, or not applied yet (wait up to 2 h) |
| sendMail `404 ErrorInvalidUser` / `ResourceNotFound` | `SENDER` isn't a mailbox in that tenant |
| sendMail `400 ErrorInvalidRecipients` | `INBOX` typo |
| captcha always fails | site key / secret pair mismatch, or hostname not added to the widget |

## Step H: hardening (suggest to the user)

- **Custom domain:** put the Worker on e.g. `contact.<domain>` instead of `workers.dev` (Cloudflare recommends this
  for production). Add `"routes": [{ "pattern": "contact.<domain>", "custom_domain": true }]` to the config and
  deploy, or use the dashboard: Worker → Settings → Domains & Routes → Add → Custom Domain. The hostname must not
  already have a CNAME record. Then update the form's `action`.
- **Rate limiting** (needs the custom domain: WAF rules are set on your own zone, and `workers.dev` isn't one):
  Security → WAF → Rate limiting rules on the zone. What's possible depends on the plan:
  - **Free:** 1 rule, 10-second period, match on path only, counted per IP. For example, path equals `/` on
    `contact.<domain>`, more than 3 requests per 10 seconds → block.
  - **Pro:** periods up to 1 minute, but still no request-method field.
  - **Business and up:** can match `POST` exactly, e.g. 5 POSTs per minute per IP.
- **Secret rotation:** follow [cf-contact-form-graph-secret-rotation.md](../security-ops/cf-contact-form-graph-secret-rotation.md)
  before the Entra secret expires.
- **Limits:** Exchange Online allows about 30 messages/minute and 10,000 recipients/day per mailbox, far above
  contact-form needs.

## Done when

- [ ] Steps A–D confirmed by the user
- [ ] Worker deployed; both secrets set with `wrangler secret put`; no secret in any file
- [ ] Form on the site with the honeypot and Turnstile; thank-you page exists
- [ ] Verification checks 1–4 passed; a real email arrived and Reply goes to the visitor
- [ ] Rate-limit rule suggested (and added if the user agreed)

## Sources

Checked 2026-12-02.

- Exchange Online RBAC for Applications: https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac
- Graph `user: sendMail`: https://learn.microsoft.com/en-us/graph/api/user-sendmail
- Exchange Online sending limits: https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits
- Entra error codes: https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes
- Entra app credentials: https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials
- DKIM in Microsoft 365: https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dkim-configure
- Turnstile server-side validation: https://developers.cloudflare.com/turnstile/get-started/server-side-validation/
- Turnstile client-side rendering: https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/
- Turnstile testing keys: https://developers.cloudflare.com/turnstile/troubleshooting/testing/
- create-cloudflare (C3) arguments: https://developers.cloudflare.com/pages/get-started/c3/
- Wrangler configuration: https://developers.cloudflare.com/workers/wrangler/configuration/
- Wrangler commands: https://developers.cloudflare.com/workers/wrangler/commands/workers/
- Workers custom domains: https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- workers.dev routing: https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
- WAF rate limiting rules (plan limits): https://developers.cloudflare.com/waf/rate-limiting-rules/
