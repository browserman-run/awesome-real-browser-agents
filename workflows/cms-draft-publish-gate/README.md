# CMS Draft / Publish Gate

Use a real browser agent to prepare CMS content, validate metadata, and queue publishing for human approval.

This workflow is for teams that want AI help inside a real logged-in CMS without giving the agent silent authority to publish, delete, change SEO settings, or modify production pages.

## Why this needs a real browser

Publishing workflows often cross messy browser-only surfaces:

- CMS editor pages,
- preview URLs,
- SEO plugins,
- media libraries,
- review comments,
- scheduled post settings,
- permissions that differ by logged-in user.

The risk is not only that the agent writes bad copy. The risk is that it changes a real page, breaks metadata, publishes too early, or loses the handoff trail.

BrowserMan lets an agent use a delegated real browser session while keeping cookies and credentials local to the browser.

## Default safety model

| Action type | Default policy |
|---|---|
| Open CMS draft/editor | allowed |
| Read page/post settings | allowed |
| Draft content changes | allowed |
| Upload/select media | approval recommended |
| Save draft | allowed if scoped |
| Change slug/canonical/SEO metadata | approval recommended |
| Schedule/publish/update live page | approval required |
| Delete/unpublish content | approval required |
| Change global CMS/settings/plugins | deny unless explicitly approved |

The useful pattern is:

> agent prepares and validates the draft, then asks before crossing the publish boundary.

## Workflow phases

1. **Scope** — define the CMS, target draft, allowed fields, and publish boundary.
2. **Collect** — inspect source doc, brief, SEO notes, assets, and current CMS state.
3. **Draft** — prepare content and metadata in the CMS editor.
4. **Validate** — check title, slug, canonical, tags/categories, links, alt text, preview, and obvious formatting issues.
5. **Gate** — queue publish/schedule/update-live for approval with source context.
6. **Receipt** — produce a review packet with preview URL, changed fields, evidence, approval route, and state left behind.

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
- [The browser-agent control plane: scope, audit, handoff, rollback](https://blog.browserman.run/blog/browser-agent-control-plane-scope-audit-handoff-rollback/)
