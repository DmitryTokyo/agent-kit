# Git

How commits, branches and pull requests are made. `<KEY>` is the task key from `issue-tracker.md`.

## Commits

```text
<KEY>-<number>: <type>: <description>
```

- English, imperative mood, the whole message ≤ 72 characters.
- Types: the table in `CONTRIBUTING.md` «Commit messages».
- <!-- fill: the hook that enforces the format, or «no hook». -->

## Branches

- Main branch: <!-- fill: master | main -->. The agent never pushes it: it stops and tells the user to do it.
- The **task branch** is named after the task folder: `.ai/tasks/<key>-<N>-<slug>/` → `<key>-<N>-<slug>` (lowercase
  key). A task whose ticket map has several parts gets one branch per part instead, `<key>-<N>-<part>`. One branch is
  one pull request. The agent pushes only these branches.
- A **small-edit branch** `<key>-0-<slug>` holds a small edit of docs with no task or folder (`/edit-docs` «Small
  edit»). Its commits use the key `<KEY>-0`.
- Getting onto the branch before the first edit: a `pr.md` in `.ai/tasks/*/` names a merged pull request →
  `/close-merge-request` first; already on it → continue; on the main branch →
  `git pull --ff-only && git switch -c <branch>`; the branch exists → `git switch <branch>`; on another task's branch →
  stop and ask the user.

## Worktrees

Work on the task that this session develops stays in the current checkout. A new worktree is a separate checkout for
parallel work: `git worktree add`, a harness worktree, or a session or subagent started in its own worktree.

- Before you create one, read `Worktree:` in `plan-human.md` of each task open in `git worktree list`. `alone`, or a
  branch diff against the main branch over 200 lines → stay in the current checkout and name the blocking branch.
- Every new worktree needs the user's yes, asked right before you create it. The question names the task, your pick
  (a worktree or the current checkout) and why this work runs in parallel. No yes → work in the current checkout.
- <!-- fill: the setup a new worktree needs before the first command, e.g. «ask the user to run `direnv allow` in it»
  | none -->

## Agent identity

The agent commits under its harness's identity, `docs/agents/harness.md` «Agent identity», so the developer's commits
and the agent's stay apart.

## Pull requests

Host: <!-- fill: GitHub | GitLab | …, the repository -->. Every call goes through <!-- fill: `gh` | a wrapper script
that adds the token inside its own process (the token is never printed) -->. `/merge-request` and
`/close-merge-request` run these operations by name:

| Operation | Command |
| --- | --- |
| find the open pull request of a branch | <!-- fill, e.g. `gh pr list --head <branch> --json number,url` --> |
| open a pull request | <!-- fill, e.g. `gh pr create --base <main> --head <branch> --title <title> --body-file <file>`; on GitLab with `remove_source_branch` --> |
| update its description | <!-- fill, e.g. `gh pr edit <number> --body-file <file>` --> |
| list unresolved review threads | <!-- fill: each with its id, file, line and first comment --> |
| reply in a thread | <!-- fill --> |
| read its state (open, merged) | <!-- fill, e.g. `gh pr view <number> --json state` --> |
| find the merged pull request of a branch | <!-- fill, e.g. `gh pr list --head <branch> --state merged --json number,url` --> |
| turn on auto-merge | <!-- fill: merge after a green pipeline and delete the branch, e.g. `gh pr merge <number> --auto --merge --delete-branch`; on GitLab `PUT /merge_requests/<iid>/merge` with `merge_when_pipeline_succeeds` | none --> |

Auto-merge paths: <!-- fill: the documentation paths, e.g. `docs/`, `.agents/skills/`, `AGENTS.md`, `CLAUDE.md`,
`CONTRIBUTING.md` | none: every pull request waits for the developer -->. Fill «turn on auto-merge» only when the
host requires a green pipeline before a merge. Otherwise the host merges at once.

Title `<KEY>-N: <title from plan-human.md>`; a part's pull request adds ` — <part>`. The body ends with the footer of
`harness.md` «Agent identity» when the harness has one. A call fails → report the pushed branch and ask the user to
open the pull request.
