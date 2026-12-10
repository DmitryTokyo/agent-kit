# AGENTS.md check

Read this file before each edit of `AGENTS.md` or `CLAUDE.md`, and when the user asks to check one. `AGENTS.md` sits in
the context of every session and every turn. Each line costs tokens and attention, also in a session that does not
need it. These rules keep the file small.

## What stays in AGENTS.md

A line stays only when an agent in an ordinary session does something wrong without it, and no other file can
catch the agent in time:

- the language of the chat;
- the repository settings, when the workflow keeps them here: the mode, the task prefix, the languages, the size
  limits. A fact that already has a place in `docs/agents/*` stays there;
- the project in one to three lines: what it does, and a fact that changes the code everywhere (one currency, no
  frontend framework);
- a hard prohibition that applies to every session: never push the main branch, a secret stays in its script;
- the rules for picking between skills whose descriptions overlap;
- a pointer: the condition, then the path. Example: «A local check of a change → pick the test user by
  `docs/agents/product.md` «Checks».»

## What goes out

| Content | Where it goes |
| --- | --- |
| a list «task → skill» | the skill's `description` already routes it: delete the line |
| the stack, versions, infrastructure, the repository URL | `docs/agents/stack.md` or nowhere: the agent reads the code |
| branch names, worktrees, how to get onto a branch | `docs/agents/git.md` |
| commands and their variables, beyond the one prefix every command needs | `docs/agents/stack.md` «Commands» |
| test users, test data, checks | `docs/agents/product.md` «Checks» |
| a rule for one kind of file | a rule file with `paths:`, or the skill of that work |
| a rule that a harness permission, a hook or a linter enforces | the permission or the hook: keep at most one line |
| the default behaviour of the agent (search with `rg`, read before you edit) | delete it |
| history, reasons, examples longer than one line | the commit message or the doc the pointer names |
| a rule of one skill | `docs/agents/skills/<skill>.md` |

## Budget

- `AGENTS.md` holds 120 lines or fewer, `CLAUDE.md` 10 lines or fewer: it only points to `AGENTS.md` and adds the
  harness's specifics.
- A section holds 10 lines or fewer. A longer section moves to its own doc, and one pointer line stays.
- An edit that adds lines over the budget moves or deletes the same number of lines in the same commit.

## Check of an edit

1. Count the lines before and after: `wc -l AGENTS.md`.
2. Test each new line against «What stays in AGENTS.md». A line fails → move it by «What goes out».
3. Test each pointer: its condition names the moment when the agent needs the doc, not only the topic. A weak
   condition → make it concrete. Do not copy the doc into `AGENTS.md`.
4. Search for a second copy of each new rule: `rg -F '<key phrase>' AGENTS.md docs/ .agents/`. A rule lives in one
   place, the others point to it.
5. Report the line count before and after, and each line you moved with its new place.

## Full check

When the user asks to check `AGENTS.md`, or it is over the budget, run steps 2–4 on every line. Show the user the
lines to delete and the lines to move, each with its new place, before any edit.
