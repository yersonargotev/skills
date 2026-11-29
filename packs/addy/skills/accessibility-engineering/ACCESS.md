---
name: accessibility-engineering
description: Audits existing interfaces for WCAG 2.2 AA conformance and remediates the violations found. Use when auditing a page or component for accessibility, running axe-core or pa11y, triaging a11y violations, or checking screen reader and contrast issues before shipping.
---

## On-demand context

Use the initiating retrieval result's explicit `surface` and `snapshot_id` for
this procedure and every nested request. The skills below link prepared Addy
Catalog Resources; they do not require native Skill-tool registration or an
installed sibling copy. For a fresh nested descriptor, use:

```sh
packy get skill addy:<skill> --surface <initiating-surface> --snapshot <initiating-snapshot-id> --json
```

Keep that host and snapshot even if catalog selection changes. If retained
content is unavailable, stop and restore that exact revision rather than use a
newer snapshot or another Pack's same-name skill. Obtaining instructions does
not execute the procedure or satisfy its runtime or human prerequisites.

Read and follow the [source procedure](SKILL.md). Where Phase 1 or See Also
routes component construction to `../frontend-ui-engineering/SKILL.md` (the
`frontend-ui-engineering` skill), read the matching prepared entry below. The
See Also accessibility auditor persona is a native role that is not prepared on
demand; the audit does not need it. Resolve the audit script relative to this
prepared directory, and audit and remediate the user's target application.

- `../frontend-ui-engineering/SKILL.md` (`frontend-ui-engineering`): [addy:frontend-ui-engineering]({{packy.access:addy:frontend-ui-engineering}})
