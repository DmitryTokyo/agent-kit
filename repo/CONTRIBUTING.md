## Commit messages

Every commit message uses this format:

```text
{{KEY}}-<number>: <type>: <description>
```

Write the description in English, imperative mood, and keep the whole message
to 72 characters or fewer.

| Type | Use for |
| --- | --- |
| `feat` | New functionality |
| `fix` | Bug fixes |
| `refactor` | Code changes without behaviour changes |
| `test` | Adding or changing tests |
| `docs` | Documentation |
| `chore` | Other technical maintenance, configuration, or tools |
| `build` | Build system or dependency changes |
| `ci` | CI/CD changes |
| `perf` | Performance improvements |
| `style` | Formatting, linting, or whitespace without logic changes |

Examples:

```text
{{KEY}}-1: feat: Add product catalog
{{KEY}}-1: fix: Handle expired payment link
{{KEY}}-1: docs: Document local setup
{{KEY}}-1: chore: Configure pre-commit
```

## Classify a task before code

Before any plan, the task gets a classification and a route. The agent proposes them from the task and a first look
at the code; the developer confirms. Deciding the route needs only enough code reading to answer the questions below,
not a solution.

### Three axes

Each axis is independent: Work Type implies neither value nor risk.

- **Product Value** — `Core` (the product's unique value), `Supporting` (backs Core up), `Generic` (every product has
  it; no direct value, not the same as simple).
- **Work Type** — `Feature`, `Bug`, `Refactoring` (structure changes, behaviour does not), `Engineering` (reliability,
  quality, technical properties), `Infrastructure` (deploy, operations), `Maintenance` (planned upkeep).
- **Engineering Risk** — `Low`, `Medium`, `High`: how bad a mistake would be. Weigh four factors, in this order:
  impact, blast radius (components and users reached), complexity, change size. A one-line auth condition is `High`.
  Risk is preliminary and rises when new dependencies or consequences surface.

Every plan states the risk, a small or a documentation plan included, and the pull request shows it. It tells the
developer how much to look at before the merge, besides the plan's manual checks:

- `Low` — nothing beyond a green pipeline (no pipeline → a green `check`); the agent has read the whole diff.
- `Medium` — skim the diff; check locally or on production by choice.
- `High` — read every file, check locally and on production.

The agent can raise the risk, only the developer lowers it. The developer merges. The exception is an auto-merge pull
request (`/merge-request`): risk Low, documentation only. It merges itself after a green pipeline.

| Example | Product Value | Work Type | Risk |
| --- | --- | --- | --- |
| Add a payment provider | Core | Feature | High |
| Fix a wrong total in the cart | Core | Bug | Medium |
| Add an export to the admin | Supporting | Feature | Medium |
| Replace a loading spinner | Generic | Feature | Low |
| Rework the deploy pipeline | Generic | Infrastructure | High |

### First look at the code

1. Is there a confirmed pattern for this change (an analogous change, or a confirmed bug cause)?
2. Does it apply without changing contracts, behaviour rules or interactions?
3. Which scenarios, components and states does the change reach?
4. Which consequences are unknown, and what checks the result?

"Only one line changes" is a claim to confirm in the code. Unknown boundaries → research.

### Route

| Workflow | When | Work |
| --- | --- | --- |
| 1. Known local solution | Pattern or cause confirmed, boundaries clear, no new rules or interactions | plan → change → checks → review |
| 2. Research and plan | Affected places or consequences are unknown. New parts, if any, are one or two (a model, a page, an endpoint) on an existing pattern, with at most one fork | research → plan with «Decisions» → change → checks → review |
| 3. Research, design and plan | A new subsystem: several new parts that interact with each other or with an outside system (an external API, an async flow, a state machine), and two or more approaches whose trade-off the developer picks | research → design → plan → change → checks → review |

Between 2 and 3: the solution fits in one paragraph and one model → workflow 2. Its explanation needs an interaction
diagram → workflow 3.

Check depth follows risk, not the size of the change. A new dependency, a pattern that does not fit, or rising risk
sends the task back to route selection. Research that finds a new subsystem proposes a switch from workflow 2 to 3; the
developer confirms. An approved design that proves wrong
sends the work back to design.

Delivery: workflow 1 lands as commits without ticket files; workflows 2 and 3 may split into tickets. An initiative
that spans several tracker tasks (a new project, an integration, a move to another framework) is an **epic**: one
research, one design and a roadmap of tasks, each task with its own plan.

### Research and design

Workflows 2 and 3 start with `/research`: enough confirmed information for the next stage, in `research.md`.
In workflow 3 it opens with `/brainstorm` — an open interview about what the developer wants and why. Then
`/create-design` agrees how the system should work: the developer picks an approach, `/grill-one` grills
the draft on the concrete decisions, and the developer approves the design before any plan. The design is two
files: `design.md` in English for agents and `design-human.md` in the task language for the developer. Diagrams (ERD,
Sequence, State Machine, Data Flow, C4) are Mermaid inside the documents, drawn when they help.

The local documents are the working copy; each approved version is also copied to the tracker
(`docs/agents/issue-tracker.md` «Document copies»).

### Plan

The developer reads one short `plan-human.md` and approves it before code: classification, route, result,
boundaries, checks, stop conditions and whether the developer reviews the change. Workflow 3 adds the order of the parts
and the checkpoints where the developer takes part, and the plan is as long as its parts need. Checks are approved
there, once; development returns to the developer only on a deviation from the plan. Review compares the diff with
the plan's result and checks, and a departure goes to the pull request as a deviation. The tracker task holds Problem and
Goal for the developer, Agent research below them, and its status and labels.

## Feature workflow

A feature is a task in the tracker (`docs/agents/issue-tracker.md`). Its working files live in `.ai/tasks/{{key}}-N-<slug>/`.

1. `/create-task` — the task in the tracker: Problem, Goal, Agent research. The agent asks only the status, creates
   the task and shows it; the developer corrects it in one phrase.
2. `/create-plan` — classification and route («Classify a task before code»). Workflow 2 →
   `/research` first; workflow 3 → `/research`, then `/create-design` («Research and design»).
   Then the human plan `plan-human.md` and the agent plan `plan-agent.md`. An epic: research and design for the whole
   initiative, then `/to-tasks` writes the roadmap, creates the epic and its tasks, and each task comes back to
   this step with the epic's design as its input. The agent stops after the plan; the developer
   starts the next step: `Delivery: commits` → `/develop`, `Delivery: tickets` → step 3.
3. `/to-tickets` — tickets and their map `tickets/00-map.md`: one ticket is one commit of at most 100 lines of
   production code. Each line of the plan's `Checks` lands in one ticket and sets its mode. A section of the map is a
   batch: a part's development tickets, its E2E ticket and its gates — agent review always, developer review when the
   plan says so, manual check when the plan has `manual` checks. A part has at most 6 development tickets and is one
   pull request; a bigger part is split in two, each named after what it delivers (`checkout-map`, `pickup-step`), not
   numbered.
4. `/orchestrate {{KEY}}-N` — the first batch of the map with an unticked ticket, once the batches it follows have every
   gate ticked; each ticket goes through the skill of its `Mode`. The developer is asked only about deviations from the
   approved checks; subagents write the tests, the code and review them; each ticket is committed on its own and ticked
   in the map. The batch lives on its branch (see «Branches and pull requests»); nothing is pushed. One ticket alone:
   `/tdd-develop {{KEY}}-N <ID>` or `/develop` with the ticket path — left uncommitted for the developer's
   `git diff`.
5. The review by another model than the author, started by the developer: the agent gives a ready prompt, the
   developer pastes it into another harness. `/review-diff {{KEY}}-N <part>` (or with a fixed point when there is no
   map) writes the review file in `.ai/tasks/{{key}}-N-<slug>/reviews/`, see «Code review». `/triage-review` shows the
   findings, the developer decides, `/develop` with the review file fixes them and ticks `Agent review`.
6. `/merge-request` — pushes the branch and opens the pull request: what was done and why, risk, what to do before and
   after the merge, what to check; the agent's notes and the plan are collapsed at the end.
7. The developer's review on the pull request, when the plan's `Developer review` is `yes` — comments on lines of the
   diff; `/merge-request` works the chosen threads, commits the round as one commit, pushes and replies in each
   thread. The developer resolves threads and ticks the gate.
8. The check ticket, when the part has one — every case clicked in the product. A failed case becomes a new ticket of
   the batch. The developer ticks the gate and merges; the next batch is free to start.
9. After the merge, `/close-merge-request` links the pull request in the tracker task, moves it to Done and its
   folder to `.ai/done/` once every part is merged, updates `{{main}}` and deletes the local branch.

## Branches and pull requests

- A task works on one branch named after its folder, `{{key}}-N-<slug>`, and one pull request into `{{main}}`. A ticket
  map with several parts gets one branch `{{key}}-N-<part>` and one pull request per part instead. The developer merges.
- The agent never pushes `{{main}}`: it stops and asks the developer to do it. Each harness's permission file
  (`docs/agents/harness.md`) denies those commands. Only the task or part branch is pushed.
- Whose change is whose is read from the history: the agent commits under its harness's identity
  (`docs/agents/harness.md` «Agent identity»), the developer as themself. Pull requests are opened under the
  developer's account.

## Code review

The agent review (`/review-diff`) writes one English file per round for the fixer,
`.ai/tasks/{{key}}-N-<slug>/reviews/<BB>-<part>-review-NN.md` for a batch or `reviews/review-NN.md` otherwise, and,
when the task language is not English, a short `review-NN.<lang>.md` beside it for the developer. Each finding has a
stable ID (`SPEC-n` for the plan and the task, `STD-n` for the code rules) and one label:

- `issue` — names the harm: who is hit, what breaks, in which state production can reach;
- `nitpick` — naming, style, a rule breach with no harm; at most 3 per review;
- `question` — only the developer can settle it; the finding names what the answer decides and how to check it;
- `suggestion` — an optional alternative.

`/triage-review` checks each finding, shows the developer what to decide, what it will fix and what it will leave,
and writes `decision: fix` or `decision: skip` on every item in the English file. No code changes before that. Work for
later is `skip` plus a tracker task.

The file also sets the review level — Agent (no developer review), Focused (the named `file:line` ranges) or Full —
the affected scope, every consequence with the check that catches it, and the deviations from the plan.

The developer reviews on the pull request, as comments on lines of the diff. Any change beyond a review round (about
30 lines, another screen or another task) becomes a ticket or a tracker task.
