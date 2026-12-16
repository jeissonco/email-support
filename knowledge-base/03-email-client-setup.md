# Setting up email on a device

**Symptoms:** "How do I add my email to Outlook/iPhone/Android", "keeps asking for password".

## Settings (cPanel hosting — fill in real hostnames)
| | Server | Port | Security |
|---|---|---|---|
| IMAP (incoming) | mail.<domain> or server hostname | 993 | SSL/TLS |
| POP3 | same | 995 | SSL/TLS |
| SMTP (outgoing) | same | 465 (SSL) or 587 (STARTTLS) | Auth required |
Username = full email address.

- Recommend **IMAP**, not POP3, when they use more than one device.
- Google Workspace / M365: just sign in with the account in the app (OAuth);
  no manual server settings.

## Common issues
- Certificate warning → using `mail.domain` instead of server hostname with a valid cert.
- Can receive but not send → SMTP auth not ticked, or ISP blocking port 25.
- Repeated password prompts → password changed, or M365 needs modern auth/app password.
