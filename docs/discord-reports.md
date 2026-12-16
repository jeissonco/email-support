# Discord reports

Sent via a Discord webhook as an embed. One message per case, updated as the
case progresses.

## Case summary (`#email-support`)

```
📧 Case #1042 — mail not arriving
Customer: Jane Smith (acme.com.au) · Plan: Business Hosting · Server: s3
Symptom: External senders get bounces since this morning
Checked: MX ✅ · SPF ✅ · DKIM ✅ · DMARC ⚠️ p=none · Blacklist ❌ s3 IP on Spamhaus
Replied: Explained we're investigating, gave ETA of 2h
Status: 🔴 Escalated — needs human (server IP delisting)
```

## Priority

| Priority | When | Where |
|---|---|---|
| 🔴 P1 | Mail down for a whole domain, server IP blacklisted, suspected compromise/spam outbreak | `#escalations` + @here |
| 🟠 P2 | Needs server/panel access, billing, account ownership doubt | `#escalations` |
| 🟢 P3 | Solved by the agent (client setup, password reset link, quota) | `#email-support` only |

## Incident detection

If 3+ cases in 30 minutes share the same server, error code or symptom, post
an incident alert in `#incidents` listing the affected customers.
