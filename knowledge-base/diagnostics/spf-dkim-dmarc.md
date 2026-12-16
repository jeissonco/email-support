# Outbound mail going to spam / rejected

**Symptoms:** "My emails go to junk", "Gmail rejects my emails", bounces mentioning SPF/DKIM/DMARC.

## Diagnose
1. **SPF** — `dns_lookup(domain, TXT)`: exactly one `v=spf1` record, includes the
   sending service (our server, `include:_spf.google.com`, `include:spf.protection.outlook.com`,
   plus any newsletter/CRM tools). Max 10 DNS lookups. Two SPF records = fail.
2. **DKIM** — look up the selector (`default._domainkey` cPanel, `google._domainkey`,
   `selector1._domainkey` M365). Must exist and be enabled in the platform.
3. **DMARC** — `_dmarc.domain` TXT. Missing = Gmail/Yahoo bulk-sender problems.
   Recommend starting with `v=DMARC1; p=none; rua=mailto:...`.
4. **Blacklists** — `blacklist_check` on the sending IP and domain. Our server IP listed → P1.
5. **Content** — lots of links, URL shorteners, image-only emails, attachments.

## Customer-fixable vs team
- Customer manages own DNS (e.g. at their registrar): give the exact record to add.
- We manage DNS / server IP listed / compromised account suspected → escalate.

## Compromise red flags (P1)
Hundreds of sent emails, customer didn't send them, bounces in other languages → assume
compromised account: escalate immediately, advise password change via official process.
