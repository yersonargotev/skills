---
name: using-agent-skills
description: Discovers and invokes agent skills. Use when starting a session, or when you need to decide which skill or workflow applies to the piece of work at hand. This is the meta-skill that governs how all other skills are discovered and invoked.
---

## On-demand context

Use the initiating retrieval result's explicit `surface` and `snapshot_id` for
this procedure and every nested request. The routes below link prepared Addy
Catalog Resources; they do not require native Skill-tool registration or an
installed sibling copy. For a fresh nested descriptor, use:

```sh
packy get skill addy:<skill> --surface <initiating-surface> --snapshot <initiating-snapshot-id> --json
```

Keep that host and snapshot even if catalog selection changes. If retained
content is unavailable, stop and restore that exact revision rather than use a
newer snapshot or another Pack's same-name skill. Obtaining instructions does
not execute the procedure or satisfy its runtime or human prerequisites.

Read and follow the [source procedure](SKILL.md). Where it names a skill in its
discovery tree, rules, lifecycle sequence or quick reference, read the matching
prepared entry below. Choosing a skill is not invoking it: follow the chosen
skill's own procedure, approvals and output destinations in the user's target
project.

- `accessibility-engineering`: [addy:accessibility-engineering]({{packy.access:addy:accessibility-engineering}})
- `api-and-interface-design`: [addy:api-and-interface-design]({{packy.access:addy:api-and-interface-design}})
- `browser-testing-with-devtools`: [addy:browser-testing-with-devtools]({{packy.access:addy:browser-testing-with-devtools}})
- `ci-cd-and-automation`: [addy:ci-cd-and-automation]({{packy.access:addy:ci-cd-and-automation}})
- `code-review-and-quality`: [addy:code-review-and-quality]({{packy.access:addy:code-review-and-quality}})
- `code-simplification`: [addy:code-simplification]({{packy.access:addy:code-simplification}})
- `constraint-driven-development`: [addy:constraint-driven-development]({{packy.access:addy:constraint-driven-development}})
- `context-engineering`: [addy:context-engineering]({{packy.access:addy:context-engineering}})
- `debugging-and-error-recovery`: [addy:debugging-and-error-recovery]({{packy.access:addy:debugging-and-error-recovery}})
- `deprecation-and-migration`: [addy:deprecation-and-migration]({{packy.access:addy:deprecation-and-migration}})
- `documentation-and-adrs`: [addy:documentation-and-adrs]({{packy.access:addy:documentation-and-adrs}})
- `doubt-driven-development`: [addy:doubt-driven-development]({{packy.access:addy:doubt-driven-development}})
- `frontend-ui-engineering`: [addy:frontend-ui-engineering]({{packy.access:addy:frontend-ui-engineering}})
- `git-workflow-and-versioning`: [addy:git-workflow-and-versioning]({{packy.access:addy:git-workflow-and-versioning}})
- `idea-refine`: [addy:idea-refine]({{packy.access:addy:idea-refine}})
- `incremental-implementation`: [addy:incremental-implementation]({{packy.access:addy:incremental-implementation}})
- `interview-me`: [addy:interview-me]({{packy.access:addy:interview-me}})
- `observability-and-instrumentation`: [addy:observability-and-instrumentation]({{packy.access:addy:observability-and-instrumentation}})
- `performance-optimization`: [addy:performance-optimization]({{packy.access:addy:performance-optimization}})
- `planning-and-task-breakdown`: [addy:planning-and-task-breakdown]({{packy.access:addy:planning-and-task-breakdown}})
- `security-and-hardening`: [addy:security-and-hardening]({{packy.access:addy:security-and-hardening}})
- `shipping-and-launch`: [addy:shipping-and-launch]({{packy.access:addy:shipping-and-launch}})
- `source-driven-development`: [addy:source-driven-development]({{packy.access:addy:source-driven-development}})
- `spec-driven-development`: [addy:spec-driven-development]({{packy.access:addy:spec-driven-development}})
- `test-driven-development`: [addy:test-driven-development]({{packy.access:addy:test-driven-development}})
