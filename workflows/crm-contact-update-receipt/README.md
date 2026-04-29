# CRM Contact Update Receipt

Use a real browser agent to inspect CRM records, propose updates, and hand back a reviewable receipt before changing customer or prospect data.

This workflow is for teams that want help with CRM hygiene without giving an AI agent silent authority to overwrite records, merge contacts, export lists, or trigger outreach.

## Why this needs a real browser

CRM work often depends on logged-in, account-specific context:

- contact and company records,
- activity history,
- support or sales notes,
- pipeline fields,
- enrichment panels,
- internal docs,
- duplicate detection UI,
- permissions that vary by user.

BrowserMan lets an agent use a delegated real browser session while cookies and credentials stay local to the browser.

## Default safety model

| Action type | Default policy |
|---|---|
| Read scoped CRM records | allowed |
| Compare fields against approved sources | allowed |
| Draft proposed updates | allowed |
| Add low-risk internal note | approval recommended |
| Edit contact/company fields | approval required |
| Merge/delete records | approval required |
| Trigger sequence/outreach/task assignment | approval required |
| Export lists or customer data | approval required |
| Change permissions, owners, billing fields | deny unless explicitly approved |

The useful pattern is:

> agent checks the CRM, proposes precise field changes with evidence, and lets a human approve before the record changes.

## Workflow phases

1. **Scope** — define CRM view, max records, allowed source systems, and forbidden fields.
2. **Inspect** — open each record and compare against approved evidence.
3. **Propose** — produce field-level update proposals with before/after values.
4. **Gate** — queue edits, merges, exports, and outreach triggers for approval.
5. **Receipt** — hand back a review packet showing evidence, proposed changes, approval route, and state left behind.

## Files

- [`prompt.md`](prompt.md) — copy-paste operator prompt.
- [`workflow.md`](workflow.md) — step-by-step operating loop.
- [`receipt.schema.json`](receipt.schema.json) — structured receipt schema.
- [`sample-receipt.json`](sample-receipt.json) — example handoff packet.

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
- [Support Inbox Approval Queue](../support-inbox-approval-queue/)
- [Lead Research with a Real Browser](../lead-research-real-browser/)
