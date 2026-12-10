# Review axes

`SKILL.md` step 6 sends you here. Review inline with each axis text in its own pass, or paste it into the prompt of that
axis's reviewer. The Standards axis always carries «Layers and modules».

**Spec axis:**

> Report (a) `plan-human.md` Result and Checks missing or partial; (b) behaviour in the diff nobody asked for, or outside
> the plan's Boundaries (scope creep); (c) requirements implemented but looking wrong, including screens or texts
> that differ from the behaviour spec; (d) a finding from the plan's Stop conditions, or code that departs from a
> decision, contract or boundary of `design.md`; (e) defects: a reachable input or state that crashes or gives a
> wrong result, with that input or state. Label each by «Labels»: a departure someone must decide on, or intent you
> cannot tell, is a `question` with the options. Quote the spec line for each.
>
> Also report (f) each addition the standard means can replace, labelled by «Additions».
>
> Before (b), trace the sibling implementations of the same path (other integrations, adapters, channels): the new
> one behaving as they already do is no scope creep.
>
> Ask **where the certainty comes from**: every branch that reads an external response (a status code, an empty
> body, an error field) and acts on one meaning of it needs evidence — a captured response, `notes.md`, a script
> run. No evidence → `question`, naming the other meanings the response can carry and the run that settles it.
> Extra defensive handling of an input nobody has observed goes to «Declined to judge». Under 400 words.

**Standards axis:**

> Report per file:line (a) every breach of a documented rule, citing file + rule; (b) every baseline smell, named,
> with the hunk quoted. Label each by the harm it causes («Labels»): a smell is at most a `nitpick`. Skip what the
> linter autofixes. Under 400 words.

**Layers and modules** (both read `docs/agents/code-rules.md` «Layers»):

> **Layers.** A unit in the wrong layer is an `issue` even when the code works. Its harm: the logic is reachable only
> through one entry point (an HTTP request, a command), and the next entry point copies it. An entry point validates
> input, calls the layer that owns the work, and returns a response. Report an entry point that holds logic another
> layer owns, or builds its result from several queries.
>
> **Module boundaries.** The diff imports a helper from another domain's module. The helper holds no rule of that
> domain → `question`: the helper now serves two domains and moves to a shared module. Name the helper, its consumers
> and one or two candidate modules; the developer picks one. A helper that holds the other domain's rules stays where it
> is: the import is then a correct dependency.
>
> A design choice with more than one sound answer (which module owns a unit, which layer does a job) → `question` with
> your pick and its cost.

**Feature flags** — only when `docs/agents/issue-tracker.md` «Conventions» says `Feature flags: used`. Add it to the
Spec axis:

> **Flag off is the old path.** For each new or changed hunk, ask whether it runs with the flag off. It runs → `issue`
> "needs flag": quote the line and name what the actor gets without the feature, such as an extra query or an external
> request. Read the callees too. Equivalence is uncertain (queries, ordering, external calls, side effects) →
> `question` "possible: needs flag", naming the concrete risk. Judge reachability with measure:
>
> - Code that reads a value that only flagged code creates in the same run, and that nothing stores, needs no gate of
>   its own.
> - Code that reads a stored value (a DB field, a JSON key, a cache, a session) needs a gate. The flag can go off after
>   some actors already have the value, and an ungated reader then runs for them.
> - A schema change and a migration ship without a flag. A missing gate there is no finding.
>
> Tests cover the flag-on path. A missing flag-off test is no finding.
