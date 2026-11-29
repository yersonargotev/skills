---
name: spec-driven-development
description: Creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet. Use when drafting a PRD or requirements document with objectives and scope, or when requirements are unclear, ambiguous, or only exist as a vague idea. Use when a single requirement spans several independently testable capabilities and needs decomposing into a capability map of modules before specifying. Use when evolving a shipped spec — scoping a V1, deferring ideas to a V2 backlog, or writing a follow-up spec for a change to an existing feature.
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

Read and follow the [source procedure](SKILL.md). Where a phase says to follow
a skill by name or by its upstream path `skills/<skill>/SKILL.md`, read the
matching prepared entry below. The phase gates stay: stop after the spec until
the human approves it, and plan only in a later turn. Resolve `SPEC.md`,
`tasks/plan.md`, the task list and other project paths against the user's
target project, never against the prepared Catalog resources.

- `skills/context-engineering/SKILL.md` (`context-engineering`): [addy:context-engineering]({{packy.access:addy:context-engineering}})
- `skills/incremental-implementation/SKILL.md` (`incremental-implementation`): [addy:incremental-implementation]({{packy.access:addy:incremental-implementation}})
- `planning-and-task-breakdown`: [addy:planning-and-task-breakdown]({{packy.access:addy:planning-and-task-breakdown}})
- `skills/test-driven-development/SKILL.md` (`test-driven-development`): [addy:test-driven-development]({{packy.access:addy:test-driven-development}})
