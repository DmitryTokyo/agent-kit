## Harness

`AGENTS.md` is the source of truth for every harness. A harness's own file (`CLAUDE.md`) only points here and adds that
harness's specifics. Skills name roles, tiers and actions; `docs/agents/harness.md` maps them for each harness.

## Git

Never push to `{{main}}`: stop and tell the user to do it themselves. Push only the branches of `docs/agents/git.md`
«Branches». Agent commits carry the identity of `docs/agents/harness.md` «Agent identity»: never strip it.

`.ai/` is gitignored: edit and move files in it freely, and never ask whether it is tracked.

## Secrets

A secret stays inside the script that needs it: call the script, and it reads the value in its own process. To show
that a secret is there, print its length, a hash prefix or `set`/`empty`. The permissions of each harness block the
usual reads of a secret.

## Skills

When a task matches a skill that is not loaded yet, invoke that skill yourself. Pick between skills by these rules:

- `/develop` is for writing or changing code. It is not for explaining code, searching files, checking something, or
  test-only work.
- A skill, a rule, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` or `docs/` → `/edit-docs`, never `/develop`.
- A ticket from `.ai/tasks/{{key}}-N-*/tickets/` → by its `Mode`: `TDD` and `E2E` → `/tdd-develop`, `no tests` →
  `/develop`. A batch of tickets → `/orchestrate {{KEY}}-N`.
- `/test-writer` takes any test work outside the red → green loop of `/tdd-develop`.
- A review is started by the developer, and the model that wrote the code never reviews it. A review of our work
  arrived → `/triage-review` before any fix. Asked for a review prompt → `~/.agents/skills/review-diff/prompt.md`.

Changing the title or description of a task → sign it by `/create-task` «History». A task is unclear → read its
`History` and author first: another model may have written it.

A setting, a default or an edge case found in a library: check it yourself against this repository and the
configuration the step runs under. Tell the user only a checked fact that changes what they do.

<!-- module:business-questions -->
## Business questions gate

The business-questions project of `docs/agents/issue-tracker.md` «Business questions» is the gate: one theme per issue, `Done` means every question in the theme is answered and distributed. When starting a task, before handing over a manual check, and before moving a task to Done:

1. Read the task's «blocked by» relations. If any blocker from that project is not `Done`, stop and name the theme with its key and the questions from the task's «Ждёт от бизнеса» section. Continue only after the user moves it to `Done` or says to proceed.
2. List the project's issues with priority `Urgent` or `High` that are not `Done`, and name each with its key and what it blocks.

A business question that comes up in conversation goes into its theme right away through `/business-questions`; the same skill walks a theme for unasked questions and distributes the partner's answers.
<!-- /module:business-questions -->
