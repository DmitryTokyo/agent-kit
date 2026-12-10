# Full plan

`SKILL.md` sends you here for a full plan. This file holds its template, the notes on its sections, `plan-agent.md`
and the builder check.

## Template

```markdown
# <KEY>-N: <title>

Task: <tracker link>
Epic: <epic-slug — a task of an epic only>
Version: <N>
Worktree: <alone|shared> — <reason>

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

## Decisions

- <new model, its fields and links | page: where it lives, how it works | endpoint>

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

## Sections of the full plan

- **Boundaries** is the task's scope. The tracker task holds Problem, Goal and Agent research.
- **Research and design**: `Route` links them, and the plan builds on them. Each fact and each decision lives in its
  own document. The plan only orders the work and names the checks.
- **Decisions** — workflow 2 only. Omit it when the task adds no new part. Write each new model, link, page or
  endpoint on one line. Add an ERD when a link is not obvious. The pick of the one fork goes here, after the
  developer's answer. The developer approves the decisions with the plan. Workflow 3 keeps its decisions in
  `design.md`.
- **Checks** are the only place where tests are decided: one line per consequence that the change can break. A test
  line names observable behaviour, never a query count or a private helper
  (`~/.agents/skills/test-writer/rules.md` «Test observable behavior», `docs/agents/testing.md`). It also names the
  change that turns it red. A result that already held before the change is `test: none — default`. `e2e` — the E2E
  actor of `docs/agents/product.md` can play it. `manual` — only a manual check shows it (`docs/agents/product.md`
  «Checks»). Development and tickets take tests from here and do not ask again.
- **Order** — workflow 3 only: the parts, what each delivers and what it waits for. `plan-agent.md` «Parts» details
  the same parts and never reorders them. One part → omit.
- **Stop conditions** — workflow 3 always has one: the approved design proves wrong → back to `/create-design`.
- **Checkpoints** — workflow 3 only, omit when there are none: a point mid-work where the developer takes part (look
  at data after a migration, try a flow on staging).
- **One screen** — workflows 1 and 2. Workflow 3 is as long as its parts need, each item still per
  [writing-for-humans.md](writing-for-humans.md).
- **Delivery**: workflow 1 → commits on the branch, no tickets. Workflows 2 and 3 → `tickets` when production lines of
  all edits exceed ~100 (`docs/agents/stack.md` «Line count»), else commits.
- **Epic** — only for a task whose folder is linked into an epic. `/close-merge-request` reads it to move the link
  along with the folder.

## plan-agent.md

English, terse, domain concepts by their names in the code.

1. **Title** — `# <KEY>-N: Agent plan`, then `Plan: plan-human.md` — the approved plan wins on any conflict.
2. **Implementation shape** — where new code lives (the layer of `docs/agents/code-rules.md` «Layers»), what is
   reused as-is.
3. **Parts** — workflows 2 and 3 with tickets only, in the plan's `Order` when it has one: core edits, then parts
   independent of each other that are each checkable in the product on their own. One line per part: name and its
   edits. Omit for a single part.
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
- logs and measurements;
- anything a repository rule decides: where a function or a constant goes, what a test mocks, how tests are split
  (`docs/agents/code-rules.md`, `docs/agents/testing.md`, `~/.agents/skills/test-writer/rules.md`).

## Agent plan and builder check

1. Write `plan-agent.md`, then check it against «What stays out of plan-agent.md» and cut what you find. Write
   `integration.md` by [integration-spec.md](integration-spec.md) when the change calls for it. `plan-agent.md` never
   names it.
2. **Builder check** — an explorer (`docs/agents/harness.md` «Roles») reads only `plan-human.md`, `plan-agent.md`
   (workflow 3: and `design.md`) and the rule files that «What stays out of plan-agent.md» names. It reports:
   - which files it would open, what it would change, which tests it would write;
   - every question that the files leave open;
   - every `plan-agent.md` line that decides what a rule decides: cut each one;
   - **what can be removed** while `Result` and `Checks` still hold. Judge each item by «Simplify the means, answer
     every question» (`SKILL.md` «Beyond the minimum»). Ask the user first when the approved plan names it.

   An answer that needs a new addition → ask the user (`docs/agents/harness.md` «Actions») and, after the yes, put it
   in `plan-human.md`. A question that the sources settle → fix `plan-agent.md`. A question that only the developer
   can answer → ask the user. Run the check again after each fix and each removal. Done when a run reports no open
   question, each removable item is removed with proof or kept, and each question of every run is closed.
