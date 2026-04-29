# Lead Research with a Real Browser

Use a real browser agent to research prospects across logged-in tools, public pages, CRM records, and internal notes — then hand a sourced lead brief to a human before any outreach happens.

This workflow is for founders, sales teams, growth operators, and agencies that want faster lead research without turning the agent into an unsupervised spam machine.

## Why this needs a real browser

Lead research often crosses surfaces that do not fit a clean API:

- LinkedIn or other professional profiles,
- company websites,
- funding/news pages,
- CRM records,
- internal notes,
- prior email threads,
- docs, spreadsheets, or dashboards.

A stateless browser or scraped HTML can miss logged-in context, account-specific views, saved lists, search filters, and private CRM notes. BrowserMan lets an agent use a delegated real browser session while keeping cookies and credentials local to the browser.

## Default safety model

| Action type | Default policy |
|---|---|
| Read approved lead/company pages | allowed |
| Read CRM records in scope | allowed |
| Collect public facts and URLs | allowed |
| Draft lead brief | allowed |
| Draft outreach copy | allowed |
| Edit CRM fields | approval recommended |
| Send email/DM/connect request | approval required |
| Export lead list | approval required |
| Purchase enrichment data | deny unless explicitly approved |
| Scrape sensitive/private personal data | deny |

The useful pattern is:

> agent researches and sources the lead, then hands off a reviewable brief before a human decides whether to contact them.

## Workflow phases

1. **Scope** — define target segment, allowed sources, CRM/list boundaries, and outreach restrictions.
2. **Collect** — inspect approved browser surfaces and save URLs/excerpts before drawing conclusions.
3. **Structure** — produce a lead brief with source-backed facts, confidence, and fit score.
4. **Draft** — optionally draft outreach, but do not send.
5. **Gate** — queue CRM edits, exports, and outreach for approval.
6. **Receipt** — produce a handoff packet with sources, decisions, skipped actions, and state left behind.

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
- [Build a Daily Brand Radar Agent with OpenClaw and BrowserMan](https://blog.browserman.run/blog/daily-brand-radar-agent-openclaw-browserman/)
