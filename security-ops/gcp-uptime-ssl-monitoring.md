# Runbook: website uptime checks and SSL expiry alerts with Google Cloud Monitoring

**For the Claude Code session reading this:** follow this runbook to watch a public website from Google's servers
around the world, and email the user when it goes down, shows the wrong content, or its HTTPS certificate is close
to expiring. It uses Cloud Monitoring uptime checks and alerting policies in an existing Google Cloud project (set up
with [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md)). You run the `gcloud` commands. The user does the browser login,
confirms the email address, and checks that the test alert email arrives. Give them those steps as a checklist and
wait for them to confirm.

## Architecture

```
Google uptime checkers (USA ×3, Europe, South America, Asia Pacific) ──HTTPS GET every minute──▶ https://example.com/
        │  checks: status 2xx, page contains MATCH_TEXT, certificate valid
        ▼
metrics: uptime_check/check_passed (true/false per checker)
         uptime_check/time_until_ssl_cert_expires (days)
        │
        ├─ alerting policy "site down":     2+ checkers failing for 1 minute ──┐
        └─ alerting policy "cert expiring": fewer than SSL_DAYS days left  ────┴──▶ email notification channel
```

The site can be hosted anywhere (Cloudflare, another host, Cloud Run). Only the monitoring lives in Google Cloud.

## Rules (do not break)

1. **Check a public URL that shows real content**, and match on text that only appears when the page works (for
   example the footer's company name), not just status 200. An error page or a parked domain can also answer 200.
2. **Leave SSL validation on** (`--validate-ssl=true`). The `gcloud` default is **off**, unlike the console. Without
   it, an expired or wrong certificate doesn't fail the check.
3. **Never put secrets in command lines, files or chat.** If the site sits behind Cloudflare Access or basic auth,
   the user enters the credentials themselves (Step C, note) and the headers are stored masked.
4. **Delete only the test resources you created in Step F.** Never delete or edit other uptime checks, policies or
   notification channels in the project without the user's explicit OK.
5. **Use a monitored mailbox or group address** for alerts (for example `ops@example.com`), not one person's inbox
   that nobody reads during holidays. Add a second channel type later if the site is critical.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROJECT_ID` | `acme-web-prod` | Existing project with billing ([gcp-project-setup.md](../cloud-setup/gcp-project-setup.md)) |
| `HOST` | `example.com` | Hostname only, no `https://` and no path |
| `CHECK_PATH` | `/` | Page to fetch |
| `MATCH_TEXT` | `Acme Pty Ltd` | Text that is in that page's HTML when it works; case-sensitive, max 1024 bytes |
| `ALERT_EMAIL` | `ops@example.com` | Where alerts go (Rule 5) |
| `SSL_DAYS` | `14` | Alert when the certificate has fewer days left than this |
| `PERIOD` | `1` | Minutes between checks: `1`, `5`, `10` or `15` |

Export them in the shell you'll use for the rest of the steps:

```sh
export PROJECT_ID=... HOST=... CHECK_PATH=/ MATCH_TEXT="..." ALERT_EMAIL=... SSL_DAYS=14 PERIOD=1
export CHECK_NAME="$HOST homepage"
```

## Step A: log in and switch on the API (user logs in; you run the rest)

1. The user runs `! gcloud auth login` if `gcloud auth list` doesn't show their account. They need **Monitoring
   Editor** (`roles/monitoring.editor`) or Owner on the project.
2. You run:
   ```sh
   gcloud config set project "$PROJECT_ID"
   gcloud services enable monitoring.googleapis.com
   gcloud components install beta    # notification channel commands are only in beta; skip if already installed
   ```
   If `gcloud components install` says the component manager is disabled (Linux package installs), install the
   `google-cloud-cli` beta package with the system package manager instead.

## Step B: email notification channel (you do this)

As of this writing, `gcloud monitoring policies` and `gcloud monitoring uptime` are GA, but notification channels
are only in `gcloud beta monitoring channels`.

```sh
gcloud beta monitoring channels create \
  --display-name="Website alerts (email)" \
  --description="Uptime and SSL alerts for $HOST" \
  --type=email \
  --channel-labels=email_address="$ALERT_EMAIL"

export CHANNEL=$(gcloud beta monitoring channels list \
  --filter='displayName="Website alerts (email)"' --format='value(name)')
echo "$CHANNEL"   # projects/<PROJECT_ID>/notificationChannels/<number>
```

Name the channel after its purpose, not the person, so the address can change later without touching the policies.
Console alternative for the user: **Monitoring** → **Alerting** → **Edit notification channels** → **Email** → **Add
new**.

## Step C: the HTTPS uptime check (you do this)

```sh
gcloud monitoring uptime create "$CHECK_NAME" \
  --resource-type=uptime-url \
  --resource-labels=host="$HOST",project_id="$PROJECT_ID" \
  --protocol=https --port=443 --path="$CHECK_PATH" \
  --validate-ssl=true \
  --status-classes=2xx \
  --matcher-type=contains-string --matcher-content="$MATCH_TEXT" \
  --period="$PERIOD" --timeout=10

export CHECK_ID=$(gcloud monitoring uptime list-configs \
  --filter="displayName=\"$CHECK_NAME\"" --format='value(name)' | sed 's#.*/##')
echo "$CHECK_ID"
```

Notes:
- `--resource-type` is `uptime-url` with a hyphen (the metrics call it `uptime_url`).
- Without `--regions`, the check runs from all regions (6 checkers); at least 3 are required.
- Redirects are followed and the final page is checked. If `CHECK_PATH` redirects (for example `www` → bare domain),
  check the final URL instead, or raise `--timeout` to 30.
- A certificate with the AIA extension (rare) always fails validation; then validation must be turned off and the
  SSL alert in Step E won't help. A revoked certificate is not treated as invalid.
- If the site is behind a firewall, allow the checker IPs: `gcloud monitoring uptime list-ips`.
- **Site behind Cloudflare Access** ([cf-access-internal-tool.md](cf-access-internal-tool.md)): create a service
  token for the check there. The user then adds it, so the secret never appears in this session (Rule 3), either in
  the console (**Monitoring** → **Uptime checks** → the check → **Edit** → **Custom headers**, tick **Encrypt
  custom headers**) or by running this themselves with `!`:
  `gcloud monitoring uptime update <CHECK_ID> --update-headers=CF-Access-Client-Id=<id>,CF-Access-Client-Secret=<secret> --mask-headers=true`.

## Step D: alert when the site is down (you do this)

This matches the console's default: alert when at least two checkers fail for at least one minute. Write
`uptime-policy.json` (no secrets in it):

```sh
cat > uptime-policy.json <<EOF
{
  "displayName": "Site down: $HOST",
  "combiner": "OR",
  "conditions": [{
    "displayName": "Uptime check failing from 2+ locations",
    "conditionThreshold": {
      "filter": "metric.type=\"monitoring.googleapis.com/uptime_check/check_passed\" AND metric.label.check_id=\"$CHECK_ID\" AND resource.type=\"uptime_url\"",
      "aggregations": [{
        "alignmentPeriod": "1200s",
        "perSeriesAligner": "ALIGN_NEXT_OLDER",
        "crossSeriesReducer": "REDUCE_COUNT_FALSE",
        "groupByFields": ["resource.label.*"]
      }],
      "comparison": "COMPARISON_GT",
      "thresholdValue": 1,
      "duration": "60s",
      "trigger": { "count": 1 }
    }
  }],
  "documentation": {
    "mimeType": "text/markdown",
    "content": "https://$HOST$CHECK_PATH is failing from two or more locations (down, wrong content, or bad certificate). Open the page, then check the hosting dashboard."
  }
}
EOF
gcloud monitoring policies create --policy-from-file=uptime-policy.json --notification-channels="$CHANNEL"
```

`REDUCE_COUNT_FALSE` counts the failing checkers; `> 1` means two or more, so one flaky location doesn't page anyone.
An expired or invalid certificate also makes this alert fire, because validation is on.

## Step E: alert before the certificate expires (you do this)

`monitoring.googleapis.com/uptime_check/time_until_ssl_cert_expires` is the number of days until the certificate the
check saw expires (after redirects). Write `ssl-policy.json`:

```sh
cat > ssl-policy.json <<EOF
{
  "displayName": "Certificate expiring: $HOST",
  "combiner": "OR",
  "conditions": [{
    "displayName": "Certificate expires in under $SSL_DAYS days",
    "conditionThreshold": {
      "filter": "metric.type=\"monitoring.googleapis.com/uptime_check/time_until_ssl_cert_expires\" AND metric.label.check_id=\"$CHECK_ID\" AND resource.type=\"uptime_url\"",
      "aggregations": [{
        "alignmentPeriod": "1200s",
        "perSeriesAligner": "ALIGN_NEXT_OLDER",
        "crossSeriesReducer": "REDUCE_MEAN",
        "groupByFields": ["resource.label.*"]
      }],
      "comparison": "COMPARISON_LT",
      "thresholdValue": $SSL_DAYS,
      "duration": "600s",
      "trigger": { "count": 1 }
    }
  }],
  "documentation": {
    "mimeType": "text/markdown",
    "content": "The HTTPS certificate for $HOST expires in under $SSL_DAYS days. Automatic renewal has probably failed. Check the certificate settings at the host (for Cloudflare: SSL/TLS → Edge Certificates)."
  }
}
EOF
gcloud monitoring policies create --policy-from-file=ssl-policy.json --notification-channels="$CHANNEL"
rm ssl-policy.json    # keep uptime-policy.json for the test in Step F
```

Picking `SSL_DAYS`: automatic certificates (Cloudflare, Let's Encrypt, Google-managed) renew well before expiry, so
14 days only fires when renewal has gone wrong. Use 21–30 for a certificate someone renews by hand. Certificate
lifetimes are getting shorter industry-wide; if the site's certificates last 47 days or less, use 7. For a site on
Cloudflare's proxy, this watches Cloudflare's edge certificate (what visitors see), not the origin's.

## Step F: test with a bad URL (you do this; the user confirms the emails)

Create a throwaway check against a page that doesn't exist, plus a throwaway policy, wait for the email, then delete
both (Rule 4: only these two).

```sh
gcloud monitoring uptime create "TEST bad url $HOST" \
  --resource-type=uptime-url --resource-labels=host="$HOST",project_id="$PROJECT_ID" \
  --protocol=https --path="/uptime-test-page-that-does-not-exist" --validate-ssl=true --period=1
export TEST_ID=$(gcloud monitoring uptime list-configs \
  --filter="displayName=\"TEST bad url $HOST\"" --format='value(name)' | sed 's#.*/##')

sed -e "s/$CHECK_ID/$TEST_ID/g" -e 's/"Site down: /"TEST Site down: /' uptime-policy.json > test-policy.json
gcloud monitoring policies create --policy-from-file=test-policy.json --notification-channels="$CHANNEL"
rm test-policy.json
```

Ask the user to watch `ALERT_EMAIL` (and the spam folder). The check needs a few minutes to collect data, so the
email usually arrives within 5–10 minutes. In the console, **Monitoring** → **Uptime checks** shows the test check
failing with 404.

To test the SSL alert path the same way, the user can temporarily edit the **Certificate expiring** policy's
threshold to `400` days in the console (every certificate today has fewer days left), wait for the email, and set it
back to `SSL_DAYS`.

When the emails have arrived, clean up the test resources only:

```sh
gcloud monitoring policies delete "$(gcloud monitoring policies list \
  --filter="displayName=\"TEST Site down: $HOST\"" --format='value(name)')"
gcloud monitoring uptime delete "$TEST_ID"
rm uptime-policy.json
```

## Pricing (tell the user)

- **Uptime checks:** the first 1 million executions per project per month are free, then $0.30 per 1,000. Each
  checker run counts: one check every minute from all 6 checkers is about 263,000 executions a month, so about three
  such checks fit in the free allowance. Use `--period=5` for more sites.
- **Alerting:** Google plans to start charging for alerting policies no sooner than 1 September 2027
  ($0.35 per metric reference per month plus $0.50 per million points). Policies on uptime metrics are listed as not
  charged. Email notifications cost nothing.
- Check https://cloud.google.com/stackdriver/pricing before adding many checks; prices change.

## Done when

- [ ] `gcloud beta monitoring channels list --format='table(displayName,type,labels.email_address)'` shows the email
      channel
- [ ] `gcloud monitoring uptime list-configs` shows the check with `useSsl: true`, `validateSsl: true` and the content
      matcher
- [ ] In the console, **Monitoring** → **Uptime checks** shows the check passing from every location
- [ ] `gcloud monitoring policies list --format='table(displayName,enabled)'` shows **Site down** and **Certificate
      expiring**, both enabled, each with the email channel
- [ ] The test alert email arrived (user confirmed), and the TEST check and TEST policy are deleted
- [ ] The user knows the pricing note and who reads `ALERT_EMAIL`

## Sources

Checked 2026-12-02 (plus `gcloud` 594.0.1 `--help` output for every command used):

- https://cloud.google.com/monitoring/uptime-checks (redirects to https://docs.cloud.google.com/monitoring/uptime-checks)
- https://docs.cloud.google.com/monitoring/uptime-checks/uptime-alerting-policies
- https://docs.cloud.google.com/monitoring/alerts/policies-in-json (uptime-check sample policy with the SSL condition)
- https://docs.cloud.google.com/monitoring/api/metrics_gcp_i_o (`uptime_check/check_passed`, `uptime_check/time_until_ssl_cert_expires`, unit days)
- https://docs.cloud.google.com/sdk/gcloud/reference/monitoring/uptime/create
- https://docs.cloud.google.com/sdk/gcloud/reference/monitoring/policies/create
- https://docs.cloud.google.com/sdk/gcloud/reference/beta/monitoring/channels/create (no GA `channels` command exists)
- https://cloud.google.com/stackdriver/pricing
