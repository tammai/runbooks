# Runbook: rotate the contact-form Worker's Entra client secret with zero downtime

**For the Claude Code session reading this:** follow this runbook to replace the Microsoft Entra client secret that
the contact-form Worker from [cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) uses to get Graph tokens. The new
secret is created next to the old one, the Worker is switched over, a real form submission is tested, and only then is
the old secret deleted, so the form never stops working. You do the `wrangler` and (optional) `az` commands and the
checks. The user does the Entra admin center steps and types or pipes the secret value into `wrangler` themselves;
give them those steps as a checklist and wait for them to confirm. **You must never see the secret value.**

## Architecture

```
Entra app registration  ── Certificates & secrets
   ├─ old secret (expires soon)   ◀── still valid until step F
   └─ new secret (created step B) ──value──▶ user ──wrangler secret put CLIENT_SECRET──▶ Worker
                                                                                          │
static page <form> ──POST──▶ Worker ──client_credentials (CLIENT_ID + CLIENT_SECRET)──▶ login.microsoftonline.com
                                     └──token──▶ Graph /users/{SENDER}/sendMail ──▶ INBOX
```

Both secrets work at the same time, so there is no gap: the Worker fetches a fresh token on every request, and the
moment `CLIENT_SECRET` changes, the next submission uses the new secret.

## Rules (do not break)

1. **Never ask for, accept, print or store the secret value.** If the user pastes it into the chat, tell them to
   treat it as leaked: delete that secret in Entra and create another one (go back to step B). It must not end up in
   chat, files, git, `wrangler.toml`, shell history or logs.
2. **Create the new secret before deleting the old one.** Delete the old secret only after a real form submission
   has worked with the new one (step E). Deleting first breaks the form until the new value is in place.
3. **Never run `az ad app credential reset`** on this app. By default it deletes **all** existing secrets and
   certificates and generates a new one, so the form breaks at once and the new value is printed into the terminal.
4. **The secret goes in only through `wrangler secret put CLIENT_SECRET`.** Same name as in the original runbook. Do
   not rename it, and do not change the code.
5. **Use the secret's Value, not its Secret ID.** The portal shows both. The Secret ID is a GUID and will not work.
6. **Delete only the old secret,** identified by its description and expiry date. Confirm which one with the user
   before they delete it.
7. **Set the lifetime to 12 months or less** and put a reminder in a shared calendar, not only one person's.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `WORKER_DIR` | `~/code/contact-form` | Folder with the Worker's `wrangler.toml` (or `wrangler.jsonc`) |
| `WORKER_NAME` | `contact-form` | `name` in `wrangler.toml` |
| `APP_NAME` | `example-site-contact-form-mailer` | The Entra app registration's display name |
| `CLIENT_ID` | `00000000-0000-0000-0000-000000000000` | Already in `wrangler.toml` under `[vars]`; read it from there, not a secret |
| `TENANT_ID` | `00000000-0000-0000-0000-000000000000` | Same, in `[vars]` |
| `FORM_PAGE` | `https://www.example.com/contact` | Live page with the form, for the real test |
| `INBOX` | `team@example.com` | Where test messages arrive (`[vars]`) |
| `REMINDER_OWNER` | `it@example.com` | Shared calendar or mailbox that gets the next rotation reminder |

Read `CLIENT_ID`, `TENANT_ID` and `INBOX` from `$WORKER_DIR/wrangler.toml` yourself, and confirm with the user that
`APP_NAME` is the app with that client ID. Ask whether the form is **currently working**. If it isn't, or if the old
secret has already expired, go to **If the secret has already expired** at the end of this runbook first.

## Step A: find the current secret's expiry (user does this; Microsoft Entra admin center → Entra ID → App registrations)

1. Sign in to the Microsoft Entra admin center (https://entra.microsoft.com) as someone who can manage this app (its
   owner, Application Administrator or Cloud Application Administrator).
2. **Entra ID → App registrations → All applications** → open `APP_NAME`. Check that the **Application (client) ID**
   matches `CLIENT_ID`.
3. **Certificates & secrets → Client secrets.** Tell Claude the **Description** and **Expires** date of each secret
   listed (not the value; the portal only shows its first few characters anyway).

Optional, if the user has the Azure CLI and prefers it (they run `! az login` themselves; you then run):

```sh
az ad app credential list --id "$CLIENT_ID" \
  --query "[].{description:displayName, keyId:keyId, expires:endDateTime}" -o table
```

This lists metadata only. Secret values can't be read back from Entra by anyone.

Normally there is exactly one secret. If there are several, ask the user which one the Worker uses. If they don't
know, the safe assumption is "any of them", and none should be deleted in step F until the new one is proven to work.

## Step B: create the new secret alongside the old one (user does this; Entra admin center → App registrations → `APP_NAME` → Certificates & secrets)

Give the user this checklist:

1. **Client secrets → New client secret.**
2. **Description:** something that tells it apart from the old one, e.g. `contact-form <YYYY-MM>`.
3. **Expires:** 12 months or less (Microsoft recommends under 12 months; the portal won't allow more than 24).
4. **Add.**
5. The new row shows a **Value** column. **Copy the Value** with the copy button next to it, **not** the **Secret
   ID**. It is shown only once: after leaving the page it can never be seen again. If they lose it, delete that
   secret and start step B again.
6. **Do not paste the value into this chat.** Keep the page open and go straight to step C.
7. Tell Claude the new secret's description and expiry date (not the value).

If the portal refuses the lifetime or won't create a secret at all, the tenant probably has an app management policy
that restricts secrets. Stop and have the user ask their Entra administrator; don't look for a workaround.

## Step C: put the new value into the Worker (user runs the command; you set it up)

`wrangler secret put` creates a new version of the Worker and deploys it immediately, so this is the switch-over.

You first check the Worker and the user's login:

```sh
cd "$WORKER_DIR"
npx wrangler whoami
npx wrangler secret list          # should list CLIENT_SECRET and TURNSTILE_SECRET (names only, never values)
```

If they aren't logged in, have them run `! npx wrangler login`.

Then the user puts the secret in. Offer them one of these two ways, both keep the value out of the chat:

- **Their own terminal (preferred):** they open a terminal, `cd` to `WORKER_DIR`, run
  `npx wrangler secret put CLIENT_SECRET`, and paste the value at the hidden prompt.
- **From the clipboard, inside Claude Code (macOS):** with the value still on the clipboard they type
  `! cd <WORKER_DIR> && pbpaste | npx wrangler secret put CLIENT_SECRET`. `wrangler` accepts piped input, and the
  value itself is never printed. Afterwards they copy something harmless to clear the clipboard.

Never put the value on a command line yourself (e.g. `echo "<value>" | ...`), since it would be in the chat and the
shell history.

Then start the log stream in the background so you can watch the test:

```sh
npx wrangler tail --format pretty
```

## Step D: test a real form submission (user does this; you watch `wrangler tail`)

1. The user opens `FORM_PAGE` in a browser, fills in the form with a test message ("secret rotation test
   <date>"), solves the Turnstile check and sends it.
2. Expected result: they land on the thank-you page, the email arrives in `INBOX`, and **Reply** goes to the address
   they typed.
3. In `wrangler tail` there should be no `token` or `sendMail` error line.

If the token call fails, the tail shows a line like `token 400 {"error":"invalid_client","error_description":"AADSTS...`:

| Code in `wrangler tail` | Meaning | What to do |
| --- | --- | --- |
| `AADSTS7000215` | Invalid client secret | Most often the **Secret ID** was copied instead of the **Value**, or the paste was cut off. Have the user delete the new secret, create another (step B), and put it again (step C). A brand-new secret can also take a few minutes to start working: wait 5 minutes and try once more before recreating it. |
| `AADSTS7000222` | The secret has expired | The wrong (old) value is still in place, or the user picked a past expiry date. Repeat steps B and C. |
| `AADSTS700016` | App not found in the tenant | `CLIENT_ID` or `TENANT_ID` in `wrangler.toml` was changed. Don't change them during a rotation; restore them from git. |

The old secret is still valid during all of this, but its value isn't stored anywhere you can reach, so going
"back" means fixing the new one, not reverting. Visitors get the "Could not send your message" error until the test
passes, so do steps B–D in one sitting.

## Step E: confirm before cleaning up (you do this)

Report to the user: the thank-you page appeared, the email arrived, and `wrangler tail` was clean. Stop the tail.
Only then go on to step F.

## Step F: delete the old secret (user does this; Entra admin center → App registrations → `APP_NAME` → Certificates & secrets)

1. **Client secrets:** find the **old** secret by its description and expiry date from step A. Read both back to the
   user and get a clear "yes, that one" before deleting (Rule 6).
2. Click the delete (trash) icon on that row → confirm.
3. Ask the user to submit the form one more time and check that it still arrives. If it doesn't, the Worker was
   still using the old secret: go back to step B now.

Optional CLI alternative, if the user prefers: after they confirm the old secret's `keyId` from step A, run
`az ad app credential delete --id "$CLIENT_ID" --key-id <old-key-id>`. Never use `reset` (Rule 3).

## Step G: set the next reminder (user does this; their calendar)

In the shared calendar of `REMINDER_OWNER`, add an event **one month before** the new secret's expiry date, titled
e.g. "Rotate contact-form Entra secret (runbook: cf-contact-form-graph-secret-rotation.md)", with the app name in
the description. A second reminder a week before is cheap insurance. Don't count on Entra to warn anyone in time, and
remember that the form fails quietly: visitors just see an error, and nobody on the team gets an email.

## Alternatives to client secrets (explain to the user only if they ask)

Microsoft recommends certificates or federated credentials over client secrets for production apps. For this
Worker:

- **Federated credentials (workload identity federation): not practical.** Entra would need to trust tokens from an
  OpenID Connect issuer that identifies the Worker. Cloudflare doesn't provide such an identity token to Workers (I
  found no documented one), so there's nothing for Entra to trust. Running your own issuer would itself need a
  private key stored in the Worker, which brings the secret back.
- **Certificate credential: possible, but a code change.** The Worker would sign a short-lived JWT client assertion
  with a private key (stored as a Worker secret) instead of sending `client_secret`. The private key never goes over
  the wire, which is better, but it's still a secret to protect and rotate, and the Worker code from the original
  runbook changes. That's a separate project, not part of a rotation.

For a low-volume contact form, a client secret limited to one mailbox (step B of the original runbook), with a
lifetime of 12 months or less and a rotation reminder, is a reasonable trade-off.

## If the secret has already expired

The form is broken now, so there's nothing to keep running: do step B, step C and step D straight away, then delete
the expired secret (step F) and set a reminder (step G).

Symptoms:

- Visitors see "Could not send your message. Please try again later." (HTTP 502) after submitting.
- `npx wrangler tail --format pretty` shows, on each submission, a line starting
  `token 400` with `AADSTS7000222` (InvalidClientSecretExpiredKeysProvided: the provided client secret keys are
  expired).
- In Entra, **Certificates & secrets** shows the secret's **Expires** date in the past.

The original runbook's troubleshooting table lists `AADSTS7000215` for "wrong or expired"; the documented code for an
expired secret is `AADSTS7000222`, while `AADSTS7000215` means the value is wrong.

Messages sent while the form was broken are lost (the Worker doesn't store them). Tell the user, so they can mention
it to anyone who may have tried to get in touch.

## Done when

- [ ] Step A: old secret's description and expiry noted
- [ ] Step B: new secret created with a lifetime of 12 months or less; its value was never pasted into the chat
- [ ] `npx wrangler secret list` shows `CLIENT_SECRET` and `TURNSTILE_SECRET`; `git grep -n CLIENT_SECRET` finds no value, only names
- [ ] A real submission from `FORM_PAGE` reached `INBOX` after the switch, and `wrangler tail` showed no `token` or `sendMail` error
- [ ] The old secret is deleted; a second real submission still arrived
- [ ] `az ad app credential list --id "$CLIENT_ID"` (or the portal) shows exactly one secret, with the new expiry
- [ ] A rotation reminder exists in a shared calendar one month before the new expiry

## Sources

All checked 2026-12-02.

- Add and manage app credentials (client secret steps, value shown once, max 24 months, recommend under 12 months,
  certificates and federated credentials): https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials
- AADSTS error codes (`AADSTS7000215`, `AADSTS7000222`, `AADSTS700016`):
  https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes
- `az ad app credential list / delete / reset` (reset clears all credentials unless `--append`):
  https://learn.microsoft.com/en-us/cli/azure/ad/app/credential
- `wrangler secret put` (piped input, creates and deploys a new version), `wrangler secret list`, `wrangler tail`:
  https://developers.cloudflare.com/workers/wrangler/commands/workers/
