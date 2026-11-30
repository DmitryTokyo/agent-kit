# Review prompt

The developer asks for a review prompt. Answer with one block they paste into another harness. Fill every `<...>`, so
that the reviewer has nothing to ask. The checkout is off the task branch or has uncommitted changes → say so first.

```text
Review <KEY>-N, branch <branch>, in <absolute repository path>.
Read ~/.agents/skills/review-diff/SKILL.md and follow it to the end.
Scope: <part <part> of the ticket map | fixed point <main>>. Task folder: .ai/tasks/<task-folder>/.
The code was written by <harness, model | unknown>. Your model wrote it, or the author is unknown and the commits are from your harness -> say so and stop.
Any diff size: review all inline. No subagents: do the hygiene and test passes yourself.
Run the tests as docs/agents/stack.md says. Not possible -> write which did not run and why.
Change no code. Write the review files in the task folder's reviews/. Ask me nothing.
```

Below the block, one line in the user's language: edit no code and switch no branch here until the review is done.
Add nothing to the block: the author's opinion and hints where to look stay out of the review.

Best: another harness with a model of another vendor. No other harness at hand → the same harness with another model;
name the choice. Asked to run the review inside this harness → send this block to that model; text returned instead
of files → `/triage-review` step 1 saves it.
