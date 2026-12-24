---
name: issue-delivery
description: Deliver one ready issue through Matt Pocock's implementation workflow, manual verification, CI, protected integration, and cleanup.
disable-model-invocation: true
---

## On-demand context

Use the initiating retrieval result's explicit `surface` and `snapshot_id` for
this procedure and every nested request. The Matty entries below are prepared
Catalog Resources from that snapshot; they do not require native Skill-tool
registration or an installed Matty copy. For a fresh nested descriptor, use:

```sh
packy get skill matty:<skill> --surface <initiating-surface> --snapshot <initiating-snapshot-id> --json
```

Keep that host and snapshot even if catalog selection changes. If retained
content is unavailable, stop and restore that exact revision rather than use a
newer snapshot or another Pack's same-name skill. Obtaining instructions does
not execute the procedure or satisfy its runtime or human prerequisites.

Read and follow the [source procedure](SKILL.md) and its gate references,
resolved relative to this entry. Where the procedure or a reference names
`/tdd` or `/code-review`, or calls the Skill tool with `tdd` or
`code-review`, read and follow the matching prepared entry:

- `/tdd`: [matty:tdd]({{packy.access:matty:tdd}})
- `/code-review`: [matty:code-review]({{packy.access:matty:code-review}})

Bootstrap step 2 is complete when both entries are readable from this
retrieval. Pass the initiating host, snapshot and these entry locations to
every independent review context.

Resolve repository instructions, `docs/agents/` files, Git state and tracker
operations against the user's target repository, never against
`resource_root`. Availability does not authorize a delivery: the user still
names one ready issue with explicit delivery intent, and every gate, pause and
authority limit of the procedure applies.
