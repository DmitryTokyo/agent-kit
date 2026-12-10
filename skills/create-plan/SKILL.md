---
name: create-plan
description: Classify a tracker <KEY>-N task and write its plan into .ai/tasks/<key>-N-<slug>/ — plan-human.md (human plan) + plan-agent.md (agent plan). Use when the user asks for a plan or a hand-off for another agent or thread.
---

# Create plan

Repository rules: read `docs/agents/skills/create-plan.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

An older task has `plan.md` and `agent.md`: read them as `plan-human.md` and `plan-agent.md`.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form.

The behaviour spec is the document `docs/agents/product.md` «Behaviour spec» names. Actors: `docs/agents/product.md` «Actors».

A task gets two documents with two readers:

- `plan-human.md` — the **human plan**: one screen the developer reads and approves before code. Classification, route,
  result, boundaries, checks, stop conditions, developer review.
- `plan-agent.md` — the **agent plan**: where to look, what to change and how the checks become tests. It links the
  plan and never repeats it.
- `integration.md` — the **integration test spec**, read only after the code is written (`/integration-test`).

## Where it lives

```text
.ai/tasks/<key>-<N>-<short-kebab-description>/plan-human.md
.ai/tasks/<key>-<N>-<short-kebab-description>/plan-agent.md
.ai/tasks/<key>-<N>-<short-kebab-description>/integration.md
```

Lowercase task key, 3–5 word description. One folder per task; reuse it if it exists. The key comes from the
conversation; no key → run `/create-task`, then use the key of the task it created.

A task of an epic is a row of its `roadmap.md`: find the epic with `grep -l '<KEY>-<N>' .ai/epics/*/roadmap.md`.
Its folder is created here, when the task starts, and linked into the epic:

```bash
mkdir -p .ai/epics/<epic-slug>/tasks
ln -s ../../../tasks/<key>-<N>-<slug> .ai/epics/<epic-slug>/tasks/<key>-<N>-<slug>
```

## Sources

- The tracker issue `<KEY>-N` via the tracker tools of `docs/agents/issue-tracker.md`: Problem, Goal and Agent research.
- `research.md` and `design.md` of the task folder, when present: the plan builds on their findings and decisions,
  each fact stays in its own document.
- A task of an epic: the epic's `design.md` and its row in `roadmap.md` — the design sections this task implements and
  its blockers.
- Sibling issues in the same epic (titles only, full text only for the ones that look adjacent) — to catch work that
  belongs to a neighbour.
- The behaviour spec — screens, buttons, texts. The plan matches it, never reinvents it.
- `CONTEXT.md` — domain terms; use them, not synonyms.
- `docs/adr/` — decisions constraining this area.
- The code: run `/recon`, then read `docs/agents/code-rules.md` for its layer rules and function-vs-class test.

Behaviour none of these settle is a product gap: ask the user. Never invent it.

## Output

`plan-human.md` + `plan-agent.md` (a small plan: `plan-human.md` alone, «Small plan»), plus `integration.md` when the change alters
what a request to an entry point leaves in the stored state and `docs/agents/testing.md` «Integration tests» is not
`none`.

Research is `/research`, design is `/create-design`.

## Classify first

The plan starts with the classifier: read `CONTRIBUTING.md` «Classify a task before code», do the first look at the
code and fill the plan's classification and route from it. `research.md` already carries a route → start from it.

- Workflow 1 → plan.
- Workflow 2 with no `research.md` in the folder → hand over to `/research`; the plan waits for it.
- Workflow 3 with no approved `design.md` → hand over to `/research`, or to `/create-design` when
  `research.md` exists; the plan waits for the approved design.
- A task of an epic → its route is chosen against the epic's design: usually workflow 1 or 2, workflow 3 when the task
  needs decisions the design left open.

## plan-human.md

The developer reads it, in the task language of `docs/agents/issue-tracker.md` «Conventions»; headings, code names,
paths and flag names stay English. Written per [writing-for-humans.md](writing-for-humans.md). Fits one screen.

Pick the size after classifying:

- **Small plan** — workflow 1, ~50 production lines or fewer (`docs/agents/stack.md` «Line count»), 1–2 files, one
  layer of `docs/agents/code-rules.md` «Layers».
- **Full plan** — everything else.

Both sizes: a branch, fallback or check covers a case from the tracker issue or from real data read this session.
Every other case the agent thinks of is one line in «Not doing» (small) or «Untouched» (full), never code.

### Beyond the minimum

The minimum is the standard means of the framework and the tools in use, the existing test suite included. Each
**addition** to it needs the developer's yes:

- a custom script or command;
- a check outside the existing test suite and linters;
- a supporting mechanism that `Result` does not name: temporary files, a cache, a lock, a retry;
- a setting or an abstraction for the future.

Take the simplest way that satisfies every requirement, `Result`, `Checks` and failure case. List each addition that
remains in «Beyond the minimum» of `plan-human.md`, in both sizes. An addition approved in `design.md` needs no second
approval. No additions → omit the section.

**Empty repository** — it has no merged code to build on:

- The first task is the thinnest working path from the input to the result.
- A test run, a linter and a type check are the minimum when they are standard for the stack.
- A layer, an interface, a library or a folder that the code of this task does not need is an addition.
- A pattern seen in one place is not yet a rule of the repository: the next task may take a simpler way.
- Every question about behaviour, data, failure and security closes as usual.

**Simplify the means, answer every question.** A removal is valid only with proof for each requirement, `Result` line,
check and failure case that the item serves: what covers it after the removal (a `file:line`, a framework feature, a
test). No proof → the item stays and the developer decides.

A question closes in one of three ways: an answer with its source, the developer's decision, or «does not arise»
with the proof of the removal. The `(agent's call)` of `/create-design` is an answer only when no option changes what
an actor sees, what is stored or how a failure ends. A question about behaviour, data, failure, security or
concurrency never closes as «does not arise» while that case can still happen. «Simpler» is not an answer.

### Small plan

```markdown
# <KEY>-N: <title>

Task: <tracker link>
Version: <N>
Worktree: <alone|shared> — <reason>
Risk: <Low|Medium|High> — <reason, one sentence, by `CONTRIBUTING.md` «Three axes»>

## Result

- <before → after, what the actor or the system sees>

## Checks

- <condition → expected result> · <test: new | extend existing | none — why>

## Beyond the minimum

- <addition> — problem now: <what fails today>; simpler way: <option, why it is not enough>; without it: <consequence>

## Not doing

- <a case the agent noticed that neither the task nor the data shows>

Delivery: commits on the branch (~N lines)
```

Two to four lines in `Result` and `Checks` each. No `plan-agent.md`, no builder check.

### Full plan

Write it by [full-plan.md](full-plan.md): the template, the notes on its sections, `plan-agent.md` and the builder
check.

### Both sizes

- **Risk**: the agent can raise it, only the developer lowers it.
- **Version** starts at 1 and rises with each approval after the first.
- **Worktree**: the developer reviews and tests one heavy task at a time. `alone` when the task adds or updates a
  package, adds a migration, or its diff will exceed 200 lines. `shared` otherwise. `docs/agents/git.md`
  «Worktrees» reads it.

## integration.md

Write it by [integration-spec.md](integration-spec.md) when the change alters what a request to an entry point leaves
in the stored state.

## Formatting

`plan-human.md` is in the task language (see «plan-human.md»); `plan-agent.md` and `integration.md` are English. UI texts and button
labels stay verbatim in any document. Wrap at 120 characters — code blocks, tables and URLs stay unbroken. The chat
with the user stays in the user's language.

## Workflow

1. Resolve the task key and folder. Classify per «Classify first».
2. Read the sources. What's missing — ask the user, they'll find it faster. Every fact about data in the plan (fields,
   options, values, states) has a source read this session: the database or the code. A fact that lives in another
   repository becomes questions for that repository's agent: write them, hand them to the user, and hold the plan
   until they are answered.
3. Draft `plan-human.md` and ask the user with its full text (`docs/agents/harness.md` «Actions»). Iterate until the
   developer approves; then write `plan-human.md` and copy it to the tracker (`docs/agents/issue-tracker.md` «Document
   copies»). The tracker task stays as it is. Small plan: go to step 5.
4. Full plan: write `plan-agent.md` and `integration.md`, then run the builder check, by
   [full-plan.md](full-plan.md) «Agent plan and builder check».
5. Hand over the file paths written, each removal with its proof, each question closed as «does not arise», and the next
   skill: `Delivery: tickets` → `/to-tickets`, commits → `/develop`. End the turn here, for a small plan too: an
   approval of the plan does not start development, the developer does.

A plan changed after approval: ask the user with the changed lines before editing `plan-human.md`, raise `Version`, copy
the new version to the tracker.

_Last modified: 2026-12-10_
