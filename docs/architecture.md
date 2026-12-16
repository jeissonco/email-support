# Architecture

```
Customer ──(email / chat)──► Intake ──► Claude agent ──► Reply to customer
                                          │   ▲            (draft or send)
                                          │   │
                                 diagnostic tools
                                 (DNS, blacklist, mail-tester,
                                  hosting panel read-only)
                                          │
                                          ▼
                                    Discord webhook
                              #email-support  (every case)
                              #escalations    (needs a human)
                              #incidents      (pattern across customers)
```

## Components

1. **Intake** — polls the support mailbox (Gmail API / IMAP) or receives
   website-chat messages. Each conversation becomes a case with an id.
2. **Agent** — Claude (Messages API with tool use). Loads the system prompt
   and the relevant knowledge-base playbook, then calls tools.
3. **Diagnostic tools** (read-only, safe to run without approval):
   - `dns_lookup(domain, type)` — MX, TXT (SPF/DMARC), DKIM selector, A, PTR
   - `blacklist_check(ip_or_domain)` — Spamhaus, Barracuda, SpamCop, etc.
   - `smtp_check(host, port)` — can we connect / is TLS offered
   - `customer_lookup(email_or_domain)` — which plan/server the customer is on
   - `mail_log_search(address, since)` — delivery logs (needs hosting access)
4. **Actions** (require approval at first):
   - `reply_to_customer(case_id, body)` — draft first, send once approved
   - `report_to_discord(channel, payload)` — always allowed
5. **Case store** — small database (SQLite/Postgres) holding case history so
   the agent remembers previous contacts and can detect patterns.

## Safety rules

- The agent never changes DNS, passwords or server settings itself.
- It never asks the customer for their password.
- It verifies the sender is the domain owner/authorised contact before
  sharing account details.
- Customer replies are drafts until Web Wizards approves autonomous sending.
