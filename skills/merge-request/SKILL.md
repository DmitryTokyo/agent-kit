---
name: merge-request
description: "Push the task or part branch and open its pull request, or work through the developer's review comments on it. Use when the user asks to push, open a PR or MR, or handle their review comments. A merged pull request goes to /close-merge-request."
---

# Merge request

Repository rules: read `docs/agents/skills/merge-request.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

An older task has `plan.md` and `agent.md`: read them as `plan-human.md` and `plan-agent.md`.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form.

Commands (`check`, `unit`, `e2e`, `one-test`, `migrate`) are keys of `docs/agents/stack.md` «Commands».

Every call to the host is an operation of `docs/agents/git.md` «Pull requests», run as that table says. A token never
reaches the command line or the chat.

## Open a pull request

An **auto-merge pull request** meets all:

- `docs/agents/git.md` «Pull requests» has the operation «turn on auto-merge» and lists auto-merge paths;
- the risk is Low;
- every path of `git diff --name-only <main>...HEAD` is under an auto-merge path;
- the description has no «Before merge» section, and the map section has no open gate.

The host merges it after a green pipeline. Any other pull request waits for the developer.

A **small-edit pull request** comes from a `<key>-0-*` branch: a small edit with no task, folder or plan (`/edit-docs`
«Small edit»). Its paths qualify → it is an auto-merge pull request without `plan-human.md`. Run steps 1, 3, 5, 6 and
8 with these changes:

- step 1 skips the risk check;
- step 5 uses the title `<KEY>-0: <summary>` and a description of one to three lines on what changes, with no task
  link;
- step 8 reports in the chat; there is no `pr.md`.

1. Check all, stop and name the failing one:
   - the current branch is a task or part branch of `docs/agents/git.md` «Branches», never the main branch;
   - `git status --porcelain` is empty;
   - `git log --oneline <main>..HEAD` lists commits;
   - the risk is known and still fits the diff ([description.md](description.md) «Build» step 3);
   - no question waits for the developer. An open choice from the task folder, the diff or the session → ask it in the
     chat now, before the push: the pull request carries the answer, never the question.
2. A batch of the ticket map → its `Agent review` gate is ticked; unticked → stop and
   give the developer the block of `~/.agents/skills/review-diff/prompt.md`.
3. Push only what the remote does not have yet:
   - `git rev-parse --abbrev-ref @{upstream}` fails → `git push -u origin <branch>`;
   - it resolves and `git log --oneline @{upstream}..HEAD` lists commits → `git push`;
   - it lists nothing → skip and say so.
4. Build the description by [description.md](description.md) «Build».
5. Find the open pull request of the branch. One exists → update its description. None → open it into the main branch
   with the title of `git.md` «Pull requests».
6. An auto-merge pull request → run «turn on auto-merge». Check that the response confirms it. A failure → report it
   and leave the merge to the developer.
7. Record it in the task folder's `pr.md`, one line per branch; this branch's line is replaced, the others stay.
   `/close-merge-request` finds the pull request by it:

   ```markdown
   - <branch>: <link> (<id>) · auto-merge: <yes | no>
   ```

8. Report the pull request link, the auto-merge state, and the gates of the map section still open on it.

## Work through review comments

1. List the unresolved review threads of the branch's pull request. None → say so and stop.
2. Ask the user (`docs/agents/harness.md` «Actions») which to work, one numbered line per thread: `<file>:<line>` (or
   `general`), the first comment. The user picks numbers.
3. Per chosen thread, read the code around it and the commit that brought it (`git blame`):
   - a defect or a rule breach → fix it per `docs/agents/code-rules.md`, update the tests it touches, run them;
   - a question → answer in plain words; a clearer version inside one function is made, a larger one only proposed;
   - a change that alters approved behaviour, a test's expected value or the plan's Boundaries → an objection: the
     argument and the place it rests on (the behaviour spec, an ADR, `CONTEXT.md`, the plan); the developer decides;
   - beyond a review round (about 30 lines, another screen or another task) → a new ticket per
     `~/.agents/skills/to-tickets/SKILL.md` «Ticket rules», or a tracker task when it lies outside this task.
4. Run `check`; green → commit the fixes of the round as one commit under the agent identity (`docs/agents/git.md`),
   with a message in the format of `/git-commit-message` step 4. The user started this skill: no confirmation
   question. Note the sha of `@{upstream}`, `git push`, then refresh the description by
   [description.md](description.md) «Refresh after a push».
5. Reply in each worked thread: `Fixed in <short sha>`, the answer, the objection, or the new ticket. The developer
   resolves threads.

_Last modified: 2026-12-10_
