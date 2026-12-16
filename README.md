# Web Wizards — Email Support Agent

A Claude-powered first line of support for Web Wizards customers with email problems.

The agent works on two sides:

1. **Customer side** — receives a customer's message, diagnoses the problem
   (DNS, MX, SPF/DKIM/DMARC, blacklists, client settings, mailbox limits) and
   replies with clear steps. Anything that needs server access or is serious
   is escalated to a human.
2. **Team side (Discord)** — posts a ticket-style summary of every case to a
   Discord channel, flags escalations with a priority, and raises an incident
   alert when it sees the same failure across several customers.

## Decisions (2026-12-16)

| Decision | Choice |
|---|---|
| Customer channel | Both: support mailbox and website chat |
| Email platforms | All three: Web Wizards hosting (cPanel-style), Microsoft 365, Google Workspace |
| Reply mode | Agent replies on its own for up to 3 turns, reporting each step to Discord. **Testing phase:** every reply is a draft that Neville approves. |
| Knowledge source | The flow on https://www.webwizards.com.au/email-help/ |

## Layout

- `docs/architecture.md` — how the pieces fit together
- `docs/discord-reports.md` — format of team reports and escalation rules
- `prompts/system-prompt.md` — the agent's system prompt
- `knowledge-base/00-web-wizards-facts.md` — contacts, mail settings, house rules
- `knowledge-base/01-triage-flow.md` — question flow (same as the email-help page)
- `knowledge-base/02-resolutions.md` — every outcome, who solves it, what to say
- `knowledge-base/diagnostics/` — DNS, bounce codes, SPF/DKIM/DMARC checks
