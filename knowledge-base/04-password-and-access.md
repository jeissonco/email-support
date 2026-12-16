# Password and account access

- **Never** ask for or accept the customer's current password in a message.
- Send them to the official reset path (webmail "forgot password", cPanel, Google/M365 admin).
- If they can't access the admin/panel, verify identity (sender address matches the
  account's contact email on file) before giving account details. Doubt → P2 escalation.
- Locked out after many failed attempts → often a brute-force block (cPHulk/CSF);
  needs team to unblock IP → P2.
