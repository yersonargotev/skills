---
name: ponytail-task-to-pr
description: >
  Turns a task into a GitHub PR, then reviews and fixes it until nothing is
  left: worktree, branch, code, tests, PR, and up to 10 review rounds, each
  with a fresh ponytail-review agent that posts inline comments, which get
  fixed, answered and resolved. Pushes and posts on GitHub, so run it only
  when the user calls /ponytail-task-to-pr by name, never on your own.
  Accepts a ticket URL or ID, plain text, or the task discussed in the chat,
  or a PR link to continue an open PR.
disable-model-invocation: true
---

## On-demand context

Use the initiating retrieval result's explicit `surface` and `snapshot_id` for
this procedure and every nested request. The link below identifies a prepared
Ponytail Catalog Resource; it does not require native Skill-tool registration
or an installed sibling copy. For a fresh nested descriptor, use:

```sh
packy get skill ponytail:<skill> --surface <initiating-surface> --snapshot <initiating-snapshot-id> --json
```

Keep that host and snapshot even if catalog selection changes. If retained
content is unavailable, stop and restore that exact revision rather than use a
newer snapshot or another Pack's same-name skill. Obtaining instructions does
not execute the procedure or satisfy its runtime or human prerequisites.

Read and follow the [source procedure](SKILL.md). Where it needs the
`ponytail-review` skill, or asks a review agent to load it or read its
`SKILL.md` in the same skills folder, use the prepared entry
[ponytail:ponytail-review]({{packy.access:ponytail:ponytail-review}}) and give
each fresh review agent that entry's location instead of a sibling path.
Resolve the worktree, branch, tests and PR against the user's intended target
repository. Preserve the procedure's invocation policy: it pushes and posts on
GitHub, so run it only when the user invokes it by name and approves the plan.
