---
name: incremental-implementation
description: Delivers changes incrementally in thin, verifiable slices. Use when implementing any feature or change that touches more than one file, or when picking up the next task from a plan. Use when rolling a change out behind a feature flag, when you're about to write a large amount of code at once, or when a task feels too big to land in one step.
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

Read and follow the [source procedure](SKILL.md). Where it defers per-increment
verification to the test-driven-development skill's Discover the Stack First
section, read that section in the matching prepared entry below. Run the
commands, and make the commits, in the user's target project, never against the
prepared Catalog resources.

- `test-driven-development`: [addy:test-driven-development]({{packy.access:addy:test-driven-development}})
