---
name: close-merge-request
description: "Close a task after its pull request merged: link it in the tracker task, move the task to Done and its folder to .ai/done/, update the main branch, delete the local branch. Use when the user says the PR or MR is merged, or asks to close it or the task, and before the first edit when a pr.md of .ai/tasks/ names a merged pull request."
---

# Close merge request

Repository rules: read `docs/agents/skills/close-merge-request.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

An older task has `plan.md` and `agent.md`: read them as `plan-human.md` and `plan-agent.md`.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form. Every call to the
host is an operation of `docs/agents/git.md` «Pull requests», run as that table says. A token never reaches the
command line or the chat.

1. `git status --porcelain` is not empty → stop and name the changes. The current branch is `<key>-0-*` → a small
   edit with no task or folder: find its merged pull request, then do step 7 only.
2. Pick the branches:
   - the current branch is a task or part branch of `docs/agents/git.md` «Branches» → this branch, its task folder
     `.ai/tasks/<key>-N-*/`;
   - on the main branch → every branch listed in a `pr.md` of `.ai/tasks/*/`;
   - nothing found → ask the user (`docs/agents/harness.md` «Actions») for the task or the pull request link.
3. Per branch, its pull request is the line of `pr.md`. No line → «find the merged pull request of a branch»; nothing
   found → ask the user for the link.
4. Read its state. Anything but `merged` → skip the branch, report its state.
5. The branch is a part of the ticket map and its section has gates the user has not ticked → skip the branch, name
   the gates.
6. Update the tracker task `<KEY>-N` through the tools of `docs/agents/issue-tracker.md`: append `- PR: <link>` to its
   `Links` section (no section → add one at the end, before `History`), the rest unchanged. The task is **finished** when it has no
   ticket map, or every section of the map has its branch merged → move it to the Done status of
   `issue-tracker.md` «Conventions».
7. `git switch <main> && git pull --ff-only`. For each merged branch that exists locally, delete it only when the main
   branch holds all of it. After a squash or rebase merge, `git log <main>..<branch>` lists every commit and proves
   nothing. Compare the files that the branch changed:

   ```bash
   git diff --quiet <main> <branch> -- $(git diff --name-only $(git merge-base <main> <branch>) <branch>)
   ```

   It passes → `git branch -D <branch>`. It fails → keep the branch, and name the differing files and the commits of
   `git log --oneline <main>..<branch>` in the report. A remote branch still on the host stays; name it in the report.
8. A finished task → `mkdir -p .ai/done && mv .ai/tasks/<folder> .ai/done/`. Its `plan-human.md` names an
   `Epic: <epic-slug>` → move the epic's link to the folder along with it:

   ```bash
   ln -sfn ../../../done/<folder> .ai/epics/<epic-slug>/tasks/<folder>
   ```

   Every task of the epic's `roadmap.md` has a link in `.ai/epics/<epic-slug>/tasks/` and every link points into
   `done/` → the epic is finished: move it to
   `.ai/done/epics/<epic-slug>/`, point each of its links at `../../../<folder>` (`done/` from there), and move the
   epic in the tracker to its finished state.
9. Report per task: the key, the pull request links, what was done, the epic when one moved or finished. List
   skipped branches with the reason.

_Last modified: 2026-12-10_
