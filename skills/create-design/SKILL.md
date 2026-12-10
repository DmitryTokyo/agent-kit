---
name: create-design
description: Write design.md for a workflow 3 task or an epic from its research.md — architecture, behaviour, contracts, interactions, boundaries and risks, with diagrams — plus design-human.md for the developer, and get the developer's approval before any plan. Use when the user asks for a design or architecture, or when /research hands over a workflow 3 task.
---

# Create design

Repository rules: read `docs/agents/skills/create-design.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form.

The design agrees **how the system should work and why this approach**: the stage between research and plan in
workflow 3 (`CONTRIBUTING.md` «Classify a task before code»). It decides; the plan that follows orders the work and
names the checks.

## Where it lives

Two files next to `research.md`, in the task folder `.ai/tasks/<key>-N-*/` or the epic folder `.ai/epics/<epic-slug>/`,
like `plan-agent.md` and `plan-human.md`:

- `design.md` — English, for agents: every technical decision. The plan and every later skill read it.
- `design-human.md` — the task language of `docs/agents/issue-tracker.md` «Conventions», for the developer: the
  decisions they judge, explained.

A large diagram goes to `design/<name>.md` beside them, linked from the document. No `research.md` → stop and hand
over to `/research`.

## Sources

- `research.md`: its requirements, findings and open questions are the input. A fact the design needs and research
  lacks → read the code for it (`/recon`) and add it to `research.md` «Key findings».
- `docs/adr/` and `docs/agents/code-rules.md`: the decisions and layer rules the design keeps or explicitly changes.
- The behaviour spec of `docs/agents/product.md`: behaviour the design changes is changed there before the code.

## Steps

1. **Approaches.** From research, come up with the real ways to build it and drop the ones the existing system or
   the requirements rule out. Ask the user (`docs/agents/harness.md` «Actions») in a message of its own: the two or
   three that remain, each concrete enough to picture in this codebase, with its trade-offs, and your pick with the
   reason. Mark the simplest one that meets every requirement; a pick that is not it names the reason. One
   sensible way only and no new subsystem (`CONTRIBUTING.md` «Route») → the task is workflow 2: name the reason, ask
   the user to confirm the switch and hand over to `/create-plan`, which puts the decisions into «Decisions». Done
   when the developer picked one approach or confirmed the switch.
2. **Draft** `design.md` in the format below, from research and the chosen approach. Every decision a builder would
   otherwise guess is in it, or listed in «Open questions». Write the problem to solve; name a tool only when the
   standard means do not solve it. List each addition, as `~/.agents/skills/create-plan/SKILL.md` «Beyond the minimum»
   defines it, in the section of that name.
3. **Grill the draft.** Invoke `/grill-one` (`docs/agents/harness.md` «Actions») with the draft and
   `research.md` as its subject: the concrete decisions — what happens to the old behaviour, which modules are reused,
   where new code plugs in, which of two conflicting sources wins. Its agreed text updates the draft. Done when
   grill-one ends with no gaps.
4. **Diagrams.** Add the to-be diagrams the decisions need, per [diagrams.md](diagrams.md).
5. **Builder check.** An explorer (`docs/agents/harness.md` «Roles») reads only `design.md` and `research.md` and
   reports how it would plan the work, every question the two files leave open, and **what can be removed** while the
   requirements still hold. Judge each item by «Simplify the means, answer every question» of `create-plan` «Beyond the
   minimum»; ask the user first when the developer chose it. Run the check again after a removal. Sort the questions
   that remain:
   - the answer needs a new addition → ask the user; it goes into «Beyond the minimum» after the yes;
   - answered by the conversation or the code → put the answer in the document;
   - minor, no option changes what an actor sees, what is stored or how a failure ends → settle it, mark it
     `(agent's call)`;
   - only the developer answers it, and the answer changes the result → ask the user, all of them in one message,
     most important first.
   Done when a run reports no question for the developer, each removable item
   is removed with proof or kept, and each question of every run is closed.
6. **Developer version.** Write `design-human.md` from the finished `design.md`, in the format below. Done when every
   decision, approach, risk, addition, `(agent's call)` and open question of `design.md` has its line there.
7. **Approve.** Ask the user with the path to `design-human.md`, each removal with its proof and each question closed
   as «does not arise». Iterate until the developer approves. A change goes into `design.md` first, then into
   `design-human.md`. A significant open question that blocks the plan → back to `/research` or the conversation,
   not into the plan.
8. Copy `design.md` to the tracker (`docs/agents/issue-tracker.md` «Document copies»).
9. Hand over the path and the next skill: a task → `/create-plan`; an epic → `/to-tasks`.

A design changed after approval (the plan hit a stop condition, the architecture proved wrong): rewrite the affected
sections of both files, raise `Version`, ask the user with the changed lines of `design-human.md`, then copy the new
version to the tracker.

## design.md

The main point on top, technical grounds below. Sections that do not apply are dropped, the order stays.

```markdown
# <KEY>-N: Design

Task: <tracker link>
Research: research.md
Version: <N>

## Summary and key decisions

- Architecture: <the proposed shape, two or three sentences>
- <decision> — <why this one>
- Approaches: <the option picked> over <the others> — <the trade-off that decided>

## How the system works

### Components and responsibilities

- <component> — <what it owns>; <new | changed | as is>

### Interactions

<who calls whom, in what order, sync or async; a sequence diagram when there are three or more steps>

### Data and contracts

<models, fields, links, API or message shapes, the invariants they keep; an ERD when models or links change>

### States

<statuses and transitions, who triggers each; a state diagram when there are more than two states>

## Boundaries, trade-offs, risks

- Untouched: <areas the design keeps as they are>
- Trade-off: <what is given up, and why that is acceptable>
- Failure: <scenario → what the system does>
- Limit: <a load, size or time the design holds up to>
- Open questions: <question> — <who answers it, before which stage>

## Beyond the minimum

- <addition> — problem now: <what fails today>; simpler way: <option, why it is not enough>; without it: <consequence>

## Technical grounds

- <research.md finding, `file:line`, ADR or doc the decision rests on>
```

- An epic: the title is `# <epic name>: Design`, `Task:` links the epic in the tracker.
- Domain words come from `CONTEXT.md`; a code name is a label beside its meaning.
- A decision that contradicts an ADR names it and says what changes; the ADR is updated with the code.
- The design holds no ticket order and no test list: they belong to the plan.
- **Version** starts at 1 and rises with each approval after the first.

English; UI texts verbatim; wrap at 120 characters, code blocks, tables and URLs unbroken. The chat with the user
stays in the user's language.

## design-human.md

The developer reads only this file to judge the design. It explains: each decision says what changes for an actor or
the system, why this way, and what the other way would cost. Its source of truth is `design.md`: every line here
retells a line there. Sections that do not apply are dropped, the order stays.

```markdown
# <KEY>-N: Design

Task: <tracker link>
Agent version: design.md
Version: <N, as in design.md>

## What changes

<for the actor and for the system, two to four sentences>

## How it works

<the path of a request or of data, step by step, in plain words; a diagram of design.md when it helps>

## Decisions

- <decision> — <why this way; what is wrong with the other way>

## Approaches

- <approach> picked over <others> — <what decided>

## Risks and limits

- <what breaks and when> — <what the system does>

## Beyond the minimum

- <addition> — <what fails now; why the simple way is not enough; what happens without it>

## Agent's calls

- <a decision marked (agent's call) in design.md>

## Open questions

- <question> — <who answers it, before which stage>
```

- Write in the task language of `docs/agents/issue-tracker.md` «Conventions». Headings, code names and paths stay
  English.
- A code name is a label beside its meaning. Explain each term once, where it first appears.
- `file:line`, field lists and request shapes stay in `design.md`.
- UI texts verbatim; wrap at 120 characters.

_Last modified: 2026-12-10_
