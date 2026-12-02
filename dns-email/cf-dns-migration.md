# Runbook: move a domain's DNS to Cloudflare without breaking email or the website

**For the Claude Code session reading this:** follow this runbook to move a domain's DNS hosting from its current
provider (registrar, web host, GoDaddy, Route 53, ...) to Cloudflare, keeping email and the website working the
whole time. Only the DNS host changes: the domain stays registered where it is, and mail stays wherever it is. You
run the read-only `dig` checks, build the record list, compare old and new, and say what to click. The user does
everything in the old DNS host's panel, the registrar and the Cloudflare dashboard; give them those steps as a
checklist and wait for their confirmation. Plan for two sessions at least a day apart: TTLs and DNSSEC need time.

After the move, [dns-email-auth-m365.md](dns-email-auth-m365.md) sets up SPF, DKIM and DMARC on Cloudflare, and
[cf-contact-form-graph.md](../deploy/cf-contact-form-graph.md) can add a contact form.

## Architecture

```
                       BEFORE                                              AFTER
registrar ── NS ──▶ old DNS host (all records)        registrar ── NS ──▶ Cloudflare (same records, copied)
                         │                                                     │
          website ◀── A/CNAME      MX ──▶ mail          website ◀── A/CNAME (DNS only first)   MX ──▶ mail (unchanged)

Move order:  export records ─▶ lower TTLs ─▶ copy to Cloudflare ─▶ compare old vs new answers
             ─▶ DNSSEC off (remove DS) and wait ─▶ switch NS at registrar ─▶ verify ─▶ DNSSEC on via Cloudflare
Rollback:    put the old nameservers back at the registrar (the old zone is kept untouched until Step J)
```

## Rules (do not break)

1. **Get a complete copy of the old records before changing anything** (Step B), and keep it. Cloudflare's scan
   only guesses common names; it misses DKIM selectors, verification records, SRV records and custom subdomains.
   A missing record means silently lost mail or a dead service.
2. **Remove DNSSEC (the DS record at the registrar) and wait before changing nameservers.** Switching with the old
   DS record still published makes the whole domain fail to resolve for validating resolvers (`SERVFAIL`): no
   website and no incoming mail. Turn DNSSEC back on through Cloudflare only after the zone is **Active**.
3. **Mail and verification records are DNS only (grey cloud).** MX and TXT can't be proxied. Any A/AAAA/CNAME used
   for mail (`mail`, `autodiscover`, `smtp`, ...), for Microsoft 365 or other service sign-up, or for domain
   verification must be DNS only. Proxying them breaks mail clients and verifications.
4. **Move first, proxy later.** During the migration, set every record to DNS only so the new zone answers exactly
   like the old one and the comparison in Step F is meaningful. Turning on Cloudflare's proxy for the website is a
   separate, later step (Step K).
5. **Don't change record values during the move.** No "while we're at it" fixes to SPF, MX or the website; do
   those after, one at a time, so a problem has one cause.
6. **Don't delete the zone at the old DNS host or cancel that service** until Step J. It is the rollback.
7. **The user signs in to the registrar, old host and Cloudflare themselves.** Never ask for passwords, MFA codes,
   auth/EPP codes or API tokens in the chat. Nothing here needs a domain transfer; don't start one.

## Step 0: ask the user for these values

| Variable | Example | Notes |
| --- | --- | --- |
| `DOMAIN` | `example.com` | The apex domain, no `www` |
| `REGISTRAR` | Namecheap, GoDaddy, ... | Where the domain is registered (Step A checks) |
| `OLD_DNS_HOST` | same as registrar, or web host | Where the records are edited today |
| `EMAIL_PROVIDER` | Microsoft 365 | Who receives mail for the domain |
| `WEBSITE_HOST` | Netlify, Squarespace, own server | Where the site runs |
| `OTHER_SERVICES` | Teams, Intune, Zoom SSO, newsletter tool | Anything else that asked them to "add a DNS record" |
| Cloudflare account | the user's login | They need one; the Free plan is enough |
| Registrar extras | email forwarding, URL forwarding | Registrar-run forwarding stops when nameservers move (Step C) |

## Step A: find out where things are today (you do this)

All read-only:

```bash
whois "$DOMAIN" | grep -iE 'registrar:|name server|dnssec'   # registrar, current NS, DNSSEC flag
dig +short NS "$DOMAIN" @1.1.1.1                             # current DNS host
dig +short DS "$DOMAIN" @1.1.1.1                             # any output = DNSSEC is ON (Rule 2)
dig +short MX "$DOMAIN" @1.1.1.1                             # where mail goes
TLD_NS=$(dig +short NS "${DOMAIN#*.}" | head -1)             # a server for the TLD (.com, .net, ...)
dig NS "$DOMAIN" @"$TLD_NS" +norecurse +noall +authority      # NS as the TLD hands it out, with its TTL
dig DS "$DOMAIN" @"$TLD_NS" +norecurse +noall +answer         # DS record and its TTL (only if DNSSEC is on)
```

For a two-level suffix such as `.co.uk`, set `TLD_NS` from `dig +short NS co.uk` instead. `whois` output varies by
registry; if it's empty, ask the user where they pay for the domain.

Tell the user in plain words: who the registrar is, who hosts DNS now, whether DNSSEC is on, and the TLD's NS
TTL (the number after the name; often 86400–172800 s = 1–2 days). That TTL is how long some resolvers may keep using
the old nameservers after the switch, and also how long a rollback can take to reach everyone. Note the DS TTL too;
Step G waits that long.

## Step B: export every record from the old host (user does this; old DNS host's DNS / zone editor)

Give the user this checklist:

- [ ] Open the DNS settings for `<DOMAIN>` at `<OLD_DNS_HOST>` (it may be called DNS Management, Zone Editor,
      Advanced DNS or Manage DNS).
- [ ] If there is an **Export** / **Download zone file** button, use it and give Claude the file.
- [ ] Otherwise, take screenshots of **every** page of the record list (check for pagination and for separate tabs
      per record type), and give them to Claude.
- [ ] Note any **subdomains managed elsewhere** (NS records for a subdomain) and any **"email forwarding"**,
      **"URL forwarding" / "redirect"** or **"parking"** features turned on for the domain.

Then (you do this) turn the export into a clean list: name, type, value, priority (MX/SRV), TTL. Also take a live
snapshot from the old nameservers for the comparison in Step F. Save this as `dns-snapshot.sh` and run it with
`bash` (read-only), adding every extra name from the export as arguments:

```bash
#!/usr/bin/env bash
# Usage: bash dns-snapshot.sh <domain> <nameserver> [extra names...]   Read-only.
D=$1; NS=$2; shift 2
NAMES="@ www mail webmail smtp autodiscover selector1._domainkey selector2._domainkey _dmarc
       enterpriseregistration enterpriseenrollment lyncdiscover sip _sipfederationtls._tcp _sip._tls $*"
for n in $NAMES; do
  if [ "$n" = @ ]; then fq=$D; else fq=$n.$D; fi
  for t in A AAAA CNAME MX TXT SRV CAA NS; do
    dig +short +norecurse "$fq" "$t" @"$NS" | sort | sed "s|^|$n $t |"
  done
done
```

```bash
OLD_NS=$(dig +short NS "$DOMAIN" @1.1.1.1 | head -1)
bash dns-snapshot.sh "$DOMAIN" "$OLD_NS" <extra names from the export> > old.txt
```

Check the list for these in particular, and ask the user about anything you can't place:

| Look for | Why it matters |
| --- | --- |
| **MX** on `@` (and any subdomain) | Incoming mail. Copy priority and target exactly. |
| **TXT** on `@`: `v=spf1`, `MS=ms...`, `google-site-verification=...`, other `*-verification` | SPF and ownership proofs; losing one can unverify the domain at that service |
| **TXT** `_dmarc`, **CNAME/TXT** `*._domainkey` | DMARC and DKIM. Selectors have arbitrary names (`selector1`, `k1`, `s1`, `google`) and the scan misses them |
| **CNAME** `autodiscover`, `enterpriseregistration`, `enterpriseenrollment`, `lyncdiscover`, `sip` | Microsoft 365 (Outlook setup, Intune, Teams) |
| **SRV** `_sipfederationtls._tcp`, `_sip._tls`, others | Teams/Skype federation, VoIP, chat; the scan usually misses them |
| **CAA** on `@` | Limits which certificate authorities may issue; if present it must also allow Cloudflare's CAs if the site will be proxied |
| **ALIAS / ANAME / "flattened"** record on `@` | Not a standard type: becomes a **CNAME** on `@` in Cloudflare (Cloudflare flattens it) |
| **Wildcard** `*` records | The scan doesn't find them |
| **NS** for a subdomain | Delegations to another provider; recreate as NS records |

## Step C: lower TTLs at the old host (user does this; at least 24 h before Step H)

- [ ] At `<OLD_DNS_HOST>`, set the TTL of the MX, website (`@`, `www`) and other important records to **300**
      seconds (5 min) or the lowest allowed. Don't change any values (Rule 5).
- [ ] Note the **old** TTLs. Wait at least that long (often 1–24 h) before Step H, so caches pick up the short one.

This makes any per-record fix during and after the switch take effect in minutes. It can't shorten the TLD's NS TTL
from Step A; that one is out of everyone's control.

If Step B found registrar **email forwarding** or **URL forwarding**, plan replacements now: Cloudflare **Email
Routing** for forwarding and a **Redirect Rule** for URL forwarding. They can only be finished once the zone is
active, so tell the user to expect a few minutes' gap, or schedule the switch for a quiet time.

## Step D: add the domain to Cloudflare (user does this; Cloudflare dashboard → Domains → Onboard a domain)

- [ ] Enter `<DOMAIN>` (the apex, no `www`). Choose to have Cloudflare **scan for DNS records** (quick scan).
- [ ] Choose the **Free** plan unless they already decided otherwise.
- [ ] Don't change nameservers yet, even though the screen asks for it. Note the two assigned nameservers
      (`<name1>.ns.cloudflare.com`, `<name2>.ns.cloudflare.com`) and give them to Claude. They are also on the
      domain's **Overview** page later.

Alternative to the scan, if Step B produced a zone file: **DNS** → **Records** → **Import and Export** → import the
file, with **Proxy imported DNS records** **unticked** (Rule 4). Records in the file need fully qualified targets
ending in a dot (`mail.example.net.`), and `$INCLUDE` isn't supported. Delete any duplicates the scan already added.

Free-plan zones that stay **Pending** for more than 28 days are deleted automatically, so don't leave this step
long before Step H.

## Step E: make Cloudflare's records match the old ones (user does this, from your list; DNS → Records)

Compare the scanned records with the list from Step B and give the user one checklist of exact edits:

- [ ] **Add** every record from Step B that is missing (name, type, value, MX/SRV priority, weight, port).
- [ ] **Delete** any scanned record that wasn't in the old zone.
- [ ] **Fix** scanned records whose value differs. In particular, if the old `@` was an ALIAS/ANAME to a hosting
      platform (Netlify, Vercel, Squarespace, ...), the scan stores today's IPs as A records; replace them with
      a CNAME on `@` to the same target, as the platform's docs say, so IP changes still follow.
- [ ] Set **every** A, AAAA and CNAME record to **DNS only (grey cloud)** for now (Rules 3 and 4).
- [ ] Leave TTL on **Auto** (300 s for DNS-only records).
- [ ] Type names without the domain (`autodiscover`, not `autodiscover.<DOMAIN>`): Cloudflare adds it.

For Microsoft 365, the expected values are in the Microsoft 365 admin center → **Show all** → **Settings** →
**Domains** → `<DOMAIN>` → **DNS records**. Use them to double-check MX, autodiscover, SPF, DKIM and any Teams or
Intune records, but copy the old zone's values: Rule 5.

## Step F: compare old and new answers (you do this)

Cloudflare's assigned nameservers should already answer for the zone while it's pending. Run the same snapshot
against them and diff:

```bash
bash dns-snapshot.sh "$DOMAIN" "<name1>.ns.cloudflare.com" <same extra names> > new.txt
diff old.txt new.txt && echo "IDENTICAL"
```

Expected, harmless differences: the `@ NS` lines; SOA-related noise; TXT records split into different string chunks;
a CNAME at `@` shown as A records (flattening). Every other line that differs is a record to fix in Step E. Repeat
until only the harmless differences remain, then show the user the final diff. If Cloudflare's nameservers return
nothing at all (`REFUSED`), compare against the dashboard list by hand instead.

## Step G: turn off DNSSEC at the old setup (user does this; only if Step A found a DS record)

- [ ] At the **registrar**, find DNSSEC (sometimes under Advanced, Security or the DNS page) and **turn it off /
      delete the DS record(s)**. If DNSSEC is managed by the old DNS host, turn it off there too.
- [ ] Tell Claude when done.

Then (you do this): `dig DS "$DOMAIN" @"$TLD_NS" +norecurse +noall +answer` (from Step A) must return nothing,
which shows the registry has dropped it. Public resolvers may still have it cached, so after that, wait
for the old DS record's TTL (noted in Step A) to expire, commonly 24–48 hours. **Do not go on to Step H until it has expired** (Rule 2). This is usually
where the session ends for the day.

## Step H: switch the nameservers (user does this; at the registrar)

Pick a quiet time. Then give the user this checklist:

- [ ] At `<REGISTRAR>`, open the domain's **Nameservers** setting and switch from the default/host nameservers to
      **custom nameservers**.
- [ ] Remove all existing nameservers and enter exactly the two Cloudflare ones from Step D. Copy and paste them;
      a typo leaves the zone pending.
- [ ] Save, and confirm any email or code the registrar sends.
- [ ] In Cloudflare, on the domain's **Overview** page, use the button to re-check nameservers if one is shown.

If the domain was bought through a reseller or the website host, the change may need to be made there instead.

## Step I: verify (you do this, with the user)

```bash
dig +short NS "$DOMAIN" @1.1.1.1                                # Cloudflare names (may take hours)
dig NS "$DOMAIN" @"$TLD_NS" +norecurse +noall +authority        # TLD_NS from Step A; must list only Cloudflare
for r in 1.1.1.1 8.8.8.8; do
  dig +short MX "$DOMAIN" @$r
  dig +short TXT "$DOMAIN" @$r
  dig +short A "www.$DOMAIN" @$r
done
```

Then with the user:
1. Cloudflare shows the domain as **Active** (and sends an email). Allow up to 24 hours.
2. **Mail in:** send a message from an outside account (Gmail) to a user at `<DOMAIN>`; it arrives.
3. **Mail out:** reply from it; it arrives, and Gmail's **Show original** shows `spf=pass`.
4. **Website:** `https://<DOMAIN>` and `https://www.<DOMAIN>` load with a valid certificate, on phone data as well
   as Wi-Fi (different resolvers).
5. **Microsoft 365:** admin center → Settings → Domains → `<DOMAIN>` shows no DNS problems.
6. Each item in `OTHER_SERVICES` still works (sign-in, newsletter sending, etc.).
7. Recreate registrar email/URL forwarding with Email Routing / Redirect Rules if Step C found any.

Some resolvers keep the old nameservers for up to the TLD NS TTL from Step A. Both zones hold the same records, so
either answer is correct; that's why Rule 5 matters.

## Step J: turn DNSSEC back on, then clean up (user does this; after the zone is Active)

1. Cloudflare → the domain → **DNS** → **Settings** → **DNSSEC** → **Enable DNSSEC**. A dialog shows the DS record
   values (preferred algorithm 13, "ECDSA Curve P-256 with SHA-256"); the **DS record** button shows them again.
2. At the registrar, add the DS record with those values. (If the domain is on Cloudflare Registrar, this is
   automatic.) Tell Claude; you check `dig +short DS "$DOMAIN" @1.1.1.1` returns it and
   `dig +dnssec "$DOMAIN" SOA @1.1.1.1` shows the `ad` flag once it has propagated.
3. After about a week with no problems: raise the TTLs at the old host back, or simply leave them; then the user
   may delete the old zone or cancel the old DNS service (Rule 6). Until then, the rollback below still works.

## Step K: optional, turn on Cloudflare's proxy for the website (later, separately)

Only for records that serve the website (`@`, `www`, and any other web host names). Never for mail, `autodiscover`
or verification records (Rule 3).

1. First: Cloudflare → **SSL/TLS** → **Overview**. Use **Full (strict)** (or Automatic, if it picks Full (strict))
   when the origin has a valid certificate. Avoid **Flexible** when the origin already redirects HTTP to HTTPS: that
   combination causes an endless redirect loop.
2. If there are CAA records, they must allow Cloudflare's certificate authorities. Cloudflare adds the ones it needs
   automatically for Universal SSL; check with `dig +short CAA "$DOMAIN"`.
3. Switch one record to **Proxied**, test the site, then the next. Some hosts (Netlify, Vercel, Squarespace) say not
   to proxy their records, or to use their own settings when you do; follow the host's docs.

## Rollback

- **Before Step H:** nothing is live on Cloudflare. Just stop; delete the pending zone if wanted.
- **After Step H, something broken that one record fixes:** fix or add that record in Cloudflare. With the short
  TTLs from Step C it takes effect within minutes.
- **After Step H, widespread breakage:** the user puts the old nameservers (from Step A) back at the registrar.
  The old zone is untouched (Rule 6), so service returns as resolvers refresh, up to the TLD NS TTL. If DNSSEC was
  already re-enabled in Step J, **first remove Cloudflare's DS record at the registrar**, and keep DNSSEC switched
  on in Cloudflare until that DS record's TTL has expired; otherwise the domain goes to `SERVFAIL`.

## Done when

- [ ] `dig +short NS <DOMAIN> @1.1.1.1` and `@8.8.8.8` return only the two Cloudflare nameservers; dashboard says **Active**
- [ ] `diff old.txt new.txt` (Step F) showed only the expected harmless differences
- [ ] Mail in and out works; a test message shows `spf=pass`; Microsoft 365 admin center reports no DNS problems
- [ ] Website loads over HTTPS on `@` and `www`
- [ ] Every MX/TXT/mail/verification record is DNS only (grey cloud)
- [ ] DNSSEC: either off at both ends, or re-enabled with `dig +short DS <DOMAIN>` returning Cloudflare's DS record
- [ ] The user knows to keep the old DNS zone for a week, then can delete it
- [ ] Next: [dns-email-auth-m365.md](dns-email-auth-m365.md) suggested if SPF/DKIM/DMARC aren't complete

## Sources

All checked 2026-12-02.

- Cloudflare, Change your nameservers (full setup): https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/
- Cloudflare, DNS records quick scan: https://developers.cloudflare.com/dns/zone-setups/reference/dns-quick-scan/
- Cloudflare, Import and export records: https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/
- Cloudflare, Proxy status: https://developers.cloudflare.com/dns/proxy-status/
- Cloudflare, DNSSEC (enable, migrating, rollback): https://developers.cloudflare.com/dns/dnssec/
- Cloudflare, DNSSEC multi-signer migration (advanced alternative, not used here):
  https://developers.cloudflare.com/dns/dnssec/dnssec-active-migration/
- Cloudflare, Nameservers pending / troubleshooting (verify commands, 28-day deletion):
  https://developers.cloudflare.com/dns/zone-setups/troubleshooting/pending-nameservers/
- Cloudflare, CAA records: https://developers.cloudflare.com/ssl/edge-certificates/caa-records/
- Cloudflare, SSL/TLS encryption modes: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/
- Microsoft Learn, Connect your domain by adding DNS records (M365 MX, autodiscover, SRV, Intune records):
  https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-with-domains/create-dns-records-at-any-dns-hosting-provider
