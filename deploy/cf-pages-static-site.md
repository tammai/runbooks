# Runbook: static site on Cloudflare (Workers static assets, deployed from GitHub)

**For the Claude Code session reading this:** follow this runbook to put a static website on Cloudflare. It ends up
on the user's own domain over HTTPS, with security headers, redirects, `www` sent to the bare domain, and automatic
deploys from GitHub (or deploys from this machine with `wrangler`). You write the files and config and run the
`wrangler` commands. The user does the clicks in the Cloudflare dashboard and on GitHub. Give them those as a
checklist and wait for them to confirm each step.

**Why Workers and not Pages:** Cloudflare's Pages docs now say *"For new static sites and full-stack applications,
start with Cloudflare Workers."* Pages still works and existing Pages projects don't need to move. New features
(Previews per branch, gradual deployments, Access on a whole Worker) land on Workers. A Worker that contains only
static files needs no code: Cloudflare serves the files, and requests for them are free and unlimited. The file is
still named `cf-pages-static-site` because people search for "Pages". The one case for Pages is a domain whose DNS is
**not** on Cloudflare: Workers Custom Domains need a Cloudflare-managed zone. This runbook assumes the zone is on
Cloudflare.

## Architecture

```
GitHub repo ──push──▶ Workers Builds ──build + `wrangler deploy`──▶ Worker "<site>" (static assets only, no code)
   │                       │                                          ├─ example.com        (Custom Domain, auto cert)
   │                       └─ other branches: `wrangler preview` ──▶  ├─ <branch>-<site>.<sub>.workers.dev (PUBLIC by default)
   │                                                                  └─ workers.dev        (turned off after go-live)
   └─ files in the build output: index.html … + _headers (security headers) + _redirects (path redirects)

www.example.com ── proxied placeholder DNS record ── Redirect Rule (301) ──▶ https://example.com/<same path + query>
http://…        ── Always Use HTTPS ──▶ https://…
```

## Rules (do not break)

1. **Everything in the build output folder is public.** Never put secrets, API keys, `.env` files or private
   documents in the site or its repo. A static site can't keep a secret; anything that needs one (a contact form, an
   API call) goes in a separate Worker, see [cf-contact-form-graph.md](cf-contact-form-graph.md).
2. **Point `assets.directory` at the build output only** (`./dist`, `./public`, `./_site`…), never at the repo root.
   The repo root would upload `.git`, `node_modules`, config and anything else lying there.
3. **Previews are public by default.** Anyone with the link can open a branch preview. Don't push unreleased or
   confidential content to a branch unless previews are protected with Cloudflare Access (Step H).
4. **No API tokens in the repo or chat.** The user logs `wrangler` in through the browser. Workers Builds makes its own
   token. If CI needs a token, the user pastes it into the CI secret store themselves.
5. **Don't delete or change existing DNS records** (the old host's `A`/`CNAME`, mail `MX`/`TXT`) without the user's
   explicit OK. Deleting the old web record is the cut-over moment, so agree on the time. Never touch mail records.
6. **Roll out the strict headers carefully.** Send the CSP as `Content-Security-Policy-Report-Only` first and check
   the browser console. Keep HSTS short (`max-age=86400`) and without `preload` until HTTPS has worked everywhere for
   a few weeks. HSTS preload is very hard to undo.
7. **Give the Cloudflare GitHub app access to this repo only** ("Only select repositories"), not the whole account.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `SITE_NAME` | `acme-site` | Worker name: lowercase, digits, dashes. Must equal `name` in `wrangler.jsonc` |
| `DOMAIN` | `example.com` | Must be an active zone in their Cloudflare account |
| `CANONICAL` | `example.com` | Which host is the real one: bare domain (default here) or `www.example.com` |
| `REPO` | `owner/acme-site` | GitHub repo with the site source; or "deploy from this machine" |
| `BUILD_COMMAND` | `npm run build` | Empty for plain HTML files |
| `OUTPUT_DIR` | `./dist` | Folder the build writes to (Rule 2) |
| `SITE_TYPE` | `plain` / `spa` | `spa` (React/Vue app with client-side routing) changes 404 handling |
| `CURRENT_HOST` | `old host, none` | Where the domain points today, so the cut-over can be planned |
| `THIRD_PARTY` | `Turnstile, Google Fonts` | External scripts, fonts, images, iframes, forms; needed for the CSP |

Then ask which of steps A–H are already done.

## Step A: check the zone and log in (user does this; Cloudflare dashboard)

1. In the Cloudflare dashboard, open the account and check that `DOMAIN` is listed and **Active** (its nameservers
   point to Cloudflare). If it isn't, stop: add the site to Cloudflare first, or use Pages instead (see the top).
2. If the site will be deployed from this machine, run `! npx wrangler login` in Claude Code and approve in the
   browser. Check with `npx wrangler whoami`.

## Step B: Wrangler config and site files (you do this)

In the site's repo, add `wrangler` as a dev dependency so local runs and Workers Builds use the same version (Previews
need 4.135.0 or later):

```bash
npm i -D wrangler@latest       # creates package.json if there is none
```

Create `wrangler.jsonc` in the repo root. Set `compatibility_date` to today's date:

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "<SITE_NAME>",
  "compatibility_date": "<today YYYY-MM-DD>",
  "assets": {
    "directory": "<OUTPUT_DIR>",
    "not_found_handling": "404-page",       // "single-page-application" if SITE_TYPE is spa
    "html_handling": "auto-trailing-slash"  // default; /about serves about.html or about/index.html
  },
  "previews": {},                           // turns on per-branch Previews (Step H)
  "workers_dev": true                       // set to false in Step F once the domain works
}
```

Notes:
- No `main` key: the Worker has no code, Cloudflare just serves the files.
- `404-page` serves the nearest `404.html` with status 404. Make sure the site has one.
- `_headers` and `_redirects` must end up **inside** `OUTPUT_DIR` after the build (for most generators, put them in
  the folder that gets copied as-is, often `public/` or `static/`). They are read by Wrangler and not served.
- Add `.wrangler/` and `node_modules/` to `.gitignore`.
- Limits: 20,000 files per version on the Free plan (100,000 on Paid), 25 MiB per file.

Test locally, then do a first deploy to the `workers.dev` address (only if the user is logged in on this machine; with
Git-connected deploys, Step C does the first deploy instead):

```bash
<BUILD_COMMAND>
npx wrangler dev                 # http://localhost:8787, check pages, 404, headers
npx wrangler deploy              # prints https://<SITE_NAME>.<subdomain>.workers.dev
```

## Step C: connect GitHub for automatic deploys (user does this; Cloudflare dashboard → Workers & Pages)

Skip if the user wants to deploy from this machine with `npx wrangler deploy` only.

1. **Workers & Pages** → **Create application** → choose **GitHub** (connect a repository). If the Worker already
   exists from Step B: open it → **Settings** → **Builds** → **Connect**.
2. When GitHub asks to install the **Cloudflare Workers and Pages** app, choose **Only select repositories** and pick
   `REPO` (Rule 7).
3. Build settings:
   - **Project/Worker name:** exactly `SITE_NAME` (the build fails if it differs from `name` in `wrangler.jsonc`)
   - **Build command:** `BUILD_COMMAND` (empty for plain HTML)
   - **Deploy command:** `npx wrangler deploy` (the default)
   - **Root directory:** empty, unless the site lives in a subfolder of a monorepo
4. **Settings** → **Build** → **Branch control**: production branch = `main` (or their default). Tick **Enable
   Preview Builds** only after reading Step H. The preview command should be `npx wrangler preview`.
5. **Save and Deploy**, then tell Claude the `workers.dev` URL it shows.

From now on, every push to `main` deploys to production. If a pull request is open, Cloudflare comments on it with
the build status and the Preview URL.

## Step D: security headers with `_headers` (you do this)

Create `_headers` so it lands in `OUTPUT_DIR`. Start with the CSP as **Report-Only** (Rule 6). Build the CSP from
`THIRD_PARTY`: every external script, style, font, image, frame or form target needs its origin listed. The example
allows Turnstile and a contact-form Worker from [cf-contact-form-graph.md](cf-contact-form-graph.md):

```txt
/*
  Content-Security-Policy-Report-Only: default-src 'self'; script-src 'self' https://challenges.cloudflare.com; frame-src https://challenges.cloudflare.com; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; form-action 'self' https://<contact-worker-host>; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; upgrade-insecure-requests
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
  X-Frame-Options: DENY
  Cross-Origin-Opener-Policy: same-origin
  Strict-Transport-Security: max-age=86400

/assets/*
  Cache-Control: public, max-age=31536000, immutable
```

Notes:
- Format: an unindented path pattern, then indented `Name: value` lines. Max 100 rules, max 2,000 characters per
  line. One `*` per pattern. If several rules match, all their headers apply (same-name headers are joined with
  commas, so don't set `Cache-Control` in two matching rules).
- Only put `immutable` caching on folders whose file names change on every build (hashed names like
  `app.3f9a1c.js`). Never on HTML.
- Inline `<script>`/`<style>` and `style="..."` attributes are blocked by this CSP. Move them into files (best), or
  add hashes. Avoid `'unsafe-inline'` for scripts.
- Cloudflare features that inject scripts (Web Analytics auto-injection, Email Address Obfuscation, Rocket Loader)
  need their origins added, or turn them off.
- After a week with no CSP reports in the browser console on every page, rename the header to
  `Content-Security-Policy`. Raise HSTS to `max-age=31536000` once the user is sure every subdomain serves HTTPS.

## Step E: path redirects with `_redirects` (you do this, if needed)

Create `_redirects` so it lands in `OUTPUT_DIR`. One rule per line: `source destination [status]`, status defaults to
302. Use 301 for permanent moves:

```txt
/old-page          /new-page              301
/blog/*            /articles/:splat       301
/docs/:slug/print  /docs/:slug            301
```

Limits: 2,000 static + 100 dynamic rules, 1,000 characters per rule; first match wins; put static rules before
dynamic ones. Supported codes are 301, 302, 303, 307, 308, plus 200 to serve another path of the same site.
**`_redirects` can't redirect between hostnames**, so `www` → bare domain is done in Step G.

## Step F: custom domain and HTTPS (user does this; Cloudflare dashboard; you edit the config)

1. **Cut-over (Rule 5).** If `DOMAIN` already has an `A`, `AAAA` or `CNAME` record for the bare domain (the old
   host), the user notes its value somewhere safe, then deletes it at the agreed time: **DNS** → **Records**. A Custom
   Domain can't be created on a hostname that already has a CNAME.
2. You add the domain to `wrangler.jsonc` and deploy (or push, for Git deploys):
   ```jsonc
   "routes": [
     { "pattern": "<DOMAIN>", "custom_domain": true }
   ],
   ```
   Dashboard alternative for the user: **Workers & Pages** → the Worker → **Settings** → **Domains & Routes** →
   **Add** → **Custom Domain**. Cloudflare creates the DNS record and the certificate itself. The certificate can
   take a few minutes.
3. User: **SSL/TLS** → **Overview**: the encryption mode must not be **Off**. Then **SSL/TLS** → **Edge
   Certificates** → turn on **Always Use HTTPS**.
4. When `https://<DOMAIN>` works, set `"workers_dev": false` in `wrangler.jsonc` and deploy again. That stops the same
   site also being served on `workers.dev`. Turning it off only in the dashboard isn't enough: the next deploy would
   turn it back on. This doesn't affect Preview URLs.

If `CANONICAL` is `www.example.com`, swap the roles of the two hosts in this step and in Step G.

## Step G: redirect `www` to the bare domain (user does this; Cloudflare dashboard)

1. **DNS** → **Records** → **Add record**: type `AAAA`, name `www`, IPv6 address `100::`, **Proxy status: Proxied**
   (orange cloud). This placeholder only exists so Cloudflare receives the `www` traffic. Skip if `www` already has a
   proxied record that isn't needed any more (Rule 5: ask first).
2. **Rules** → **Overview** → **Create rule** → **Redirect Rule** (a template "Redirect from WWW to root" may be
   offered; check it matches the following):
   - **When incoming requests match:** wildcard pattern, request URL `https://www.*`
   - **Then:** target URL `https://${1}`, status code **301**, **Preserve query string** ticked
3. With Always Use HTTPS on, `http://www.…` first goes to `https://www.…` and then to the bare domain. That is fine.

## Step H: preview deployments (you and the user)

With **Enable Preview Builds** ticked (Step C), every push to a branch other than `main` runs `npx wrangler preview`
and gets a Preview URL: `https://<branch>-<SITE_NAME>.<subdomain>.workers.dev`. Each deploy also gets a fixed
Deployment URL. From this machine: `npx wrangler preview --name <name>`.

**Preview URLs are public by default (Rule 3).** `workers.dev` previews send `X-Robots-Tag: noindex`, so search
engines skip them, but anyone with the link can open them. To require a login, the user goes to **Workers & Pages** →
the Worker → **Access** tab → **Protect this Worker behind Access** → **Previews only** → choose who may sign in (their
Cloudflare account members or an email domain) → **Apply Access**. See
[cf-access-internal-tool.md](../security-ops/cf-access-internal-tool.md) for identity providers and policies. Free plan: 100 Previews
per Worker; the least recently deployed one is deleted when the limit is reached.

Previews don't inherit production settings. Anything special for previews goes in the `previews` block of
`wrangler.jsonc`.

## Done when

- [ ] `npx wrangler deployments list` shows the latest deploy; a push to `main` deploys by itself (if Step C was done)
- [ ] `curl -sI https://<DOMAIN>/` returns `200` with `content-security-policy` (or `-report-only`),
      `strict-transport-security`, `x-content-type-options` and `referrer-policy` headers
- [ ] `curl -sI http://<DOMAIN>/` returns `301` to `https://<DOMAIN>/`
- [ ] `curl -sI "https://www.<DOMAIN>/some/path?x=1"` returns `301` with `location: https://<DOMAIN>/some/path?x=1`
- [ ] `curl -sI https://<DOMAIN>/does-not-exist` returns `404` (or `200` with the app shell for a SPA)
- [ ] Each `_redirects` rule answers with the expected status and `location` (`curl -sI https://<DOMAIN>/old-page`)
- [ ] `curl -sI https://<SITE_NAME>.<subdomain>.workers.dev/` no longer serves the site (`workers_dev` is false)
- [ ] A preview URL in a private browser window either asks for a Cloudflare Access login, or the user has agreed
      that previews stay public
- [ ] The browser console on the main pages shows no CSP violations; the user agreed when to switch from Report-Only
- [ ] No secrets in the repo or the build output (`git grep -iE "secret|api[_-]?key|token"` reviewed)
- [ ] For a contact form, continue with [cf-contact-form-graph.md](cf-contact-form-graph.md)

## Sources

Checked 2026-12-02:

- https://developers.cloudflare.com/pages/ (the "start with Cloudflare Workers" note)
- https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/
- https://developers.cloudflare.com/workers/static-assets/compatibility-matrix/
- https://developers.cloudflare.com/workers/static-assets/get-started/
- https://developers.cloudflare.com/workers/static-assets/binding/
- https://developers.cloudflare.com/workers/static-assets/routing/advanced/html-handling/
- https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/
- https://developers.cloudflare.com/workers/static-assets/headers/
- https://developers.cloudflare.com/workers/static-assets/redirects/
- https://developers.cloudflare.com/workers/platform/limits/
- https://developers.cloudflare.com/workers/ci-cd/builds/
- https://developers.cloudflare.com/workers/ci-cd/builds/configuration/
- https://developers.cloudflare.com/workers/ci-cd/builds/build-branches/
- https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/
- https://developers.cloudflare.com/workers/previews/
- https://developers.cloudflare.com/workers/previews/get-started/
- https://developers.cloudflare.com/workers/previews/custom-domains/
- https://developers.cloudflare.com/workers/configuration/previews/ (Version URLs)
- https://developers.cloudflare.com/workers/configuration/routing/custom-domains/
- https://developers.cloudflare.com/workers/configuration/routing/workers-dev/
- https://developers.cloudflare.com/workers/configuration/cloudflare-access/
- https://developers.cloudflare.com/rules/url-forwarding/examples/redirect-www-to-root/
- https://developers.cloudflare.com/rules/url-forwarding/single-redirects/create-dashboard/
- https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/
