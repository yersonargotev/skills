---
name: ask-emil
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

## On-demand context

Use the initiating retrieval result's explicit `surface` and `snapshot_id` for
this procedure and every nested request. The routes below link prepared Emil
Catalog Resources; they do not require native slash-command registration or an
installed sibling copy. For a fresh nested descriptor, use:

```sh
packy get skill emil:<skill> --surface <initiating-surface> --snapshot <initiating-snapshot-id> --json
```

Keep that host and snapshot even if catalog selection changes. If retained
content is unavailable, stop and restore that exact revision rather than use a
newer snapshot or another Pack's same-name skill. Obtaining instructions does
not execute the procedure or satisfy its runtime or human prerequisites.

Read and follow the [source procedure](SKILL.md). Where it names a skill with
slash syntax, or asks you to read that skill's `SKILL.md`, read the matching
prepared entry below. Recommending a route is not invoking it: the user chooses
whether to follow it, and the chosen skill keeps its own invocation policy,
approvals and output destinations in the user's target project.

- `/animate`: [emil:animate]({{packy.access:emil:animate}})
- `/animate-expo`: [emil:animate-expo]({{packy.access:emil:animate-expo}})
- `/animation-performance`: [emil:animation-performance]({{packy.access:emil:animation-performance}})
- `/animation-vocabulary`: [emil:animation-vocabulary]({{packy.access:emil:animation-vocabulary}})
- `/apple-design`: [emil:apple-design]({{packy.access:emil:apple-design}})
- `/ask-sonner`: [emil:ask-sonner]({{packy.access:emil:ask-sonner}})
- `/break-ui`: [emil:break-ui]({{packy.access:emil:break-ui}})
- `/choreograph`: [emil:choreograph]({{packy.access:emil:choreograph}})
- `/emil-design-eng`: [emil:emil-design-eng]({{packy.access:emil:emil-design-eng}})
- `/find-animation-opportunities`: [emil:find-animation-opportunities]({{packy.access:emil:find-animation-opportunities}})
- `/fix-layout-shift`: [emil:fix-layout-shift]({{packy.access:emil:fix-layout-shift}})
- `/gestures`: [emil:gestures]({{packy.access:emil:gestures}})
- `/improve-animations`: [emil:improve-animations]({{packy.access:emil:improve-animations}})
- `/interrupt-ui`: [emil:interrupt-ui]({{packy.access:emil:interrupt-ui}})
- `/learn-taste`: [emil:learn-taste]({{packy.access:emil:learn-taste}})
- `/mobile-native`: [emil:mobile-native]({{packy.access:emil:mobile-native}})
- `/pick-ui-library`: [emil:pick-ui-library]({{packy.access:emil:pick-ui-library}})
- `/prototype`: [emil:prototype]({{packy.access:emil:prototype}})
- `/remove-animations`: [emil:remove-animations]({{packy.access:emil:remove-animations}})
- `/review-animations`: [emil:review-animations]({{packy.access:emil:review-animations}})
- `/ui-research`: [emil:ui-research]({{packy.access:emil:ui-research}})
- `/write-swift`: [emil:write-swift]({{packy.access:emil:write-swift}})
