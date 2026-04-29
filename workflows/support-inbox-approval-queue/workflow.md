# Workflow: Support Inbox Approval Queue

## 0. Operator configuration

Before the agent opens the inbox, define:

- inbox URL or helpdesk queue,
- allowed ticket labels/statuses,
- maximum tickets to inspect,
- allowed supporting systems,
- actions that are read-only,
- actions that require approval,
- actions that are forbidden.

Example boundary:

```yaml
inbox: "Support > Unassigned > last 24h"
max_tickets: 10
allowed_sites:
  - helpdesk.example.com
  - crm.example.com
  - orders.example.com
read_only_by_default: true
approval_required:
  - send_reply
  - refund_order
  - cancel_subscription
  - change_plan
  - export_customer_data
forbidden:
  - delete_customer
  - change_billing_method
  - bulk_export
```

## 1. Open queue

Use the delegated browser session to open the support queue. Do not ask for passwords or cookies in chat.

Capture:

- queue URL,
- timestamp,
- visible filters,
- ticket count,
- any warnings about stale/session state.

## 2. Inspect tickets one by one

For each ticket:

1. Open the ticket.
2. Record ticket ID and URL.
3. Read the latest customer message.
4. Identify customer/account/order references.
5. Open only approved supporting pages.
6. Record evidence URLs and excerpts.
7. Do not change state unless explicitly allowed.

## 3. Classify

Classify each ticket:

- `billing`
- `refund_request`
- `bug_report`
- `login_issue`
- `how_to`
- `sales_question`
- `angry_customer`
- `needs_human`
- `unknown`

Also assign:

- urgency: `low | medium | high | urgent`
- confidence: `low | medium | high`
- proposed action: `draft_reply | internal_note | escalate | request_approval | skip`

## 4. Draft response

Draft a customer-facing response when safe.

Rules:

- Be factual and concise.
- Do not promise refunds, credits, timelines, discounts, or legal/financial terms unless evidence and policy allow it.
- If uncertain, draft an internal note instead.
- Include evidence references in the receipt, not necessarily in the customer reply.

## 5. Gate risky actions

Any customer-visible, financial, destructive, or account-changing action must be queued for approval.

Approval request should include:

- exact action requested,
- reason,
- evidence,
- expected customer impact,
- rollback/undo path if available.

## 6. Produce receipt

At the end, produce a receipt matching [`receipt.schema.json`](receipt.schema.json).

The receipt is the handoff artifact. It should let a tired human reviewer understand what happened without replaying the entire browser session.
