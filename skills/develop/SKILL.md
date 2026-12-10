---
name: develop
description: "Write or modify code directly, without a TDD ticket — a task whose approved plan says `Delivery: commits`, a ticket with `Mode: no tests`, a review file, or a plain fix. A ticket from .ai/tasks/<key>-N-*/tickets/ with `Mode: TDD` goes to /tdd-develop."
---

# Develop

Repository rules: read `docs/agents/skills/develop.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

An older task has `plan.md` and `agent.md`: read them as `plan-human.md` and `plan-agent.md`.

Project context, domain language and guardrails live in `AGENTS.md` and `CONTEXT.md`. How code is written
lives in `docs/agents/code-rules.md`: read it in full before writing code. Commands (`check`, `unit`, `e2e`, `migrate`)
are keys of `docs/agents/stack.md` «Commands».

## Before implementing

Run `git status --porcelain` first. Any output → stop and ask the user: commit, stash, or continue because the changes
belong to this task. Nothing else happens until the tree is clean or the user said continue.

Then pick the input. Every input but a plain fix works on the task branch: get onto it per `docs/agents/git.md`
«Branches».

### A task with a plan

The task folder `.ai/tasks/<key>-N-*/` with the approved `plan-human.md`. A plan with `## Not doing` and no `## Route` is a
small plan: it has no `plan-agent.md`. A full plan also needs `plan-agent.md`. A required file is missing → stop: say which, the
task key and title, and point to `/create-plan`. `plan-human.md` says `Delivery: tickets` and the folder has
no `tickets/` → stop and suggest `/to-tickets`.

- Full plan: work inside its `Boundaries`. A finding from its `Stop conditions` → stop, show it and return the task to
  route selection.
- Full plan: `plan-agent.md` «What to fix» is the edit list; its «Tests» say where each test goes.
- Small plan: `Result` is the edit list and `Checks` give the tests. Do no work listed in `Not doing`. The change
  outgrows the small plan limits of `/create-plan` → stop and return the task to route selection.
- Tests are the plan's `Checks`: `new` / `extend existing` lines → through `/test-writer`; `e2e`, `manual`
  and `none` lines get no unit test. A test the checks do not name, or a check you cannot test as written, is a
  deviation: ask the user before acting on it.
- A ticket or plan line and the repository's rules (`code-rules.md`, `testing.md`, the test-writer rules) disagree —
  e.g. a check names a case the testing rules reject → the rules win. Name the disagreement and ask the user; never
  write or drop the case silently.

### A ticket with `Mode: no tests`

Its description and checklist are the task; tests are not needed. Do the manual check from the ticket's tests line,
then tick the checklist and set `Status: done`; once committed, tick its line in `tickets/00-map.md` with
` — <short hash>`. A ticket with `Mode: TDD` → stop, suggest `/tdd-develop`.

### A review file

Input is a review file from `.ai/tasks/<key>-N-*/reviews/` → fix every item at
`decision: fix`. An item without a decision or at `decision: ?` → stop and run `/triage-review`. A finding that changes approved behaviour, or that you disagree with → ask the user. Existing tests are
the check, new ones only when the finding asks for them. Each fixed item gets its box ticked and one `fixed:` line; the
fixes are one commit per `/git-commit-message`, at most 100 lines of production code. No `decision: fix` item left open → tick `Agent review` in the map section for that batch. The final report lists every item
by ID with its outcome: fixed, skipped or asked.

### A plain fix

No task folder: the user's message is the task. If the user did NOT explicitly ask for tests, ask whether tests are
needed before implementing. When tests are agreed, invoke `/test-writer`.

### Recon

When a concrete task is known (feature, fix, refactor), run `/recon` first and use its summary as context — do
not re-read those files. Skip recon only for a single-file change at a known location.

Fixing a test that your change breaks is allowed; keep the fix minimal.

### Scope

The task is the only scope. Read callers and dependents only to see what a choice would break, never to fix or refactor them on your own initiative. When anything about how to proceed is unknown or ambiguous — a new contract not covering what the old one did, an effect reaching beyond what was asked — stop and ask one question instead of deciding.

### Simplicity

Minimum code that solves the task: no features, abstractions, configurability or error handling for cases nobody asked for. If 200 lines could be 50, rewrite.

## After writing code

1. `check` — green. A schema change ends with `migrate` first.
2. In one message: an explorer (`docs/agents/harness.md` «Roles»), cheap tier, with the prompt below, and
   `/hygiene-review` on the same files. `{DIFF_BASE}` is `HEAD` for uncommitted work, otherwise the commit or
   branch the change started from.

   ```
   Read docs/agents/code-rules.md, then run `git diff {DIFF_BASE} -- {CHANGED_FILES}`. Report every breach of its
   rules in added or changed lines only. Fix nothing. One line per breach: file:line — rule — suggested fix.
   Nothing found → "No code-rules findings."
   ```

   A clear breach of a written rule → fix it. Ambiguous, or the plan says otherwise → ask the user before touching.
   The final report lists every finding, one line each: `file:line — rule — fixed | asked`; zero findings → say so.
3. After fixes, `check` again.

A task with a plan, also:

4. Compare the diff with `plan-human.md` `Result` and `Checks`. The final report lists every departure as a deviation,
   with the reason — it goes to the pull request.
5. Behaviour the plan does not describe, or a departure from it → append a check to the end of `plan-human.md` `Checks`:
   `- <condition → expected result> (added in development)`. Never edit or remove existing items.
6. The task folder has `integration.md` → `/integration-test`.
7. The worktree stays uncommitted: the next step is `/git-commit-message`. A batch then waits for a review by another
   model, which the developer starts.
8. Risk High → the final report ends with one line: the local check comes before the merge and the production check
   after it, both as steps in the pull request description that `/merge-request` writes.

_Last modified: 2026-12-10_
