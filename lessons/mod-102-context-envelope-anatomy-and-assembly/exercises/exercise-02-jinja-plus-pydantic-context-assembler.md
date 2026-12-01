# exercise-02: Jinja Plus Pydantic Context Assembler

**Estimated effort:** 4 hours

## Objective

Implement the `envelope` package sketched in chapter 03: a typed,
tested context assembler that builds the envelope for one real
feature and emits payloads for at least two of the three provider
surfaces (Anthropic Messages + OpenAI Chat Completions, Anthropic +
OpenAI Responses, or any pair). This exercise is the heart of mod-102;
if only one deliverable from this module survives into your portfolio,
it should be this one.

## Prerequisites

- Chapter `03-jinja-pydantic-assembler.md` read end-to-end.
- Exercise 01 complete — you need the slot-to-field mapping internalised.
- Toolchain from mod-101 exercise 04 working.

## What to produce

A small Python package in your sandbox repo with this shape (names
are a suggestion):

```
envelope/
  __init__.py
  models.py             # Pydantic slot models + EnvelopeContext
  templates/
    system_persona.md.j2
    user_turn.md.j2
    ...                  # one template per text slot
  assemble.py           # Jinja env + per-provider adapters
  invariants.py         # per-slot validators (tokens, provenance)
tests/
  fixtures/
    <feature>_v1.json   # one representative EnvelopeContext input
  snapshots/
    <feature>_anthropic_v1.json
    <feature>_openai_v1.json
  test_envelope_snapshot.py
  test_invariants.py
```

Requirements (hard):

1. **Typed slot models.** `models.py` defines a Pydantic model for
   each slot your feature uses *and* an `EnvelopeContext` that
   composes them. Every piece of content has a declared source and
   version (`Provenance` type from chapter 03 or equivalent).
2. **Per-slot invariants.** At minimum:
   - a maximum-length constraint on the system slot's policy text,
   - a max-items constraint on the retrieved-docs list,
   - a required-field constraint on at least one slot's provenance.
3. **Jinja templates with `StrictUndefined`.** A missing variable is
   a raised exception, not a silent empty string.
4. **Two provider adapters.** At least two of
   `assemble_anthropic`, `assemble_openai_chat`, `assemble_openai_responses`,
   `assemble_gemini`. Each is a pure function of `EnvelopeContext`.
5. **Snapshot test.** `test_envelope_snapshot.py` renders the payload
   for your fixture and compares against a committed snapshot. The
   test fails loudly on *any* envelope change; reviewers can read the
   diff.
6. **Invariant tests.** `test_invariants.py` has:
   - a case that passes validation,
   - a case that fails due to max-length,
   - a case that fails due to missing provenance.

Requirements (soft but strongly recommended):

- Post-render token-budget check using the appropriate provider's
  token counter (chapter 03's `_check_tokens` sketch).
- Cache-marker placement is explicit in the Anthropic adapter.
- End-user attribution is set (OpenAI `user=` or Anthropic
  `metadata.user_id=`).

The feature can be either:

- The feature you inventoried in mod-101 exercise 05, extended to an
  assembler.
- A small open-source LLM example (support bot, code assistant,
  analytics copilot) you have cloned and read.
- A fresh toy feature of your choice.

## Starter guidance

- Begin from the fixture, not the model. Write an example JSON file
  of the input first (`tests/fixtures/<feature>_v1.json`). Then
  build the Pydantic models that parse it. If the model is painful
  to write, the fixture is wrong.
- Keep adapters **thin**. The adapters should look mechanical to a
  reader — "slot X from context goes to field Y on the payload."
  All logic should live in the typed models or the templates.
- Resist the urge to add every slot. If your feature uses six slots,
  build models and templates for those six and no more. Scaffolding
  the remaining slots is a stretch.
- Snapshot the payload as `json.dumps(..., indent=2, sort_keys=True,
  default=str)` so whitespace and key order are stable across machines.
- Run the Anthropic `messages.count_tokens` endpoint against the
  rendered system block once; record the number in the snapshot or
  a separate fixture. You will compare against this in mod-106.
- Treat your assembler as a *library*. Put nothing inside `if __name__
  == "__main__"` guards except an optional CLI; the assembler is
  called from tests and from downstream code, not run as a script.

## Acceptance criteria

- The package exists at the committed path and `pip install -e .` (or
  equivalent) succeeds.
- `pytest` runs green on the fixture + snapshot + invariant tests.
- Both provider adapters produce payloads that are *shape-correct*
  for the provider. (You do not need to actually call the provider;
  constructing the kwargs is enough. If you do call, record the
  response id in a comment.)
- Every slot the feature uses has a provenance field on its model and
  the field is populated in the fixture.
- Snapshot file is committed and matches the current renderer output.
- Invariant tests cover a valid case plus at least two failure cases.
- README.md in the package root documents: feature purpose, slots
  used, how to run tests, where to add a new slot.

## Stretch goals

- Add the third provider adapter. Keep the models and templates shared;
  only the adapter changes.
- Add a *second* fixture representing a different tenant / configuration
  of the same feature (different policy text, different retrieval
  results). Confirm the snapshot test correctly rejects accidental
  cross-tenant changes.
- Add a token-budget invariant to `invariants.py` using the
  appropriate provider's counter. Commit a test that triggers the
  budget failure on a deliberately oversized fixture.
- Put the assembler behind an HTTP endpoint (`/assemble/<feature>`)
  with Starlette or Flask, returning the payload for debugging in a
  browser. Not production; design-review-friendly.
- Add a tool-result turn to the fixture (slot 5) and extend the
  adapters to render it correctly across providers. Add a snapshot
  specifically for the tool-result pairing invariant (chapter 01).
