# Triage flow (mirrors the email-help page)

Ask one question at a time. Skip questions the customer already answered.

## Q1: What's happening?
| Customer says | Go to |
|---|---|
| Can't get into my email / keeps asking for password | Webmail test |
| Can't send (receiving is fine) | R-SEND |
| Some emails don't arrive / slow | Q-JUNK |
| My emails land in people's junk | R-SPAMREC |
| Add email to phone/computer | Q-SETUP |
| Email is with M365/Google/other and stopped working | R-DNS |
| Something else | R-OTHER |

## Q-JUNK: Checked Junk/Spam (in webmail too)?
Found them → R-JUNK · Not there → Q-DEVICES

## Q-DEVICES: Do missing emails show on another device?
Yes, one device only → R-POP · Missing everywhere → Q-SIGNIN

## Q-SIGNIN: Can you sign in normally?
Yes → R-QUOTA · No → Webmail test

## Webmail test
Ask them to open https://<their-domain>/webmail and sign in with full email address
and email password. Could they sign in?
Yes → Q-CHANGE · Password rejected → R-PASSWORD · Page didn't load → R-NOLOAD

## Q-CHANGE: Did this start after something changed?
New PC or new Outlook app (or not sure) → R-NEWOUTLOOK · New phone/tablet → R-PHONE ·
Changed password → R-PWCHANGE · Nothing changed → R-APP

## Q-SETUP: Which device?
iPhone/iPad → R-IPHONE · Android → R-ANDROID · Computer → R-COMPUTER

## Agent extra: diagnostics before answering
Before R-DNS, R-SPAMREC, R-NOLOAD, R-QUOTA and R-SEND, check MX/SPF/DKIM/DMARC,
blacklists and (when available) quota and mail logs. See `diagnostics/`.
