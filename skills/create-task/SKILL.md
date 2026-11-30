---
name: create-task
description: Create tasks in the project's tracker (docs/agents/issue-tracker.md). Use when the user asks to create, add, file, or register a task, issue, bug, or work item, or to cut an epic into tasks.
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

Infer what the user already supplied. Ask the user (`docs/agents/harness.md` «Actions») only for what's missing, in
one message, before creating anything:

- status — a short choice of the tracker's starting statuses (e.g. `Backlog`, `Todo`, `In Progress`), any other status
  accepted;
- priority — preserve the user's value; none given → ask, `Medium` as the recommended pick, `High` and `Urgent` as the
  other choices, any other priority accepted;
- project (epic), when the task clearly belongs to one and the user hasn't named it;
- Product Value and Work Type (`CONTRIBUTING.md` «Three axes») — classify the task yourself and ask to confirm, your
  pick first. Where they live in the tracker: `docs/agents/issue-tracker.md` «Conventions».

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
- **Decisions** — what the user already decided. The repository uses feature flags (`issue-tracker.md` «Conventions»)
  → a line `Feature flag: <name | none>` too.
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

## Show before creation

1. Write the whole description once, to `.ai/drafts/<slug>.md`. Change it later with targeted edits.
2. Show title, status, labels, priority and the description itself in the chat. The description is longer than one
   screen → show Problem and Goal, and a link to the file for the rest.
3. Ask the user for approval. A correction → edit the file, show the changed lines and ask again. A change to Problem
   or Goal can make Agent research wrong: correct it too.

Several tasks at once → one message with all of them.

Done when: the user approved the draft. The user can edit the file: send it as it is on disk.

## Create

1. Resolve team, project, status, assignee, Product Value and Work Type. Any value ambiguous or missing → ask; never
   silently switch.
2. Search the team for an existing matching task (titles only) to avoid duplicates on retries.
3. Create the issue with the description from the draft file, then delete the draft.
4. Only with the business-questions module (`docs/agents/issue-tracker.md` «Business questions»): list the issues of
   its project that are not `Done`: these are themes of business questions. For each open question the new task cannot
   be finished without, record it on the task as `/business-questions` describes under «Development side».

## Business questions

Only with the business-questions module: a question to the partner or the business is a line in a theme of its
project, not a development task: use `/business-questions`.

## Report

Each task identifier with its clickable link, plus team, project, status, priority, assignee, Product Value and Work
Type. With the
business-questions module, for a new development task, also the business questions that block it.

_Last modified: 2026-12-01_
