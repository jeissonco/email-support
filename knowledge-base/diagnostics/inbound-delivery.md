# Mail not arriving (inbound)

**Symptoms:** "I'm not receiving emails", senders get bounces, specific senders missing.

## Diagnose
1. Ask: since when? all senders or one? any bounce message the sender received?
2. `dns_lookup(domain, MX)` — MX must point to the right host for the customer's
   platform (our cPanel server, Google `smtp.google.com`, M365 `*.mail.protection.outlook.com`).
   Domain recently moved/renewed? Check nameservers and domain expiry.
3. Mailbox full? (`customer_lookup` quota). Full mailboxes bounce with `552` / "over quota".
4. Check spam/junk folder and any filters or forwarders the customer set up.
5. One sender only → likely the sender's side or our spam filter rejecting them;
   check `mail_log_search`.

## Bounce codes
| Code | Meaning | Action |
|---|---|---|
| 550 5.1.1 | Mailbox doesn't exist | Check spelling / that mailbox exists |
| 552 / 5.2.2 | Mailbox full | Customer frees space or upgrades → P3 |
| 554 / 5.7.1 | Rejected as spam/policy | Check logs, escalate P2 |
| 4xx | Temporary | Usually resolves; if > 4 h, escalate |

## Escalate when
- MX is correct but mail still isn't reaching the server → P1 if whole domain.
- DNS records need changing and we manage the DNS → P2.
