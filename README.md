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

## Status

Design phase. Open decisions:

| Decision | Options | Recommendation |
|---|---|---|
| Customer channel | support@ mailbox, website chat, both | Start with the support@ mailbox |
| Email hosting platform | cPanel/WHM, Google Workspace, Microsoft 365 | TBD |
| Reply mode | Autonomous, draft + human approval | Draft + approval for the first weeks |

## Layout

- `docs/architecture.md` — how the pieces fit together
- `docs/discord-reports.md` — format of team reports and escalation rules
- `prompts/system-prompt.md` — the agent's system prompt
- `knowledge-base/` — troubleshooting playbooks the agent follows
