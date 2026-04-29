# Scopes, Gates, Receipts

Real-browser agents need more than a prompt that says “be careful.”

When an agent uses a logged-in browser, it is operating inside delegated authority. The browser session may contain cookies, customer records, admin panels, drafts, billing pages, CRM data, support inboxes, and internal tools.

This repo uses a simple safety model for practical workflows:

> scope before execution, gates during execution, receipts after execution.

## 1. Scope: what can the agent touch?

Scope defines the boundary of delegated access.

A good workflow should answer:

- Which browser session or profile is delegated?
- Which websites are allowed?
- Which tabs, queues, records, drafts, or pages are in scope?
- Is the agent read-only by default?
- Which supporting systems may it inspect?
- Which data types are forbidden?
- How does the user revoke access?

Example:

```yaml
allowed_sites:
  - helpdesk.example.com
  - orders.example.com
  - crm.example.com
read_only_by_default: true
max_items: 10
forbidden:
  - export_customer_data
  - edit_billing_method
  - delete_record
```

Scope is the answer to:

> What could the agent touch while it was running?

## 2. Gates: what requires approval?

Gates define the boundary between “agent may proceed” and “human must approve.”

Reading, summarizing, drafting, and collecting evidence can often run quickly. Risky actions should pause for approval.

Common approval boundaries:

- send a customer-facing message,
- publish or update a live page,
- refund, cancel, credit, or charge,
- export customer/prospect data,
- merge or delete a record,
- enroll someone in an outreach sequence,
- change permissions or ownership,
- update global settings.

Example:

```yaml
allowed_without_approval:
  - inspect_ticket
  - draft_reply
  - save_draft
approval_required:
  - send_reply
  - refund_order
  - publish_draft
  - update_crm_field
  - export_records
```

Gates are the answer to:

> What should the agent ask before doing?

## 3. Receipts: what happened?

A receipt is the handoff artifact after the run.

Do not settle for “I completed the task.” A useful receipt should let a tired human understand the run without replaying the whole browser session.

A good receipt includes:

- original task,
- session/sites used,
- records/tickets/drafts inspected,
- source URLs and evidence excerpts,
- changed or proposed fields,
- risky actions requested,
- approvals granted or still pending,
- skipped actions,
- warnings and uncertainty,
- browser/app state left behind,
- rollback or return route.

Example approval item:

```json
{
  "requested_action": "refund_order ORD-7781",
  "reason": "Customer requested cancellation before fulfillment.",
  "risk": "financial",
  "evidence_urls": [
    "https://orders.example.com/orders/ORD-7781",
    "https://docs.example.com/refund-policy"
  ],
  "return_route": "https://helpdesk.example.com/tickets/SUP-1042"
}
```

Receipts are the answer to:

> What did the agent actually touch, decide, skip, or leave behind?



## Capability metadata for tools and servers

When a workflow depends on an external tool, MCP server, browser script, or plugin, do not treat installation as trust. A README, star count, or package name is not a permission model.

Each tool should have inspectable capability metadata before it is used in a workflow:

```json
{
  "tool_id": "crm-update-tool",
  "description": "Reads CRM records and proposes field-level updates.",
  "can_touch": [
    "crm.example.com/contacts/*"
  ],
  "read_actions": [
    "read_contact",
    "read_company",
    "read_activity_history"
  ],
  "write_actions": [
    "propose_field_update",
    "add_internal_note"
  ],
  "approval_required": [
    "save_field_update",
    "merge_records",
    "export_records",
    "trigger_outreach"
  ],
  "forbidden": [
    "delete_record",
    "edit_billing_fields",
    "change_permissions"
  ],
  "receipt_fields": [
    "record_url",
    "field",
    "before",
    "after",
    "evidence_urls",
    "approval_id"
  ]
}
```

Capability metadata should be boring and explicit. It should answer:

- What accounts, sessions, sites, or records can this tool touch?
- Which actions are read-only?
- Which actions can write or mutate state?
- Which actions always require approval?
- Which actions are forbidden?
- What receipt does the tool leave behind?

For browser workflows, this is especially important because a single browser session may already contain broad logged-in authority. Install should imply inspectable delegation, not blind trust.

## Approval chains: source context and inherited scope

Some workflows involve more than one agent, tool, thread, or browser session. That makes approvals harder. A generic “Approve” button is not enough if the reviewer cannot tell where the request came from or where execution will return.

Every approval request should carry source context:

```json
{
  "source_thread_id": "support-triage-2026-04-29",
  "agent_id": "support-inbox-agent",
  "browser_session_id": "browser-session-abc",
  "requested_action": "refund_order ORD-7781",
  "return_route": "https://helpdesk.example.com/tickets/SUP-1042",
  "inherited_scope": [
    "helpdesk.example.com",
    "orders.example.com/orders/ORD-7781"
  ]
}
```

This prevents a common failure mode: one agent finishes first, drains another agent’s approval queue, and routes the approved action back into the wrong thread, browser session, or record.

Approval chains should make these questions visible:

- Which agent requested the action?
- Which task/thread/browser session did it come from?
- What scope did it inherit from previous steps?
- Is the requested action still inside that scope?
- Where should execution resume after approval or denial?
- What receipt should be updated afterward?

If scope changes across the chain, make the transition explicit. Permissions can accidentally shrink until the workflow breaks, or expand until the agent can touch more than intended. Both are operational bugs.

## Policy is preflight; receipt is postflight

Keep these separate.

- **Policy / scope / gates** define what the agent may do before execution.
- **Receipts** record what the agent actually did after execution.

If both live in one vague trace, you cannot tell whether a failure was caused by bad permissioning, bad execution, or bad observation.

## Workflow checklist

Before shipping a workflow example, answer these questions:

### Scope

- [ ] What browser/account/session is delegated?
- [ ] Which sites or surfaces are allowed?
- [ ] What is read-only by default?
- [ ] What is explicitly forbidden?
- [ ] Do external tools/scripts declare capability metadata?

### Gates

- [ ] Which actions are allowed without approval?
- [ ] Which actions require approval?
- [ ] Does every approval request include source context and a return route?
- [ ] If multiple agents/tools are involved, does the approval carry inherited scope?
- [ ] Can approval or denial resume in the correct thread, browser session, and record?
- [ ] Are financial, destructive, external-send, publish, export, and account-change actions gated?

### Receipts

- [ ] Does the receipt include source URLs/evidence?
- [ ] Does it record proposed or actual changes?
- [ ] Does it list approval requests and skipped risky actions?
- [ ] Does it describe browser/app state left behind?
- [ ] Does it include rollback or next-step guidance where possible?

## Related BrowserMan reading

- [Browser agents should be auditable, not undetectable](https://blog.browserman.run/blog/browser-agents-should-be-auditable-not-undetectable/)
