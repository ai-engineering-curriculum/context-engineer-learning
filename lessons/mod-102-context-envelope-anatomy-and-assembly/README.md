# mod-102-context-envelope-anatomy-and-assembly: Context Envelope Anatomy and Assembly

**Estimated effort:** 14 hours

The second module of the Context Engineer track. Builds on the one-page
slot inventory from mod-101 and turns it into a working, typed, tested
context assembler across Anthropic, OpenAI (Chat Completions and
Responses), and Google Gemini — with per-slot invariants, structured
outputs, and an explicit pre/in/post-call contract.

## Learning objectives

- Read the message-role conventions for Anthropic Messages, OpenAI Chat
  Completions / Responses, and Google Gemini — system, user, assistant,
  tool, developer, cache-control, metadata — at a level sufficient to
  translate any application requirement into the correct slot.
- Author context-assembly code using Jinja templates with Pydantic-typed
  context variables, enforcing per-slot invariants (max tokens, required
  fields, source-provenance tag).
- Compose context with DSPy-shape primitives (signatures, modules,
  predictors) as an alternative to string-templating when the pipeline
  needs optimisation.
- Author structured-output schemas (JSON Schema, OpenAI Structured
  Outputs, Anthropic tool-result shaping) and defend the choice between
  schema-constrained decoding, post-hoc validation, and retry-on-invalid.
- Distinguish pre-call context (system, instructions, retrieved docs,
  few-shot) from in-call context (user turn, tool-result turn) from
  post-call context (assistant turn feeding the next step) — and write
  the assembly contract each requires.

## Chapters

- [`01-message-role-conventions-across-providers.md`](01-message-role-conventions-across-providers.md)
  — the roles (system, developer, user, assistant, tool) as each
  provider actually accepts them, plus request-level fields (metadata,
  decoding, caching).
- [`02-slot-to-role-translation.md`](02-slot-to-role-translation.md)
  — the twelve envelope slots from mod-101, each mapped to its exact
  field on Anthropic, OpenAI, and Google.
- [`03-jinja-pydantic-assembler.md`](03-jinja-pydantic-assembler.md)
  — the Jinja + Pydantic assembler pattern: typed slot models, strict
  templates, pure provider adapters, per-slot invariants, snapshot
  tests.
- [`04-dspy-signature-assembly.md`](04-dspy-signature-assembly.md)
  — DSPy signatures and modules as the compilable alternative; when
  optimisation justifies the switch away from string templating.
- [`05-structured-output-schemas.md`](05-structured-output-schemas.md)
  — the three provider surfaces (OpenAI Structured Outputs, Gemini
  response schema, Anthropic tool-as-schema) and the three strategies
  (schema-constrained decoding, post-hoc validation, retry-on-invalid).
- [`06-pre-in-post-call-context-contract.md`](06-pre-in-post-call-context-contract.md)
  — the pre-call / in-call / post-call split; what the assembly
  contract requires on each; how the three fit together across turns.
- [`07-what-this-module-ships.md`](07-what-this-module-ships.md)
  — the five concrete deliverables this module hands forward and the
  quality bar they must clear.

## Exercises

- [`exercise-01`](exercises/exercise-01-cross-provider-envelope-shape-walkthrough.md)
  — render the same slot inventory as a payload on all four provider
  surfaces (Anthropic Messages, OpenAI Chat Completions, OpenAI
  Responses, Google Gemini).
- [`exercise-02`](exercises/exercise-02-jinja-plus-pydantic-context-assembler.md)
  — build the typed Jinja + Pydantic assembler end to end with
  snapshot and invariant tests across two provider adapters.
- [`exercise-03`](exercises/exercise-03-dspy-signature-based-assembly-rewrite.md)
  — rewrite one slice of the assembler as a DSPy signature + module,
  run one optimiser pass, write the Jinja-vs-DSPy design note.
- [`exercise-04`](exercises/exercise-04-structured-output-schemas-and-validation-strategy.md)
  — author schemas on all three provider surfaces plus the Pydantic
  validator and the retry policy.
- [`exercise-05`](exercises/exercise-05-pre-call-in-call-post-call-contract-diagram.md)
  — produce the one-page pre/in/post-call contract diagram for one
  real feature across two or more turns.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent content
  cycles.
- `quizzes/` — knowledge checks land here on subsequent content
  cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — provider
reference docs (Anthropic Messages, OpenAI Chat Completions and
Responses, Google Gemini), structured-output docs, caching docs, Jinja,
Pydantic, and DSPy references.

## Next

Mod-103 ([`../mod-103-retrieval-into-context`](../mod-103-retrieval-into-context))
picks up slot 6 (retrieved documents) and plugs a retrieval pipeline
behind the typed slot field this module ships. Mod-104 does the same
for slot 7 (memory). Both modules read the pre/in/post-call contract
diagram from exercise 05 as the integration spec.
