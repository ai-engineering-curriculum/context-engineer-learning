# exercise-03: DSPy Signature-Based Assembly Rewrite

**Estimated effort:** 3 hours

## Objective

Rewrite one slice of the assembler you built in exercise 02 as a DSPy
signature + module. Run at least one DSPy optimiser pass against a
tiny hand-built example set. Document the tradeoff vs. the Jinja +
Pydantic version in a short design note.

The point of this exercise is *not* that DSPy is better. The point is
that you can defend the choice either way after building both.

## Prerequisites

- Chapter `04-dspy-signature-assembly.md` read end-to-end.
- Exercise 02 complete — you need a working baseline to rewrite.
- `dspy-ai` installed (from mod-101 exercise 04).
- Access to at least one provider's API key configured for DSPy's
  `dspy.LM(...)` client.

## What to produce

Two artefacts:

### 1. A DSPy module alongside your existing assembler

A new file in your exercise-02 package (e.g.,
`envelope/dspy_variant.py`) that implements the *same feature* with a
DSPy signature. Requirements:

1. **A `dspy.Signature` class** with:
   - a module docstring that encodes the instructions (equivalent to
     your Jinja system slot),
   - a typed `InputField` for every input the feature consumes
     (user turn, retrieved docs, memory snapshot if used, etc.),
   - a typed `OutputField` for every output (`draft`, `confidence`,
     `citations`, or your feature's equivalent).
2. **A module instantiation.** `dspy.ChainOfThought(YourSignature)` or
   `dspy.Predict(YourSignature)` — pick the one that matches your
   feature.
3. **A runnable entry point** that takes the same `EnvelopeContext`
   from exercise 02 (or a slimmer version) and calls the DSPy
   predictor. Return the outputs as the same Pydantic result model
   your Jinja version returns, so downstream code sees the same
   shape.
4. **An optimiser pass.** Build a *tiny* `trainset`
   (3–10 `dspy.Example`s), define a trivial metric
   (`metric(example, prediction, trace=None) -> float`), compile with
   `dspy.teleprompt.BootstrapFewShot` (or the current equivalent),
   save the compiled artefact to disk (`compiled/<feature>.json`).
5. **Load the compiled artefact in the entry point** and confirm it
   runs end to end.

### 2. A design note (one page)

A short markdown note (`notes/mod-102/dspy-vs-jinja-<feature>.md`)
with three sections:

1. **What survived.** Which parts of the exercise-02 assembler stayed
   outside DSPy (Pydantic models, provenance, invariants, retrieval,
   memory, metadata).
2. **What moved.** Which slots DSPy now writes on your behalf
   (instructions, formatting, few-shots).
3. **Design-review defense.** Three sentences: in production, would
   you ship the Jinja version or the DSPy version for this feature,
   and why? Include the condition that would flip the decision (e.g.,
   "if we had a stable eval set with ≥100 examples, DSPy wins").

## Starter guidance

- Keep the DSPy slice *small*. If your exercise-02 feature uses six
  slots, do not try to express all six in one signature. Pick the
  "reasoning" slot — the one where the model is actually transforming
  inputs into outputs — and leave envelope plumbing in Pydantic.
- The `trainset` can be completely hand-built. Three examples is
  enough to see the optimiser do *something*. Do not spend a day on
  a realistic eval set — that is mod-108 territory.
- The metric for exercise 03 can be deliberately simple: exact match
  on a required field, membership of expected citations, length
  bounds. A real metric is mod-108 territory.
- Configure DSPy's LM to the same model you used in exercise 02 so
  behaviour differences are *envelope* differences, not *model*
  differences.
- If you cannot get the DSPy optimiser to produce a non-trivial
  improvement on a 3-example set, that is fine. Record the result,
  including the compiled JSON, in your artefact. This is itself a
  finding about when DSPy helps.
- Use `dspy.inspect_history()` (or the current equivalent in your
  installed DSPy version) to see the actual compiled prompt. Paste a
  truncated version into your design note so a reader can compare
  against your Jinja template.

## Acceptance criteria

- `envelope/dspy_variant.py` exists, imports cleanly, and runs end
  to end against at least one provider.
- Signature declares typed input and output fields; docstring is
  non-empty.
- A `trainset` of ≥ 3 `dspy.Example`s is committed; a `metric`
  function is defined.
- One optimiser pass runs and produces a saved compiled artefact
  (`compiled/<feature>.json` or equivalent).
- The entry point can load the compiled artefact and call it.
- Design note at the committed path has the three sections and names
  a concrete condition that would flip the Jinja-vs-DSPy decision.
- The Jinja + Pydantic assembler from exercise 02 still passes its
  snapshot and invariant tests — the DSPy variant is additive, not
  destructive.

## Stretch goals

- Swap the LM between providers (`dspy.LM("anthropic/...")` →
  `dspy.LM("openai/...")`) and re-run the same signature. Note
  which provider produces the closest output to your target without
  recompilation.
- Grow the `trainset` to 20+ examples and the metric to something
  less trivial (e.g., F1 of cited chunks vs. gold citations). Note
  whether the optimiser produces a measurably different compiled
  artefact.
- Hybridise: keep the DSPy signature for the reasoning slot and the
  Jinja assembler for the envelope plumbing. Produce a diagram of
  the two layers.
- Add observability (print the compiled prompt on every call; stash
  it alongside the response). This feeds mod-111.
- Try `dspy.MIPROv2` (or the current equivalent) as the optimiser
  instead of `BootstrapFewShot`. Compare compiled artefacts and
  metric scores.
