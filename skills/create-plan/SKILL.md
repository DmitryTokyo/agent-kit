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

```markdown
# <KEY>-N: <title>

Task: <tracker link>
Epic: <epic-slug — a task of an epic only>
Version: <N>

## Classification

<Product Value> · <Work Type> · risk <Low|Medium|High>: <reasons for the risk, one sentence>

## Route

Workflow <1|2|3>. <basis: the pattern or confirmed cause; for 2 — link to research.md; for 3 — links to research.md
and design.md; a task of an epic — the epic's design.md>

## Result

- <before → after, what the actor or the system sees>

## Boundaries

- Changes: <areas, in domain words>
- Untouched: <areas, neighbouring task key if any>

## Checks

- <condition → expected result> · <test: new | extend existing | e2e | manual | none — why>

## Beyond the minimum

- <addition> — problem now: <what fails today>; simpler way: <option, why it is not enough>; without it: <consequence>

## Order

1. <part: what it delivers> — after <part | —>

## Stop conditions

- <finding that stops the work and returns it to route selection>

## Developer review

<yes | no> — <why>; <which changes to look at>
Checkpoints: <point in the work → what the developer does>

Delivery: <commits on the branch (~N lines) | tickets (~N lines)>
```

- **Boundaries** is the task's scope; the tracker task holds Problem, Goal and Agent research. `Result` and `Checks` are
  what review compares the diff with.
- **Checks** are the only place tests are decided: one line per consequence the change can break. A test line names
  observable behaviour, never a query count or a private helper (`~/.agents/skills/test-writer/rules.md` «Test
  observable behavior», `docs/agents/testing.md`), and the change that turns it red; a result that already held
  before the change is `test: none — default`. `e2e` — the E2E actor of `docs/agents/product.md` can play it;
  `manual` — only a manual check shows it (`docs/agents/product.md` «Checks»). Development and tickets take tests from
  here and do not ask again.
- **Research and design**: `Route` links them and the plan builds on them; each fact and each decision lives in its
  own document, the plan only orders the work and names the checks.
- **Order** — workflow 3 only: the parts, what each delivers and what it waits for. `plan-agent.md` «Parts» details the
  same parts and never reorders them. One part → omit.
- **Stop conditions** — workflow 3 always has one: the approved design proves wrong → back to `/create-design`.
- **Checkpoints** — workflow 3 only, omit when there are none: a point mid-work where the developer takes part (look
  at data after a migration, try a flow on staging).
- **One screen** — workflows 1 and 2. Workflow 3 is as long as its parts need, each item still per
  [writing-for-humans.md](writing-for-humans.md).
- **Delivery**: workflow 1 → commits on the branch, no tickets. Workflows 2 and 3 → `tickets` when production lines of
  all edits exceed ~100 (`docs/agents/stack.md` «Line count»), else commits.
- **Epic** — only for a task whose folder is linked into an epic; `/close-merge-request` reads it to move the
  link along with the folder.
- **Risk** (both sizes): the agent can raise it, only the developer lowers it.
- **Version** starts at 1 and rises with each approval after the first.

## plan-agent.md

English, terse, domain concepts by their names in the code.

1. **Title** — `# <KEY>-N: Agent plan`, then `Plan: plan-human.md` — the approved plan wins on any conflict.
2. **Implementation shape** — where new code lives (the layer of `docs/agents/code-rules.md` «Layers»), what is
   reused as-is.
3. **Parts** — workflows 2 and 3 with tickets only, in the plan's `Order` when it has one: core edits, then parts
   independent of each other that are each checkable in the product on their own. One line per part: name and its edits.
   Omit for a single part.
4. **What to fix** — one numbered heading per edit. A line about required ordering first, if there is one.
5. **Tests** — per test line of the plan's `Checks`, by its mark. Omit when the plan has no test lines.

### How to write a fix

A heading and a few sentences:

- **where** — file, function, model; the layer per `docs/agents/code-rules.md`;
- **what's wrong or missing** — one sentence, with a number if there is one;
- **what to do** — the direction, precise enough to remove guesswork, including the edge case if one exists (no
  active photo, a second press of the same button, an empty list);
- **function or class** — only when non-obvious: the one-line verdict of the function-vs-class test of
  `code-rules.md`, not the reasoning.

```markdown
### 2. Second "Buy" press

`orders/services/cart.py`, `get_or_create_cart`: a second press creates a second `Cart`. Look up the Customer's open
`Cart` and replace its `CartItem`. Function in the domain service; the Channel adapter only calls it.
```

### How to write the tests

- **`new` / `extend existing`** — one heading per behaviour or function: the seam (a layer of `code-rules.md`
  «Layers»), the case, the expected value as a literal, and the test file: existing to extend, or the new location of
  `docs/agents/testing.md` «File placement».
- **`e2e`** — one bullet per scenario under its actor flow, grouped by part: a bold title naming the behaviour in plain
  words, then `Given` (data the reader needs to follow the steps; omit when empty), `Steps` (commands, button texts,
  message numbers where a later step refers to them), `Expected` (what the product sent and what is in the DB, as
  literals). The seam is the whole E2E harness of `docs/agents/testing.md`.
- **`manual`** — nothing here: the check line in the plan is the case.

### What stays out of plan-agent.md

- anything the plan already says: classification, result, checks, boundaries;
- justifications, benefits, comparison of options — they live in `research.md` and `design.md`;
- finished code or test code — the agent writes it, looking at the named file;
- logs and measurements.

## integration.md

English, terse. One integration test for the task's main path, written by `/integration-test`:

- **Test** — the test name and file.
- **Path** — the entry point and the request payload.
- **Arrange** — the data the actor has before the request.
- **Assert** — the stored state after the request: records, statuses, requests that left the process.
- **Domain** — the parametrize values: the whole domain the path serves, not only the value the task adds.
- **Mocks** — what leaves the process on this path.
- **Replaces** — the test of the same path that asserts only the response, if one exists.
- **Goes red when** — each production line of the change whose revert turns the test red.
- **Run** — the command for this test (`one-test` of `docs/agents/stack.md` «Commands»).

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
   copies»). The tracker task stays as it is. Small plan: go to step 6.
4. Write `plan-agent.md`, then check it against «What stays out of plan-agent.md» and cut what is found. Write
   `integration.md` when the change calls for it; `plan-agent.md` never names it.
5. **Builder check** — an explorer (`docs/agents/harness.md` «Roles») reads only `plan-human.md` and `plan-agent.md`
   (workflow 3: and `design.md`) and reports which files it would open, what it would change, which tests it would
   write, every question the two files leave open, and **what can be removed** while `Result` and `Checks` still hold.
   Judge each item by «Simplify the means, answer every question» («Beyond the minimum»); ask the user first when the
   approved plan names it. An answer that needs a new addition («Beyond the minimum») → ask the user and, after the yes,
   put it in `plan-human.md`. A question the sources settle → fix `plan-agent.md` and run the check again, also after
   each removal; a question only the developer can answer → ask the user. Done when a run reports no open question, each
   removable item is removed with proof or kept, and each question of every run is closed.
6. Hand over the file paths written, each removal with its proof, each question closed as «does not arise», and the next
   skill: `Delivery: tickets` → `/to-tickets`, commits → `/develop`. End the turn here, for a small plan too: an
   approval of the plan does not start development, the developer does.

A plan changed after approval: ask the user with the changed lines before editing `plan-human.md`, raise `Version`, copy
the new version to the tracker.

_Last modified: 2026-12-01_
