# Pull request description

Every call to the host is an operation of `docs/agents/git.md` «Pull requests».

## Build

1. Collect the sources from the task folder `.ai/tasks/<key>-N-*/`: `plan-human.md`, `notes.md`, `research.md` and
   `design.md` if present (`plan-human.md` names an `Epic:` → the design of `.ai/epics/<epic-slug>/`), and the latest
   review file of this scope (`/review-diff` step 8). No `plan-human.md` → a repository rule allows this task to have no
   plan → the tracker task is the source; otherwise stop and ask. The review file wins over the plan for consequences
   and deviations.
2. Run every check from the review file's consequences, else from `plan-human.md` «Checks». A failed check → stop and
   report it: no pull request opens on a red check.
3. Read the whole diff. Take the risk from `plan-human.md` (`Risk:` or «Classification»). No risk there → ask the
   developer, recommended level first, and write the answer into the plan when there is one. Raise it when the diff
   reaches past the plan, adds a migration the plan does not name, or shows a new consequence, and say so in the
   reason. Only the developer lowers it.
4. Write the description by this template, in the language of `docs/agents/git.md` (English when it names none).
   Everything the developer reads is above `Agent notes`, in product words: what a person sees or does. Code names only
   for things to copy or find.

   ```markdown
   **<What was wrong or missing, why it matters, and what works now. One to three sentences.>**

   Task: <tracker link> · Risk: <🟢 Low | 🟡 Medium | 🔴 High> · Flag: <`name`>
   Risk reason: <one sentence>

   ## Before merge

   - [ ] <action → expected result>

   ## Check locally

   **Setup**

   1. <command or action of the developer: what to start, what to put where>
   - Agent did: <what the agent prepared itself, e.g. «created 4 test products with photos»>

   **Checks**

   1. <screen → action → expected result>

   ## After merge

   - [ ] <action → expected result; what a failure means, when it is not obvious>

   ## Decisions

   - <decision already made> — <reason>

   <details>
   <summary>Agent notes</summary>

   - <note>

   </details>
   ```

   - **Flag** — omit in a project without feature flags; no flag for this task → `none`.
   - **Before merge** — what must be done by hand first, in the order of execution: a script on production with the
     exact command, a variable, a setting. None → omit the section.
   - **Check locally** — the part's `manual` checks at any risk, and the main paths when risk is High. None → omit the
     section. `docs/agents/product.md` «Checks» says `Users: live` → omit the section and write these checks into
     the task folder's `local-check.md` (step 5): the pull request holds only what runs on production. The developer
     walks it from a clean start, without other sources:
     - «Setup» lists every step before the first check, in order: servers, a tunnel, settings, data. Give the exact
       command and where to put each value. A step from `README.md` → link its section, do not copy it.
     - Do each setup step you can do yourself before the push, such as test data in the local database. List it under
       «Agent did». Nothing done → omit the line.
     - «Checks» — one step per action, in the format of `docs/agents/product.md` «Checks», with the exact place to
       click and the values to enter.
   - **Check steps** in `Check locally` and `After merge` are the minimum: one step per consequence that
     `plan-human.md` `Checks` names, flag off first, then flag on. One step changes every field it needs, saves once
     and reads the result once. Name the actor and the record by id. Start from the data as it is now: a repair of
     data or a rare case gets a step only when the plan names it.
   - **After merge** — everything done by hand after the merge, in the order of execution: the flag, a periodic task,
     a script or data fix, a setup step, then the checks on production. Nothing → `Nothing to do.`
   - **Decisions** — answers the developer gave outside the plan, and departures from the plan's «Result» and «Checks»
     (commits outside the task included). None → omit the section.
   - **Agent notes** — for the agent that opens this pull request later: what is unverified or has no test, small
     deviations from rules. Then `plan-human.md`, `research.md` and `design.md`, each in its own nested `<details>`:
     `.ai/` is not in the repository. An epic's design goes in with its «Summary and key decisions» section only.
     Passed checks stay out.

   Done when the developer reads the part above `Agent notes` in a minute, without code, and knows what was done and
   why, and what to do before and after the merge. It holds no question and no request to review code.

   The manual steps (`Before merge`, `Check locally`, `After merge`) use the manual check language of
   `docs/agents/product.md` «Checks» when it names one.
5. `Users: live` and local checks exist → write `.ai/tasks/<key>-N-*/local-check.md` in the manual check language of
   `docs/agents/product.md` «Checks». A rerun of «Build» rewrites the file.

   ```markdown
   # <KEY>-N <part>: local check

   ## Setup

   1. <command or action of the developer: what to start, what to put where>
   - Agent did: <what the agent prepared itself>

   ## Checks

   1. <screen → action → expected result>

   ## Break it

   1. <failure to cause → how: the function to comment out, the remote response to replace → expected behaviour>
   ```

   - **Setup** and **Checks** — by the rules of `Check locally`.
   - **Break it** — the edge cases of the diff that only a local run can cause safely: a remote service returns an
     error, an empty answer or a timeout, a step fails halfway. Name the exact place to change and say to revert it
     after the check. No such case → omit the section.

## Refresh after a push

Input: the sha of `@{upstream}` noted before the push.

1. Find the open pull request of the branch (`pr.md`, else the host). None → stop.
2. Read its description against `git diff <noted sha>..HEAD` and `git log --oneline <noted sha>..HEAD`.
3. Pick the smallest edit that covers the pushed commits:
   - they change what the pull request does → «Build» again, keeping the plan blocks of `Agent notes`;
   - they change only one section (risk, before or after merge, checks, decisions, notes) → rewrite it by «Build»
     steps 3–4;
   - neither → leave the description and skip step 4.
4. Update its description.
5. Report whether the description changed and which section.
