# Runbook: SPF, DKIM and DMARC for a Microsoft 365 domain on Cloudflare DNS

**For the Claude Code session reading this:** follow this runbook to set up email authentication (SPF, DKIM and
DMARC) for a custom domain that sends mail through Microsoft 365 and whose DNS is hosted on Cloudflare. You run the
read-only `dig` checks, work out the exact record values, count SPF lookups and read message headers. The user does
the clicks in the Cloudflare dashboard and the Microsoft Defender portal (or runs the Exchange Online PowerShell
commands). Give them those steps as a checklist and wait for their values. The DMARC rollout takes weeks: finish the
first pass in one session and tell the user when to come back for the next stage.

If the domain's DNS is not on Cloudflare yet, do [cf-dns-migration.md](cf-dns-migration.md) first. The contact form
in [cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) depends on this runbook (its Step D): without DKIM and DMARC,
its messages tend to land in spam.

## Architecture

```
                     ┌──────────────── Cloudflare DNS for <domain> (all records DNS only / grey cloud) ─────────────┐
                     │  @                     TXT    v=spf1 include:spf.protection.outlook.com ... -all  (ONE record) │
                     │  selector1._domainkey  CNAME  <Selector1CNAME from Microsoft>                               │
                     │  selector2._domainkey  CNAME  <Selector2CNAME from Microsoft>                               │
                     │  _dmarc                TXT    v=DMARC1; p=none → quarantine → reject; rua=mailto:...        │
                     └──────────────────────────────────────▲───────────────────────────────────────────────────┘
                                                            │ receivers look these up
user@<domain> ── Microsoft 365 (signs with DKIM) ──▶ Gmail / Outlook / ... ── checks SPF + DKIM + DMARC
website, newsletter tool, invoicing app ...  ─────▶      (each one must be in SPF or DKIM-sign as <domain>)
                                                            │
                                     daily aggregate reports└──▶ rua mailbox / DMARC report service
```

- **SPF** lists which servers may send mail for the domain.
- **DKIM** signs each message. Microsoft 365 keeps the keys; the two CNAMEs point receivers at them.
- **DMARC** tells receivers what to do when a message fails both, and sends the domain owner daily reports.

## Rules (do not break)

1. **Exactly one SPF record per name.** Edit the existing `v=spf1` TXT record; never add a second one. Two SPF
   records make SPF fail (`permerror`) for all mail from the domain.
2. **Keep SPF at 10 DNS lookups or fewer.** Each `include:`, `a`, `mx`, `exists` and `redirect` counts, including
   the ones nested inside includes. More than 10 also makes SPF fail. Count before the user saves (Step B).
3. **Take the DKIM CNAME targets only from Microsoft** (Defender portal or `Get-DkimSigningConfig`). Never build them
   by hand. Microsoft changed the format for domains added from May 2025, and the two formats can't be mixed.
4. **These records are DNS only (grey cloud).** TXT records can't be proxied anyway. The DKIM CNAMEs must not be
   proxied: a proxied CNAME returns Cloudflare's IPs instead of Microsoft's target, and DKIM fails.
5. **Never jump straight to `p=reject`.** Start at `p=none` with `rua` reporting, and only tighten after the reports
   show every legitimate sender passing. A wrong strict policy silently drops real mail (invoices, password resets,
   the contact form).
6. **Don't delete records you don't recognise.** Before any change, have the user export the zone (Cloudflare →
   DNS → Records → Import and Export → Export) and keep the file. Old records often belong to a sender someone
   still uses.
7. **The user signs in to Microsoft 365 and Cloudflare themselves.** Never ask for passwords, MFA codes or API
   tokens in the chat.
8. **No `ruf=` (failure reports) by default.** They can contain parts of real messages, many receivers don't send
   them, and Microsoft 365 never does. Aggregate reports (`rua=`) are enough.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `DOMAIN` | `example.com` | The custom domain people send mail from |
| `INITIAL_DOMAIN` | `example.onmicrosoft.com` | M365 admin center → Settings → Domains; the `*.onmicrosoft.com` one |
| `OTHER_SENDERS` | website host, Mailchimp, HubSpot, Xero, the contact form | Everything else that sends mail **as** `@<DOMAIN>` |
| `RUA_MAILBOX` | `dmarc-reports@example.com` | A shared mailbox or group, not a person's inbox; or use Cloudflare DMARC Management (Step F) |
| `M365_ADMIN` | `admin@example.com` | An admin who can change Defender email authentication settings (e.g. Security Administrator); avoid Global Admin if a narrower role works |
| Cloud | Worldwide | GCC High, DoD and 21Vianet use a different SPF include (see Sources) |

Then ask which of SPF, DKIM and DMARC they think are already in place. Don't trust the answer; Step A checks.

## Step A: look at what's published now (you do this)

These are read-only public DNS lookups. Run them against Cloudflare's resolver and Google's to rule out caching:

```bash
for r in 1.1.1.1 8.8.8.8; do
  echo "== $r"
  dig +short NS  "$DOMAIN" @$r                          # should be *.ns.cloudflare.com
  dig +short MX  "$DOMAIN" @$r                          # Microsoft 365 MX
  dig +short TXT "$DOMAIN" @$r | grep -i 'v=spf1'       # must be exactly ONE line
  dig +short CNAME "selector1._domainkey.$DOMAIN" @$r
  dig +short CNAME "selector2._domainkey.$DOMAIN" @$r
  dig +short TXT "_dmarc.$DOMAIN" @$r
done
```

On Windows, use `nslookup -type=TXT <name>` and `nslookup -type=CNAME <name>` instead.

Report to the user in plain words: which records exist, which are missing, and any problem, especially:
- The NS records aren't Cloudflare → stop, do [cf-dns-migration.md](cf-dns-migration.md) first.
- More than one `v=spf1` line → Rule 1; Step B merges them.
- A `selector1._domainkey` **TXT** record instead of a CNAME → it has to be replaced by the CNAME in Step D.
- An `_dmarc` record already at `p=quarantine` or `p=reject` → don't loosen it without asking why it was set.

## Step B: inventory senders and fix SPF (you work out the value; user edits the record)

1. Go through `OTHER_SENDERS` with the user. For each one, find the vendor's own setup page for "SPF" and "DKIM"
   or "domain authentication", and note what they ask for. Prefer a vendor that can **DKIM-sign as `<DOMAIN>`**:
   that passes DMARC even when SPF can't. Anything not under the user's control (bulk marketing) is better on a
   subdomain such as `news.<DOMAIN>`, which gets its own SPF record and its own 10-lookup budget.
2. Build the single SPF value. For Microsoft 365 only:
   ```
   v=spf1 include:spf.protection.outlook.com -all
   ```
   With other senders, add their `include:` (or `ip4:`/`ip6:`) values before `include:spf.protection.outlook.com`,
   for example `v=spf1 include:<vendor-include> include:spf.protection.outlook.com -all`.
   - `-all` is what Microsoft recommends once DKIM and DMARC are in place. If the existing record ends in `~all`
     and the sender list is uncertain, keep `~all` until the DMARC reports in Step G confirm the list, then switch.
   - Don't add `a`, `mx` or `ptr` unless a sender really needs them; they cost lookups and `ptr` is deprecated.
3. Count the lookups. Save this as a script and run it with `bash` (it only reads public DNS):
   ```bash
   #!/usr/bin/env bash
   # Usage: bash spf-count.sh <domain>   Prints the SPF DNS-lookup count. Must be 10 or less.
   spf_count() {
     local spf term n=0
     spf=$(dig +short TXT "$1" | sed 's/" "//g; s/"//g' | grep -i '^v=spf1')
     for term in $spf; do
       case "${term#[+~?-]}" in
         include:*)  n=$((n + 1 + $(spf_count "${term#*:}"))) ;;
         redirect=*) n=$((n + 1 + $(spf_count "${term#*=}"))) ;;
         a|a:*|a/*|mx|mx:*|mx/*|exists:*|ptr|ptr:*) n=$((n + 1)) ;;
       esac
     done
     echo "$n"
   }
   spf_count "$1"
   ```
   It counts what is published now. To check a draft value, add 1 for each new `include:` plus
   `bash spf-count.sh <that include's domain>`. Over 10: move a sender to a subdomain, drop senders nobody uses,
   or replace a vendor's include with its documented IP ranges (never do that for Microsoft; its IPs change).
4. Give the user the checklist (Cloudflare dashboard → the domain → **DNS** → **Records**):
   - [ ] Find the existing TXT record on `@` (name shows as `<DOMAIN>`) whose content starts with `v=spf1`.
   - [ ] **Edit** it and paste the new value. If there are two, put the merged value in one and delete the other.
   - [ ] If there is none, **Add record**: Type `TXT`, Name `@`, Content the value, TTL `Auto`.
   - [ ] Save.
5. Re-run the SPF line from Step A and the counter until both show the new record and a count of 10 or less.

## Step C: get the DKIM CNAME values (user does this; Microsoft Defender portal or Exchange Online PowerShell)

**Portal (easiest):**
1. Go to https://security.microsoft.com/authentication?viewid=DKIM (Microsoft Defender → **Email & collaboration**
   → **Policies & rules** → **Threat policies** → **Email authentication settings** → **DKIM** tab).
2. Find `<DOMAIN>`. If **Toggle** is already **Enabled** and **Status** is **Valid**, DKIM is on; skip to Step E.
3. If **Status** is **NoDKIMKeys**: try to slide **Toggle** to **Enabled**. A **Client error** dialog appears; that
   is expected. Select **OK**. The status becomes **CnameMissing**.
4. Click the domain's row (not the checkbox or toggle) to open its details. Under **Publish CNAMEs**, select
   **Copy** and paste the two values to Claude. Leave the panel open; Step E comes back to it.

**PowerShell (alternative):** the user runs these and pastes the output (it holds no secrets):

```powershell
Connect-ExchangeOnline -UserPrincipalName <M365_ADMIN>
Get-DkimSigningConfig -Identity <DOMAIN> | Format-List Name,Enabled,Status,Selector1CNAME,Selector2CNAME
# If the domain isn't listed at all, create its keys first (signing stays off until Step E):
New-DkimSigningConfig -DomainName <DOMAIN> -Enabled $false -KeySize 2048
Get-DkimSigningConfig -Identity <DOMAIN> | Format-List Name,Enabled,Status,Selector1CNAME,Selector2CNAME
```

What you should get back (Rule 3: use the real values, these are only the shape):
- **Domains added from May 2025:** `selector1-<domain-with-dashes>._domainkey.<initial-prefix>.<x>-v1.dkim.mail.microsoft`,
  where `<x>` is a single letter Microsoft assigns (for example `n` or `r`).
- **Older domains:** `selector1-<domain-with-dashes>._domainkey.<initial-prefix>.onmicrosoft.com`.

Check the pasted values: dots in the domain are dashes (`example-com`), and the prefix is the `INITIAL_DOMAIN`
part before `.onmicrosoft.com`.

## Step D: publish the DKIM CNAMEs (user does this; Cloudflare dashboard → the domain → DNS → Records)

Give the user this checklist with the real values filled in:

- [ ] If Step A found a TXT record named `selector1._domainkey` or `selector2._domainkey`, delete it first.
- [ ] **Add record**: Type `CNAME`, Name `selector1._domainkey`, Target `<Selector1CNAME>`,
      **Proxy status: DNS only (grey cloud)**, TTL `Auto`. Save.
- [ ] **Add record**: Type `CNAME`, Name `selector2._domainkey`, Target `<Selector2CNAME>`,
      **Proxy status: DNS only (grey cloud)**, TTL `Auto`. Save.
- [ ] Type only `selector1._domainkey` in Name. Cloudflare adds the domain itself; typing the full name gives
      `selector1._domainkey.<DOMAIN>.<DOMAIN>`. No trailing dot needed on the target.

Both records are required even though only one selector signs at a time; the other is used for key rotation.

Then check (you do this). Each must print the target exactly, not an IP address:

```bash
dig +short CNAME "selector1._domainkey.$DOMAIN" @1.1.1.1
dig +short CNAME "selector2._domainkey.$DOMAIN" @1.1.1.1
```

An IP address in the answer means the record is proxied (orange cloud): Rule 4, have the user switch it to DNS only.

## Step E: turn DKIM signing on (user does this; Defender portal, same DKIM panel)

1. Wait a few minutes after Step D (Microsoft has to see the CNAMEs; it can take longer).
2. In the domain's details panel, switch on **Sign messages for this domain with DKIM signatures**. A dialog says it
   may take several minutes to sync; select **OK**.
3. The status should become **Signing DKIM signatures for this domain** (on the list: **Valid**, toggle
   **Enabled**).

PowerShell alternative: `Set-DkimSigningConfig -Identity <DOMAIN> -Enabled $true`. If it errors saying the CNAMEs
aren't found, compare the records with Step C's values character by character (dashes, dots, underscores), wait
longer and try again.

Optional, later: new DKIM keys are 1024-bit unless created with `-KeySize 2048`. `Selector1KeySize` in
`Get-DkimSigningConfig` shows the size. To move to 2048-bit: `Rotate-DkimSigningConfig -Identity <DOMAIN> -KeySize 2048`.
A rotation takes 4 days to take effect and another can't start until it's done. The CNAMEs don't change.

## Step F: publish DMARC at `p=none` (user does this; Cloudflare dashboard)

Pick where reports go:
- **Option 1, Cloudflare DMARC Management (free, easiest to read):** Cloudflare dashboard → the domain → **Email**
  → **DMARC Management** → **Enable DMARC Management**. If there is no DMARC record it offers to add one; if there
  is, it adds a Cloudflare `rua` address to it. Then check the record it wrote and make sure it says `p=none` (edit
  it in DNS → Records if not). Reports show up in that page within about 24 hours.
- **Option 2, a mailbox:** `RUA_MAILBOX` must be a shared mailbox or group the user can read. If it's on a
  different domain than `<DOMAIN>`, that other domain must publish a TXT record
  `<DOMAIN>._report._dmarc.<other-domain>` with value `v=DMARC1;`, or receivers won't send reports there.

The record (Option 2; with Option 1, Cloudflare writes it):

| Type | Name | Content | Proxy | TTL |
| --- | --- | --- | --- | --- |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:<RUA_MAILBOX>` | DNS only (automatic for TXT) | Auto |

- [ ] If a `_dmarc` record exists, **edit** it instead of adding a second one (two DMARC records = no DMARC).
- [ ] Save, then tell Claude.

Check (you do this): `dig +short TXT "_dmarc.$DOMAIN" @1.1.1.1` shows exactly one record starting `v=DMARC1;`.

About `pct=`: Microsoft's docs still show a `pct=10 → 25 → 50 → 100` ladder, but the current DMARC standard
(RFC 9989, May 2026) marks `pct` as historic because receivers applied it inconsistently. Leave it out (the default
is 100%) and move between policies in whole steps instead.

## Step G: test, then read reports (you do this, with the user)

1. Ask the user to send a normal email from Outlook as `someone@<DOMAIN>` to a Gmail (or other outside) address,
   open it there, choose **Show original** (Gmail) or **View source**, and paste the headers to you. Also do this
   for one message from each of `OTHER_SENDERS` (a test newsletter, a test contact-form submission, an invoice).
2. In the headers, look for `Authentication-Results`. Each sender needs `dmarc=pass`, which means at least one of:
   - `spf=pass` **and** `smtp.mailfrom` is `<DOMAIN>` or a subdomain of it, or
   - `dkim=pass` **and** `header.d=<DOMAIN>` (or a subdomain). For Microsoft 365 you should see
     `header.s=selector1` or `selector2`.
   A sender with `dkim=pass header.d=<vendor-domain>` and an SPF pass on the vendor's own bounce domain fails DMARC:
   set up that vendor's "custom domain / DKIM" feature.
3. Tell the user to come back after **2–4 weeks** of reports. Then read the reports with them (Option 1: the
   DMARC Management page; Option 2: the XML attachments, which you can parse). For each source that sends real mail,
   confirm it passes DMARC. Unknown sources failing everything are usually spoofers; that's what DMARC will block.

## Step H: tighten the policy in stages (user edits the `_dmarc` record; you check before each step)

Only move to the next stage when the reports since the last change show every legitimate sender passing (Rule 5).

| Stage | `_dmarc` TXT content | Wait before next stage |
| --- | --- | --- |
| 1 (Step F) | `v=DMARC1; p=none; rua=mailto:<RUA_MAILBOX>` | 2–4 weeks of clean reports |
| 2 | `v=DMARC1; p=quarantine; rua=mailto:<RUA_MAILBOX>` | 2–4 weeks of clean reports |
| 3 | `v=DMARC1; p=reject; rua=mailto:<RUA_MAILBOX>` | stays; keep reading reports monthly |

- If anything legitimate fails after a step, go back one stage, fix that sender, and try again.
- Once at stage 2 or 3, switch SPF from `~all` to `-all` if Step B left it soft.
- Keep the `rua` tag forever; it's how a new, forgotten sender gets noticed.
- If the user owns other domains that never send mail, suggest `v=spf1 -all` and `v=DMARC1; p=reject;` on those,
  and no DKIM records.

## Done when

- [ ] `dig +short TXT <DOMAIN>` shows exactly one `v=spf1` record containing `include:spf.protection.outlook.com`,
      and `bash spf-count.sh <DOMAIN>` prints 10 or less
- [ ] `dig +short CNAME selector1._domainkey.<DOMAIN>` and `selector2` both return the Microsoft targets (not IPs)
- [ ] Defender → Email authentication settings → DKIM shows `<DOMAIN>` **Enabled** / **Valid**
      (or `Get-DkimSigningConfig -Identity <DOMAIN>` shows `Enabled : True`)
- [ ] `dig +short TXT _dmarc.<DOMAIN>` shows exactly one `v=DMARC1` record with `rua=`
- [ ] Test messages from Microsoft 365 and every sender in `OTHER_SENDERS` show `dmarc=pass` in their headers
- [ ] The user has a dated reminder for the next DMARC stage, and knows not to skip it straight to `p=reject`

## Sources

All checked 2026-12-02.

- Microsoft Learn, Set up SPF for Microsoft 365: https://learn.microsoft.com/en-us/defender-office-365/email-authentication-spf-configure
- Microsoft Learn, Set up DKIM (CNAME format, portal path, PowerShell, Cloudflare example):
  https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dkim-configure
- Microsoft Learn, Set up DMARC (syntax, rollout, cross-domain reports, M365 sends no ruf):
  https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dmarc-configure
- RFC 9989, DMARC (obsoletes RFC 7489; `pct` historic, `t=` tag): https://www.rfc-editor.org/rfc/rfc9989.html
- dmarc.org, IETF publishes updated DMARC specification: https://dmarc.org/2026/05/ietf-publishes-updated-dmarc-specification/
- Cloudflare, Proxy status (TXT/MX always DNS only): https://developers.cloudflare.com/dns/proxy-status/
- Cloudflare, DMARC Management: https://developers.cloudflare.com/dmarc-management/enable/
- Cloudflare, Import and export DNS records: https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/
