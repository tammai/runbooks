# Runbook: Firebase project for a web or mobile app, with secure defaults

**For the Claude Code session reading this:** follow this runbook to add Firebase to Google Cloud projects (one for
development, one for production), turn on sign-in, lock down Firestore and Cloud Storage with deny-by-default
security rules that have tests, turn on App Check, restrict the browser API key, and deploy rules from GitHub Actions
without any key file. You run the `firebase` and `gcloud` commands, write the rules, tests, config and workflow. The
user does the browser steps (CLI login, Firebase console, reCAPTCHA, billing) and confirms anything that costs money
or can't be undone. Give them those steps as a checklist and wait for their values.

**Prerequisite:** [gcp-project-setup.md](gcp-project-setup.md) is done **for each project** (dev and prod), including
billing, the budget and Step G (the `github` Workload Identity pool). Firebase is added on top. Don't redo it.

## Architecture

```
<app>-dev  (GCP project + Firebase)            <app>-prod (GCP project + Firebase, tagged "production")
  test users only, localhost allowed             real users, no localhost, App Check enforced
        │                                                │
        └──────── same repo: firestore.rules, storage.rules, firebase.json, .firebaserc (aliases dev/prod)
                         │
  rules unit tests ──▶ Emulator Suite (demo- project, never touches real data)
                         │
  git push main ──▶ GitHub Actions ──OIDC──▶ WIF pool "github" ──impersonates──▶ firebase-deployer SA
                                                                   └─ firebase deploy --only firestore:rules,storage

browser / app ──(public config: apiKey, appId)──▶ Auth ─▶ Firestore / Storage
                 + App Check token (reCAPTCHA Enterprise / App Attest / Play Integrity)
                 access decided by Security Rules, not by the API key
```

## Rules (do not break)

1. **Never deploy open or test-mode rules.** No `allow read, write: if true;`, no `if request.time < timestamp.date(…)`
   expiring test rules, and no bare `if request.auth != null` for data that belongs to one user. Start from deny-all
   and allow only specific paths for specific users.
2. **Every rules change has tests that pass in the emulator before it is deployed.** Tests run against a `demo-`
   project ID, never a real project.
3. **No service account keys.** Never use **Project settings → Service accounts → Generate new private key**, never
   `gcloud iam service-accounts keys create`, and don't use `firebase init hosting:github` (it creates a key). CI
   uses Workload Identity Federation (Step J). `firebase login:ci` / `FIREBASE_TOKEN` is deprecated; don't use it.
4. **Separate dev and prod projects.** Dev never holds real users' data. Tests, the emulator and local development
   never point at prod. Every deploy command names the project: `--project dev` or `--project prod`.
5. **The Firebase web config (`apiKey`, `appId`, …) is not a secret**, but the key must stay restricted to Firebase
   APIs. Never add other billable Google APIs (Gemini, Maps, Vertex AI) to it; they get their own restricted keys,
   and a Gemini Developer API key never goes in client code at all.
6. **A budget is an alert, not a spending cap.** Tell the user this. Spend caps exist only for a few products (see
   Step A).
7. **Adding Firebase to a GCP project can't be undone,** and Firestore and Storage locations can't be changed after
   creation. Confirm project and location with the user first.
8. **Don't delete projects, databases, buckets, users or apps, and don't disable App Check enforcement** unless the
   user asks for that exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `DEV_PROJECT_ID` | `acme-app-dev` | Existing GCP project from gcp-project-setup |
| `PROD_PROJECT_ID` | `acme-app-prod` | Existing GCP project from gcp-project-setup |
| `PROD_PROJECT_NUMBER` | `123456789012` | `gcloud projects describe "$PROD_PROJECT_ID" --format='value(projectNumber)'` |
| `LOCATION` | `asia-southeast1` | Firestore and Storage location, **permanent**; near the users |
| `PLATFORMS` | `web`, `ios`, `android` | Which apps to register |
| `WEB_DOMAINS` | `app.example.com`, `example.com` | Where the web app runs (for the key, sign-in and App Check) |
| `SIGN_IN` | `Google`, `Email/Password` | Sign-in providers |
| `PRODUCTS` | `firestore`, `storage`, `hosting` | What the app uses |
| `GITHUB_REPO` / `GITHUB_REPO_ID` | `owner/repo` / `987654321` | Optional, for CI deploys |

## Step A: billing plan and budget (user does this; Firebase console → project → Usage and billing)

1. If the GCP project already has billing linked (gcp-project-setup Step C), Firebase puts it on the **Blaze**
   (pay-as-you-go) plan automatically. Blaze is needed for Cloud Storage for Firebase and most server features. Dev
   can stay on Spark (no billing) if it uses only Auth and Firestore within the free tier.
2. Check the budget from gcp-project-setup covers the project, and remind the user of Rule 6: budget alerts don't
   pause anything. Firebase can **cap** spending (pause the service for the rest of the month at 100% of budget) only
   for Cloud Functions for Firebase, App Hosting, Firebase AI Logic and Extensions. Ask whether they want that for
   any of those.

## Step B: install the CLI and log in (user does this)

1. Install (you can do this): `npm install -g firebase-tools` (needs Node.js 18 or later). Check with
   `firebase --version`.
2. Log in. It opens a browser, so the user types `! firebase login` in Claude Code, with the same Google account
   they use for the GCP projects.
3. Check: `firebase projects:list` shows the projects they have access to.

## Step C: add Firebase to both projects (you do this, after the user confirms; Rule 7)

```sh
firebase projects:addfirebase "$DEV_PROJECT_ID"
firebase projects:addfirebase "$PROD_PROJECT_ID"
```

If the CLI says the Firebase terms haven't been accepted, the user does it in the Firebase console instead: **Create
a project → Add Firebase to Google Cloud project** (link at the bottom) → pick the project → follow the steps.
Turn **off** Google Analytics for dev (test traffic would mix with real data).

What this changes: a `firebase:enabled` label, a "Browser key" API key restricted to Firebase APIs, a Firebase service
agent and a `firebase-adminsdk` service account, and several Firebase APIs enabled. The `firebase-adminsdk`
account has broad admin rights; nothing should use it from outside Google, and it must never get a key (Rule 3).

Then the user tags prod: Firebase console → prod project → **Project settings → General → Environment type →
Production**. It makes the console warn before risky changes.

Set up aliases in the repo so commands can't hit the wrong project:

```sh
firebase use --add   # pick DEV_PROJECT_ID, alias "dev"; run again for PROD_PROJECT_ID, alias "prod"
firebase use dev     # default for local work
```

This writes `.firebaserc` (safe to commit; it only holds project IDs).

## Step D: register the apps (you do this)

```sh
firebase apps:create WEB "<app name> web" --project dev
firebase apps:create WEB "<app name> web" --project prod
firebase apps:sdkconfig WEB <app-id> --project prod
```

The web config may go in the client code and in git (Rule 5). Keep the dev and prod configs in separate env files
picked at build time, so a dev build can't talk to prod. For iOS and Android, `apps:create IOS|ANDROID` needs the
bundle ID or package name; the user downloads `GoogleService-Info.plist` / `google-services.json` from **Project
settings → Your apps**. Those files hold the same non-secret config.

## Step E: sign-in (user does this; Firebase console → Authentication)

For each project:

1. **Sign-in method** tab → enable only the providers in `SIGN_IN`. For Google sign-in, set the support email.
2. **Settings** tab → **Authorized domains**: add `WEB_DOMAINS`. In **prod, remove `localhost`** if it's listed
   (projects created after April 28, 2025 don't add it). Keep `localhost` in dev only.
3. **Settings** tab → **User actions**: keep **Email enumeration protection** on (on by default for projects since
   September 15, 2023). With email/password sign-in, also set a **Password policy** if offered.
4. Ask whether every signed-up user should get access. If the app is for a closed group, sign-ups should be blocked
   (Settings → User actions → uncheck **Enable create (sign-up)**) and users added by an admin, and the rules should
   check a custom claim or an allow-list document, not just `request.auth != null`.

## Step F: create Firestore and Storage (user does this; Firebase console → Databases & Storage)

1. **Firestore → Create database** → Standard edition → location `LOCATION` (Rule 7) → **Start in production mode**
   (denies all client access). **Never pick test mode**; it lets anyone read and overwrite everything for 30 days
   and is easy to forget.
2. **Storage → Get started** (Blaze only) → location → production rules. Buckets in `US-CENTRAL1`, `US-EAST1` or
   `US-WEST1` get the "Always Free" tier; other locations are billed at Cloud Storage prices.
3. Do the same in dev.

## Step G: security rules with tests (you do this)

```sh
firebase init --project dev
```

Select **Firestore**, **Storage** and **Emulators**. Choose the existing `firestore.rules` / `storage.rules` file names, and the Firestore, Storage and Auth emulators.
Then replace the rules with deny-by-default ones that open only what the app needs. Start from the app's real data
model; this is an example for per-user data:

`firestore.rules`

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Each user reads and writes only their own profile, and can't change who owns it.
    match /users/{userId} {
      allow read: if request.auth != null && request.auth.uid == userId;
      allow create, update: if request.auth != null && request.auth.uid == userId
                            && request.resource.data.keys().hasOnly(['name', 'createdAt'])
                            && request.resource.data.name is string
                            && request.resource.data.name.size() <= 100;
      allow delete: if false;
    }
    // Everything else stays closed. There is no catch-all allow.
  }
}
```

`storage.rules`

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{userId}/{fileName} {
      allow read, delete: if request.auth != null && request.auth.uid == userId;
      allow create, update: if request.auth != null && request.auth.uid == userId
                            && request.resource.size < 5 * 1024 * 1024
                            && request.resource.contentType.matches('image/.*');
    }
  }
}
```

Rules to keep in mind while writing them: validate field names, types and sizes on writes; never let a client set
its own role, `isAdmin`, price or owner field; check `request.auth.token.email_verified` before trusting an email
address; data only the server touches stays `if false` (the Admin SDK on the server ignores rules).

**Tests** with `@firebase/rules-unit-testing` (install as dev dependencies with `firebase`, plus a test runner such
as `vitest`). `tests/rules.test.js`:

```js
import { readFileSync } from "node:fs";
import { test, afterAll } from "vitest";
import { initializeTestEnvironment, assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { doc, getDoc, setDoc } from "firebase/firestore";

const env = await initializeTestEnvironment({
  projectId: "demo-rules-test",            // demo- prefix: emulator only, never a real project
  firestore: { rules: readFileSync("firestore.rules", "utf8") },
});
afterAll(() => env.cleanup());

test("owner can write own profile", async () => {
  await assertSucceeds(setDoc(doc(env.authenticatedContext("alice").firestore(), "users/alice"), { name: "A" }));
});
test("user can't read someone else's profile", async () => {
  await assertFails(getDoc(doc(env.authenticatedContext("bob").firestore(), "users/alice")));
});
test("signed-out users get nothing", async () => {
  await assertFails(getDoc(doc(env.unauthenticatedContext().firestore(), "users/alice")));
});
test("unknown collections are closed", async () => {
  await assertFails(setDoc(doc(env.authenticatedContext("alice").firestore(), "anything/x"), { a: 1 }));
});
test("extra fields are rejected", async () => {
  await assertFails(setDoc(doc(env.authenticatedContext("alice").firestore(), "users/alice"), { name: "A", isAdmin: true }));
});
```

Write the same kind of tests for every path in `storage.rules`. Run them with the emulators started and stopped
around the test command:

```sh
firebase emulators:exec --project demo-rules-test --only firestore,storage,auth "npx vitest run"
```

All tests must pass before Step H.

## Step H: deploy the rules (you do this; dev first, then prod after the user confirms)

```sh
firebase deploy --only firestore:rules,storage --project dev
# user tests the dev app, then:
firebase deploy --only firestore:rules,storage --project prod
```

A deploy overwrites whatever is in the console, so rules are only ever edited in the repo. Releases take several
minutes to propagate everywhere. If the user had rules in the console, pull them into the repo and review them first.

## Step I: App Check (user and you)

1. **Web key (user does this; Google Cloud console → Fraud Defense / reCAPTCHA, in the prod project):** create a
   **Web** key, score-based, no checkbox challenge, domains = `WEB_DOMAINS`. No `localhost` in the prod key. Note
   the site key (public).
2. **Register (user does this; Firebase console → Security → App Check → Apps):** register the web app with
   **reCAPTCHA Enterprise** and the site key. iOS apps use **App Attest** (DeviceCheck as fallback), Android apps
   use **Play Integrity**. Repeat in dev with a dev key.
3. **Code (you do this):** right after `initializeApp`:

   ```js
   import { initializeAppCheck, ReCaptchaEnterpriseProvider } from "firebase/app-check";
   initializeAppCheck(app, {
     provider: new ReCaptchaEnterpriseProvider(import.meta.env.VITE_RECAPTCHA_SITE_KEY),
     isTokenAutoRefreshEnabled: true,
   });
   ```

   For localhost and CI, use the debug provider in dev builds only: set `self.FIREBASE_APPCHECK_DEBUG_TOKEN = true`
   before `initializeAppCheck`, and the user registers the printed token under App Check → Apps → ⋮ → **Manage debug
   tokens**. A debug token is a secret: never commit it or ship it in a production build. In CI it comes from a
   repository secret.
4. **Monitor, then enforce (user does this):** release the app with App Check, then watch **Security → App Check**
   metrics for a few days. When nearly all requests are verified, click **Enforce** for Firestore, Storage and
   Authentication (each separately). Enforcement takes up to 15 minutes. Old mobile app versions without App Check
   will stop working, so wait until most users have updated.

App Check makes abuse harder, but it doesn't replace rules. Rules decide who can see what.

## Step J: restrict the browser API key (you do this; check with the user)

Firebase's browser key is created already restricted to Firebase APIs. Check it in each project:

```sh
gcloud services api-keys list --project="$PROD_PROJECT_ID" --format='table(uid,displayName,restrictions.apiTargets)'
gcloud services api-keys describe <key-uid> --project="$PROD_PROJECT_ID" --format='yaml(restrictions)'
```

1. **API restrictions:** if the key allows anything outside Firebase services (for example Maps, Gemini /
   Generative Language API, Vertex AI or other billable APIs), tell the user and move that use to a separate key.
   Don't remove Firebase APIs from the list unless you've checked Firebase's table of APIs that must stay; removing
   the wrong one breaks sign-in or the database.
2. **Website restriction (web key only)**, after the user agrees. The flag **replaces** any existing referrers, so
   list all of them:

   ```sh
   gcloud services api-keys update <key-uid> --project="$PROD_PROJECT_ID" \
     --allowed-referrers="https://app.example.com/*,https://example.com/*"
   ```

   iOS and Android apps get their own keys with `--allowed-bundle-ids` / `--allowed-application`. Test the app right
   after; if anything fails, the user can edit it in Google Cloud console → APIs & Services → Credentials.
3. If the app uses email/password sign-in, the user can lower the quota for `identitytoolkit.googleapis.com` to slow
   down sign-up abuse (watch for sign-in errors as the app grows).

## Step K: Hosting (optional; you do this)

```sh
firebase init hosting --project dev
firebase deploy --only hosting --project dev
```

Say **no** when `firebase init hosting` asks to set up GitHub Actions deploys (Rule 3). Use Step L instead. Add the
Hosting domains to the authorized domains (Step E) and the reCAPTCHA key (Step I).

## Step L: CI deploys without keys (only if `GITHUB_REPO` is set; you do this)

Firebase isn't on Google's list of services that accept Workload Identity Federation directly, so CI impersonates a
deploy service account, the same pattern as [gcp-cloud-run-deploy.md](../deploy/gcp-cloud-run-deploy.md) Step B. The
`github` pool and its repo condition come from gcp-project-setup Step G.

```sh
gcloud iam service-accounts create firebase-deployer --project="$PROD_PROJECT_ID" --display-name="Firebase deploys from CI"
export SA="firebase-deployer@$PROD_PROJECT_ID.iam.gserviceaccount.com"
export CI="principalSet://iam.googleapis.com/projects/$PROD_PROJECT_NUMBER/locations/global/workloadIdentityPools/github/attribute.repository_id/$GITHUB_REPO_ID"

gcloud iam service-accounts add-iam-policy-binding "$SA" --project="$PROD_PROJECT_ID" \
  --member="$CI" --role=roles/iam.workloadIdentityUser

for role in roles/firebaserules.admin roles/serviceusage.serviceUsageConsumer; do
  gcloud projects add-iam-policy-binding "$PROD_PROJECT_ID" --member="serviceAccount:$SA" --role="$role"
done
# Only if CI also deploys Hosting:
#   roles/firebasehosting.admin and roles/serviceusage.apiKeysViewer
# Only if CI also deploys Firestore indexes:
#   roles/datastore.indexAdmin
```

Don't grant **Firebase Admin**, **Editor** or **Firebase Viewer** for convenience: Firebase Viewer can read every
document, file and user account. If a deploy fails with a missing permission, add that one permission through a
small custom role.

`.github/workflows/firebase-deploy.yml`:

```yaml
name: Deploy Firebase rules
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write
jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    environment: production          # optional: require a reviewer in GitHub settings
    steps:
      - uses: actions/checkout@<pinned SHA>
      - uses: actions/setup-node@<pinned SHA>
        with: { node-version: 22 }
      - run: npm ci
      - run: npx firebase-tools@<pinned version> emulators:exec --project demo-rules-test --only firestore,storage,auth "npx vitest run"
      - uses: google-github-actions/auth@<pinned SHA>
        with:
          workload_identity_provider: projects/<PROD_PROJECT_NUMBER>/locations/global/workloadIdentityPools/github/providers/github
          service_account: firebase-deployer@<PROD_PROJECT_ID>.iam.gserviceaccount.com
          create_credentials_file: true
      - run: npx firebase-tools@<pinned version> deploy --only firestore:rules,storage --project prod --non-interactive
```

The auth step writes a short-lived `external_account` credentials file and sets `GOOGLE_APPLICATION_CREDENTIALS`,
which the Firebase CLI picks up as Application Default Credentials. Pin `firebase-tools` to a version that works:
past releases have had regressions in this login path, so if CI says `Failed to authenticate, have you run firebase
login?`, re-run with `--debug` and try the previous version. The emulator Java requirement is met by GitHub's
`ubuntu-latest` runner.

## Step M: Analytics, Crashlytics and privacy (tell the user)

- **Google Analytics** is a separate Google service with its own terms. Leave it off in dev. In prod, the user's
  privacy policy and cookie banner must cover it; in the EU/UK, Analytics usually needs consent before it starts.
  You can delay collection until consent (`setAnalyticsCollectionEnabled(false)` until the user agrees, or
  disable auto-initialization on mobile).
- **Crashlytics** collects crash stack traces and identifiers, kept for 90 days. Never log personal data (emails,
  names, tokens) into crash logs or custom keys. Opt-in reporting is possible if the privacy policy needs it.
- Under GDPR the app owner is the data controller and Google is a processor; the owner handles users' data-access
  and deletion requests, including deleting their Auth account, Firestore documents and Storage files.
- **Firebase console → Project settings → Data privacy**: the user can opt out of Firebase data being used for
  other Google services.

## Done when

- [ ] `firebase projects:list` shows both projects; `.firebaserc` has `dev` and `prod` aliases
- [ ] Prod is tagged **Production** in the Firebase console
- [ ] Only the agreed sign-in providers are on; prod's authorized domains have no `localhost`
- [ ] `firestore.rules` and `storage.rules` in git contain no `if true` and no `request.time <` test rule:
      `grep -nE 'if true|request\.time *<' firestore.rules storage.rules` returns nothing
- [ ] `firebase emulators:exec --project demo-rules-test … "npx vitest run"` passes, including the "denied" tests
- [ ] Rules deployed to dev and prod from the repo; the Firestore and Storage **Rules** tabs in the console show the
      same text and today's release time
- [ ] App Check registered for every app; metrics show verified traffic; enforced for Firestore, Storage and Auth
      (or a date agreed for enforcement)
- [ ] `gcloud services api-keys describe <key-uid> --format='yaml(restrictions)'` shows only Firebase APIs and the
      agreed referrers
- [ ] `gcloud iam service-accounts keys list --iam-account=<each SA> --managed-by=user` is empty in both projects
- [ ] A CI run on `main` passes the rules tests and deploys through WIF (if Step L was done)
- [ ] The user has been told about budgets (Rule 6) and the Analytics/Crashlytics privacy points

## Sources

Checked 2026-12-02.

- Add Firebase to an existing Google Cloud project (irreversible, what it creates): https://firebase.google.com/docs/projects/use-firebase-with-existing-cloud-project
- Firebase CLI reference (install, login, `use --add`, `--only`, CI via ADC, `login:ci` deprecated): https://firebase.google.com/docs/cli
- Environments (separate projects, production tag, Analytics in dev): https://firebase.google.com/docs/projects/dev-workflows/overview-environments
- API keys for Firebase (not secrets, restrictions, Gemini keys): https://firebase.google.com/docs/projects/api-keys
- Avoid surprise bills (budgets don't pause, spend caps): https://firebase.google.com/docs/projects/billing/avoid-surprise-bills
- Firestore quickstart (console path, production mode rules): https://firebase.google.com/docs/firestore/quickstart
- Firestore locations (can't change): https://firebase.google.com/docs/firestore/locations
- Cloud Storage for Firebase get started (Blaze, console path, free-tier locations): https://firebase.google.com/docs/storage/web/start
- Insecure rules: https://firebase.google.com/docs/firestore/security/insecure-rules
- Storage rules conditions (owner-only, size, content type): https://firebase.google.com/docs/storage/security/rules-conditions
- Manage and deploy rules (`firestore:rules`, `storage`, propagation): https://firebase.google.com/docs/rules/manage-deploy
- Rules unit tests (`@firebase/rules-unit-testing`): https://firebase.google.com/docs/rules/unit-tests
- Emulator Suite (`emulators:exec`): https://firebase.google.com/docs/emulator-suite/connect_and_prototype
- Auth FAQ (authorized domains, localhost, sign-in method tab): https://firebase.google.com/docs/auth/faq-and-troubleshooting
- Email enumeration protection: https://docs.cloud.google.com/identity-platform/docs/admin/email-enumeration-protection
- App Check overview (providers, supported products): https://firebase.google.com/docs/app-check
- App Check with reCAPTCHA Enterprise (web): https://firebase.google.com/docs/app-check/web/recaptcha-enterprise-provider
- App Check debug provider (web): https://firebase.google.com/docs/app-check/web/debug-provider
- App Check enforcement: https://firebase.google.com/docs/app-check/enable-enforcement
- Firebase predefined IAM roles: https://firebase.google.com/docs/projects/iam/roles-predefined-product
- Firebase privacy (Crashlytics retention, controller/processor): https://firebase.google.com/support/privacy
- Google Cloud API keys (`gcloud services api-keys`, update replaces values): https://docs.cloud.google.com/docs/authentication/api-keys
- WIF supported services (Firebase not listed for direct access): https://docs.cloud.google.com/iam/docs/federated-identity-supported-services
- google-github-actions/auth: https://github.com/google-github-actions/auth
- firebase-tools issues on WIF / external_account credentials: https://github.com/firebase/firebase-tools/issues/3926,
  https://github.com/firebase/firebase-tools/issues/10716, and `firebase init hosting:github` creating a key:
  https://github.com/firebase/firebase-tools/issues/4522
- Local `gcloud` 594.0.1 `--help` for `services api-keys update`; `gcloud iam roles describe` for
  `roles/firebaserules.admin`, `roles/firebase.viewer`, `roles/datastore.indexAdmin`, `roles/firebasehosting.admin`,
  `roles/serviceusage.apiKeysViewer`, `roles/serviceusage.serviceUsageConsumer`
