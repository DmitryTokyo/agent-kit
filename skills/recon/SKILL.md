---
name: recon
description: Map the code relevant to a task in an explorer subagent and return a compact context summary. Use before implementing a feature or fix that touches unfamiliar code paths.
---

# Recon

Repository rules: read `docs/agents/skills/recon.md` first, if it exists; its rules win over this skill's text. Say which file you read, or that there is none.

Spawn an explorer (`docs/agents/harness.md` «Roles») to map the code relevant to the task. The subagent reads files; the main context receives only the compact output.

## When to use

- The task touches 3+ files or unfamiliar code paths
- A new feature in an existing app
- A bug whose cause is unknown
- Any task where you would otherwise do 5+ file reads to orient yourself

## Steps

1. No task description given → ask: «Опиши задачу для recon.»
2. Spawn the explorer with the prompt below, `{TASK}` filled in.
3. Read no files before the subagent returns.
4. Use the summary as working context. Read files yourself only where it leaves a gap: an entry under
   "Not found / unsure", or a symbol you are about to change that is missing from "Usages".

## Subagent prompt

````
You are a code exploration agent. The stack and the layout: docs/agents/stack.md «Stack» and
«Layout». Domain terms come from CONTEXT.md; behaviour from the spec docs/agents/product.md names.

Task to prepare context for:
{TASK}

Find all code relevant to this task and return a COMPACT summary. Explore and report only: the
caller implements from your report, so what you leave out, the caller does not know.

1. Locate relevant code with `rg`: `rg -l '<task words>'` for the area, `rg -n '<symbol>'` for each symbol the task changes, then read the files it names. Texts in `docs/` and string literals are searched the same way.
2. Read only the parts needed for this task, and read a whole function or class at a hit: the matching line alone does not show the guards and defaults.
3. For every symbol the task changes (function, method, class, model field, callback data, UI text key), list every usage: `rg -n '<symbol>'` for code symbols, string literals and `docs/`.
4. Return the output below.

Done when every symbol from step 3 has its usages listed, or is named under "Not found / unsure".

---

## Relevant files
- `path/to/file.py` — what role this file plays for the task

## Key code
Only the snippets needed, verbatim, max 30 lines each, with their line range:

```python
# path/to/file.py:L42-L67
<snippet>
```

## Usages
- `symbol_name` — `path/to/file.py:L12`, `path/to/other.py:L88`

## Patterns & constraints
- Existing patterns the implementation must follow
- Constraints, gotchas, non-obvious dependencies (ADRs in docs/adr/ that apply)
- Similar existing code to reference

## Not found / unsure
- What you searched for and did not find (with the search you ran)
- Where you are guessing rather than reading it in the code
- "Nothing" if neither applies

---

Snippets only, no full file dumps, no unrelated imports. Omit files with no relevant code.
State as fact only what you read in the code; everything else goes under "Not found / unsure".
````

_Last modified: 2026-12-08_
