# Review files

`SKILL.md` step 8 sends you here. The English file is the one the fixer works from and the developer sets decisions in.

```markdown
# <KEY>-N review NN

> Reader: invoke the `triage-review` skill before you answer the user or change code.
> No skill tool → read `~/.agents/skills/triage-review/SKILL.md` and follow it.

Reviewer: <harness> · <model ID from the harness | unknown>
Task: <tracker link>
Base: `<base>` · Commits: `<first>..<last>`
<"No plan-human.md — checked against the tracker issue only." — when there is no plan>

Fixer: fix every item at `decision: fix`. Tick it `[x]` and add one `fixed:` line saying
what changed. Leave `decision: ?` and `decision: skip` items untouched.

## Previous round
- SPEC-1 closed · STD-2 reopened: <why>

## Spec
- [ ] **SPEC-3** issue · decision: ? · `path/file.py:42` — <problem>. Harm: <who, what breaks, which state>. Spec: "<quoted
  line>" → <fix direction>
- [ ] **SPEC-4** question · decision: ? · `path/file.py:60` — <what is unknown>. Decides: <what changes with the
  answer>. Check: <run or lookup that settles it>

## Standards
- [ ] **STD-5** nitpick · decision: ? · `path/file.py:58` — possible <smell>: <problem> → <fix direction>

## Declined to judge
- Spec | Standards · <what> — <why it is outside the axis>

## Review level
<Agent | Focused | Full> — <why, against the diff>
- `path/file.py:40-75` — <what the developer must decide or confirm>

## Affected scope
<modules and consumers> — <why this boundary is enough>

## Consequences
- <consequence> → <check> → <passed | failed | CI pending>

## Deviations
- <departure from the plan> — <why>
```

Omit «Previous round» on round 01, «Declined to judge» and «Deviations» when there are none. An empty axis keeps its heading with «none».

The task language of `docs/agents/issue-tracker.md` «Conventions» is not English → also write the developer's file
next to it, `review-NN.<lang>.md` (`<BB>-<part>-review-NN.<lang>.md` for a batch), from the finished English file:
prose in that language, one sentence per finding saying what is wrong and why it matters, grouped under `issue`,
`question`, `nitpick`, `suggestion` in the English file's order. Name the file and function in words; no IDs, rule
citations or line ranges. End with the review level and the places the developer must read. The English file stays
the one the fixer works from and the developer sets decisions in.

```markdown
# <KEY>-N review NN

## issue
- <file, function>: <what is wrong and what it leads to>

## question
- <file, function>: <what is unknown and how to check it>

## nitpick
- <file, function>: <what to change>

## suggestion
- <file, function>: <how it could be written instead>

## What to read
<level> — <places and what to decide in them>
```
