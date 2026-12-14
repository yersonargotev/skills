---
name: delulu
description: Rewrite a prompt into its most ambitious version that can still be checked.
disable-model-invocation: true
---

I want a bigger version of this task, not only a faster one. My estimate of what an agent can do is probably too modest, and so is yours. My prompt is the one given with this request, or else my most recent one. Start from it and the files, code, and data it touches, not from a summary.

1. Name the multiplier my prompt sits at. Most prompts are 2x: the same plan, done faster.
2. Write the 10x and 100x versions of the goal. A bigger multiplier changes the plan, not only the speed. For each, name what breaks first: verifying the work, deciding whether it should ship, or killing it when it should not.
3. If the prompt implies an estimate, divide it by 30 and state what would have to be true to meet it. Sort what stands in the way into real constraints, steps that exist only because building used to be slow, and missing checks.
4. Choose the most ambitious version that can still be checked. Give it guardrails, a definition of done, a check other than you or me (a benchmark, property test, proof, reproduction, or real-user signal), and a kill criterion.
5. Rewrite my prompt to ask for that version. State the goal, guardrails, definition of done, and check; leave the steps to the agent.

When the check for the chosen version does not exist yet, make building it the first part of the rewritten prompt. Only rewrite the prompt: do not carry it out, build the check, or edit files. Do not raise the goal past what any check could confirm. End with the rewritten prompt, ready to paste.
