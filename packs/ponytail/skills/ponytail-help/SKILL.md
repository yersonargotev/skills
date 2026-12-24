---
name: ponytail-help
description: >
  Explain Ponytail 5's Packy edition, available skills, conversational levels,
  and project installation choices when the user asks how to use Ponytail.
  Read-only help; does not install resources or change modes.
---

# Ponytail Help

Explain only the relevant entries below. This Pack contains skills and an
independently selectable project instruction. It does not install the upstream
plugin's hooks, band or statusline, MCP server, or persistent mode tracker.

## Skills and levels

| Skill | Purpose |
|---|---|
| `ponytail` | Choose the smallest change that fully solves the task. |
| `ponytail-review` | Review a diff for correctness, safety, load, tests, speed, and unnecessary complexity. |
| `ponytail-audit` | Apply the same quality review to the whole repository. |
| `ponytail-debt` | Collect deliberate shortcuts marked with `shortcut:` or legacy `ponytail:` comments. |
| `ponytail-gain` | Explain Ponytail 5's upstream benchmark results and limitations. |
| `ponytail-task-to-pr` | Turn a task into a reviewed GitHub PR: code, PR, then review rounds until nothing is left. Pushes and posts on GitHub; runs only when the user invokes it. |
| `ponytail-help` | Explain this Packy edition. |

Use the client’s skill invocation mechanism to invoke `ponytail` or
`ponytail-review`. Skills omitted from a selected installation are not available there.

The `ponytail` skill accepts `lite`, `full` (default), or `ultra`:

- `lite`: build what was asked and name the smaller option in one line.
- `full`: make the smallest complete change and leave a check for non-trivial logic.
- `ultra`: question unjustified scope before building while preserving explicit requirements.

Levels last within the conversation until changed. "Stop ponytail" or
"normal mode" ends the conversational mode. There is no cross-session mode
file or `PONYTAIL_DEFAULT_MODE` support in this Pack.

## Project installation

From the target Git project, preview before applying. These commands are
instructions for the user, not authorization to run them during help:

```sh
packy install ponytail --surface agents --dry-run
packy install ponytail --surface agents
```

The complete Pack includes all seven skills **and persistent guidance**. Packy
blocks installation if another Pack, such as Argote, already owns the host's
instruction file. In that case select only skills. For just the conversational
coding skill, select it explicitly:

```sh
packy install ponytail --surface agents --resource skill:ponytail --dry-run
packy install ponytail --surface agents --resource skill:ponytail
```

Repeat `--resource skill:<name>` to include other skills. Persistent guidance is
`instruction:ponytail-guidance`; it is not a dependency of any skill. Use
`--surface claude` for Claude.

Project guidance is installed into `AGENTS.md` for Agents and
`CLAUDE.md` for Claude. Stopping a conversational mode leaves that guidance
in effect. Existing unmanaged text is preserved, but separate Packs cannot
share ownership of this file. To switch an existing complete installation to
skills only, preview and uninstall that Pack surface, then reinstall with the
desired skill roots. Preserve local edits and resolve any drift before removal.

```sh
packy uninstall ponytail --surface agents --dry-run
packy uninstall ponytail --surface agents
```

## Updates and verification

```sh
packy catalog refresh
packy update ponytail --surface agents --project --dry-run
packy update ponytail --surface agents --project
packy verify --json
```

Refresh changes catalog availability; it does not update installed content.
Packy owns installation and removal. Do not edit its managed instruction
markers, receipts, or copied skills as a way to change conversation modes.
Interactive installation may offer a separate personal activation or host
trust step; accepting that step changes personal configuration independently
of the shared project installation.
