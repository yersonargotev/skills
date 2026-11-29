---
name: debugging-and-error-recovery
description: Guides systematic root-cause debugging. Use when tests fail, builds break, something that worked yesterday broke, behavior doesn't match expectations, or you encounter any unexpected error. Use when you need to figure out what broke and why — a systematic approach to finding and fixing the root cause rather than guessing. Use when asked what broke, why a test started failing, or why code throws, even when the diff, the function, or the stack trace is pasted inline and the cause looks obvious from reading it, so that the cause is named, the fix is minimal, and the reply says how to confirm it.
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

Read and follow the [source procedure](SKILL.md). Where it defers test-command
discovery to the test-driven-development skill's Discover the Stack First
section, read that section in the matching prepared entry below. Run the
commands of the user's target project, never commands against the prepared
Catalog resources.

- `test-driven-development`: [addy:test-driven-development]({{packy.access:addy:test-driven-development}})
