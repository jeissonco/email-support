# Web Wizards facts (source: webwizards.com.au/email-help, 2026-12-16)

- Phone (Perth team): (08) 9350 9392
- Support email: solutions@webwizards.com.au
- Office: Unit 17/179 Sevenoaks St, Cannington WA 6107
- Outlook guide: https://www.webwizards.com.au/outlook-keeps-logging-me-out/
- Webmail: https://<customer-domain>/webmail (full email address + email password)

## Mail settings for mail hosted by Web Wizards
| | Server | Port | Security | Username | Auth |
|---|---|---|---|---|---|
| Incoming (IMAP) | mail.<customer-domain> | 993 | SSL/TLS | full email address | yes |
| Outgoing (SMTP) | mail.<customer-domain> | 465 | SSL/TLS | full email address | yes, same as incoming |

- Always recommend IMAP, never POP or Exchange.
- Recommended apps: classic Outlook, Thunderbird, Mac Mail, iPhone Mail, Gmail app on Android.
  The **new Outlook** app does not connect reliably to our hosted mail.
- "If we gave you different settings, use those."

## Customers on Microsoft 365 / Google Workspace / other providers
Their mailbox lives with that provider, but the domain and DNS are often managed by
Web Wizards. Problems there are usually missing or outdated DNS records
(MX, SPF, DKIM; M365 needs two DKIM records). Web Wizards changes DNS, never the agent.

## House rules
- We never send passwords by email.
- Too many wrong password attempts (often an old device with a saved password)
  temporarily block the customer's connection.
