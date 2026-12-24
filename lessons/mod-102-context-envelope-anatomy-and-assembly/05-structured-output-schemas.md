# Structured Output Schemas and Validation Strategies

## Motivation

Slot 9 of the envelope — structured output schema — is where the model's
response stops being prose and starts being an API contract. Every LLM
feature that feeds downstream code (routing, UI rendering, workflow
triggers, database writes) hits this slot. Get it right and the downstream
code is boring; get it wrong and you spend production time writing regex
patches against prose.

This chapter covers the three provider surfaces for structured output —
JSON Schema on OpenAI, response schemas on Google Gemini, tool-as-schema
on Anthropic — and the three *strategies* you choose between on every
feature: schema-constrained decoding, post-hoc validation, and
retry-on-invalid. The goal is not to memorise shapes but to be able to
defend a choice in a design review.

## Three strategies, one picture

Call the provider with a desired output shape. What can enforce the shape?

| Strategy | How it works | Primary cost | Primary benefit |
|---|---|---|---|
| **Schema-constrained decoding** | Provider restricts the token-generation process to only emit tokens that keep the output a valid instance of the declared schema. | Supported shapes are a subset of JSON Schema; some features refused. | The response is schema-valid on the first try, by construction. |
| **Post-hoc validation** | Provider returns free-form output (usually prose asking for JSON). Caller parses and validates. On failure, surface an error. | On failure the whole call is wasted; latency gets variable. | Full schema expressivity; works on any provider. |
| **Retry-on-invalid** | Variant of post-hoc. On parse/validation failure, feed the error back to the model and ask for a corrected output. | Costs doubling or more on the (hopefully rare) retry path. | Reasonable floor behaviour; absorbs occasional model drift. |

Most production stacks use a **layered** version: schema-constrained
decoding when the provider supports it, post-hoc validation always (because
schemas are expressive enough to pass but semantically wrong), and
retry-on-invalid *only* when the validation failure is likely transient
(parse errors, trivial type mismatches), never for semantic failures.

The rest of the chapter grounds each strategy on a provider.

## Strategy 1: schema-constrained decoding

### OpenAI Structured Outputs

OpenAI's Structured Outputs feature lets you pass a JSON Schema on the
request and have the provider guarantee a schema-valid response. The
docs are the authoritative reference:
<https://platform.openai.com/docs/guides/structured-outputs>.

On Chat Completions:

```python
schema = {
    "type": "object",
    "properties": {
        "draft": {"type": "string"},
        "confidence": {"type": "number", "minimum": 0, "maximum": 1},
        "citations": {
            "type": "array",
            "items": {"type": "string"},
            "minItems": 0,
        },
    },
    "required": ["draft", "confidence", "citations"],
    "additionalProperties": False,
}

resp = client.chat.completions.create(
    model="gpt-4o",
    messages=[...],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "SupportDraft",
            "schema": schema,
            "strict": True,
        },
    },
)
draft = json.loads(resp.choices[0].message.content)
```

What `strict: True` enforces: the output is a valid JSON instance of the
schema. What it does *not* enforce: that `draft` is non-empty, that
`citations` refer to real documents, or that `confidence` reflects the
model's actual belief. Semantics are still yours to check.

Supported subset: OpenAI's structured outputs accepts only a specific
subset of JSON Schema. You can usually assume support for `type`,
`properties`, `required`, `enum`, `anyOf`, arrays with `items`, numeric
ranges, and `additionalProperties: false`. Features like
`patternProperties`, arbitrary `$ref`, and some recursive schemas can be
restricted. For the authoritative list of supported keywords and the
nesting/property caps, see the "Supported schemas" section of the OpenAI
Structured Outputs guide:
<https://developers.openai.com/api/docs/guides/structured-outputs>.

### Google Gemini response schemas

Gemini accepts a schema on the `GenerateContentConfig` as `response_schema`
(an OpenAPI-subset schema) paired with
`response_mime_type = "application/json"`:

```python
from google import genai
from google.genai import types

schema = {
    "type": "OBJECT",
    "properties": {
        "draft": {"type": "STRING"},
        "confidence": {"type": "NUMBER"},
        "citations": {"type": "ARRAY", "items": {"type": "STRING"}},
    },
    "required": ["draft", "confidence", "citations"],
}

resp = client.models.generate_content(
    model="gemini-2.5-pro",
    contents=[...],
    config=types.GenerateContentConfig(
        system_instruction="...",
        response_mime_type="application/json",
        response_schema=schema,
    ),
)
draft = json.loads(resp.text)
```

Caveat: Gemini uses the OpenAPI Schema *subset* defined in the Gemini API
docs, which is close to but not identical with JSON Schema. Types are
`STRING`/`NUMBER`/`OBJECT`/`ARRAY`/`BOOLEAN`/`INTEGER` (uppercase). Use the
Google docs as source:
<https://ai.google.dev/gemini-api/docs/structured-output>.

### Anthropic: tool-as-schema

Anthropic Messages does not advertise a direct JSON-Schema-constrained
decoding mode. The idiomatic pattern is **"tool as schema":** declare a
tool whose `input_schema` is the desired output, and set `tool_choice` to
force that tool. The model's response is a `tool_use` content block whose
`input` is your structured payload.

```python
tool = {
    "name": "return_draft",
    "description": "Return the structured draft response.",
    "input_schema": {
        "type": "object",
        "properties": {
            "draft": {"type": "string"},
            "confidence": {"type": "number", "minimum": 0, "maximum": 1},
            "citations": {"type": "array", "items": {"type": "string"}},
        },
        "required": ["draft", "confidence", "citations"],
    },
}

resp = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    system=[...],
    tools=[tool],
    tool_choice={"type": "tool", "name": "return_draft"},
    messages=[...],
)

# The response's first content block is a tool_use; `input` is your dict.
tool_use = next(b for b in resp.content if b.type == "tool_use")
payload = tool_use.input
```

Pros: works today, uses Anthropic's own tool-schema path (which has
first-class treatment inside the model). Cons: the response shape is a
tool-call, not a plain text message, and your downstream code has to know
that. Document this in your assembler.

Anthropic now also documents a direct response-schema surface:
request-level `output_config.format` with `type: "json_schema"`, which
constrains decoding to a JSON Schema you supply. See
<https://platform.claude.com/docs/en/build-with-claude/structured-outputs/format-api-responses>.
The tool-as-schema pattern above remains an idiomatic alternative and is
the path quoted in older Anthropic examples.

### Structured outputs with DSPy

DSPy's signature output fields are the schema. DSPy picks the best
available strategy for the configured provider — constrained decoding when
supported, formatted free-text parsing otherwise — and retries on parse
failure. You don't author the schema separately; the Pydantic / typed
Python types on the signature are the schema.

## Strategy 2: post-hoc validation

Even when schema-constrained decoding is available, you still want
post-hoc validation on the caller's side. Reasons:

- **Schema valid ≠ semantically valid.** Nothing in a schema says
  "citations must refer to the runbook chunks in the input"; a
  schema-valid response can still cite non-existent chunks.
- **Schemas are subsets.** If your schema uses features the provider's
  constrained decoder doesn't support, you have to fall back to prose +
  validation anyway.
- **Portability.** The same validation code works when you port between
  providers.

Pydantic is the obvious tool:

```python
from pydantic import BaseModel, Field


class SupportDraft(BaseModel):
    draft: str = Field(min_length=1)
    confidence: float = Field(ge=0.0, le=1.0)
    citations: list[str]

    def validate_against_input(self, retrieved_chunk_ids: set[str]):
        bad = [c for c in self.citations if c not in retrieved_chunk_ids]
        if bad:
            raise ValueError(f"citations reference unknown chunks: {bad}")
```

Invariants Pydantic cannot express (citations must come from the input,
`draft` language matches the user language, PII rules) go in explicit
`model_validator`s or a separate validator pass.

## Strategy 3: retry-on-invalid

When validation fails, two options:

- **Hard fail.** Surface an error upstream; the caller decides what to do.
- **Retry.** Re-call the model with the validation error appended, asking
  it to produce a corrected output.

Retry works best for **parse-shape** failures (the model put a trailing
comma, used the wrong type, omitted a required field) and is least useful
for **semantic** failures (citation refers to a chunk the model fabricated
— a retry will likely fabricate differently).

A minimal retry loop:

```python
from pydantic import ValidationError


def call_and_validate(assembled_payload, max_retries: int = 1):
    messages = list(assembled_payload["messages"])
    last_error: str | None = None

    for attempt in range(1 + max_retries):
        if last_error is not None:
            messages = messages + [
                {"role": "assistant", "content": "..."},  # last raw output
                {"role": "user", "content": (
                    f"The previous response failed validation: {last_error}. "
                    "Reply with a valid instance of the required schema."
                )},
            ]

        resp = client.messages.create(
            **{**assembled_payload, "messages": messages},
        )
        raw = _extract_json(resp)
        try:
            return SupportDraft.model_validate(raw)
        except ValidationError as e:
            last_error = str(e)

    raise RuntimeError(f"validation failed after retries: {last_error}")
```

Policy choices to make explicit in your assembler contract:

- How many retries?
- Which errors are retryable? (Parse yes; semantic no.)
- Is retry on the same conversation (a new user turn) or a fresh call?
- Is the retry counted against a user-facing latency budget?
- Is the pre-retry raw text recorded in your observability stack?

The default to pick in design review: at most one retry, only for parse
errors, same conversation, with a trace. More than that is a product
decision.

## Choosing a strategy

The decision tree is small:

1. **Is there a well-defined schema at all?** If not, go write one. Prose
   responses to downstream code are not an interface.
2. **Does the chosen provider support schema-constrained decoding for the
   schema you have?** If yes (OpenAI structured outputs, Gemini response
   schema, Anthropic tool-as-schema) — use it.
3. **Always add caller-side validation** (Pydantic). Schema validity is
   necessary, not sufficient.
4. **Add retry only where parse failures are the main failure mode** and
   the latency budget allows it. Otherwise prefer a hard fail and a
   surfaced error upstream.

A worked example of defending the choice:

> On the support-draft call, we use Anthropic's tool-as-schema path
> (`return_draft` tool, `tool_choice` forced) because the account is on
> Claude and Anthropic's tool JSON output is tightly shaped. We layer
> Pydantic validation on the caller side to enforce the invariants the
> schema cannot express — specifically, that every cited chunk id appeared
> in the input `runbooks`. We allow one retry for parse errors only
> (`ValidationError` on type / required / enum), not for the
> cited-chunk invariant, because a model that fabricates citations once
> tends to fabricate on retry too. All raw outputs are recorded by the
> observability layer (mod-111) regardless of whether validation passed.

That paragraph is the shape of a design-review-ready defence of the
strategy.

## Schema design tips (that aren't "use strict mode")

- **Prefer closed schemas.** `additionalProperties: false` wherever the
  provider supports it; `Literal`/`enum` for categorical fields.
- **Constrain numeric ranges.** `minimum` / `maximum` on anything that
  represents a bounded quantity (confidences, probabilities, counts).
- **Make arrays bounded.** `maxItems` on any list the downstream code
  loops over.
- **Tag with a schema version.** A top-level `schema_version` string
  in the output lets you detect drift in observability.
- **Keep the top-level object.** Even if the response is logically a
  list, wrap it in an object with one property. Easier evolution,
  better structured-output support across providers.

## Pitfalls

- **Schema and system-prompt drift.** The system prompt describes the
  output shape; the schema defines it. If they disagree, the model has
  two sources of truth and will pick the easier one. Keep them in sync
  or make the schema the single source and mention only *purpose* in the
  system prompt.
- **Mixing strategies within one call.** Don't ask for schema-constrained
  decoding *and* for Markdown formatting in the same response. Pick one
  output modality.
- **Letting Pydantic silently coerce.** Pydantic v2 coerces by default
  (strings to numbers, etc.). Use `strict=True` on the validator for
  fields where the type must match exactly.
- **Not validating when the provider claims to.** OpenAI Structured
  Outputs can still produce semantically wrong outputs; keep the Pydantic
  pass.

## Summary

- Slot 9 has three provider surfaces: OpenAI Structured Outputs (JSON
  Schema, `strict`), Gemini response schemas (OpenAPI subset), Anthropic
  tool-as-schema.
- There are three validation strategies: schema-constrained decoding,
  post-hoc validation, retry-on-invalid. The right production stack
  layers all three.
- Pydantic is the shared post-hoc validator across providers and the
  schema for DSPy signatures.
- Retry belongs on parse failures, not on semantic failures.
- Defend your strategy in design review; it is a choice, not a default.
