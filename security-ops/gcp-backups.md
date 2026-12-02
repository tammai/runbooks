# Runbook: automated backups with tested restores on Google Cloud (Cloud SQL and Cloud Storage)

**For the Claude Code session reading this:** follow this runbook to turn on automated backups for a Cloud SQL
instance and for Cloud Storage buckets, set an alert for failed backups, and prove that restores work by restoring
into **new, throwaway** resources on a schedule. It assumes a project set up with
[gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) (its own gcloud configuration, groups, budget alerts and essential
contacts). You run the `gcloud` commands. The user decides retention and schedules, creates the alert in the
console, checks restored data, and confirms anything that deletes. Give them those steps as a checklist and wait for
their answers.

## Architecture

```
Cloud SQL instance (prod, deletion protection on)
   ├─ automated daily backup ── kept N days ──────┐
   ├─ transaction logs (point-in-time recovery) ──┤──▶ restore TEST ──▶ new instance "<instance>-rt-<date>"
   ├─ on-demand backup before risky changes        │                    (checked, then deleted)
   └─ audit log "automatedBackup" ──▶ log-based alert ──▶ ALERT_EMAIL

Cloud Storage bucket (prod)
   ├─ soft delete (deleted/overwritten objects kept 7–90 days)
   ├─ object versioning + lifecycle rules (keep a few old versions, for a limited time)
   └─ optional: Storage Transfer Service, daily ──▶ backup bucket in another region
                (copies new/changed objects, never deletes)
```

A backup you haven't restored is a hope, not a backup. The schedule at the end of this runbook is part of the job.

## Rules (do not break)

1. **Never restore into the production instance or bucket during a test.** A Cloud SQL restore **overwrites all data
   on the target instance**. In every test, `--restore-instance` and clone targets must be a **new** instance whose
   name ends in `-rt-<date>`. Read the command back to yourself before running it. Restoring over production is only
   for a real incident, only when the user asks for exactly that, and only after taking an on-demand backup of the
   current state.
2. **Only delete what this runbook created for a test** (names containing `-rt-`, and the test file under
   `restore-test/`). Never delete production instances, buckets, backups or objects, and never run
   `gcloud sql instances delete` on a name you didn't create in this session. Check with the user before each delete.
3. **Never lock a bucket retention policy** (`--lock-retention-period`) unless the user says it's a legal or
   compliance requirement and confirms in writing that they understand it **cannot be undone**: the policy can never
   be removed or shortened, objects can't be deleted early, and the project can't be deleted while it exists.
4. **Keep backups out of reach of the thing they protect.** Turn on deletion protection and "retain backups on
   delete" for Cloud SQL, keep soft delete on for buckets, and never add `--delete-from` to a backup transfer job
   (otherwise a deletion in production also deletes the copy).
5. **Restored copies are production data.** Same region rules, same access, no wide-open authorized networks
   (`0.0.0.0/0`), and delete them the same day.
6. **`--lifecycle-file` replaces the bucket's whole lifecycle configuration.** Read the existing rules first and
   merge them into the new file, or you'll silently remove the bucket's existing rules.
7. **On-demand Cloud SQL backups are kept until someone deletes them** and are billed the whole time. Note each one
   you create and delete it once it's no longer needed (with the user's OK).
8. Don't run destructive or account-wide commands beyond these steps (same as Rule 7 in
   [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md)).

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `PROJECT_ID` | `acme-web-prod` | Project from [gcp-project-setup.md](../cloud-setup/gcp-project-setup.md) |
| `REGION` | `asia-southeast1` | Region of the resources |
| `SQL_INSTANCE` | `acme-db` | Leave empty if there's no Cloud SQL |
| `BACKUP_START_TIME` | `18:00` | **UTC**, HH:MM. Pick a quiet hour (18:00 UTC is 02:00 in Singapore) |
| `RETAINED_BACKUPS` | `30` | Daily backups to keep, 1–365. Defaults: 7 (Enterprise), 15 (Enterprise Plus) |
| `LOG_DAYS` | `7` | Days of point-in-time recovery. Max 7 on Enterprise, 35 on Enterprise Plus |
| `BUCKETS` | `acme-uploads acme-exports` | Buckets that hold data worth keeping (not caches or build output) |
| `SOFT_DELETE` | `30d` | 7–90 days. Default is 7 days |
| `KEEP_VERSIONS` | `5` | Old versions kept per object (only for buckets with versioning) |
| `NONCURRENT_DAYS` | `30` | Delete an old version this many days after it was replaced |
| `BACKUP_REGION` | `asia-east1` | Optional, for the cross-region copy. Must differ from `REGION`; check data-residency rules |
| `ALERT_EMAIL` | `ops@example.com` | Monitored inbox or group that gets backup-failure alerts |
| `RESTORE_OWNER` | `ops@example.com` | Person or group who does the restore tests on schedule |

```sh
gcloud config configurations activate "$PROJECT_ID"   # created in gcp-project-setup.md step B
export PROJECT_ID=... REGION=... SQL_INSTANCE=... BACKUP_START_TIME=... RETAINED_BACKUPS=... LOG_DAYS=...
export BUCKETS="..." SOFT_DELETE=... KEEP_VERSIONS=... NONCURRENT_DAYS=... BACKUP_REGION=... ALERT_EMAIL=...
export TODAY=$(date -u +%Y%m%d)
```

The person running the commands needs Cloud SQL Admin (`roles/cloudsql.admin`) and Storage Admin
(`roles/storage.admin`) on the project, through a group (gcp-project-setup Rule 2). The user creating the alert needs
Monitoring Editor (`roles/monitoring.editor`).

## Step A: look at what's there now (you do this)

```sh
gcloud sql instances describe "$SQL_INSTANCE" \
  --format="yaml(databaseVersion,region,settings.edition,settings.tier,settings.backupConfiguration,settings.deletionProtectionEnabled,settings.ipConfiguration)"

for b in $BUCKETS; do gcloud storage buckets describe "gs://$b"; done
```

Summarize for the user in plain words: are daily backups on, at what time, how many are kept, is point-in-time
recovery on (`pointInTimeRecoveryEnabled` for PostgreSQL and SQL Server, `binaryLogEnabled` for MySQL), and is
deletion protection on. For each bucket: location, soft delete duration (`soft_delete_policy`), versioning, existing
lifecycle rules, and any retention policy.

If the instance's backups are **enhanced backups managed by the Backup and DR Service** (the Cloud SQL **Backups**
page in the console says so, or `backupConfiguration` mentions a backup vault or `ENHANCED`), stop: retention is set
in the Backup and DR backup plan, not with the commands below. Tell the user and only do the restore tests.

## Step B: Cloud SQL automated backups and point-in-time recovery (you do this, after the user agrees on values)

Tell the user first: run this in a quiet period. Most of these settings don't restart the instance, but gcloud will
say so and ask if a change needs a restart. If it asks, stop and check with the user.

PostgreSQL or SQL Server:

```sh
gcloud sql instances patch "$SQL_INSTANCE" \
  --backup-start-time="$BACKUP_START_TIME" \
  --retained-backups-count="$RETAINED_BACKUPS" \
  --enable-point-in-time-recovery \
  --retained-transaction-log-days="$LOG_DAYS" \
  --deletion-protection \
  --retain-backups-on-delete
```

MySQL: the same command, but `--enable-bin-log` instead of `--enable-point-in-time-recovery`.

What these do:
- daily automated backup in the window starting at `BACKUP_START_TIME` (UTC), keeping the last `RETAINED_BACKUPS`;
- point-in-time recovery: restore to any second in the last `LOG_DAYS` days. It always restores into a **new**
  instance;
- deletion protection: the instance can't be deleted until someone turns it off first;
- retain backups on delete: if the instance is deleted anyway, its backups are kept.

Backups go to the nearest multi-region by default. If the user's data must stay in one country or region, add
`--backup-location=<region>` and tell them.

Check:

```sh
gcloud sql instances describe "$SQL_INSTANCE" --format="yaml(settings.backupConfiguration,settings.deletionProtectionEnabled)"
gcloud sql backups list --instance="$SQL_INSTANCE" --limit=5    # after the first window has passed
```

## Step C: on-demand backup before risky changes (you do this, every time)

Before a schema migration, a major version upgrade, a bulk data fix or deleting data, take a named backup:

```sh
gcloud sql backups create --instance="$SQL_INSTANCE" --description="before <change> $TODAY"
gcloud sql backups list --instance="$SQL_INSTANCE" --limit=3   # note its ID; status must be SUCCESSFUL
```

Only start the change once the status is `SUCCESSFUL`. Write the backup ID and the reason down in the change notes.
Once the change has been fine for a while (agree how long with the user, e.g. two weeks), delete it with the user's
OK: `gcloud sql backups delete <ID> --instance="$SQL_INSTANCE"` (Rule 7).

## Step D: alert on failed backups (user does this; Google Cloud console → Logging → Logs Explorer)

Cloud SQL writes an audit log entry for each automated backup window. First, you confirm the log and the field name
on a recent entry:

```sh
gcloud logging read 'logName="projects/'"$PROJECT_ID"'/logs/cloudaudit.googleapis.com%2Fsystem_event" AND protoPayload.methodName="cloudsql.instances.automatedBackup" AND resource.type="cloudsql_database"' \
  --limit=1 --format=json
```

Find the `windowStatus` field (normally under `protoPayload.metadata`) and adjust the path in the query below if it
differs. Then give the user this checklist:

1. **Monitoring → Alerting → Edit notification channels → Email → Add new**: `ALERT_EMAIL`. (Skip if it exists.)
2. **Logging → Logs Explorer**, select the project, paste this query and click **Run query**:
   ```
   logName="projects/<PROJECT_ID>/logs/cloudaudit.googleapis.com%2Fsystem_event"
   protoPayload.methodName="cloudsql.instances.automatedBackup"
   resource.type="cloudsql_database"
   protoPayload.metadata.windowStatus=("STATUS_FAILED" OR "STATUS_ATTEMPT_FAILED")
   ```
3. **Actions → Create log alert.** Name: `Cloud SQL backup failed`. Time between notifications: 1 hour. Notification
   channel: the email from item 1. **Save**.
4. Tell Claude it's saved.

Statuses: `STATUS_SUCCEEDED` is fine; `STATUS_SKIPPED` means the instance was stopped (no new data, so no backup).
`STATUS_FAILED` or `STATUS_ATTEMPT_FAILED` means: take an on-demand backup (step C) and look at the `message` field.

Also make sure the security contact from gcp-project-setup step H is a monitored inbox, since Google sends
technical notices there too.

## Step E: Cloud Storage soft delete, versioning and lifecycle (you do this)

**Soft delete** keeps deleted **and overwritten** objects for the set duration, so they can be restored. New buckets
get 7 days. Google recommends soft delete as the main protection; versioning on top gives the most protection. Set it
on every bucket in `BUCKETS`:

```sh
for b in $BUCKETS; do gcloud storage buckets update "gs://$b" --soft-delete-duration="$SOFT_DELETE"; done
```

**Versioning** keeps older versions as "noncurrent" objects you can list and copy back at any time (no deadline),
which is useful for files that get edited in place. Ask the user which buckets need it. Without lifecycle rules,
versions pile up forever and are billed like live data, so add both together.

First read the existing lifecycle rules (Rule 6):

```sh
gcloud storage buckets describe "gs://<bucket>" --format="json(lifecycle_config)"
```

Write `lifecycle.json`, adding any existing rules to the `rule` list:

```json
{
  "rule": [
    { "action": { "type": "Delete" }, "condition": { "isLive": false, "numNewerVersions": <KEEP_VERSIONS> } },
    { "action": { "type": "Delete" }, "condition": { "isLive": false, "daysSinceNoncurrentTime": <NONCURRENT_DAYS> } }
  ]
}
```

The first rule keeps at most `KEEP_VERSIONS` old versions, the second removes any old version `NONCURRENT_DAYS` days
after it was replaced. Old versions deleted by these rules then also go into soft delete for `SOFT_DELETE`.

```sh
gcloud storage buckets update "gs://<bucket>" --versioning --lifecycle-file=lifecycle.json
rm lifecycle.json
```

Lifecycle changes can take up to 24 hours to apply.

**Retention policies and Bucket Lock:** don't add them as a backup measure. An unlocked retention policy blocks
deleting or replacing objects until they reach the set age, which surprises apps that overwrite files. Locking it is
permanent (Rule 3).

## Step F: optional cross-region copy with Storage Transfer Service (you do this, if `BACKUP_REGION` is set)

Soft delete and versioning live inside the same bucket. They don't help if the bucket's region has an outage or the
whole bucket is deleted after soft delete expires. A daily copy to a bucket in another region covers that. (A
dual-region bucket helps with outages but not with mistakes: deletions are replicated too.)

```sh
gcloud services enable storagetransfer.googleapis.com
export PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')
export STS_AGENT="project-$PROJECT_NUMBER@storage-transfer-service.iam.gserviceaccount.com"
export BACKUP_BUCKET="$PROJECT_ID-backup-$BACKUP_REGION"

gcloud storage buckets create "gs://$BACKUP_BUCKET" --location="$BACKUP_REGION" \
  --uniform-bucket-level-access --public-access-prevention --soft-delete-duration="$SOFT_DELETE"
gcloud storage buckets update "gs://$BACKUP_BUCKET" --versioning
# add the lifecycle.json rules from step E here too

gcloud storage buckets add-iam-policy-binding "gs://$BACKUP_BUCKET" --member="serviceAccount:$STS_AGENT" --role=roles/storage.legacyBucketReader
gcloud storage buckets add-iam-policy-binding "gs://$BACKUP_BUCKET" --member="serviceAccount:$STS_AGENT" --role=roles/storage.objectUser
for b in $BUCKETS; do
  gcloud storage buckets add-iam-policy-binding "gs://$b" --member="serviceAccount:$STS_AGENT" --role=roles/storage.legacyBucketReader
  gcloud storage buckets add-iam-policy-binding "gs://$b" --member="serviceAccount:$STS_AGENT" --role=roles/storage.objectViewer
  gcloud transfer jobs create "gs://$b" "gs://$BACKUP_BUCKET/$b/" \
    --description="daily backup of $b" --schedule-repeats-every=1d
done
```

If the IAM bindings fail because the service agent doesn't exist yet, have the user create the first job in the
console (**Storage Transfer Service → Create transfer job**), which creates the agent and grants access, then
continue here.

Do **not** add `--delete-from` (Rule 4). Changed files overwrite the copy, and the backup bucket's versioning keeps
the previous one. Check the first run with `gcloud transfer operations list --limit=5` and in the console
(**Storage Transfer Service → Transfer jobs**).

## Step G: restore tests (you do this with the user; repeat on schedule)

Create a record of each test (date, what was restored, how long it took, problems found) wherever the user keeps
ops notes. The time a restore takes is the real answer to "how long would we be down?".

**G1. Cloud SQL point-in-time restore (monthly, about 15–30 minutes).** Restore the instance as it was an hour ago
into a new instance:

```sh
export TEST="$SQL_INSTANCE-rt-$TODAY"
export PITR_TIME=$(date -u -v-1H +%Y-%m-%dT%H:%M:%S.000Z)   # macOS; on Linux: date -u -d '1 hour ago' +...
gcloud sql instances clone "$SQL_INSTANCE" "$TEST" --point-in-time="$PITR_TIME"
```

The clone copies the source's settings, so straight away stop it from making its own backups or blocking deletion:

```sh
gcloud sql instances patch "$TEST" --no-backup --no-enable-point-in-time-recovery \
  --no-retain-backups-on-delete --no-deletion-protection      # MySQL: --no-enable-bin-log instead of PITR
gcloud sql databases list --instance="$TEST"
```

Then the user (or whoever knows the data) checks it in the console: **SQL → `<TEST>` → Cloud SQL Studio**, sign in
with a database user, and run a few checks agreed in advance, e.g. row counts of the main tables and the newest
record's timestamp (it should be about `PITR_TIME`). They report the result to Claude.

**G2. Cloud SQL backup restore (quarterly).** This tests the daily backups themselves. Create an empty instance with
the same version, edition and size, then restore the latest backup into it:

```sh
gcloud sql instances describe "$SQL_INSTANCE" --format="value(databaseVersion,settings.edition,settings.tier)"
export TEST="$SQL_INSTANCE-rt-$TODAY"
gcloud sql instances create "$TEST" --database-version=<same> --edition=<same> --tier=<same> \
  --region="$REGION" --no-backup
# if prod has only a private IP, also add: --network=<same network> --no-assign-ip

gcloud sql backups list --instance="$SQL_INSTANCE" --limit=3      # pick the newest SUCCESSFUL ID
gcloud sql backups restore <BACKUP_ID> --restore-instance="$TEST" --backup-instance="$SQL_INSTANCE"
```

Before pressing yes at gcloud's "data will be lost" prompt, check that `--restore-instance` is `$TEST` and not
`$SQL_INSTANCE` (Rule 1). The target must be at least as large (vCPU and RAM) as the source, the same database
version, and running. Then check the data as in G1.

**Clean up both tests the same day**, after the user has checked the data and agreed:

```sh
echo "$TEST"                          # must end in -rt-<date>; never the production name
gcloud sql instances delete "$TEST"
```

**G3. Cloud Storage restore (quarterly).** In one bucket from `BUCKETS`:

```sh
export B=<bucket>
echo "restore test $TODAY" | gcloud storage cp - "gs://$B/restore-test/canary.txt"
gcloud storage rm "gs://$B/restore-test/canary.txt"
```

- Bucket **with versioning**: the deleted file is now a noncurrent version.
  ```sh
  gcloud storage ls --all-versions "gs://$B/restore-test/canary.txt"           # note the #<generation>
  gcloud storage cp "gs://$B/restore-test/canary.txt#<generation>" "gs://$B/restore-test/canary.txt"
  ```
- Bucket **without versioning**: it's soft-deleted.
  ```sh
  gcloud storage ls --soft-deleted "gs://$B/restore-test/"
  gcloud storage restore "gs://$B/restore-test/canary.txt"
  ```

Check: `gcloud storage cat "gs://$B/restore-test/canary.txt"` prints the test line. Then remove it again with
`gcloud storage rm`.

If step F was done, also copy one real file back from the backup bucket into a scratch location (not over the
original) and compare: `gcloud storage cp "gs://$BACKUP_BUCKET/$B/<some-file>" ./restore-check/` and check it opens.
Delete the local copy afterwards.

### Restore test schedule

| When | Test | Who |
| --- | --- | --- |
| Monthly | G1 (point-in-time) + glance at `gcloud sql backups list` and the transfer job history | `RESTORE_OWNER` with Claude |
| Quarterly | G2 (backup restore) + G3 (bucket restore) | `RESTORE_OWNER` with Claude |
| After any change to backup settings, database version or bucket layout | G1 + G3 | Whoever made the change |
| Any time the alert from step D fires | Step C now, then find the cause | `ALERT_EMAIL` recipients |

Ask the user to put the monthly and quarterly tests into a shared calendar, assigned to `RESTORE_OWNER`.

## Costs to watch

Tell the user these, since backups cost money quietly:

- **Cloud SQL backups:** the first backup is about the size of the data, later ones are incremental. More
  `RETAINED_BACKUPS` means more storage. **On-demand backups and backups retained after deleting an instance are
  kept until deleted** (Rule 7).
- **Point-in-time recovery logs:** more `LOG_DAYS` means more log storage; busy databases write a lot of logs.
- **Restore tests:** each test instance is billed like a full-size instance while it exists. Delete it the same day.
- **Soft delete:** deleted and overwritten objects are billed for the whole soft delete duration. Buckets with lots of
  churn (temp files, logs) can cost noticeably more; for those, the default 7 days or even off may be right.
- **Versioning:** noncurrent versions are billed at the same rate as live data. The lifecycle rules in step E cap it.
  Nearline, Coldline and Archive objects also have minimum storage durations (early-deletion charges).
- **Cross-region copy:** a second full copy of the data, plus network charges between regions and operation
  charges. Check the Cloud Storage and Storage Transfer Service pricing pages for the regions involved.
- The budget alerts from gcp-project-setup step C will catch a slow creep; check the Billing reports page by service
  (Cloud SQL, Cloud Storage) after the first month.

## Done when

- [ ] `gcloud sql instances describe "$SQL_INSTANCE" --format="yaml(settings.backupConfiguration,settings.deletionProtectionEnabled)"` shows backups enabled, the agreed start time and retention, point-in-time recovery on, and deletion protection on
- [ ] `gcloud sql backups list --instance="$SQL_INSTANCE" --limit=3` shows a recent `SUCCESSFUL` automated backup
- [ ] The log-based alert "Cloud SQL backup failed" exists and sends to `ALERT_EMAIL` (user confirmed)
- [ ] `gcloud storage buckets describe gs://<bucket>` shows the agreed soft delete duration for every bucket in `BUCKETS`, and versioning plus lifecycle rules where agreed; no locked retention policy was added
- [ ] If step F: `gcloud transfer jobs list` shows one daily job per bucket and the first run succeeded
- [ ] Restore tests G1, G2 (if Cloud SQL) and G3 passed once, with times recorded; `gcloud sql instances list` shows no leftover `-rt-` instances
- [ ] Any on-demand backups taken are noted with a date to delete them
- [ ] Monthly and quarterly restore tests are in a shared calendar for `RESTORE_OWNER`

## Sources

All checked 2026-12-02. Flags were also checked against local `gcloud <command> --help` (Google Cloud SDK 594.0.1).

- Cloud SQL backups overview (on-demand kept until deleted, final and retained backups, enhanced backups, costs):
  https://cloud.google.com/sql/docs/postgres/backup-recovery/backups
- Restore overview (target requirements, overwrites all data on target, rate limits):
  https://cloud.google.com/sql/docs/postgres/backup-recovery/restore
- Restore an instance (`gcloud sql backups restore`): https://cloud.google.com/sql/docs/postgres/backup-recovery/restoring
- Point-in-time recovery (always creates a new instance, `gcloud sql instances clone --point-in-time`):
  https://cloud.google.com/sql/docs/postgres/backup-recovery/pitr
- Audit logs for automated backups (`cloudsql.instances.automatedBackup`, `windowStatus` values):
  https://cloud.google.com/sql/docs/postgres/backup-recovery/view-audit-logs-for-automated-backups
- Log-based alerts (Logs Explorer → Actions → Create log alert):
  https://cloud.google.com/logging/docs/alerting/log-based-alerts
- Soft delete (7-day default, 7–90 days, covers overwrites, lifecycle deletes become soft-deleted):
  https://cloud.google.com/storage/docs/soft-delete
- Object Versioning (noncurrent billed like live, Google recommends soft delete, both for most protection):
  https://cloud.google.com/storage/docs/object-versioning
- Use versioned objects (`ls --all-versions`, restore with `cp ...#<generation>`):
  https://cloud.google.com/storage/docs/using-versioned-objects
- Object Lifecycle Management (`isLive`, `numNewerVersions`, `daysSinceNoncurrentTime`, up to 24 h to apply):
  https://cloud.google.com/storage/docs/lifecycle
- Bucket Lock (locking is irreversible, project lien): https://cloud.google.com/storage/docs/bucket-lock
- Storage Transfer Service service agent permissions: https://cloud.google.com/storage-transfer/docs/iam-cloud and
  https://cloud.google.com/storage-transfer/docs/source-cloud-storage
