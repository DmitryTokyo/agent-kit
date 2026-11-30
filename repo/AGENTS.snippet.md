## Harness

`AGENTS.md` is the source of truth for every harness; a harness's own file (`CLAUDE.md`) only points here and adds
that harness's specifics. Shared skills are linked into the harnesses' home folders, the project's own live in `.agents/skills/`; they name roles, tiers and actions; `docs/agents/harness.md`
maps them for each harness.

## Git

Never push to `{{main}}`: stop and tell the user to do it themselves. Push only the task or part branch of `docs/agents/git.md` «Branches». Agent commits carry the identity of `docs/agents/harness.md` «Agent identity» — never strip it, the user tells their changes from the agent's by it.

## Agent skills

### Development

When I ask you to write, develop, build or fix something in code, offer to invoke the `/develop` skill before starting; a task with an approved plan that says `Delivery: commits` goes there too. It covers layers and responsibility boundaries, verification commands, the layout inside an app, constant rules, Celery and code quality. Tests go through `/test-writer`, which `/develop` references. A batch of tickets from a task's map goes through `/orchestrate {{KEY}}-N`. A single ticket from `.ai/tasks/{{key}}-N-*/tickets/` is routed by its `Mode` field: `TDD` and `E2E` go through `/tdd-develop`, `no tests` goes through `/develop`.

When I ask you to fix or extend a skill, a rule, `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` or `docs/`, use `/edit-docs`: no plan beyond a few lines, never `/develop` for these files.

Task chain and code review: `CONTRIBUTING.md` «Feature workflow» and «Code review». Pushes, pull requests and the developer's review comments go through `/merge-request`; a merged pull request goes through `/close-merge-request`.

<!-- module:codegraph -->
### Code search

CodeGraph indexes the Python code. A structural question goes to it, by its MCP tools when the `codegraph` server is connected, by the CLI otherwise:

- who calls a symbol → `codegraph callers <symbol>`
- what a change to a symbol reaches → `codegraph impact <symbol>`
- which tests cover changed files → `codegraph affected <files> -q`
- one symbol with its source and call trail → `codegraph node <name>`
- an unfamiliar area, full sources included (about 20 KB per call) → `codegraph explore <words>`, inside `/recon`

The CLI reads the index as of the last `codegraph sync`; run it after editing files. Text outside Python code — `docs/`, skills, string literals in tests — goes to grep.
<!-- /module:codegraph -->

### Issue tracker

Epics and tasks live in the tracker of `docs/agents/issue-tracker.md`. A task's working files are in `.ai/tasks/{{key}}-N-*/`; `.ai/` is gitignored, so edit and move files in it freely and never ask whether it is tracked. See `docs/agents/issue-tracker.md`.

Changing the title or description of a task → sign it by `/create-task` «History». A task is unclear → read its `History` and author first: another model may have written it.

### Review

A review of our work arrived (pasted, a file, a subagent result) → `/triage-review` before any fix. A review is started by the developer, and the model that wrote the code never reviews it. Asked for a review prompt → `~/.agents/skills/review-diff/prompt.md`.

### Domain docs

Single-context: `CONTEXT.md` and `docs/adr/` in the repository root. See `docs/agents/domain.md`.

<!-- module:business-questions -->
### Business questions gate

The business-questions project of `docs/agents/issue-tracker.md` «Business questions» is the gate: one theme per issue, `Done` means every question in the theme is answered and distributed. When starting a task, before handing over a manual check, and before moving a task to Done:

1. Read the task's «blocked by» relations. If any blocker from that project is not `Done`, stop and name the theme with its key and the questions from the task's «Ждёт от бизнеса» section. Continue only after the user moves it to `Done` or says to proceed.
2. List the project's issues with priority `Urgent` or `High` that are not `Done`, and name each with its key and what it blocks.

A business question that comes up in conversation goes into its theme right away through `/business-questions`; the same skill walks a theme for unasked questions and distributes the partner's answers.
<!-- /module:business-questions -->
