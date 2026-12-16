# Resolutions

Agent = the agent guides the customer, report P3.
Team = tell the customer the team will follow up, report P2 (P1 if a whole domain
is down, our server is blacklisted, or an account looks compromised).

| Id | Cause | Who | What to tell the customer |
|---|---|---|---|
| R-NEWOUTLOOK | New Outlook app doesn't connect reliably to our mail | Agent | Mailbox and password are fine. Use classic Outlook or Thunderbird. Link the Outlook guide. |
| R-APP | Email app misconfigured | Agent | Update saved password on every device; remove and re-add the account with full email address. |
| R-PASSWORD | Password wrong or connection blocked | Team | We'll check the mailbox and help reset it. Never send passwords by email. |
| R-NOLOAD | Webmail doesn't load | Agent checks address; if right → Team | Possible domain/hosting issue. Run DNS and domain-expiry checks first. |
| R-QUOTA | Mailbox full | Team (capacity) | Meanwhile: delete big attachments, empty Trash and Sent. |
| R-IPHONE | Set up iPhone | Agent | Settings > Apps > Mail > Mail Accounts > Add Account > Other > Add Mail Account; IMAP; settings table; SSL on. |
| R-ANDROID | Set up Android | Agent | Gmail app > profile > Add another account > Other > Manual setup > Personal (IMAP); keep Require sign-in on. |
| R-COMPUTER | Set up computer | Agent | Classic Outlook/Thunderbird/Mac Mail, IMAP, "outgoing server requires authentication", remember password. |
| R-DNS | M365/Google mail with our DNS, record missing | Team | Ask their IT/provider for required records and send them to us. Offer the message below. |
| R-SEND | SMTP settings | Agent; if not settings → Team | Turn on outgoing auth, full email as username, keep and forward any bounce-back. |
| R-SPAMREC | SPF/DKIM/DMARC missing or wrong | Team | We'll check the records. Ask if they use Mailchimp or similar. |
| R-JUNK | Emails in junk | Agent | Mark "Not junk", add sender to contacts. Frequent → team checks spam filter. |
| R-POP | A device uses POP | Agent guides; switch → Team | Don't remove the POP account until emails are backed up; re-add as IMAP. |
| R-PHONE | New device needs settings | Agent | IMAP, full email address, update/remove the account on the old device. |
| R-PWCHANGE | Old password saved on devices | Agent; still blocked → Team | Update password everywhere, remove account from unused devices. |
| R-OTHER | Unknown | Team | Collect what's happening and on which device. |

## Message customers can send their IT provider (R-DNS)
> Hi, our email has stopped working properly. Our domain and DNS are managed by
> Web Wizards. Could you please send us the DNS records our email needs (MX, SPF and
> DKIM, including both DKIM records if we're on Microsoft 365), so Web Wizards can
> check and add them? Thanks
