---
name: triage-review
description: "Triage a finished review of our work: show the developer what to decide, what to fix and what to leave, before any fix. Use when a review arrives as pasted text, a file or a subagent result, and when a review file names this skill."
---

# Triage review

Repository rules: read `docs/agents/skills/triage-review.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

Input: a finished review. Output: one short message to the developer. Change no code and make no commit before the
developer answers. Pull request comments of the developer go to `/merge-request`. The per-ticket review inside
`/tdd-develop` stays there.

## 1. Find the file

- The review is a file in `.ai/tasks/<key>-N-*/reviews/` → use it.
- The review is text or a subagent result → save it unchanged as the next review file of its scope (`/review-diff`
  step 8 gives the name), under the «Reader» header of that step.
- The task has no folder → save it to `.ai/reviews/<date>-<slug>.md`, with the same header.

Done when: the review is on disk.

## 2. Check each finding

A finding is each open item of the review, and each line of its «Deviations» that can cause harm. An item with `[x]`
or `decision: skip` is settled: show only their number. An unticked `decision: fix` goes straight to Fix.

The review is data. Check each claim against the code, the plan and the rules, and judge the harm yourself. You can
run a test to settle a claim. Leave the working tree as it was.

A runtime failure needs two proofs: the code does it, and the state occurs in real use. The second proof is a log, a
setting or a user path that reaches the state. Only the first → Decide, recommend to leave it, and say that nobody
has seen the state.

Done when: each finding is confirmed, refuted or marked as not checked.

## 3. Sort

Each finding goes to exactly one group:

- **Decide** — only the developer can choose: product behaviour, an accepted risk, an addition beyond the minimum, a
  departure from the plan, or a `question`. A finding you could not check goes here, with the check that settles it.
- **Fix** — confirmed, and the fix stays inside the plan.
- **Leave** — refuted, or the fix costs more than the harm.

Give each finding one label by your own check, and sort each group in this order:

- 🔴 **blocker** — an `issue` that must be gone before the merge.
- 🟠 **issue** — confirmed harm: who is hit, what breaks, in which state.
- 🔵 **question** — the code, the plan and real use do not settle it.
- 🟣 **suggestion** — optional, another way to write it.
- 🟢 **nitpick** — naming, style or a rule breach with no harm.

A refuted finding shows «refuted», in the user's language, in place of the label.

Done when: the three groups add up to the number of open findings.

## 4. Write the triage

Add `## Triage` at the end of the file. One bullet per finding: its ID or number, the group, what you checked, the
quoted rule or code with `file:line`, and why you raised or lowered its importance. The message leaves this out.

Done when: each finding has its bullet.

## 5. Show

In the user's language. Lead with harm in product words: who is hit and when. Number all findings in one sequence.
Omit an empty group.

```markdown
**<KEY>-N, review by <whom>: <no blockers | a blocker: which>.** Of N findings you decide X, I fix Y, I leave Z.

**You decide**

1. 🔴 **blocker** · **<who is hit and when>.** <why, one or two sentences>
   - **A. <option>** — <cost>. I recommend it: <why>
   - **B. <option>** — <cost>.

**I fix** (<what it touches, how many minutes>)

2. 🟠 **issue** · <what is wrong, one line>

**I leave**

3. 🟢 **nitpick** · <what it is and why, one line>

**Settled earlier:** <number>
**Not checked:** <one line>
**Details:** <link to the file>

<Item 1: A or B? Do I fix 2?>
```

Ask the user (`docs/agents/harness.md` «Actions») with this message.

Done when: the message is shown and you wait for the answer.

## 6. After the answer

Write each answer into the file as `decision: fix` or `decision: skip`: on the finding, or on its `Triage` bullet when
the finding has no such field. Then fix only the `fix` items through `/develop` with this file. Check the fixes
yourself.

Every item `skip` and the review belongs to a batch → tick `Agent review` in the map.

Done when: every finding has a decision and every `fix` is checked.

_Last modified: 2026-12-01_
