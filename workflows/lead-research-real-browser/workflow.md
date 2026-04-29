# Workflow: Lead Research with a Real Browser

## 0. Operator configuration

Before the agent starts, define:

- target segment,
- input list or search query,
- allowed public sources,
- allowed logged-in tools,
- maximum leads to inspect,
- disallowed data types,
- actions that require approval.

Example boundary:

```yaml
target_segment: "B2B SaaS founders hiring support or growth operators"
max_leads: 10
allowed_sites:
  - linkedin.com
  - company websites
  - crm.example.com
  - news.google.com
  - docs.example.com
read_only_by_default: true
approval_required:
  - send_email
  - send_dm
  - connect_request
  - edit_crm
  - export_lead_list
forbidden:
  - scrape_private_personal_data
  - guess_private_emails
  - purchase_enrichment_data
  - mass_outreach
```

## 1. Start with the input list

Input can be:

- a CRM view,
- a LinkedIn/search result page,
- a list of companies,
- a CSV/spreadsheet,
- a market category.

Capture:

- input URL or source,
- timestamp,
- filters/search terms,
- total candidates visible,
- run limit.

## 2. Inspect each lead/company

For each candidate:

1. Open approved sources only.
2. Record the canonical company/person URL.
3. Collect facts with excerpts and source URLs.
4. Check CRM/internal notes if allowed.
5. Do not send messages, connect, enrich, export, or edit records without approval.

## 3. Build a sourced lead brief

Each lead brief should include:

- person/company,
- role and relevance,
- company size/stage if available,
- current trigger/event,
- likely pain or use case,
- evidence URLs,
- confidence level,
- suggested next action.

## 4. Draft outreach only as a draft

If asked, draft outreach copy, but do not send.

Rules:

- Use only sourced facts.
- Avoid fake familiarity.
- Do not imply prior relationship if none exists.
- Mark uncertain claims clearly.
- Keep drafts short and human-reviewable.

## 5. Gate risky actions

Queue approval for:

- sending email/DM,
- connection requests,
- CRM edits,
- exports,
- enrichment purchases,
- any bulk action.

Approval request should include exact text/action, recipient/profile URL, evidence, and risk.

## 6. Produce receipt

At the end, produce a receipt matching [`receipt.schema.json`](receipt.schema.json).

The receipt should let a human decide what to do next without trusting the agent’s memory.
