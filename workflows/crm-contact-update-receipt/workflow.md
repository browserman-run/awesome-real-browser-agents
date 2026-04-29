# Workflow: CRM Contact Update Receipt

## 0. Operator configuration

Before the agent opens the CRM, define:

- CRM URL or view,
- record type: contact, company, deal, account,
- maximum records to inspect,
- approved evidence sources,
- fields that can be proposed,
- fields/actions that require approval,
- forbidden fields/actions.

Example boundary:

```yaml
crm_view: "https://crm.example.com/views/stale-contacts"
max_records: 10
allowed_sites:
  - crm.example.com
  - linkedin.com
  - company websites
  - support.example.com
read_only_by_default: true
proposable_fields:
  - title
  - company
  - website
  - linkedin_url
  - lifecycle_stage
  - notes
approval_required:
  - update_field
  - add_internal_note
  - merge_records
  - assign_owner
  - trigger_sequence
  - export_records
forbidden:
  - delete_record
  - edit_billing_fields
  - change_permissions
  - mass_update
```

## 1. Open CRM view

Use the delegated browser session to open the scoped CRM view.

Capture:

- CRM view URL,
- timestamp,
- filters visible,
- record count,
- current user/account context if visible.

## 2. Inspect each record

For each scoped record:

1. Open the record.
2. Record CRM ID and URL.
3. Read existing values for allowed fields.
4. Open approved supporting sources only.
5. Record source URLs and excerpts.
6. Do not save edits unless explicitly approved.

## 3. Propose field-level changes

Each proposed change should include:

- field name,
- current value,
- proposed value,
- reason,
- evidence URL/excerpt,
- confidence,
- risk.

Do not propose unsupported guesses. If evidence is weak, mark `needs_human`.

## 4. Gate risky actions

Queue approval for:

- field updates,
- owner assignment,
- notes that affect customer context,
- record merge/delete,
- sequence enrollment,
- list export,
- bulk update.

Approval requests should route back to the exact CRM record and source task/thread.

## 5. Produce receipt

At the end, produce a receipt matching [`receipt.schema.json`](receipt.schema.json).

The receipt should make the CRM hygiene work reviewable without requiring the human to replay the full browser session.
