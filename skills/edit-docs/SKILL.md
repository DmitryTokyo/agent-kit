---
name: edit-docs
description: Edit skills, rules, AGENTS.md, CLAUDE.md, CONTRIBUTING.md or docs/ — files that are not application code — with a task folder, a short plan and one commit, or a small edit with no task. Use when the user asks to fix, tweak or extend a skill, a rule or documentation, or to check that AGENTS.md is not bloated.
---

# Edit docs

Repository rules: read `docs/agents/skills/edit-docs.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

A light path for changes to instructions and documentation. The plan is two to five lines; no `plan-agent.md`, research or
recon. Application code, tests and migrations are out of scope: use `/develop`.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form.

## Small edit

A small edit is a fix of a skill, a rule or a prompt. It has no task, folder or plan. Its key is `<KEY>-0`:

1. Already on a `<key>-0-*` branch → continue. Else stash the edits, switch to the main branch, run
   `git pull --ff-only`, create `<key>-0-<short-kebab-slug>`, and pop the stash.
2. Edit the files by step 4 «Edit».
3. Commit through `/git-commit-message` with the prefix `<KEY>-0:`.
4. Push and open the pull request through `/merge-request`.

A serious change, such as a new skill or a changed workflow, gets its own task by the steps below.

## 1. Task

Take the tracker task from the conversation. None → create it through `/create-task` and continue with its key.

Done when: the task key is known.

## 2. Branch and folder

Get onto the task branch (`docs/agents/git.md` «Branches»). Create `.ai/tasks/<key>-<N>-<short-kebab-slug>/` if it is
missing.

Done when: the branch is the task's branch and the folder exists.

## 3. Plan

Write a short `plan-human.md` in the folder, in the format of `/create-plan` («plan-human.md») with only these parts:

```markdown
# <KEY>-N: <title>

Task: <tracker link>
Version: 1
Risk: <Low|Medium|High> — <reason, one sentence, by `CONTRIBUTING.md` «Three axes»>

## Route

Workflow 1. Documentation change.

## Result

- <before → after, one or two sentences>

## Boundaries

- Changes: <files, `path:line`>
- Untouched: application code
```

Two to five lines in `Result` and `Boundaries` together. No `Classification` or `Checks`; no `plan-agent.md`.
English, wrapped at 120 characters. Ask the user with its text (`docs/agents/harness.md` «Actions») only when the
request leaves the files or the intent unclear; otherwise go on.

Done when: `plan-human.md` lists every file the change touches.

## 4. Edit

- Change each file in place with targeted edits; never rewrite a whole file.
- Touch only the files in `plan-human.md` `Boundaries`. A new file or a wider change → add it there and tell the user.
- Skill, rule, `AGENTS.md` or `CLAUDE.md` → follow `/writing-for-agents`; ask the user to invoke it if it is not
  loaded.
- `AGENTS.md` or `CLAUDE.md` → also check the edit by [agents-md.md](agents-md.md). The user asks to check one, with no
  edit → run its «Full check» and stop.
- Update `_Last modified:_` in a skill that has the line.

Done when: every change in `plan-human.md` is applied.

## 5. Commit

Show `git diff --stat`, then commit through `/git-commit-message`. The first push of the branch goes through
`/merge-request`.

Done when: the commit exists.

_Last modified: 2026-12-10_
