# exercise-04: Structured Output Schemas and Validation Strategy

**Estimated effort:** 2 hours

## Objective

Author structured-output schemas for the feature you built in
exercise 02 on *all three* provider surfaces — JSON Schema for OpenAI
Structured Outputs, response schema for Google Gemini, tool-as-schema
for Anthropic — plus the Pydantic validator that runs on the caller
side regardless of provider. Document and justify the retry-on-invalid
policy you ship.

## Prerequisites

- Chapter `05-structured-output-schemas.md` read.
- Exercise 02 complete — you need the feature's outputs defined.
- `pydantic` v2 installed.
- At least one provider's API key configured (two or three if you
  want to *call* the schemas, not just construct them).

## What to produce

Three artefacts in your exercise-02 repo:

### 1. Three schemas plus a Pydantic validator

In `envelope/schemas.py` (or equivalent):

1. **One Pydantic model** for the feature's output
   (`FeatureOutput` or similar). This is the single source of truth.
   It carries field-level validators (`Field(min_length=...,
   ge=..., le=...)`), semantic validators (`@model_validator`), and
   a `schema_version: Literal["v1"]` tag.
2. **An OpenAI Structured Outputs schema** derived from or hand-written
   to match the Pydantic model. Pass it via `response_format` on a
   Chat Completions or Responses request.
3. **A Google Gemini response schema** (OpenAPI subset) matching the
   Pydantic model. Pass it via `response_schema` +
   `response_mime_type`.
4. **An Anthropic tool-as-schema** — a tool whose `input_schema` is
   the Pydantic shape, used with `tool_choice: {"type": "tool",
   "name": "..."}`.

At least two of the three provider paths must actually run against
the provider and produce a response that validates. The third can be
shape-only if you don't have an account.

### 2. Validation and retry policy module

In `envelope/validate.py`:

1. **`validate_output(raw)`** — accepts the raw provider response
   (text / tool_use.input / parsed JSON) and returns a validated
   `FeatureOutput`. Uses Pydantic for shape validation plus any
   semantic invariants your feature needs (e.g., "every cited chunk
   id must appear in the input `runbooks` list").
2. **`call_and_validate(provider, payload, *, max_parse_retries: int = 1)`**
   — a wrapper that calls the provider, validates, and retries on
   parse errors only. Semantic errors (your custom
   `@model_validator`) do *not* retry — they raise.
3. **Tests** in `tests/test_validate.py`:
   - a valid-output test that round-trips through the validator,
   - a parse-error test that a stubbed "bad JSON" input causes
     exactly one retry,
   - a semantic-error test that a bad citation causes a hard
     failure (no retry),
   - a budget test that no more than `max_parse_retries` retries
     actually happen.

Use a stub LM for the retry tests. Do not actually call the provider
in unit tests.

### 3. Design-review note

A short markdown note (`notes/mod-102/structured-output-<feature>.md`)
that documents:

1. **Which schema path is in production per provider** (constrained
   decoding where supported, tool-as-schema on Anthropic).
2. **Which invariants Pydantic enforces** and which the provider's
   schema enforces (there will be overlap and gaps — list both).
3. **The retry policy**, expressed as four lines:
   - which errors retry,
   - how many times,
   - whether the retry is in-conversation or a fresh call,
   - what is logged on retry.
4. **The failure story.** What happens in your feature when the
   output fails validation after all retries? (A hard 5xx? A
   fallback response? A human-in-the-loop queue?) One paragraph.

## Starter guidance

- Start by hand-writing the JSON Schema for the OpenAI path. Keep it
  closed (`additionalProperties: false`), bounded (`maxItems`,
  `minimum`, `maximum`), and tagged with `schema_version`. The
  Pydantic model should enforce the same invariants.
- Pydantic v2 can emit a JSON Schema via `model_json_schema()`. Try
  it as a starting point, but *inspect* the output — strict mode on
  OpenAI rejects some JSON Schema features (`$defs`, certain `anyOf`
  shapes). Hand-edit if needed.
- For Gemini, keep in mind the types are uppercase (`STRING`,
  `OBJECT`) and the schema is OpenAPI-subset, not JSON Schema. The
  `genai.types.Schema` helper is useful.
- For Anthropic, the tool's `input_schema` is JSON Schema. Set
  `tool_choice={"type": "tool", "name": "..."}` to force the output
  shape.
- Build retries with a counter, not with an exception-retry decorator.
  You want precise control over which exceptions retry (parse-shape
  only) and the ability to assert exact retry count in tests.
- Keep the stub LM in tests dead-simple — a class with a `__call__`
  that returns successive canned outputs from a list. You are
  testing the retry *policy*, not the provider.

## Acceptance criteria

- `envelope/schemas.py` exports: a Pydantic `FeatureOutput`, an
  OpenAI JSON schema dict, a Gemini `response_schema`, and an
  Anthropic tool definition.
- Two of the three provider paths actually run against the provider
  and return a validator-accepted response; a short snippet of each
  response is pasted in the design note.
- `envelope/validate.py` has `validate_output` and
  `call_and_validate` with the retry semantics specified.
- `pytest` runs green on the valid, parse-error, semantic-error, and
  retry-budget tests.
- Design note at the committed path has all four numbered sections
  and names the failure-mode story in one paragraph.
- No retry on semantic errors; a test proves this.

## Stretch goals

- Implement the semantic validator ("citations must come from the
  input") as a separate callable so exercise 05 can reuse it in the
  contract diagram.
- Add a schema-version migration: define `FeatureOutput_v2` with one
  added optional field, have the validator accept both versions, and
  write the migration test.
- Add a *structured error* return shape for tool-side failures
  (mod-105 preview): a `tool_result` content block whose payload is
  `{"error": {"code": "...", "message": "..."}}`, which the model
  can see and reason about.
- Use DSPy's output-field typing from exercise 03 as the schema
  source: have DSPy's typed outputs validated by the same Pydantic
  model. If the shapes drift, the test catches it.
- Compare provider error messages when the schema is violated. On
  which provider is the diagnostic most actionable? Record the
  comparison; it informs mod-108's eval error-handling.
