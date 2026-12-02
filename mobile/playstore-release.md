# Runbook: publish an Android app on Google Play (first release and updates)

**For the Claude Code session reading this:** follow this runbook to get an Android app from the user's Gradle
project onto Google Play, and to ship later updates. You do the code, Gradle signing setup, version numbers, the
release build and (optionally) CI upload. The user does everything in Play Console (account, identity checks, app
setup, policy forms, testers, rollout) and anything where they type a password. Give them those steps as a
plain-language checklist and wait for them to confirm or give you values. For a **repeat release**, skip to Step G;
Steps A–F are one-time setup.

## Architecture

```
Play Console developer account (personal or organization, identity verified)
   └─ App (package name = applicationId, permanent)
        ├─ Play App Signing: Google holds the app signing key ◀── you sign uploads with the UPLOAD key (keystore)
        ├─ Policy and programs → App content: privacy policy, app access, ads, content rating, target audience, data safety
        ├─ Store listing: name, descriptions, icon, feature graphic, screenshots
        └─ Test and release:
             internal (≤100, minutes) → closed (12+ testers × 14 days for new personal accounts) → open → production
                                                                         staged rollout % ──▶ 100%

Gradle ── bump versionCode ──▶ bundleRelease (.aab signed with upload key) ──▶ upload (Play Console, or CI via
                                                                           Play Developer API as a service account)
```

## Rules (do not break)

1. **The upload keystore and its passwords never go in git, chat output or a ticket.** Add `*.jks`, `*.keystore`
   and `keystore.properties` to `.gitignore` before creating them. The user types passwords themselves.
2. **Back up the upload keystore and passwords** in the user's password manager (plus one offline copy). With Play
   App Signing a lost upload key can be reset, but it costs time; without a backup, releases stop until then.
3. **Let Google hold the app signing key (Play App Signing).** Don't upload your own app signing key unless the app
   must share a key with another store or an existing app; once enrolled, Google never gives the key back.
4. **Upload `.aab` (Android App Bundle), not `.apk`.** Required for new apps since August 2021.
5. **Every upload needs a higher `versionCode`.** Play rejects a reused or lower one. Never decrease it.
6. **CI uses keyless auth where possible.** If a JSON service account key is unavoidable, it lives only in the CI
   secret store, and the service account gets only release permissions for this app, never Admin.
7. **Don't invent the user's answers on policy forms.** Data safety, content rating, ads and target audience are legal
   declarations. Draft from the code, the user answers.
8. **Demo credentials are for a dedicated test account** with fake data, never a real customer or admin.
9. **Don't roll out to production, increase a rollout, or halt one on the user's behalf** unless they ask for that
   exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `ACCOUNT_TYPE` | `organization` | `personal` or `organization` (needs D-U-N-S). Affects Step B |
| `ACCOUNT_CREATED` | `2026-11-20` | Personal accounts created after Nov 13, 2023 need the closed test in Step H |
| `PACKAGE_NAME` | `com.example.myapp` | `applicationId` in Gradle. **Permanent** once uploaded |
| `APP_NAME` | `My App` | Store name |
| `DEFAULT_LANGUAGE` | `en-US` | |
| `PRIVACY_POLICY_URL` | `https://www.example.com/privacy` | Required for every app; public web page, not a PDF |
| `ACCOUNT_DELETION_URL` | `https://www.example.com/delete-account` | Only if users can create accounts |
| `MODULE` | `app` | Gradle module that builds the app |
| `KEYSTORE_PATH` | `~/keys/myapp-upload.jks` | **Outside** the repo |
| `HAS_ADS` | `no` | Includes ads from third-party SDKs |
| `CI` | `GitHub Actions` / `none` | Only if uploads should run from CI (Step J) |
| `GCP_PROJECT_ID` | `acme-ci` | Only for CI; see [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) |

Then ask which steps they have already done.

## Step A: developer account (user does this; play.google.com/console/signup)

1. Sign in with the Google Account that will own the account (for a company: a shared company account, not someone's
   personal Gmail).
2. Choose the type:
   - **Personal:** the user's legal name, address, email and phone are verified; legal name, country and developer
     email are shown on Google Play (full address too if they sell things).
   - **Organization:** needs a **D-U-N-S Number** ("You can't create an organization developer account without" one;
     free, can take up to 30 days). The organization's name, D-U-N-S, address, email and phone are shown on Google Play.
3. Pay the one-time US$25 fee, accept the agreement, and complete **identity verification** (Google may ask for
   government ID). Name and address come from the linked Google payments profile, so it must match.
4. On Play Console **Home**, check for **Android developer verification** notices. Since September 30, 2026 every Play
   package must be registered to a verified developer; Google auto-registers most apps, but if Home asks the user to
   register a package name, do it before releasing.

## Step B: upload key and Gradle signing (you do this; the user types passwords)

1. User generates the upload key (RSA 2048+, valid 25+ years). Either Android Studio → Build → Generate Signed
   Bundle/APK → Create new, or in a terminal (they type the passwords at the prompts):
   ```sh
   ! keytool -genkeypair -v -keystore <KEYSTORE_PATH> -alias upload -keyalg RSA -keysize 2048 -validity 10000
   ```
   Then they save the keystore file and both passwords in the password manager (Rule 2).
2. You make `keystore.properties` in the project root, gitignored (Rule 1), with placeholders the user fills in:
   ```properties
   storeFile=<KEYSTORE_PATH>
   storePassword=<user fills in>
   keyAlias=upload
   keyPassword=<user fills in>
   ```
3. You wire it into `<MODULE>/build.gradle.kts`, falling back to environment variables so CI never needs the file:
   ```kotlin
   import java.util.Properties
   import java.io.FileInputStream

   val keystoreProps = Properties().apply {
       val f = rootProject.file("keystore.properties")
       if (f.exists()) load(FileInputStream(f))
   }
   fun signingValue(key: String, env: String) = keystoreProps.getProperty(key) ?: System.getenv(env)

   android {
       signingConfigs {
           create("release") {
               signingValue("storeFile", "UPLOAD_KEYSTORE_PATH")?.let { storeFile = file(it) }
               storePassword = signingValue("storePassword", "UPLOAD_KEYSTORE_PASSWORD")
               keyAlias = signingValue("keyAlias", "UPLOAD_KEY_ALIAS")
               keyPassword = signingValue("keyPassword", "UPLOAD_KEY_PASSWORD")
           }
       }
       buildTypes { getByName("release") { signingConfig = signingConfigs.getByName("release") } }
   }
   ```
   Adapt to Groovy (`build.gradle`) if that's what the project uses. Check `git status` shows no keystore or
   properties file before committing.

## Step C: project requirements (you do this)

1. **Package name:** `applicationId` = `PACKAGE_NAME`. It can never change after the first upload.
2. **Target API level:** since **August 31, 2026**, new apps and updates must target **Android 16 (API 36)** or
   higher (Wear OS and Automotive: 35; TV and XR: 34). Set `targetSdk = 36` (and `compileSdk` ≥ 36), then go through
   the Android 15 and 16 behavior-change lists and test. Existing apps below API 35 stop being offered to new users on
   newer devices.
3. **Versions** (Rule 5): `versionCode` is an integer that must go up on every upload; `versionName` (e.g. `1.0.1`) is
   what users see. Repeat releases: bump both; a re-upload of the same release bumps only `versionCode`.
4. **Account deletion:** if users can create accounts, the app must offer an **in-app** way to delete the account and
   its data **and** a **web page** (`ACCOUNT_DELETION_URL`) where people can request it without the app. Data kept
   for legal or fraud reasons must be stated in the privacy policy.
5. Remove debug-only code, set `isMinifyEnabled` as the project already does, and make sure the release build isn't
   `debuggable`.

## Step D: create the app (user does this; Play Console → Home → Create app)

App name, default language, App or Game, Free or Paid (**Free can't later become Paid**), accept the declarations.
Then the **Dashboard** shows a "Set up your app" task list. Steps E and F work through it.

## Step E: App content declarations (user does this; Policy and programs → App content; you draft answers)

Look through the code, manifest permissions and SDKs, and give the user suggested answers for each. They answer:

1. **Privacy policy:** `PRIVACY_POLICY_URL`. Required even if the app collects nothing.
2. **App access:** if any part needs login, **Sign-in details** → Add new instructions → demo username/password
   (Rule 8) and any steps (OTP, 2FA). Up to five sets. Missing or broken credentials are a common rejection.
3. **Ads:** yes/no, including SDK ads (`HAS_ADS`).
4. **Content rating:** the questionnaire (IARC). Unrated apps may be removed.
5. **Target audience and content:** age groups. If children are included, the Families policy applies; warn the user.
6. **Data safety:** what data the app **and its SDKs** collect and share, security practices, and the data deletion
   questions (enter `ACCOUNT_DELETION_URL` if the app has accounts). Required for any app on closed, open or production
   tracks (internal-only apps are exempt).
7. Any other forms the page lists (sensitive permissions, health, financial features, government apps, etc.).

## Step F: store listing (user does this; Grow users → Store presence → Main store listing; you draft text)

You draft the short description (80 characters) and full description (4,000 characters). The user uploads the
app icon (512 × 512 PNG), feature graphic (1024 × 500), and phone screenshots (at least 2), plus tablet screenshots
if the app supports tablets. Make screenshots from an emulator with `adb exec-out screencap -p > <file>.png`.

## Step G: build the release (you do this; every release)

```sh
./gradlew :<MODULE>:bundleRelease
# output: <MODULE>/build/outputs/bundle/release/<MODULE>-release.aab
```

Check it's signed with the upload key (not the debug key):

```sh
keytool -printcert -jarfile <MODULE>/build/outputs/bundle/release/<MODULE>-release.aab
```

The owner shown must be the upload certificate's, not `CN=Android Debug`.

## Step H: testing tracks (user does this; Test and release → Testing)

1. **Internal testing** (first upload): create a release, upload the `.aab`. On the very first release Play asks
   about **app signing**: keep the default (Google generates the app signing key; Rule 3). The key the `.aab` is
   signed with becomes the registered upload key. Add up to 100 testers by email; builds reach them within minutes.
   Testers join from the link on the track page. Internal tests may skip normal review.
2. **Closed testing:** testers by email list (≤2,000 per list) or Google Group. **Personal accounts created after
   November 13, 2023 must run a closed test with at least 12 testers opted in for at least 14 days in a row** before
   they can apply for production (Dashboard → **Apply for production**, which asks about the test, the app, and
   readiness). Tell the user early: friends must accept the opt-in link and stay opted in; the clock restarts if
   the count drops below 12. Organization accounts don't need this.
3. **Open testing** (optional): anyone can join from the store page.
4. **Pre-launch report** (Test and release → Testing → Pre-launch report): Google runs the app on real devices after
   an upload and reports crashes, accessibility and security issues. Read it with the user; fix crashes before
   production. Put demo credentials in its Settings if login blocks the crawler.

## Step I: production release (user does this; Test and release → Production)

1. **Countries/regions:** pick where the app is available.
2. **Create new release** → add the `.aab` (or **promote** the tested release from a testing track), release name,
   release notes (you draft). **Save** → **Review release**; fix any errors or warnings shown.
3. **Rollout:** the first production release goes to everyone (staged rollout is only for updates). For updates,
   choose a **staged rollout** percentage (e.g. 10%), then **Manage rollout → Update rollout** to raise it
   (e.g. 10 → 50 → 100) while watching crashes in Android vitals. **Halt rollout** stops new users getting it;
   people who already updated keep it. **Resume rollout** continues.
4. **Send for review** from Publishing overview. Reviews can take several days, longer for new accounts. Rejections
   arrive by email and in Policy status.

## Step J: CI uploads with the Google Play Developer API (only if `CI` is set)

Play Console **no longer needs a Google Cloud project to be linked** (the old "API access" linking step is gone).

1. **You, in `GCP_PROJECT_ID`:** enable the API and create a service account with **no** project roles:
   ```sh
   gcloud services enable androidpublisher.googleapis.com --project="$GCP_PROJECT_ID"
   gcloud iam service-accounts create play-publisher --display-name="Play publisher" --project="$GCP_PROJECT_ID"
   ```
2. **User, in Play Console → Users and permissions → Invite new users:** the email
   `play-publisher@<GCP_PROJECT_ID>.iam.gserviceaccount.com`, **app-level** permissions for this app only:
   *Release apps to testing tracks*, and *Release to production, exclude devices, and use Play App Signing* only if CI
   should publish to production. No account-level or Admin permissions (Rule 6).
3. **Keyless (preferred), GitHub Actions:** set up Workload Identity Federation as in
   [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) Step G, using the **impersonation** fallback (Play Console needs a
   service account email to invite): grant the repo's principal `roles/iam.workloadIdentityUser` on the
   `play-publisher` service account. In the workflow, `google-github-actions/auth` with
   `service_account: play-publisher@...` and `create_credentials_file: true` writes a short-lived credentials file
   (no secret in it). fastlane's `upload_to_play_store` accepts that file as `json_key` (its docs list Workload
   Identity credentials). Example lane call:
   ```ruby
   upload_to_play_store(track: "internal", aab: "<MODULE>/build/outputs/bundle/release/<MODULE>-release.aab",
                        json_key: ENV["GOOGLE_APPLICATION_CREDENTIALS"], release_status: "completed")
   ```
   For production updates use `track: "production", rollout: "0.1"` (a fraction: 0.1 = 10%).
4. **Fallback, JSON key:** only if the CI system can't do federation and the org policy allows keys (the
   [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) baseline blocks them). The user creates the key, puts it straight
   into the CI secret store, and deletes the local file. Never print it.
5. **Upload key in CI:** store the keystore as a base64 secret (`UPLOAD_KEYSTORE_BASE64`) plus the three
   `UPLOAD_KEY*` password/alias secrets; the workflow decodes it to a temp file, sets `UPLOAD_KEYSTORE_PATH`, builds,
   and deletes the file.

## Lost or leaked upload key (user does this, with you)

1. User makes a new upload key (Step B.1) and you export its certificate:
   ```sh
   keytool -export -rfc -keystore <new-keystore>.jks -alias upload -file upload_certificate.pem
   ```
2. Play Console → the app → **Protected with Play → Play Store protection → Manage Play app signing** (if the menu
   differs, search "Play app signing") → Upload key certificate → **Request upload key reset**, give a reason, upload
   the `.pem`. Needs admin permission.
3. Wait for Google's confirmation email before uploading with the new key. Update CI secrets. The app signing key
   (and so users' updates) is not affected.

## Repeat releases (checklist)

1. You: bump `versionCode` and `versionName`, check `targetSdk` still meets the current requirement, commit.
2. You: Step G (or CI Step J to the internal track). Draft release notes.
3. User: test from internal (or closed) track; check the pre-launch report.
4. User: update Data safety if new SDKs or data were added; check Policy status for warnings.
5. User: promote to production with a staged rollout (Step I.3), raise to 100% over a few days.

## Done when

- [ ] Developer account verified; no open Android developer verification tasks on Home
- [ ] Upload keystore exists outside the repo and in the password manager; `git log --all -- '*.jks' '*.keystore' keystore.properties` is empty
- [ ] Play App Signing enabled (Google holds the app signing key)
- [ ] `targetSdk` ≥ 36; release `.aab` signed with the upload key; `versionCode` higher than the last upload
- [ ] All App content declarations complete; privacy policy live; demo credentials work; account deletion in app and on the web if there are accounts
- [ ] Store listing complete; internal test done; closed test 12 × 14 days done (new personal accounts) and production access granted
- [ ] Production release approved and rolled out (staged for updates)
- [ ] If CI: service account has app-level release permissions only; keyless auth, or JSON key only in CI secrets

## Sources

All checked 2026-12-02.

- Required information to create a developer account (personal vs organization, D-U-N-S, what's shown publicly):
  https://support.google.com/googleplay/android-developer/answer/13628312
- Get started with Play Console (US$25 one-time fee): https://support.google.com/googleplay/android-developer/answer/6112435
- Testing requirements for new personal accounts (after Nov 13, 2023; 12 testers; 14 continuous days; Apply for
  production questions): https://support.google.com/googleplay/android-developer/answer/14151465
- Registering Play package names (Android developer verification, September 30, 2026):
  https://support.google.com/googleplay/android-developer/answer/16984799
- Target API level (API 36 from August 31, 2026; extension to November 1, 2026):
  https://developer.android.com/google/play/requirements/target-sdk
- Android App Bundle required for new apps since August 2021: https://developer.android.com/guide/app-bundle
- Sign your app (upload key, 25-year validity, `keystore.properties`, `keytool -export -rfc`):
  https://developer.android.com/studio/publish/app-signing
- Play App Signing and upload key reset (menu path, admin permission):
  https://support.google.com/googleplay/android-developer/answer/9842756 and
  https://support.google.com/googleplay/android-developer/answer/7384423
- Testing tracks (100 internal, 2,000 per email list, menu paths):
  https://support.google.com/googleplay/android-developer/answer/9845334
- Pre-launch report: https://support.google.com/googleplay/android-developer/answer/9842757
- Staged rollouts (updates only; update, halt, resume): https://support.google.com/googleplay/android-developer/answer/6346149
- App content declarations (privacy policy, app access, ads, content rating, target audience):
  https://support.google.com/googleplay/android-developer/answer/9859455
- Data safety form: https://support.google.com/googleplay/android-developer/answer/10787469
- Account deletion requirements: https://support.google.com/googleplay/android-developer/answer/13327111
- Users and permissions (release permission names): https://support.google.com/googleplay/android-developer/answer/9844686
- Play Developer API getting started ("You no longer need to link your developer account to a Google Cloud
  Project"; invite the service account in Users and permissions): https://developers.google.com/android-publisher/getting_started
- fastlane `upload_to_play_store` (`json_key` accepts Workload Identity credentials, `rollout`, `track`):
  https://docs.fastlane.tools/actions/upload_to_play_store/
- google-github-actions/auth (WIF, `create_credentials_file`): https://github.com/google-github-actions/auth

Not verified against an official Google page: that the Play Developer API accepts tokens from a WIF-impersonated
service account (Google's Play docs don't mention federation; it works in practice because the API sees the service
account, and fastlane documents support), the store-listing graphic sizes and description lengths and "Free can't become Paid"
(long-standing Play Console rules, not re-checked), how long an upload key reset takes, and review times.
