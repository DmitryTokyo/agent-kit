---
name: create-task
description: Create tasks in the project's tracker (docs/agents/issue-tracker.md). Use when the user asks to create, add, file, or register a task, issue, bug, or work item, or to cut an epic into tasks. Ask only a missing status; pick priority, labels and the feature flag yourself.
---

# Create tracker tasks

Repository rules: read `docs/agents/skills/create-task.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

The behaviour spec is the document `docs/agents/product.md` «Behaviour spec» names. Actors: `docs/agents/product.md` «Actors».

The tracker of `docs/agents/issue-tracker.md` holds the task's problem, goal, agent research, status and labels. Scope and acceptance criteria come later, in the human plan of `/create-plan`; commit-sized tickets in `/to-tickets`.

## Defaults

- Team, tools, epic, language and what descriptions never carry: `docs/agents/issue-tracker.md` «Tracker» and
  «Conventions», even when a global skill has another default.
- Normal/default issue type.
- Domain terms from `CONTEXT.md`; actors from `docs/agents/product.md` «Actors».

## Collect missing fields

Keep every value the user supplied. Status is the one field you ask. The user gave none → ask the user
(`docs/agents/harness.md` «Actions») before you create anything: a short choice of the tracker's starting statuses
(e.g. `Backlog`, `Todo`, `In Progress`). Any other status is accepted.

Pick the other fields yourself. The user sees them after creation («Report») and corrects them in one phrase:

- **Priority** — from the context of the request. No sign in the request → `Medium`.
- **Project (epic)** — only when the task clearly belongs to one.
- **Product Value and Work Type** — classify the task by `CONTRIBUTING.md` «Three axes». Where they live in the
  tracker: `docs/agents/issue-tracker.md` «Conventions».
- **Feature flag** — «Feature flag» below.

## Feature flag

Only when `docs/agents/issue-tracker.md` «Conventions» says `Feature flags: used`. Otherwise skip this section and
write no flag line.

A flag name or «no flag» from the user wins. Otherwise pick the flag by the effect on users, whatever the Work Type:

- The change alters what runs in production for users: queries, filters, business logic, entry points, templates,
  background tasks. A refactoring counts → a flag.
- The change does not reach users at runtime: documentation, comments, skills, agent hooks, CI, manifests and config
  data, a new or updated library, tests only → `none`.
- Unsure → a flag.

Name the flag by what the task does, in the words of its Goal. Use the name pattern of «Conventions». The name is
free when `rg -F <flag>` finds nothing in the repository. «Conventions» names another free-name check → it passes too.
The name is taken → pick another name and check it again.

Done when: `Decisions` holds `Feature flag: <free name>` or `Feature flag: none — <why users are not touched>`.

## Task shape

Problem and Goal are for the developer. Everything below the rule is for the agent. Language and heading names:
`docs/agents/issue-tracker.md` «Conventions».

```markdown
## Problem

<what is broken or missing, for whom, and why>

## Goal

- <what is true after this task>

---

## Agent research

### Now

- <current state in the code, logs or data, and the evidence>

### Decisions

- <decision of the user> — <reason>

### Prior work

- <earlier task, commit or document of the same area>

### Links

- <plan, research, pull request, related tasks>

### History

- <YYYY-MM-DD> created · <harness> · <model>
```

- **Problem** — product words: the symptom and its cause. Code names go to Agent research. The cause is neither stated
  by the user nor confirmed by evidence → ask the user.
- **Goal** — a person can check each bullet without the code. Constraints that the user named go here.
- **Agent research** — each line comes from the user or from a fact you checked. Mark a guess `Unverified:` and an
  undecided point `Open:`. A requirement nobody asked for goes to the user as a question.
- **Decisions** — what the user already decided, and the flag line of «Feature flag».
- **Prior work** — search `git log --oneline --grep=<area>`, `git log --oneline -S<symbol>` and task titles in the
  tracker. Print identifiers and titles, at most 10 lines per search. Nothing found → `- none found`.
- Omit an empty section. `Prior work` and `History` always stay.

Boundaries, acceptance criteria, files to change and steps go into `plan-human.md` and `plan-agent.md` (`/create-plan`).

A task is sized to one coherent behaviour an actor notices — several commits, one manual check pass. Bigger → propose splitting it into several tasks before creating anything.

## History

`History` is the last section: who wrote the task, for statistics and for the agent that takes it later. Lines are
only added.

- **Harness** — the one you run in, by its name in `docs/agents/harness.md`.
- **Model** — the exact ID your harness gave you in this session (system prompt or its config). None there →
  `unknown`; never guess it from your own style or training.
- **Edit** — a change to the title or description adds
  `- <YYYY-MM-DD> edited · <harness> · <model> — <what changed and why, one line>`. Status, labels, comments and an
  added link need no line.
- The task has no `History` → add the section with your edit line and, above it,
  `- <creation date> created · <author in the tracker> · unknown`.
- The task is unclear → read `History` and the author first: another model may have written it.

## Create

Create the task without approval of a draft. The user reviews it after creation («Report»).

1. Write the whole description once, to `.ai/drafts/<slug>.md`. Keep the file: a correction edits it.
2. Resolve team, project, status, assignee, Product Value and Work Type in the tracker. A value does not resolve →
   ask; never silently switch.
3. Search the team for an existing matching task (titles only) to avoid duplicates on retries.
4. Create the issue with the description from the draft file.
5. Only with the business-questions module (`docs/agents/issue-tracker.md` «Business questions»): list the issues of
   its project that are not `Done`: these are themes of business questions. For each open question the new task cannot
   be finished without, record it on the task as `/business-questions` describes under «Development side».

## Business questions

Only with the business-questions module: a question to the partner or the business is a line in a theme of its
project, not a development task: use `/business-questions`.

## Report

Show each created task. Several tasks → one message with all of them.

- The task identifier and a clickable link.
- One line: team, project, status, priority, assignee, Product Value, Work Type, and the flag when the repository uses
  flags.
- A description of up to three paragraphs → its text in the chat. Longer → Problem, Goal and a link to the draft file.
- With the business-questions module, for a new development task: the business questions that block it.

A correction after creation → one tracker update with only the changed field. A change to the title or description
also edits the draft file and adds a `History` line. A change to Problem or Goal can make Agent research wrong:
correct it too.

_Last modified: 2026-12-10_
