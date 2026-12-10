---
name: git-commit-message
description: Review this repository's git changes, split them into logical chunks, propose <KEY>-N commit messages, and stage and commit only after explicit approval; a task branch already pushed is pushed again. Use for commit-message or local-commit requests.
---

# Git commit messages

Repository rules: read `docs/agents/skills/git-commit-message.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

`<KEY>` is the task key of `docs/agents/issue-tracker.md` «Tracker»; `<key>` is its lowercase form.

Propose one commit per logical chunk of the current diff, then stage and create local commits after the user
approves. Only a task branch that is already pushed gets pushed (step 7).

## 1. Get the task number

Branch `<key>-0-*` → the key is `<KEY>-0`, a small edit with no task (`/edit-docs` «Small edit»). Skip the rest of
this step.

An `<KEY>-<number>` already in the conversation (any case: `<KEY>-5`, `<key>-5`) → use it, skip this step.

Otherwise collect candidates from `git log -20 --oneline`, `git branch --show-current`, and `.ai/tasks/<key>-*` folder names. Ask the user (`docs/agents/harness.md` «Actions») for the task number, a short single choice:

- one option per candidate
- fewer than 2 candidates → add an explicit «another number» option

Inspect no changes before the answer.

## 2. Inspect the changes

`git diff --stat HEAD`; if empty, `git diff --cached --stat`. Read the full diff when the stat does not reveal intent. The user asked for staged changes only → use the `--cached` variants.

## 3. Group

- Self-contained chunks derived from the diff; invent no behaviour.
- Prefer chunks under about 300 changed lines, without fragmenting one atomic change.
- A chunk that finishes a ticket in `.ai/tasks/<key>-N-*/tickets/` is one commit.

## 4. Draft messages

```text
<KEY>-123: type: Short concrete description
```

The format and its hook: `docs/agents/git.md` «Commits».

- Type from the table in `CONTRIBUTING.md`, chosen by you from the diff.
- English, imperative mood, whole message ≤ 72 characters.
- Domain concepts in `CONTEXT.md` vocabulary. A new domain concept not in the glossary → mention it after the messages.
- Mixed changes → say so, then list each chunk with its file scope and message.
- No explanation unless asked.

Validate every message against the format before asking: a hook, if `git.md` names one, rejects the rest.

## 5. Confirm

Ask the user (`docs/agents/harness.md` «Actions») with the commits, «do these commit messages fit?» in the last line.
The user's reply approves them or corrects them. The message lists every proposed commit, numbered, each as its full message on one line and its
file scope on the next:

  ```text
  1. <KEY>-123: feat: Add consent screen
     src/consent/screens.py, src/consent/keyboards.py
  2. <KEY>-123: test: Cover consent service
     src/consent/tests/unit/test_consent.py
  ```

A list missing any message is broken — rebuild it before printing.

A correction → revise and print the list again. A reply that neither approves nor corrects → leave the worktree unchanged.

## 6. Commit

After confirmation, per chunk in order:

```bash
git add <files for this chunk>
git commit -m "<KEY>-123: type: message"
```

One `git add` + `git commit` pair per chunk; nothing staged before step 5. Report the commits and their file scope.

## 7. Push a pushed branch

Only a task or part branch of `docs/agents/git.md` «Branches», never the main branch.
`git rev-parse @{upstream}` fails → the branch was never pushed: stop here; its first push and pull request go through
`/merge-request`. It resolves → note that sha, `git push`, then, except on a `<key>-0-*` branch, refresh the pull
request description by `~/.agents/skills/merge-request/description.md` «Refresh after a push» with the noted sha.

_Last modified: 2026-12-10_
