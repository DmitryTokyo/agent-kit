# Issue tracker

## Tracker

- <!-- fill: tracker, team or project, URL. -->
- Task key: `<KEY>` = <!-- fill: e.g. AG -->. A task is `<KEY>-N`.
- <!-- fill: the tools to read, list and save issues, e.g. `mcp__linear__get_issue`, `list_issues`, `save_issue`. -->

## Conventions

- An epic is <!-- fill: a Linear project | a milestone | a parent issue -->; its tasks are issues in it. Status lives
  only in the tracker.
- Title and description in <!-- fill: language -->. Code identifiers, statuses and UI texts stay as in the code.
- Assignee: the current user unless the user names another person.
- A finished task moves to <!-- fill: the Done status, e.g. `Done` -->.
- <!-- fill: what task descriptions never carry, e.g. «no feature flags». -->
- Tracker IDs a skill needs on every call (project, task type, statuses, labels, assignee): <!-- fill: a file of the
  project that lists them, so a skill reads them there and does not query them again | none -->.
- Blocking uses the tracker's native «blocks» relations.
- A task description has Problem and Goal for the developer and, below a rule, Agent research with Links and History
  (`/create-task` «Task shape»). Scope and the expected result live in `plan-human.md`.
- Feature flags: <!-- fill: used | not used -->. <!-- fill, when used: the name pattern, e.g.
  `flag_is_<scope>_<feature>_enabled` for a Feature and `flag_is_<scope>_<what_is_fixed>_fix_enabled` for a Bug, and
  the free-name check besides `rg -F <flag>`, e.g. a script that reads the flag on production | none -->
- Product Value and Work Type (`CONTRIBUTING.md` «Three axes») live in <!-- fill: label groups `Product Value` and
  `Work Type` | custom fields | the Problem section, when the tracker has neither -->.

## Working files

`.ai/` is gitignored: edit and move files in it freely. A task's working files live in
`.ai/tasks/<key>-N-<slug>/`: `research.md`, `design.md` and `design-human.md` (workflow 3, with large diagrams in
`design/`), `plan-human.md`
(the human plan), `plan-agent.md` (the agent plan), `notes.md`, `tickets/` (a ticket is one commit, `00-map.md`
is the batches and their progress), `reviews/` (the agent review rounds, per batch or for the whole task), `pr.md`
(the pull request of each branch). A finished task's folder moves to `.ai/done/`.

An epic's working files live in `.ai/epics/<epic-slug>/`: `research.md`, `design.md`, `roadmap.md` (its tasks and
their order) and `tasks/` — a symlink per started task to its folder in `.ai/tasks/` or `.ai/done/`. A task
gets its folder when its work starts, so `.ai/tasks/` holds only the work in progress. A finished epic moves to
`.ai/done/epics/`.

A task folder keeps the other files of the task in two folders:

- `scripts/` — only the scripts the developer runs. Name each `<NN>-<local|local-prod>-<slug>.<ext>`: `NN` is the run
  order, `local` runs only locally, `local-prod` runs locally first, then on production. Keep one file per script and
  change it in place.
- `temporary/` — every other file the agent writes: its own check scripts, drafts, downloaded data, request payloads,
  logs.

With no task folder, these files go to `.ai/tmp/`, each name prefixed with `<key>-<N>-` once the task is known.
Create a task folder → move its `.ai/tmp/<key>-<N>-*` files into it. Write nothing to `/tmp`, the harness temp path or
a new folder at the repository root.

`.ai/drafts/` holds task drafts until the task is created. `.ai/reviews/` holds reviews of work without a task.

The local files are the working copy: skills read and edit only them.

## Document copies

The tracker keeps a copy of each approved document so it is not lost and its history is visible. The copy goes one
way, local → tracker, and is never read back.

- A task's documents: <!-- fill: where a task's copies go, e.g. «a comment on the task» | «none» -->.
- An epic's documents: <!-- fill: where an epic's copies go, e.g. «a project update (`save_status_update`)» | «a
  comment on the parent issue» | «none» -->.

When a skill says "copy the document to the tracker": post a new entry there — earlier entries stay, so the tracker
shows every version. The entry is:

```markdown
**<file name> v<Version>** — copy of `.ai/<path>`; edited locally, not here.
Changed: <one line: what this version changed; «first version» for v1>

<the document in full>
```

`research.md`, `design.md`, `plan-human.md` and `roadmap.md` are copied; `design-human.md`, `plan-agent.md`,
`notes.md`, tickets and reviews are not. An epic not yet created in the tracker → its copies wait for `/to-tasks`. «none» → skip the step.

## When a skill says "publish to the tracker"

Create an issue through `/create-task`.

## When a skill says "load the ticket"

Read the issue by its `<KEY>-N` key; commit-sized tickets come from `.ai/tasks/<key>-N-*/tickets/`.

<!-- module:business-questions -->
## Business questions

Business questions live in the tracker: <!-- fill: project and label, e.g. project «Вопросы к бизнесу», label
`Бизнес` -->. One issue is one theme of the business; a question is a numbered line inside its theme.

- The partner reads the theme card and answers in it: ticks options, chooses «обсудить», writes a comment. The card's
  text is business language only.
- What a question holds in development is recorded in the development task or the epic, in the section «Ждёт от
  бизнеса»; the task gets a «blocked by» relation on the theme.
- A theme that depends on another theme gets «blocked by» on it.
- `Done` — every question in the theme is answered and the answers are distributed to ADRs, `CONTEXT.md`, the
  behaviour spec, epics and tasks.
- A question that comes up in conversation goes into its theme right away.

The card format, statuses and steps are in `/business-questions`.
<!-- /module:business-questions -->
