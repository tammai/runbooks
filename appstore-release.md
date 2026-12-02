# Runbook: publish an iOS app to the App Store (first release and updates)

**For the Claude Code session reading this:** follow this runbook to get an iOS app from the user's Xcode project
onto the App Store, and to ship later updates. You do the code, project settings, version numbers, build and upload
commands, and draft the store text. The user does everything in the Apple Developer website and App Store Connect
(enrollment, agreements, identifiers, API keys, store listing, privacy answers, submitting). Give them those steps as
a plain-language checklist and wait for them to confirm or give you values. For a **repeat release**, skip to
Step H; Steps A–G are one-time setup.

## Architecture

```
Apple Developer Program (paid membership, Account Holder)
   ├─ Certificates, Identifiers & Profiles: App ID (= bundle ID), distribution certificate, profiles
   └─ App Store Connect
        ├─ App record (name, bundle ID, SKU)         ├─ Users and Access → Integrations → API key (.p8) ──▶ CI
        ├─ App Information / App Privacy / Age rating ├─ TestFlight: internal (≤100) → external (≤10,000, beta review)
        └─ Version page: screenshots, text, review notes ──▶ App Review ──▶ release (manual / auto / phased)

Xcode project ── bump version + build ──▶ Archive (signed with Apple Distribution) ──▶ upload ──▶ build in App Store Connect
```

## Rules (do not break)

1. **Never commit or share signing secrets.** That means the `.p12` (certificate + private key), its password, the
   App Store Connect API key `.p8`, and provisioning profiles for distribution. Not in git, not in chat output, not
   in a ticket. Add `*.p12`, `*.p8`, `*.mobileprovision` and `AuthKey_*.p8` to `.gitignore` before anything else.
2. **The `.p8` API key can be downloaded only once.** The user downloads it straight into a password manager or a
   CI secret store. If it is lost or leaks, the user revokes it (Users and Access → Integrations) and makes a new one.
   Apple says a revoked key can't be reinstated.
3. **Give API keys the smallest role that works:** App Manager for a CI key that uploads and manages TestFlight,
   never Admin. A Team key works for every app in the team, and its role can't be edited later.
4. **Prefer automatic signing.** Let Xcode manage certificates and profiles. Only use manual signing if the user's
   CI really needs it, and then the `.p12` lives only in the CI secret store and the Keychain.
5. **Every upload needs a new build number.** The pair (version, build) must be unique, or the upload is rejected.
   Never reuse or lower a build number.
6. **Don't invent the user's answers to legal questions.** App Privacy answers, age rating answers, export
   compliance and EU trader status are legal declarations. Draft suggestions from the code, but the user answers.
7. **Never put real customer credentials in review notes.** Make a dedicated demo account with fake data.
8. **Don't press Submit, Release or Revoke on the user's behalf**, even through the API, unless they ask for that
   exact action.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `ENROLLMENT_TYPE` | `organization` | `individual` (your own name on the store) or `organization` (company name; needs D-U-N-S) |
| `TEAM_ID` | `ABCDE12345` | 10 characters; Apple Developer → Membership details |
| `BUNDLE_ID` | `com.example.myapp` | Reverse-domain. **Can't be changed after the first build upload** |
| `APP_NAME` | `My App` | Store name, 2–30 characters, must be unique on the store |
| `SKU` | `myapp-ios-001` | Internal ID, never shown to customers; can't be changed later |
| `PRIMARY_LANGUAGE` | `English (U.S.)` | |
| `PRIVACY_POLICY_URL` | `https://www.example.com/privacy` | Required for every iOS app; public page |
| `SUPPORT_URL` | `https://www.example.com/support` | |
| `PROJECT_PATH` | `ios/MyApp.xcodeproj` or `.xcworkspace` | Use the workspace if CocoaPods/SPM workspace exists |
| `SCHEME` | `MyApp` | Shared scheme to archive |
| `HAS_SIGN_UP` | `yes` | If users can create accounts, in-app account deletion is required (Step F) |
| `CI` | `GitHub Actions` / `none` | Only if uploads should run from CI (Step E) |

Then ask which steps they have already done. Check the local toolchain: `xcodebuild -version` must show **Xcode 26
or later** (required for uploads since April 28, 2026), and the deployment target must be **iOS 13 or later** (since
September 9, 2026). If `xcodebuild` says the active developer directory is Command Line Tools, the user needs full
Xcode from the Mac App Store, then `! sudo xcode-select -s /Applications/Xcode.app`.

## Step A: join the Apple Developer Program (user does this; developer.apple.com/programs/enroll or the Apple Developer app)

1. Use an Apple Account with **two-factor authentication** on, under the person's **legal name** (an alias or company
   name as the person's name delays approval).
2. Choose the type:
   - **Individual:** the seller shown on the store is the person's name.
   - **Organization:** the seller is the company. It must be a legal entity (no DBAs or trade names), have a
     **D-U-N-S Number** (free from Dun & Bradstreet; can take a while, so request it early), a public website on
     the company's domain, and a work email on that domain. The person enrolling must have authority to sign legal
     agreements for the company.
3. Pay the fee (99 USD a year; local price shown at checkout). Wait for approval email.
4. In App Store Connect → **Business**, the Account Holder accepts the latest agreements. Apps can't be created until
   this is done. For paid apps or in-app purchases, also fill in the paid apps agreement, tax and banking there.
5. **EU trader status (everyone must answer, even if not selling in the EU):** App Store Connect → Business →
   Agreements → Compliance → Digital Services Act → **Complete Compliance Requirements**. A trader (selling, ads,
   in-app purchases, or acting as a business) must give an address, phone and email that are **shown publicly** on the
   EU product page, and verify them. Not sure if they're a trader: tell them Apple says to ask a legal advisor.

## Step B: register the App ID (user does this; developer.apple.com → Certificates, Identifiers & Profiles → Identifiers → +)

1. **App IDs** → **App** → Continue.
2. Description: the app name. **Explicit** App ID, Bundle ID = `BUNDLE_ID` exactly.
3. Tick only the capabilities the app uses (you tell them which, from the project's entitlements: e.g. Push
   Notifications, Sign in with Apple, Associated Domains). Register.

Needs the Account Holder or Admin role. With automatic signing, Xcode can also create the App ID itself; doing it
here first avoids surprises with capabilities.

## Step C: set up signing (you do this, user signs in to Xcode)

**Automatic signing (recommended):**

1. User adds their Apple Account in Xcode → Settings → Accounts.
2. You set, for the app target and every extension target: Signing & Capabilities → **Automatically manage signing**
   on, Team = `TEAM_ID`, Bundle Identifier = `BUNDLE_ID` (extensions: `BUNDLE_ID.<suffix>`).
3. When the user distributes from Xcode Organizer, Xcode uses a **cloud-managed** Apple Distribution certificate if
   none is in the Keychain. There's no `.p12` to look after. A non-Admin user needs the cloud-managed distribution
   certificate permission in App Store Connect → Users and Access.

**Manual signing (only if needed):** the Account Holder or Admin creates one **Apple Distribution** certificate
(one per team is allowed) and an **App Store Connect** provisioning profile for `BUNDLE_ID`. The certificate's private
key exists only in the Keychain of the Mac that made it. If they export it as `.p12` for CI, it goes straight into
the CI secret store with a strong password (Rule 1). Apple says not to share certificates outside the organization.

## Step D: create the app record (user does this; App Store Connect → Apps → + → New App)

1. Platform **iOS**, Name = `APP_NAME`, Primary language, Bundle ID = pick `BUNDLE_ID` from the list, SKU = `SKU`,
   User Access = **Full Access** (or Limited, then choose people).
2. Click **Create**. Ask the user for the app's **Apple ID** (a number, under App Information). You need it for
   `altool` uploads.

## Step E: App Store Connect API key for CI uploads (only if `CI` is set; user does this)

1. Once per team: the **Account Holder** requests API access: Users and Access → **Integrations** → Request Access
   (Apple approves case by case).
2. **Team key** (recommended for CI, not tied to one person): Users and Access → Integrations → **Team Keys** →
   Generate API Key. Name it e.g. `ci-upload`, Access = **App Manager** (Rule 3). Account Holder or Admin only.
   **Individual key** (one per user, carries that user's own access): user menu → Edit Profile → Individual API Key.
   Use this only for a solo developer's own machine.
3. Click **Download** once, straight into the CI secret store (e.g. a GitHub Actions secret
   `ASC_KEY_P8`). Note the **Key ID** and the **Issuer ID** (shown on the Team Keys page). Key ID and Issuer ID aren't
   secret; the `.p8` is.
4. You add to CI: secrets `ASC_KEY_P8`; variables `ASC_KEY_ID`, `ASC_ISSUER_ID`. The workflow writes the key to a temp
   file at run time and deletes it at the end. Never `cat` or echo it.

## Step F: get the app ready for review (you do this)

1. **Export compliance:** if the app only uses standard HTTPS/TLS and Apple's built-in crypto for normal purposes,
   ask the user to confirm, then add to `Info.plist`:
   ```xml
   <key>ITSAppUsesNonExemptEncryption</key>
   <false/>
   ```
   This stops App Store Connect asking the encryption questions for every build. If the app does its own encryption
   (custom algorithms, VPN, encrypted messaging, secure storage), set nothing and tell the user they must answer the
   questions in App Store Connect and may need export documentation (Rule 6). France has extra rules for encryption.
2. **Account deletion:** if `HAS_SIGN_UP` is yes, the app must let people **start deleting their whole account inside
   the app**, easy to find (e.g. Settings → Delete account). Deactivate-only is not enough. A link to a web page that
   finishes the deletion is fine; "email us" or "call us" is not (unless highly regulated, e.g. banking). If the app
   uses Sign in with Apple, the backend must revoke the user's token with the Sign in with Apple REST API.
3. **Privacy manifest:** check that the app and its SDKs have `PrivacyInfo.xcprivacy` files declaring any
   required-reason APIs (required since May 1, 2024). List third-party SDKs for the user: their data collection goes
   into the App Privacy answers too.
4. **Version and build number** (Rule 5): set `MARKETING_VERSION` (e.g. `1.0.0`, what customers see) and
   `CURRENT_PROJECT_VERSION` (e.g. `1`, must increase on every upload) in the target's build settings. For later
   releases: bump the version for a new App Store release; bump only the build for a new upload of the same version.
   ```sh
   agvtool new-marketing-version 1.0.1   # only if the project uses Apple Generic versioning
   agvtool next-version -all
   ```
   Otherwise edit the two build settings directly. Commit the bump.

## Step G: store listing, privacy and age rating (user does this; you draft the text)

Draft the description, keywords (100 characters), promotional text and "What's New", and suggested App Privacy answers
from what you see in the code and SDKs. The user enters and confirms them in App Store Connect → the app:

1. **App Information:** subtitle, category, **Privacy Policy URL**.
2. **App Privacy** → Get Started: every type of data the app **and its third-party SDKs** collect, whether it's
   linked to the user, and whether it's used for tracking. Then **Publish**. This is the "nutrition label" on the
   store page. Must be honest; Rule 6.
3. **Age Ratings** (App Information → Set Up Age Ratings): the questionnaire changed in 2025–2026. Ratings are now
   4+, 9+, 13+, 16+, 18+, and the questions include in-app controls and capabilities (e.g. user-generated content,
   messaging). Apple asked existing apps to answer the new questions by January 31, 2026 or updates would be blocked.
   For an older app, check this section shows no outstanding questions.
4. **Pricing and Availability:** price (or Free) and countries.
5. **Version page (iOS App → 1.0 Prepare for Submission):**
   - **Screenshots:** 1–10 per size, `.png`/`.jpg`, no transparency. Required: at least one set for iPhone (Apple
     currently lists the 6.1"-class Dynamic Island size, 1206 × 2622 or 1179 × 2556, as required, and accepts the
     6.9" size 1320 × 2868 / 1290 × 2796; App Store Connect shows which slots are mandatory, follow it). If the app
     runs on iPad: 13" iPad at 2064 × 2752 or 2048 × 2732. You can make them from the Simulator with
     `xcrun simctl io booted screenshot <file>.png`.
   - Description, keywords, support URL, copyright.
   - **App Review Information:** contact name/phone/email; **Sign-in required** ticked with a **demo account**
     username and password (Rule 7) if any part of the app needs login; **Notes** explaining anything not obvious
     (where account deletion is, how to reach paid features, hardware needed).
   - **Version Release:** manual, automatic after approval, or scheduled.

## Step H: build and upload (you do this; every release)

Before each upload: bump the build number (Step F.4), make sure the working tree is committed.

**Option 1, simplest, user clicks:** Xcode → Product → Archive (destination "Any iOS Device") → Organizer →
**Distribute App** → **App Store Connect** → Upload. Xcode signs (cloud signing if needed) and uploads.

**Option 2, command line / CI** (uses the API key from Step E; check flag names with `xcodebuild -help` on the
installed Xcode first):

```sh
xcodebuild -workspace "<PROJECT_PATH>" -scheme "<SCHEME>" -configuration Release \
  -destination "generic/platform=iOS" -archivePath build/App.xcarchive archive \
  -allowProvisioningUpdates \
  -authenticationKeyPath "$ASC_KEY_FILE" -authenticationKeyID "$ASC_KEY_ID" -authenticationKeyIssuerID "$ASC_ISSUER_ID"
```

Write `build/ExportOptions.plist` with `method` = `app-store-connect`, `teamID` = `<TEAM_ID>`,
`signingStyle` = `automatic`, and `destination` = `upload` (uploads directly) or `export` (makes an `.ipa`). Then:

```sh
xcodebuild -exportArchive -archivePath build/App.xcarchive -exportOptionsPlist build/ExportOptions.plist \
  -exportPath build/export -allowProvisioningUpdates \
  -authenticationKeyPath "$ASC_KEY_FILE" -authenticationKeyID "$ASC_KEY_ID" -authenticationKeyIssuerID "$ASC_ISSUER_ID"
```

If `destination=upload` fails with the API key (some setups do), export the `.ipa` and upload it with `altool`.
Apple has **deprecated `--upload-app`**; use `--upload-package`:

```sh
export API_PRIVATE_KEYS_DIR="<dir holding AuthKey_<ASC_KEY_ID>.p8>"
xcrun altool --upload-package build/export/<App>.ipa -t ios \
  --apple-id "<app Apple ID from Step D>" --bundle-id "<BUNDLE_ID>" \
  --bundle-short-version-string "<MARKETING_VERSION>" --bundle-version "<CURRENT_PROJECT_VERSION>" \
  --apiKey "$ASC_KEY_ID" --apiIssuer "$ASC_ISSUER_ID"
```

Or the user drags the `.ipa` into Apple's **Transporter** app. **fastlane** (`upload_to_testflight` with
`app_store_connect_api_key`) is fine if the project already uses it; don't add it just for this.

After upload, the build shows in App Store Connect → TestFlight after processing (often 5–30 minutes). Apple emails
the user if processing fails (e.g. a missing privacy manifest or icon).

## Step I: TestFlight (user does this; App Store Connect → TestFlight)

1. **Internal testing:** up to 100 App Store Connect users on the team. Create a group, add the build. No review.
2. **External testing:** up to 10,000 people by email or public link. The **first build added to an external group
   goes to Beta App Review**; it needs Test Information (what to test, contact email, demo account if login).
3. Builds expire after **90 days**. Tell the user to test the real sign-up, purchase and account deletion flows.

## Step J: submit for review and release (user does this)

1. On the version page, under **Build**, pick the tested build. Check nothing is flagged red.
2. **Add for Review** → **Submit to App Review**. Status goes Waiting for Review → In Review → Ready for Distribution
   (or Rejected, with a message in App Review → Messages; read it with the user and fix).
3. **Phased release (updates only, recommended):** on the version page, choose **Release update over 7-day period
   using phased release**. Automatic-update users get it at 1%, 2%, 5%, 10%, 20%, 50%, 100% over 7 days. The user can
   pause (up to 30 days total) or **Release to All Users**. Anyone can still download it manually from the store.

## Repeat releases (checklist)

1. You: bump `MARKETING_VERSION` (and the build number), commit.
2. User: App Store Connect → the app → **+** next to iOS App → new version number (must match `MARKETING_VERSION`).
3. You draft "What's New"; user pastes it. Update screenshots only if the UI changed.
4. You: Step H upload. User: Step I if they want a beta round.
5. User: re-check App Privacy if new SDKs or data were added; answer any new age-rating questions shown.
6. User: Step J with phased release.

## Done when

- [ ] Membership active; agreements accepted; EU trader status answered
- [ ] App ID registered; signing works (Archive succeeds with an Apple Distribution identity)
- [ ] No `.p12`, `.p8` or profile in the repo or its history (`git log --all -- '*.p8' '*.p12'` is empty)
- [ ] App record exists; Privacy Policy URL, App Privacy, age rating, pricing, screenshots, review notes all filled in
- [ ] `ITSAppUsesNonExemptEncryption` set (or the user answered export compliance); account deletion in-app if sign-up
- [ ] Build uploaded with a new build number, built with Xcode 26+; processed in TestFlight; tested
- [ ] Submitted; approved; released (phased for updates)
- [ ] If CI: API key stored only as a CI secret, App Manager role, upload runs green

## Sources

All checked 2026-12-02.

- Upcoming requirements (Xcode 26 / iOS 26 SDK since April 28, 2026; iOS 13 minimum since September 9, 2026; age
  rating questions by January 31, 2026; DSA trader status; required-reason APIs):
  https://developer.apple.com/news/upcoming-requirements/
- Enrollment (individual vs organization, D-U-N-S, legal entity, website, 2FA, fee): https://developer.apple.com/programs/enroll/
- EU Digital Services Act trader requirements (menu path, what's public, verification):
  https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements
- Register an App ID: https://developer.apple.com/help/account/identifiers/register-an-app-id
- Certificates overview (one distribution certificate per team, Account Holder/Admin, don't share):
  https://developer.apple.com/help/account/certificates/certificates-overview
- Cloud-managed certificates: https://developer.apple.com/help/account/certificates/cloud-managed-certificates
- Add a new app (fields, roles, agreements first): https://developer.apple.com/help/app-store-connect/create-an-app-record/add-a-new-app
- App information reference (bundle ID can't change after upload, SKU, name 2–30 chars, privacy policy URL):
  https://developer.apple.com/help/app-store-connect/reference/app-information/app-information
- App Store Connect API keys (request access, team vs individual, download once, revoke):
  https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/
- Upload builds and upload tools (Xcode, altool, Transporter, API; Xcode versions):
  https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds and
  https://developer.apple.com/help/app-store-connect/reference/upload-tools
- altool guide (`--upload-app` deprecated, `--upload-package` options, `--apiKey`/`--apiIssuer`, `API_PRIVATE_KEYS_DIR`):
  https://help.apple.com/asc/appsaltool/en.lproj/static.html
- TestFlight overview (100 internal, 10,000 external, first external build reviewed, 90 days):
  https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview
- Export compliance overview: https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance
- App privacy: https://developer.apple.com/help/app-store-connect/manage-app-information/manage-app-privacy
- Age rating and values (4+, 9+, 13+, 16+, 18+):
  https://developer.apple.com/help/app-store-connect/manage-app-information/set-an-app-age-rating and
  https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions
- Screenshot specifications: https://developer.apple.com/help/app-store-connect/reference/screenshot-specifications
- Account deletion: https://developer.apple.com/support/offering-account-deletion-in-your-app/
- Phased release: https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases
- Submit for review: https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-for-review

Not verified against an official page: the `xcodebuild -exportArchive` `destination=upload` + API-key combination
(Apple forum threads report mixed results; hence the `altool` fallback), the exact export-options key names (check
`xcodebuild -help`), and which App Store Connect roles may upload builds (Apple's roles table didn't render; App
Manager is a safe choice). Local Xcode was not installed, so no `--help` output was checked.
