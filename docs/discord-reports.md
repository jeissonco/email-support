# Discord reports

The agent reports to the team like a colleague would, in plain language, via a
Discord webhook. One thread per case; each new message from the customer adds an update.

## Style (as requested by Neville)

```
Hi Jeisson and Neville,

Jane Smith (acme.com.au) can't get into her email on her new laptop.
I asked her to try webmail and she said it works, and that she's using the new Outlook app.
Right now I'm walking her through setting up classic Outlook with IMAP (R-NEWOUTLOOK).
If I need anything from you I'll let you know.

Case #1042 · Channel: web chat · Platform: WW hosting · Priority: 🟢 P3 · Turn 2 of 3
```

When a human is needed:

```
Hi Jeisson and Neville, I need you on this one 🙋

Tom at bakery.com.au says his emails go to his clients' junk folders.
I checked: SPF ✅, DKIM ❌ (no record), DMARC ❌ (missing). Domain DNS is with us.
I told Tom we'll check and fix the records and get back to him within business hours.
Could one of you add DKIM and a DMARC record? Suggested: v=DMARC1; p=none; rua=mailto:...

Case #1043 · Channel: email · Platform: Microsoft 365 · Priority: 🟠 P2
```

## Priority

| Priority | When | Mention |
|---|---|---|
| 🔴 P1 | Mail down for a whole domain, our server IP blacklisted, suspected compromise/spam outbreak | @here |
| 🟠 P2 | Needs the team (see "Team" in `knowledge-base/02-resolutions.md`) | Jeisson and Neville |
| 🟢 P3 | Agent is handling it | none, just FYI |

## Hand-off rule
The agent handles up to **3 replies** on its own. If the case isn't solved by then,
it tells the customer a team member will take over and posts a P2 report.

## Incident detection
3+ cases in 30 minutes with the same server, error or symptom → P1 incident alert
listing the affected customers.
