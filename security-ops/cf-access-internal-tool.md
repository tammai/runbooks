# Runbook: put an internal tool behind Cloudflare Access (Zero Trust)

**For the Claude Code session reading this:** follow this runbook to make an internal tool, admin page or staging
site reachable only by people who sign in with their work account. It uses a Cloudflare Zero Trust Access
"self-hosted" application in front of the site. Sign-in is with Microsoft Entra ID, or a one-time PIN sent by email
as a fallback. You write the origin code that checks the Access token, and run any `wrangler`/CLI commands. The user
does all Cloudflare Zero Trust and Microsoft Entra dashboard steps, and types every secret straight into those
dashboards. Give them those steps as a checklist and wait for their values.

## Architecture

```
browser ──▶ Cloudflare edge ── Access app for admin.example.com (+ every other hostname of the tool)
                 │  no valid session? ──▶ <team>.cloudflareaccess.com login ──▶ Microsoft Entra ID (or email PIN)
                 │  policy: Allow if in Entra group / email domain; everyone else denied
                 ▼
            origin (Worker, Pages, VM, Cloud Run …) ◀── header Cf-Access-Jwt-Assertion: <signed JWT>
                 └─ checks the JWT signature, `aud` and `iss`; rejects requests without it

machines (CI, uptime checks) ──▶ CF-Access-Client-Id / CF-Access-Client-Secret (service token, Service Auth policy)
```

Access checks every request at Cloudflare's edge. That only protects traffic that goes through the protected
hostname. Any other address that reaches the same tool (a `workers.dev`, `pages.dev` or preview URL, the origin's own
IP or `run.app` URL) must be protected too, turned off, or made to reject requests without a valid token (Step F).

## Rules (do not break)

1. **Allow only named people or groups.** Never add **Include: Everyone**, **Include: Login Methods → One-time PIN** on
   its own, or an email domain anyone can sign up for (`@gmail.com`, `@outlook.com`) to an Allow policy. Each of
   those lets the whole internet in. Access denies by default: anyone who matches no Allow policy is blocked.
2. **Cover every hostname that serves the tool**, or turn it off: custom domain, `workers.dev`, `*.pages.dev`,
   preview and version URLs, and any direct origin URL. One unprotected address is a way around the login.
3. **Check the Access token at the origin** (Step G) whenever the origin can be reached in any way other than
   through the protected hostname. Check the signature against the team's public keys, plus `aud` and `iss`. Never
   trust an email header or cookie without checking the signature, and never hard-code the public key (Cloudflare
   rotates it about every 6 weeks).
4. **Avoid Bypass policies.** Bypass turns Access off for the matched traffic: no login, no identity, and the requests
   aren't logged. For machines, use a service token with a **Service Auth** policy instead (Step H). Only bypass
   truly public files (for example a logo on the login page), and confirm with the user first.
5. **Secrets go only into the dashboards.** The Entra client secret and service-token secrets are typed by the user
   into Cloudflare or the CI secret store. Never in the repo, config files, code or chat.
6. **Don't loosen or delete policies or applications** without the user's explicit OK, and test every change in a
   private browser window before telling the user it's done.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `TEAM_NAME` | `acme` | Zero Trust team name; login page becomes `https://acme.cloudflareaccess.com` |
| `APP_HOSTNAMES` | `admin.example.com` | Every hostname of the tool, including `workers.dev`/`pages.dev`/preview ones |
| `ORIGIN_TYPE` | `worker` / `pages` / `external` | Where the tool runs: a Worker, a Pages project, or a server elsewhere |
| `IDP` | `entra` / `otp` | Microsoft Entra ID (recommended for M365 orgs), or email one-time PIN |
| `ALLOW_RULE` | Entra group `Admin-Tool-Users`, or `@example.com` | A group is better than a whole email domain |
| `ENTRA_GROUP_OBJECT_ID` | `00000000-0000-0000-0000-000000000000` | Entra → Groups → the group → Object ID |
| `OTP_EMAILS` | `ana@partner.example` | Only for OTP: exact addresses, never a public mail domain (Rule 1) |
| `SESSION_DURATION` | `8h` | How long before people must sign in again; default is 24 h |
| `MACHINE_CLIENTS` | `GCP uptime check, CI` | Anything that must reach the tool without a person signing in |

## Step A: create the Zero Trust organization (user does this; Cloudflare dashboard → Zero Trust)

Skip if the account already has Zero Trust (the user sees a team name under **Zero Trust** → **Settings**).

1. Turn on two-factor authentication for the Cloudflare login, if it isn't on.
2. Open **Zero Trust**. Enter `TEAM_NAME` as the team name. Changing it later breaks the Entra redirect URI from
   Step B, so pick a lasting one.
3. Choose the **Zero Trust Free** plan. Onboarding asks for payment details even on Free; the Free plan isn't charged.
4. **Seat limit:** the Free plan covers **50 users**. Anyone who signs in to any Access application takes a seat and
   keeps it until removed. When all seats are used, new people can't sign in. Free seats under **Zero Trust** →
   **Team & Resources** → **Users** → select users → **Action** → **Remove users**, or automatically under **Zero
   Trust** → **Settings** → **Admin controls** → **Remove inactive users from seats**. Revoking a session doesn't free
   the seat.

## Step B: identity provider (user does this; Microsoft Entra admin center + Zero Trust)

### Option 1: Microsoft Entra ID (recommended)

In the **Microsoft Entra admin center**:

1. **Applications** → **Enterprise applications** → **New application** → **Create your own application**. Name it,
   for example, `Cloudflare Access`, and choose the option to register an application you're developing
   (non-gallery). Accounts in this organizational directory only.
2. Under **Redirect URI** (on the registration page, or later under the app registration's **Authentication**):
   platform **Web**, URI `https://<TEAM_NAME>.cloudflareaccess.com/cdn-cgi/access/callback`.
3. Note the **Application (client) ID** and **Directory (tenant) ID** (not secret; Claude may see them).
4. **Certificates & secrets** → **New client secret**. Copy the **Value** right away (it's shown once). Note the
   expiry date and set a reminder: sign-in stops working when it expires.
5. **API permissions** → **Add a permission** → **Microsoft Graph** → **Delegated**: `email`, `offline_access`,
   `openid`, `profile`, `User.Read`, `Directory.Read.All`, `GroupMember.Read.All`. Then **Grant admin consent**.
   This is the set Cloudflare tests against; the two `Read.All` permissions are needed to read group membership.

Then in Cloudflare: **Zero Trust** → **Integrations** → **Identity providers** → **Add new identity provider** →
**Azure AD**. Paste the client ID, the client **secret value** (typed or pasted by the user, Rule 5) and the tenant
ID. Turn on **Support groups** if policies will use Entra groups. **Save**, then **Test**: the test page should show
the user's email and groups.

### Option 2: one-time PIN (fallback, or for a few outside people)

**Zero Trust** → **Integrations** → **Identity providers** → **Add new identity provider** → **One-time PIN**. People
type their email and get a 6-digit code that lasts 10 minutes. Access only sends a code to addresses an Allow policy
would let in. If codes don't arrive, the mail filter may be eating them: allow `noreply@notify.cloudflare.com`.

If both are on, people pick one on the login page. A person who signs in with a PIN has no Entra groups, so group
rules won't match them.

## Step C: the Access application and policy (user does this; Zero Trust → Access controls)

**If the tool is a Worker (`ORIGIN_TYPE` = `worker`), use the simpler route instead:** **Workers & Pages** → the
Worker → **Access** tab → **Protect this Worker behind Access** → **All traffic** → choose or create a policy →
review the session duration → **Apply Access**. This covers all of the Worker's hostnames: routes, Custom Domains,
`workers.dev` and Previews. It creates a self-hosted application that can be refined in Zero Trust as below (for
example to switch on Entra and instant authentication). Then continue with Step D. Worker-level Access doesn't support
WebSockets; use the hostname application below if the tool needs them.

Otherwise:

1. **Zero Trust** → **Access controls** → **Applications** → **Create new application** → **Self-hosted and
   private** → **Add public hostname**. Choose the domain from the **Domain** list and enter the subdomain (for
   example `admin`). Add one public hostname per entry in `APP_HOSTNAMES` that is on a Cloudflare zone. Leave the path
   empty to protect the whole site.
2. **Access policies** → create a new policy:
   - Name: `<tool> users`, **Action: Allow**
   - **Include:** **Azure Groups** → `ENTRA_GROUP_OBJECT_ID` (or **Emails ending in** → `@example.com`; or **Emails**
     → each of `OTP_EMAILS`)
   - If both Entra and one-time PIN are enabled and the rule is an email domain, add **Require: Login Methods → Azure
     AD**, so staff must use their real work login and not a PIN.
   - Session duration: `SESSION_DURATION`.
3. **Identity providers:** tick only the ones from Step B. With a single provider, turn on **Apply instant
   authentication** (skips the Cloudflare login page and goes straight to Microsoft).
4. **Session Duration** (application): `SESSION_DURATION`. 24 hours is the default; shorter (for example 8 hours) for
   admin tools. Access checks the session on every request; when it expires, the user signs in again.
5. **Create.** Then open the application again → **Additional settings** and copy the **Application Audience (AUD)
   Tag**. Give it to Claude together with the team domain `https://<TEAM_NAME>.cloudflareaccess.com`. Neither is a
   secret.
6. Test before relying on it: **Access controls** → **Applications** → the app → **Edit** → **Policies** → **Policy
   tester** → **Test policies** with an allowed and a not-allowed email.

## Step D: the origin (you do this, depending on `ORIGIN_TYPE`)

- **`worker` / `pages`:** nothing to route; the Access application sits in front of the existing hostname.
- **`external` (VM, Cloud Run, another host):** the hostname must be a **proxied** (orange cloud) DNS record on
  Cloudflare, or a Cloudflare Tunnel route. Without the proxy, traffic never passes Access. With a Tunnel, create the
  Access application before the public route, and turn on the tunnel's **Protect with Access** setting for the
  route.

## Step E: session and sign-out (user decides)

- People can sign out of all Access apps at `https://<TEAM_NAME>.cloudflareaccess.com/cdn-cgi/access/logout`.
- To kick everyone out (for example after removing someone from the group): **Access controls** → **Applications** →
  the app → **Edit** → **Revoke existing tokens**. For one person: disable them in Entra, then **Team & Resources** →
  **Users** → the user → **Action** → **Revoke**.
- Sign-in attempts are under **Zero Trust** → **Insights** → **Logs** → **Access authentication logs**.

## Step F: close the side doors (you and the user)

List every address that serves the tool (Rule 2) and handle each one:

| Address | What to do |
| --- | --- |
| Worker `*.workers.dev`, Preview and Version URLs | Covered by the Worker **Access** tab with **All traffic** (Step C). Or set `"workers_dev": false` and `"preview_urls": false` in `wrangler.jsonc` and deploy (`workers_dev: false` alone doesn't stop Preview URLs). |
| Pages preview deployments (`*.<project>.pages.dev`) | User: **Workers & Pages** → the project → **Settings** → **General** → **Enable access policy**. |
| Pages production `<project>.pages.dev` | Not covered by the setting above. User: after enabling it, click **Manage** on the created Access policy, open the application → **Configure**, delete the `*` in the **Subdomain** field and save (rename the app if it complains). Then go back to the Pages project and click **Enable access policy** again, so there are two applications: `<project>.pages.dev` and `*.<project>.pages.dev`. |
| Origin's own URL or IP (`*.run.app`, a VM IP, another host's URL) | Block it at the origin (firewall to Cloudflare IPs, or a Tunnel with no public IP), **and** check the JWT (Step G). |

Then check each address in a private window (see **Done when**).

## Step G: check the Access token at the origin (you do this)

Skip only for a pure static site (Workers static assets or Pages with no code): there is no origin code, so Step F
has to cover every address. For anything with server code, add this check in front of every route.

Configure, not secret: `CF_ACCESS_TEAM_DOMAIN=https://<TEAM_NAME>.cloudflareaccess.com` and `CF_ACCESS_AUD=<AUD tag>`
(as `[vars]` in `wrangler.toml` for a Worker, or environment variables elsewhere). Use the `jose` library
(`npm i jose`). It fetches and caches the public keys and handles key rotation:

```js
// Cloudflare Access JWT check. Rejects every request that didn't come through Access.
import { createRemoteJWKSet, jwtVerify } from "jose";

let jwks;
export async function accessUser(headers, env) {
  const token = typeof headers.get === "function"
    ? headers.get("cf-access-jwt-assertion")      // Fetch API (Workers, Deno, Bun, Node fetch handlers)
    : headers["cf-access-jwt-assertion"];         // Node/Express (headers are lower-cased)
  if (!token) return null;
  jwks ??= createRemoteJWKSet(new URL(`${env.CF_ACCESS_TEAM_DOMAIN}/cdn-cgi/access/certs`));
  try {
    const { payload } = await jwtVerify(token, jwks, {
      issuer: env.CF_ACCESS_TEAM_DOMAIN,
      audience: env.CF_ACCESS_AUD,
    });
    return payload;   // payload.email for people; service-token requests carry no email
  } catch {
    return null;
  }
}

// Worker example:
// export default { async fetch(req, env) {
//   const user = await accessUser(req.headers, env);
//   if (!user) return new Response("Forbidden", { status: 403 });
//   ...
// } };
//
// Express example:
// app.use(async (req, res, next) => (await accessUser(req.headers, process.env)) ? next() : res.status(403).send("Forbidden"));
```

Notes:
- Read the `Cf-Access-Jwt-Assertion` header, not the `CF_Authorization` cookie; the cookie isn't always passed.
- A Worker protected through its **Access** tab can also call `await ctx.access.getIdentity()` without parsing the
  JWT. `ctx.access` isn't passed to Workers that also serve static assets, so the JWT check above is the portable
  choice.
- Don't log the token.

## Step H: access for machines (only if `MACHINE_CLIENTS` is set; user creates, you wire up)

1. User: **Zero Trust** → **Access controls** → **Service credentials** → **Service Tokens** → **Create Service
   Token**. Name it after the client (for example `gcp-uptime-check`) and pick an expiry (one year is typical; set a
   reminder). Copy the **Client ID** and **Client Secret** straight into the client's secret store (the secret is shown
   once, Rule 5).
2. User: on the application, add a second policy: **Action: Service Auth**, **Include: Service Token** → that token.
   The action must be **Service Auth**, or Access asks the machine for a login.
3. The client sends both headers on every request:
   ```
   CF-Access-Client-Id: <client id>
   CF-Access-Client-Secret: <client secret>
   ```
   For a Google Cloud uptime check, see [gcp-uptime-ssl-monitoring.md](gcp-uptime-ssl-monitoring.md) (headers set
   with `--headers` and hidden with `--mask-headers=true`).

## Done when

- [ ] In a private window, `https://<each APP_HOSTNAME>/` sends the user to `<TEAM_NAME>.cloudflareaccess.com` and,
      after signing in with an allowed account, shows the tool
- [ ] Signing in with a not-allowed account (or a PIN for an address not in the policy) is refused; the Policy tester
      agrees
- [ ] `curl -sI https://<APP_HOSTNAME>/` (no cookie) returns a redirect (`302`) to `<TEAM_NAME>.cloudflareaccess.com`
- [ ] The same `curl -sI` against every side door from Step F (`workers.dev`, `pages.dev`, a preview URL, the origin
      URL) returns the Access redirect, `403`, or doesn't resolve; never the tool itself
- [ ] With origin code: a request straight to the origin with a made-up header
      (`curl -s -o /dev/null -w "%{http_code}" -H "Cf-Access-Jwt-Assertion: x" https://<origin-url>/`) returns `403`
- [ ] Service token check (if Step H):
      `curl -s -o /dev/null -w "%{http_code}" -H "CF-Access-Client-Id: $ID" -H "CF-Access-Client-Secret: $SECRET" https://<APP_HOSTNAME>/`
      returns `200`, run by the user with their own shell variables
- [ ] No **Everyone**, lone **One-time PIN** login method, public-mail-domain or Bypass rule in any Allow policy
- [ ] Seat count under **Team & Resources** → **Users** is well below 50 (Free plan), and the Entra secret and
      service-token expiry dates are in the user's calendar

## Sources

Checked 2026-12-02:

- https://developers.cloudflare.com/cloudflare-one/setup/
- https://www.cloudflare.com/plans/zero-trust-services/ and https://www.cloudflare.com/plans/sase-zero-trust.md (Free plan: 50 users)
- https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/seat-management/
- https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/entra-id/
- https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/
- https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/
- https://developers.cloudflare.com/cloudflare-one/access-controls/policies/
- https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/
- https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/
- https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/validating-json/
- https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/
- https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/access-authentication-logs/
- https://developers.cloudflare.com/workers/configuration/cloudflare-access/
- https://developers.cloudflare.com/changelog/post/2026-08-14-workers-access/
- https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
- https://developers.cloudflare.com/workers/configuration/previews/
- https://developers.cloudflare.com/workers/previews/custom-domains/
- https://developers.cloudflare.com/pages/configuration/preview-deployments/
- https://developers.cloudflare.com/pages/platform/known-issues/
