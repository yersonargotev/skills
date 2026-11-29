---
name: constraint-driven-development
description: Establishes a project's quality bar as a written contract and stops agents quietly lowering it. Interviews the user on which dimensions matter, supplies sane default thresholds when they have no number in mind, records everything in CONSTRAINTS.md, and watches the diff for a weakened bar — new @ts-ignore or eslint-disable suppressions, skipped or deleted tests, assertions stripped out, unimplemented stubs, thresholds edited down. Use when no quality bar is written down, when the user says "set up constraints" or "define our standards", when the user wants dimensions they care about — accessibility, web performance, coverage — set up as enforced constraints, when an agent keeps silencing checks or skipping tests to get to green, when you need a coverage or performance threshold and don't know what number to pick, or when an agent writes more code than anyone will read.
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

Read and follow the [source procedure](SKILL.md). Where the intake follows the
one-question-at-a-time discipline from `interview-me`, read the matching
prepared entry below for that discipline; this procedure keeps its own
questions, defaults and four-question limit. Write `CONSTRAINTS.md` and install
checkers in the user's target project, never in the prepared Catalog resources.
Other skills it names are recommendations, not required steps.

- `interview-me`: [addy:interview-me]({{packy.access:addy:interview-me}})
