---
name: review-diff
description: "Review a batch of the ticket map (<KEY>-N <part>) or a diff since a fixed point (commit, branch, HEAD~N) on two axes, Standards (this repo's rules) and Spec (the task's plan), then set the affected scope, checks and review level. Use when the user asks to review a branch, commits, or work in progress."
---

# Review diff

Repository rules: read `docs/agents/skills/review-diff.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

An older task has `plan.md` and `agent.md`: read them as `plan-human.md` and `plan-agent.md`.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form.

The behaviour spec is the document `docs/agents/product.md` «Behaviour spec» names. Actors: `docs/agents/product.md` «Actors».

Two-axis review, inline by default, each axis in its own pass; cheap subagents give a second look at hygiene and
tests. Reports stay separate: no merging, no reranking across axes. The review is a file a fixer in another session
works from; this skill fixes no code.

Asked only for a review prompt → [prompt.md](prompt.md) and stop. The developer starts each review; never start or
repeat one yourself.

## Another model reviews

The model that wrote the code does not review it. Best: another harness with a model of another vendor. At least:
another model in the same harness. Before step 1, once the commits of the scope are known:

- The commit authors (`git log --format='%an' <base>..HEAD`) name the harness that wrote each commit, per
  `docs/agents/harness.md` «Agent identity». Every commit is by the developer or another harness, and nothing says that
  their model is yours → go on.
- A commit is by your harness, or there are uncommitted changes → ask the user which model wrote them, unless the
  request says it. Another model → go on.
- Your model wrote the code, or this conversation did → stop and offer [prompt.md](prompt.md) for another harness.

## 1. Pin the fixed point

`<KEY>-N <part>` → a **batch**: the section of `.ai/tasks/<key>-N-*/tickets/00-map.md` for that part (the first section
with an unticked `Agent review` when no part is given; older maps: `Ревью агентом`). Base: the parent of the first
commit hash in its ticket lines; diff: `git diff <base> <last hash>`. A ticket line without a hash → stop: the batch is
unfinished.

Otherwise take the fixed point from the user; if none given, ask.

- Base: `git merge-base <fixed-point> HEAD`.
- Diff: `git diff <base>` (includes uncommitted changes).
- Commits: `git log <base>..HEAD --oneline`.
- Untracked: `git ls-files --others --exclude-standard` — `git diff` omits them; include the relevant new source files.

**Done when:** the ref resolves and the diff or the untracked list is non-empty. Stop here otherwise.

## 2. Find the spec

1. Task key `<KEY>-N` from commit prefixes, or from the user. No key → ask the user and wait; never skip the spec.
2. Task folder `.ai/tasks/<key>-N-*/` (case-insensitive): `plan-human.md`, `plan-agent.md`, `research.md`, `design.md`,
   `tickets/*.md`, and the latest review file of this scope (step 8) — the previous round, if any. `plan-human.md` names an
   `Epic:` → also `.ai/epics/<epic-slug>/design.md`.
3. The tracker issue `<KEY>-N` via the tracker tools of `docs/agents/issue-tracker.md`: Problem, Goal and Agent research. Older tasks
   carry `## Decisions` and acceptance criteria there: they are part of the spec.
4. The behaviour spec — the sections for the screens the diff touches.

No `plan-human.md` → the spec is the tracker issue alone; say so in the review. Where an older issue's `## Decisions` and
`plan-human.md` disagree, the issue wins: report the gap, never bend the code toward the plan.

## 3. Collect standards sources

- `AGENTS.md` (Guardrails)
- `docs/adr/` — the ADRs touching the changed areas
- `docs/agents/code-rules.md`
- `docs/agents/hygiene.md`
- `~/.agents/skills/test-writer/rules.md` and `docs/agents/testing.md` — for changed test files

Plus the smell baseline below. Repo rules override it; each smell is at most a `nitpick`, labelled "possible <smell>".

- **Mysterious Name**: name doesn't reveal what it does or holds → rename.
- **Duplicated Code**: same logic shape in several hunks/files → extract, call from both.
- **Feature Envy**: method uses another object's data more than its own → move it there.
- **Data Clumps**: same fields/params travel together → bundle into a dataclass or model.
- **Primitive Obsession**: primitive stands in for a domain concept → give it a type or enum.
- **Repeated Switches**: same `if`-cascade on the same type recurs → one shared map or polymorphism.
- **Shotgun Surgery**: one logical change scatters edits across many files → gather into one module.
- **Divergent Change**: one module edited for unrelated reasons → split by reason.
- **Speculative Generality**: params, hooks, abstractions the spec doesn't need → inline back.
- **Message Chains**: long `a.b().c().d()` navigation → hide behind one method.
- **Middle Man**: class/function that only delegates → call the target directly.
- **Refused Bequest**: subclass ignores most of what it inherits → composition.

## 4. Previous round

With a previous round, check it first: every `[x]` item verified in the code — holds → closed; does not → reopened
under its ID. Every unticked item carries over under its ID, its `decision` kept.

## 5. Size the diff

`git diff <base> --stat` plus the line counts of the untracked files. Over ~800 changed lines → ask the user
(`docs/agents/harness.md` «Actions»): review all inline, spawn one reviewer per axis, or review only the files they
name.

**Done when:** the diff is under the bound, or the user has picked a mode.

## 6. Review

In one message, in the background:

- an explorer (`docs/agents/harness.md` «Roles»), cheap tier, with the subagent prompt of `/hygiene-review`:
  the changed and new files, diff base `<base>`;
- the diff touches test files → a reviewer, standard tier, with the subagent prompt of `harness.md` for
  `~/.agents/skills/review-diff/test-review.md` and the input `Files: <changed and new test files>`,
  `Diff base: <base>`.

Then review inline, Spec axis first, then Standards, each in its own pass with its axis text. Whatever an axis
considers and sets aside as outside it goes to «Declined to judge» with the reason: nothing is dropped silently.

**Labels.** Every finding carries one label, the hygiene and test findings included:

- `issue` — names the **harm**: who is hit, what breaks, in which state production can reach. A defect, lost or
  corrupted data, a broken requirement, contract or boundary, an unneeded test, an uncovered case, a rule breach that
  causes harm. No harm named → at most `nitpick`.
- `nitpick` — naming, style, a rule breach with no harm. At most 3 per review, the cheapest to skip dropped first.
- `question` — the code, the task folder and production cannot settle it: the developer answers. Name what the
  answer decides and how to check it.
- `suggestion` — "I would write it this way": optional, skipped unless the developer picks it.

**Additions.** An addition is what `~/.agents/skills/create-plan/SKILL.md` «Beyond the minimum» says. The fix of a
finding needs a new addition → the finding is a `question`, whatever its harm: name the harm, the simpler fix and what
the addition brings. A `skip` leaves the harm in «Consequences» as unchecked. An addition in the diff that neither the
approved `plan-human.md` nor `design.md` names, and the standard means do the same, with proof of each case it covers →
`issue`: its harm is the needless code, its fix is the removal, even when `plan-agent.md` or a ticket asks for it. No
proof → `question`. An approved addition is no finding.

**Reachable states.** A finding that holds only in one combination of feature flags or settings: read each one's
production value where the repository rules say how (`docs/agents/skills/review-diff.md`). The combination never
occurs on production → no finding. It occurs, or no source says → the finding stands; quote the production value or
say that none was found.

When the user picked one reviewer per axis, spawn a reviewer (`harness.md` «Roles») per axis instead, both in one
message. Each prompt carries the diff command, commit list, untracked files, and that axis's text of [axes.md](axes.md); Spec adds the
spec file paths and the tracker issue text, Standards adds the standards file paths and the smell baseline pasted in
full. Both prompts also carry «Labels», «Additions», the text of «Beyond the minimum» it names, and:

> You are read-only: change no file and spawn nothing. End with «Declined to judge»: what you considered and set aside
> as outside this axis, one line each with the reason.

The axis texts: [axes.md](axes.md). Inline, read each before its pass. One reviewer per axis → paste that axis's text
into its prompt.

**Done when:** both axes are written and the hygiene explorer (and the test reviewer, if spawned) has reported.

## 7. Scope, checks, level, deviations

Inline, from the diff and its callers:

1. **Consequences.** Each contract, side effect or property that changes or must stay unchanged, with who depends on
   it and the failure it could cause.
2. **Affected scope.** The changed module, its consumers and related components, plus one sentence on why that
   boundary is enough. Boundary uncertain → the scope is the full suite.
3. **Checks.** Per consequence, the check that can catch its failure: a unit test for isolated logic, `e2e` when
   components must work together, a static or artifact check for docs and config. Run the affected-scope tests
   (`unit` / `one-test` of `docs/agents/stack.md` «Commands»); the full suite runs in CI — read its result on the pull
   request when there is one. A consequence whose failure no check can catch is an `issue` when a test in the existing
   suite can catch it: name the test. A check that needs an addition → `question` by «Additions».
4. **Review level.** Start from `plan-human.md` «Developer review»: `no` → Agent; `yes` → Focused. No such
   section → by `Risk`: Low → Agent, Medium or no risk → Focused. Raise to Full when risk is High or the diff reaches past the plan's Boundaries. Focused and Full name the exact `file:line` ranges or
   decisions the developer must read.
5. **Deviations.** Compare the diff with `plan-human.md` «Result» and «Checks». Each item the diff misses or departs from
   is a deviation.

**Done when:** every consequence has a check with its result, and every departure from the plan is listed as a
deviation.

## 8. Write the review files

The scope's review file is `.ai/tasks/<key>-N-*/reviews/<BB>-<part>-review-NN.md` for a batch, `reviews/review-NN.md`
otherwise; `NN` is one past the latest round of that scope (`01` for the first). The file is self-contained: a fixer in
another session reads only it, in English. The hygiene explorer's and the test reviewer's findings fold into Standards,
each tagged «hygiene» or «test review», labelled by the same harm test as your own. IDs stay stable across rounds:
`SPEC-n`, `STD-n`, numbering continues from the previous round. Every new item starts at `decision: ?`.

Write it by [review-file.md](review-file.md): the English file, and the developer's file when the task language is
not English.

The developer answers each item through `/triage-review`, which sets its `decision` to `fix` or `skip` in the English
file; work that should happen later is `skip` plus a tracker task. A batch with no finding → tick `Agent review` in
the map.

In chat, in the user's language: the file paths, the count per label, the worst `issue` in one sentence, the review
level, and the next step — `/triage-review` with the review file, in the session that fixes.

_Last modified: 2026-12-10_
