# Workflow: CMS Draft / Publish Gate

## 0. Operator configuration

Before the agent opens the CMS, define:

- CMS URL,
- target draft/page/post,
- source document or brief,
- allowed fields to edit,
- metadata that must be checked,
- action boundary for publish/update/delete.

Example boundary:

```yaml
cms: "WordPress / Webflow / Ghost / custom CMS"
target: "draft only"
allowed_sites:
  - cms.example.com
  - docs.example.com
  - assets.example.com
read_only_by_default: false
allowed_without_approval:
  - edit_draft_body
  - edit_draft_title
  - save_draft
approval_required:
  - publish
  - schedule
  - update_live_page
  - change_slug
  - change_canonical
  - upload_media
  - delete_or_unpublish
forbidden:
  - change_global_settings
  - install_plugins
  - edit_user_permissions
```

## 1. Open source and target draft

Use the delegated browser session to open the source brief/doc and CMS draft.

Capture:

- source URL,
- CMS editor URL,
- current draft/live status,
- current title/slug/canonical if visible,
- current categories/tags/status.

## 2. Prepare draft changes

The agent may prepare draft changes inside scoped fields.

Rules:

- Preserve the source intent.
- Do not invent claims, links, citations, or customer quotes.
- Do not remove existing legal/compliance notes.
- Keep a changed-fields list.

## 3. Validate metadata and preview

Check:

- title,
- slug,
- canonical URL,
- meta description,
- tags/categories,
- cover/hero image,
- image alt text,
- internal/external links,
- preview URL,
- obvious formatting issues.

Record warnings rather than silently fixing high-risk metadata.

## 4. Gate publish boundary

Publishing, scheduling, updating a live page, deleting, or unpublishing requires approval.

Approval request should include:

- exact action requested,
- source thread/task ID if available,
- CMS editor URL,
- preview URL,
- changed fields,
- validation warnings,
- rollback/undo path.

Approval queues should carry source context so the action returns to the correct CMS draft/session.

Suggested approval metadata:

```json
{
  "source_thread_id": "task-123",
  "agent_id": "cms-draft-agent",
  "browser_session_id": "browser-session-abc",
  "requested_action": "publish_draft",
  "return_route": "cms.example.com/editor/post-456"
}
```

## 5. Produce receipt

At the end, produce a receipt matching [`receipt.schema.json`](receipt.schema.json).

The receipt should let a human reviewer understand what changed and decide whether to publish without replaying the browser session.
