---
name: project-goals
description: Define how a project and each of its subsystems measure success, or check current work against goals already written down. Use when the user asks what success looks like, which metrics matter, whether the project is on track, or whether a change serves its goals.
---

# Project goals

Produce a short **goals document** that lets anyone tell, from evidence, whether the project is succeeding and which part is holding it back. The user owns the goals. You find the evidence, draft, and ask.

Look for an existing goals document first: follow pointers in `AGENTS.md`, `CLAUDE.md` and the README, then search the docs. When one exists and the user wants work assessed, go to *Check against the goals*. Otherwise write or revise it.

## Write the goals

1. **Collect what is already promised.** Read the README, specs, ADRs, the issue tracker and recent releases. Note who the project serves, what it promises them, and what it rules out. List contradictions between sources; the user settles them.
2. **State the project goal.** One sentence: who can do what because this exists. If it would still be true after the project failed its users, rewrite it.
3. **Pick the project signals.** Choose one to three things you can observe that would move if the goal were being met. Prefer results users get over activity such as commits, tickets closed or lines covered. When no user result can be observed today, say so, use the closest proxy, and state what it misses.
4. **Walk the subsystems.** Take them from the architecture as it is in the code. Choose the three to seven parts that can fail independently, and group similar content into one. For each part, name what it contributes to the project goal and one signal of its own. A subsystem whose contribution you cannot name is a finding: list it under *Findings* with no table row, and do not invent a goal for it.
5. **Make each signal readable.** Fill in every field below. Run the measurement now when it is cheap and either read-only or confined to a scratch directory, so the baseline is a real reading. Note any known bias beside it. Write `not measured` when there is none, and never estimate one.
6. **Settle the targets with the user.** Propose a target and your reason for each signal, a few at a time. Mark a target `proposed` until the user accepts it. When the user is not available, leave every target `proposed` and list the questions.

| Field | What it holds |
| --- | --- |
| Signal | The observable quantity or yes/no result |
| How to read it | The exact command, query or manual procedure |
| Baseline | The reading, with its date and revision |
| Target | The value that counts as success, and `agreed` or `proposed` |
| Guardrail | What must not get worse while chasing the target |
| Read when | The event or interval that triggers a reading |

Save the document where the repository keeps such notes, or as `docs/goals.md` when there is no convention. Order it as: the goal, what is out of scope, a table of project signals, a table of subsystem signals, *Findings*, open questions, and *Procedures*. Keep everything before *Procedures* to about one page. The tables hold the other fields; each *How to read it* goes under *Procedures*, named after its signal. Offer to link the document from `AGENTS.md`, `CLAUDE.md` or the README; edit those files only after a yes.

Tell the user the goal, the readings that need attention, the findings and the questions. Link the document for the rest.

Done when every signal has a way to read it, every baseline is a dated reading or `not measured`, and every target shows whether the user agreed to it.

## Check against the goals

1. Name the goals and guardrails that the change, release or period could affect. When none apply, say so: the work may be unnecessary, or the goals may be missing something. When asked about both a change and the project overall, report them separately, and credit a change only with effects its own evidence shows.
2. Take fresh readings with the documented procedure. If a procedure no longer works, or repeating it contradicts the recorded baseline, report that as a result.
3. Report each signal as **met**, **not met** or **unknown**, with its baseline, current reading and target. A missing reading or target is unknown, never met. Say when the target is still `proposed`.
4. Close with the subsystem that most limits the project goal and the next action you recommend.

Give the check in the reply; save it only when the user asks. Report a target that looks wrong; do not adjust it to fit the reading. Change the document only when the user agrees to the new goal.
