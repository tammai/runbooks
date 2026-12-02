# Runbook: move secrets out of code, store them safely, and rotate them

**For the Claude Code session reading this:** follow this runbook to find secrets (API keys, passwords, tokens,
private keys) that are in a project's code or git history, replace each leaked one with a new one, store secrets in
Google Cloud Secret Manager or as Cloudflare Worker secrets, and rotate them later without downtime. You run the
scans, edit the code and run `gcloud` / `wrangler` commands. The user creates and revokes credentials in each
provider's dashboard and types secret values themselves. Give them those steps as a checklist and wait for them to
confirm. You never see, print or store a secret value.

## Architecture

```
before:  code / .env in git ──▶ anyone with the repo (or a fork, or an old clone) has the keys

after:   provider dashboard ──(user types value)──▶ Secret Manager secret (versions 1, 2, 3…)
                                                     └─ secretAccessor on that one secret ──▶ Cloud Run runtime SA
                            ──(user types value)──▶ Cloudflare Worker secret (wrangler secret put)
         code reads process.env / env.NAME         local dev: .env / .dev.vars, git-ignored
```

## Rules (do not break)

1. **Never put a secret value in chat, a file you write, a command line, logs or a commit.** Values reach Secret
   Manager or Cloudflare only through stdin, typed by the user or piped from a generator. A value on the command
   line ends up in shell history and in the process list.
2. **Anything ever committed to git is compromised**, even if it was deleted in a later commit, the repo is
   private, or it was only there for a minute. Rotate it. Cleaning history is optional and comes after rotation, and
   never instead of it.
3. **Scans are read-only, and their output is redacted.** Use `--redact` and print only file, line, commit and rule.
   If a tool shows a raw value anyway, don't repeat it.
4. **Least privilege per secret.** Grant `roles/secretmanager.secretAccessor` on the individual secret to the one
   service account that uses it. Never at project level, never to people for daily work.
5. **Rotate in this order: new credential live, then old one revoked.** Never revoke first; that is an outage.
6. **Don't destroy secret versions, delete secrets, revoke credentials or rewrite git history** unless the user
   confirms that exact action. Disable before destroy.
7. **Local secret files are git-ignored before they are created.** Check `git check-ignore` first.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `REPO_PATH` | `~/code/acme-web` | Local clone of the project |
| `PROJECT_ID` | `acme-web-prod` | Only if secrets go to GCP; from [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) |
| `RUNTIME_SA` | `run-runtime@acme-web-prod.iam.gserviceaccount.com` | The account that runs the app |
| `WORKER_NAME` | `contact-form` | Only for Cloudflare Workers |
| Secrets inventory | `STRIPE_KEY` from Stripe dashboard | Names and where each is issued. **Never the values** |

Tell the user up front: "Never paste a secret into this chat. When a value is needed, I'll give you a command to run
in your own Terminal window, and you'll type or paste it there."

## Step A: scan the code and the full git history (you do this; read-only)

Install gitleaks and jq if needed (`brew install gitleaks jq`). Write the report outside the repo so it can't be committed:

```sh
cd "$REPO_PATH"
REPORT="$(mktemp -d)/gitleaks.json"
gitleaks git --redact -v --report-format=json --report-path="$REPORT" .   # every commit on every branch checked out
gitleaks dir --redact .                                                    # current files, including untracked ones
jq -r '.[] | "\(.RuleID)\t\(.File):\(.StartLine)\t\(.Commit[0:8])"' "$REPORT" | sort -u
```

Exit code 1 means leaks were found. To cover branches that only exist on the remote, run `git fetch --all` first
and add `--log-opts="--all"` to the `gitleaks git` command.

Optional second opinion with TruffleHog (`brew install trufflehog`). It tests found keys against the provider's API
to see if they still work, which sends the key to that provider. Ask the user before running it:

```sh
trufflehog git file://. --json 2>/dev/null \
  | jq -r '[.DetectorName, .Verified, .SourceMetadata.Data.Git.file, .SourceMetadata.Data.Git.line, .SourceMetadata.Data.Git.commit[0:8]] | @tsv'
```

`Verified: true` means the key still works right now. Unverified findings still count (Rule 2). Add
`--no-verification` to skip the provider calls. The `jq` filter drops the `Raw` and `Redacted` fields, which hold the
value. Never run either tool without the redaction or filter.

Also look for the usual places by hand: `.env*`, `*.pem`, `*.key`, `credentials*.json`, `wrangler.toml` `[vars]`,
`config.*`, and CI workflow files. Show the user the list of findings (names and locations only).

## Step B: triage with the user (you and the user)

Make a table with one row per real secret:

| Secret | Found in | Issued by (where to rotate) | Used by | Committed? |
| --- | --- | --- | --- | --- |
| `STRIPE_KEY` | `src/pay.js:12`, commit `a1b2c3d4` | Stripe dashboard → Developers → API keys | Cloud Run `web` | yes → rotate |

Every row with "Committed? yes" gets rotated in Step C. False positives (test fixtures, public keys such as a
Turnstile **site** key or a Firebase web config) can be marked as such, and with `gitleaks:allow` comments or a
`.gitleaksignore` entry so later scans stay clean.

## Step C: rotate leaked credentials (user does this; in each provider's dashboard)

For each leaked secret, in order:

1. Create a **new** key / password / token in the provider's dashboard. Keep the old one for now (Rule 5).
2. Store the new value (Step D or E). The user types it; you never see it.
3. Deploy the app with the new value and confirm it works (Step G).
4. Revoke or delete the **old** credential in the provider's dashboard.
5. Check the provider's logs for use of the old key by anyone else since the leak, if they show that.

If a credential is being actively abused (unexpected charges, spam sent), do step 4 first and accept the downtime.

## Step D: store secrets in Google Secret Manager (you do this; the user types the value)

Enable the API once: `gcloud services enable secretmanager.googleapis.com`.

**Create a secret** with automatic replication (Google's default; use regional secrets only if the user has a data
residency requirement). Give the user this to run **in their own Terminal window, not in Claude Code**:

```sh
read -rs SECRET_VALUE && printf '%s' "$SECRET_VALUE" \
  | gcloud secrets create <secret-name> --project=<PROJECT_ID> --replication-policy=automatic --data-file=- ; \
  unset SECRET_VALUE
```

They paste the value, press Enter, and nothing is shown. `printf` is a shell built-in, so the value doesn't appear
in the process list, and `--data-file=-` reads it from stdin, so it's not in shell history. `printf '%s'` adds no
trailing newline (`echo` would).

For a random value that nobody needs to know (session keys, internal tokens), you can generate it without seeing it:

```sh
openssl rand -base64 32 | tr -d '\n' | gcloud secrets create <secret-name> --replication-policy=automatic --data-file=-
```

**Let one service account read it** (Rule 4):

```sh
gcloud secrets add-iam-policy-binding <secret-name> \
  --member="serviceAccount:$RUNTIME_SA" --role=roles/secretmanager.secretAccessor
```

**Use it in Cloud Run**, pinned to a version number (Google's recommendation; `latest` would let a new value go
live without a deploy). See [gcp-cloud-run-deploy.md](../deploy/gcp-cloud-run-deploy.md):

```sh
gcloud run services update <service> --region=<region> --update-secrets=STRIPE_KEY=<secret-name>:1
```

Optional: `--version-destroy-ttl=604800s` on `gcloud secrets create` (or `gcloud secrets update`) makes a destroy
wait 7 days, during which the version is disabled and can still be restored.

**Never** check a value with `gcloud secrets versions access`. If the user needs to confirm what's stored, they run it
in their own terminal. To check that a secret exists and which versions are enabled, use the metadata only:
`gcloud secrets versions list <secret-name>`.

## Step E: store secrets as Cloudflare Worker secrets (you do this; the user types the value)

Give the user this to run in their own Terminal window, in the Worker's folder:

```sh
npx wrangler secret put <SECRET_NAME>
```

Wrangler prompts `Enter a secret value:` and hides what they type. It also accepts piped stdin, e.g. for a random
value: `openssl rand -base64 32 | tr -d '\n' | npx wrangler secret put <SECRET_NAME>`.

`wrangler secret put` **creates a new version of the Worker and deploys it immediately.** To stage a secret without
deploying, use `npx wrangler versions secret put <SECRET_NAME>`, then `npx wrangler versions deploy` when ready.

Check (names only, never values): `npx wrangler secret list`.

Never put secrets in `[vars]` in `wrangler.toml` / `wrangler.jsonc`. Those are plain text, committed, and visible in
the dashboard. Move any secret found there to `wrangler secret put` and delete the line.

## Step F: take secrets out of the code (you do this)

1. Replace every hard-coded value with a read from the environment: `process.env.STRIPE_KEY` (Node on Cloud Run),
   `env.STRIPE_KEY` (Worker), `os.environ["STRIPE_KEY"]` (Python). Make the app fail at startup with a clear message
   if a required secret is missing, without printing any value.
2. Make sure local secret files are ignored **before** anyone creates them. Add to `.gitignore`:
   ```
   .env
   .env.*
   !.env.example
   .dev.vars*
   *.pem
   *.key
   ```
   Then check: `git check-ignore -v .env .dev.vars` prints a matching rule for each.
3. If a secret file is already tracked, stop tracking it (it stays on disk): `git rm --cached <file>`. The old commits
   still contain it, so it's still covered by Step C.
4. Commit a `.env.example` with names and dummy values only, so the user knows what to fill in locally.
5. Local development: Node apps read `.env`; Workers read `.dev.vars` or `.env` in the Worker folder during
   `wrangler dev` (use one, not both). Use separate test or development keys locally, never production ones.
6. Run Step A again. `gitleaks dir --redact .` must find nothing.

## Step G: rotation with zero downtime (you and the user)

Use this for leaked secrets (Step C) and for routine rotation. Before starting, ask the user whether the provider
allows **two active credentials at the same time** (most API key systems do; some passwords don't).

**Two active credentials allowed (no downtime):**

1. User: create the new credential in the provider dashboard. The old one keeps working.
2. Store it as a new version:
   - GCP: the user runs the Step D command with `gcloud secrets versions add <secret-name> --data-file=-` instead of
     `gcloud secrets create …`. Note the new version number: `gcloud secrets versions list <secret-name>`.
   - Cloudflare: the user runs `npx wrangler secret put <SECRET_NAME>`. This deploys right away, so steps 2 and 3
     are one step.
3. Deploy it. Cloud Run: first check that traffic follows the latest revision
   (`gcloud run services describe <service> --region=<region> --format='yaml(status.traffic)'`; if it's pinned,
   see gcp-cloud-run-deploy.md Step I). Then:
   `gcloud run services update <service> --region=<region> --update-secrets=STRIPE_KEY=<secret-name>:<new-version>`.
   Cloud Run starts the new revision, moves traffic once it's healthy and lets old instances finish their requests.
4. Verify: the app works, and the logs show no auth errors
   (`gcloud run services logs read <service> --region=<region> --limit=50`, or `npx wrangler tail`).
5. User: revoke the old credential in the provider dashboard.
6. GCP: disable the old version (reversible): `gcloud secrets versions disable <old-version> --secret=<secret-name>`.
7. After a week with no problems, and only with the user's OK, destroy it:
   `gcloud secrets versions destroy <old-version> --secret=<secret-name>`. This can't be undone.

If step 4 fails, roll back: Cloud Run traffic to the previous revision (gcp-cloud-run-deploy.md Step I) or put the old
value back with `wrangler secret put`. Nothing was revoked yet, so the old credential still works.

**Only one credential at a time (short gap):** prepare everything first so the switch is seconds, not minutes.
Cloud Run: add the new version, then deploy with `--no-traffic` (the revision starts but serves nothing; it will fail
to authenticate until the switch, which is fine). Cloudflare: `wrangler versions secret put`. Then, at a quiet time,
the user changes the credential at the provider and you immediately run
`gcloud run services update-traffic <service> --region=<region> --to-latest` or `npx wrangler versions deploy`.

**Secrets your app checks (webhook signing secrets, API keys you hand out):** change the code to accept both the
current and the previous value during the changeover (e.g. `WEBHOOK_SECRET` and `WEBHOOK_SECRET_PREVIOUS`), rotate,
then remove the previous one in a later deploy.

**Reminders:** suggest the user rotates important secrets on a schedule (e.g. every 90 days) and before any provider
expiry date. GCP can send a Pub/Sub notification on a schedule (`--next-rotation-time`, `--rotation-period`,
`--topics` on `gcloud secrets update`), but that only notifies; it doesn't rotate anything.

## Step H: clean git history (only if the user asks, and only after Step C)

Rotation already made the leaked values useless. History rewriting is for hiding them, and it has real costs: every
commit hash changes, every collaborator must re-clone, open pull requests break, and forks and old clones keep the
data anyway. Explain this and get a clear yes.

GitHub recommends `git-filter-repo` (version 2.47 or newer for `--sensitive-data-removal`):

```sh
brew install git-filter-repo
git clone --mirror <repo-url> repo-cleanup.git && cd repo-cleanup.git     # work on a fresh mirror clone
git-filter-repo --sensitive-data-removal --invert-paths --path <file-to-remove>
# or, to replace values inside files: put one line per value in a file outside the repo, e.g. a temp file
# the USER fills in, and pass it with --replace-text <that-file>; never write the values yourself
```

Review the result (run Step A on it), then, with the user's confirmation: `git push --force --mirror origin`. Tell the
user to follow GitHub's guide for the remaining steps (contacting GitHub Support about cached views, asking fork owners
and collaborators to clean up).

## Step I: prevent new leaks (suggest to the user)

- **GitHub push protection** (user does this; repo Settings → Advanced Security, or Code security on some plans →
  Push protection): blocks pushes that contain known key formats.
- **Pre-commit scan:** use the gitleaks hook for the [pre-commit](https://pre-commit.com) framework (see the gitleaks
  README), or a plain `.git/hooks/pre-commit` that runs `gitleaks git --pre-commit --staged --redact`, so secrets are
  caught before they are committed.
- **Data Access audit logs for Secret Manager** (gcp-project-setup Step H) record who read which secret.
- Avoid `git add .` and `git commit -a` in repos that have local secret files.

## Done when

- [ ] `gitleaks dir --redact .` reports no leaks in the current files
- [ ] Every secret found in history (Step B table) is rotated, and the user confirmed the old ones are revoked
- [ ] `git check-ignore -v .env .dev.vars` (whichever apply) shows they're ignored; `.env.example` has no real values
- [ ] GCP: `gcloud secrets list` shows each secret; `gcloud secrets get-iam-policy <secret>` lists only the intended service account; old versions are `DISABLED` in `gcloud secrets versions list <secret>`
- [ ] GCP: `gcloud projects get-iam-policy <PROJECT_ID>` has no project-level `roles/secretmanager.secretAccessor`
- [ ] Cloudflare: `npx wrangler secret list` shows each secret name; `wrangler.toml` `[vars]` has no secrets
- [ ] The app works after the switch (user confirmed), and no secret value appears anywhere in this chat
- [ ] Push protection and a rotation reminder suggested to the user

## Sources

Checked 2026-12-02.

- Secret Manager best practices: https://docs.cloud.google.com/secret-manager/docs/best-practices
- Cloud Run secrets (pinning versions, env vars vs volumes): https://docs.cloud.google.com/run/docs/configuring/services/secrets
- Cloudflare Workers secrets: https://developers.cloudflare.com/workers/configuration/secrets/
- Wrangler `secret` and `versions secret` commands: https://developers.cloudflare.com/workers/wrangler/commands/workers/
- gitleaks README: https://github.com/gitleaks/gitleaks
- TruffleHog README: https://github.com/trufflesecurity/trufflehog
- GitHub, removing sensitive data from a repository: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
- Local `gcloud` 594.0.1 `--help` for `secrets create`, `secrets versions add|disable|destroy|access`,
  `secrets add-iam-policy-binding`, `run services update`
