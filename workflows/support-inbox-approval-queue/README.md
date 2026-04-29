# Support Inbox Approval Queue

Use a real browser agent to triage a support inbox, draft replies, collect evidence, and queue risky actions for human approval.

This workflow is for teams that want help with support operations without giving an AI agent silent authority to send messages, issue refunds, change customer records, or close tickets.

## Why this needs a real browser

Support work rarely lives in one clean API. A useful operator may need to inspect:

- the support inbox or helpdesk,
- the customer profile,
- order/payment pages,
- shipping status,
- CRM notes,
- internal docs,
- prior conversations.

Those surfaces often require existing login state, MFA, cookies, tabs, and messy UI context. BrowserMan lets the agent use a delegated real browser session without exporting cookies into the agent runtime.

## Default safety model

| Action type | Default policy |
|---|---|
| Read support tickets | allowed |
| Open customer/order pages | allowed if in scope |
| Draft replies | allowed |
| Add private notes | approval recommended |
| Send customer-facing messages | approval required |
| Refund, cancel, delete, comp, credit | approval required |
| Change customer profile or subscription | approval required |
| Export customer data | deny unless explicitly approved |

The useful pattern is not “agent handles support alone.” The useful pattern is:

> agent gathers context, drafts the response, explains the evidence, and asks before crossing irreversible or customer-visible boundaries.

## Workflow phases

1. **Scope** — define the inbox, ticket labels, time window, and action boundaries.
2. **Collect** — open each ticket and inspect only approved supporting systems.
3. **Classify** — assign category, urgency, confidence, and required action.
4. **Draft** — write a reply or internal note.
5. **Gate** — separate safe drafts from risky actions requiring approval.
6. **Receipt** — produce a review packet with URLs, evidence, decisions, and next steps.

## Files

- [`prompt.md`](prompt.md) — copy-paste operator prompt.
- [`workflow.md`](workflow.md) — step-by-step operating loop.
- [`receipt.schema.json`](receipt.schema.json) — structured receipt schema.
- [`sample-receipt.json`](sample-receipt.json) — example review packet.

## BrowserMan setup

```bash
npm install -g browserman-cli
browserman setup
browserman doctor
browserman browser ping --json
```

Then run your agent with BrowserMan MCP/API/CLI access and provide the prompt in this folder.

## Related BrowserMan reading

- [Browser agents should be auditable, not undetectable](https://blog.browserman.run/blog/browser-agents-should-be-auditable-not-undetectable/)
- [What happens when your company inbox gets an AI operator?](https://blog.browserman.run/blog/company-inbox-ai-operator/)
