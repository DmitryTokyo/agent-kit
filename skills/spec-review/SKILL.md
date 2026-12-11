---
name: spec-review
description: Independently review a specification against its discussion, clarify decisions, and repair the spec and tickets.
disable-model-invocation: true
---

# Spec review

Adapted from Lancetnik/skills `skills/engineering/spec-review` at `e7c6c14d` (2026-12-10). MIT.

Repository rules: read `docs/agents/skills/spec-review.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

Run it in the session where the spec was discussed, usually right after `/grilling`. One invocation performs one
independent review followed by clarification and repair. A further review requires the user to invoke the skill again.

1. Find the log file of this session by [references/session-log.md](references/session-log.md). Done when you hold
   its absolute path and have read its last lines to confirm it is this conversation.
2. Pick the report folder by the repository's rules: `docs/agents/skills/spec-review.md`, else the rule for
   working files in `docs/agents/issue-tracker.md`. The repository names no folder → ask the user. Name the file
   `spec-review-<N>.md`, where `<N>` is the next free round number.
3. Launch a fresh, isolated reviewer (`docs/agents/harness.md` «Roles», strong tier) with this prompt: *"Read
   `<absolute path of references/reviewer.md>` and follow it for: spec and tickets `<exact paths or links>`, session
   log `<path>`, report path `<path>`. You are the subagent — do not spawn anything, you cannot talk to the user."*
   Pass no summary of the discussion and no excerpts from it.
4. Read the report at the path returned by the reviewer. Use its full list of defects to formulate and ask the user a
   new round of clarifying questions, in the round format of `/grilling` when it is installed. The main session
   decides which questions are needed, without discarding reviewer findings; keep unresolved items open.
5. Resolve every finding: repair the specification and related tickets within the authorized editing scope, or
   explicitly dismiss the finding with supporting evidence or the user's decision. Track each finding by ID and record
   its disposition in the report. Continue clarification rounds until the entire report is addressed; answering only
   the first batch of questions does not complete this step. If a finding cannot be resolved, report the blocker and
   pause rather than use another review to carry it forward.

_Last modified: 2026-12-11_
