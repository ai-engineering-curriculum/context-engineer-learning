# Field-Level Behavioural Delta

## Motivation

Chapter 01 named every field in a tool definition and claimed that each
one is context the model reads. This chapter does the work of defending
that claim field by field — what `name` changes, what `description`
changes, what the JSON-schema `type` and `enum` change, what argument
names and descriptions change — and lays down the ablation methodology
you use to *measure* the delta on your own stack.

This is the chapter the exercise 01 deliverable actually tests. If you
skip it and go straight to writing tool definitions, you will write them
on hunches, not on measured response. That is the posture mod-108 exists
to replace.

## Primary reading

The provider docs are the primary sources — vendors describe the
behavioural effect of each field explicitly in places:

- Anthropic — *Tool use with Claude.*
  <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>
- Anthropic — *How to implement tool use* (field-level guidance on name
  and description).
  <https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/implement-tool-use>
- OpenAI — *Function calling* guide.
  <https://platform.openai.com/docs/guides/function-calling>
- OpenAI — *Structured outputs* (the JSON-schema subset supported by
  `strict: true`).
  <https://platform.openai.com/docs/guides/structured-outputs>
- Google — *Function calling with the Gemini API.*
  <https://ai.google.dev/gemini-api/docs/function-calling>

Read the "best practices" section of each. They are the vendor's
checklist for field-level craft; your job is to defend that checklist on
*your* workload.

## The field-by-field inventory

Six surfaces of a tool definition behave differently. Each has a
distinct error mode when under-engineered.

### 1. The tool `name`

What the model sees: a token sequence like `search_tickets` or
`db.customer.search`. Models treat this as a strong prior on what the
tool does.

Craft rules, in priority order:

- **Make the verb explicit.** `search_tickets` beats `tickets`. The model
  resolves disambiguation between similarly-named tools on the verb.
- **Scope the noun.** `search_support_tickets` beats `search_tickets`
  when another `search_product_catalog` tool exists. Models confuse
  bare `search` tools across domains.
- **Use snake_case consistently.** Mixing `searchTickets` and
  `send_email` in one catalog increases wrong-tool rate marginally; the
  cost of consistency is zero.
- **Avoid numeric or version suffixes in the name itself.** `search_v2` as
  the live name carries the v1/v2 split into every call. Use the `version`
  field on `ToolDefinition` (chapter 01) for this — not the model-visible
  name.
- **Do not reuse a name across incompatible shapes.** If `search` used to
  accept `{query: str, k: int}` and now accepts `{natural_language: str,
  filters: dict}`, rename. Model priors from cached / frequent patterns
  persist across argument-schema changes.

### 2. The tool `description`

The free-text prose at the tool level. The highest-leverage field in the
whole definition.

A description does four jobs, in this order:

1. **Say what the tool does in one sentence.**
2. **Say when to use it.** Positive selection: "Use when the user asks
   about …"
3. **Say when NOT to use it.** Negative selection: "Do not use for …"
4. **Point at its pair / alternative.** "For X, use `tool_y` instead."

A worked contrast:

**Under-engineered:**
```
description: "Searches the database."
```
Why this fails: no scoping, no selection cue, no negative. If the catalog
contains any other `search` tool, selection rate drops noticeably.

**Engineered:**
```
description: |
  Searches the customer-support ticket database by natural-language
  query. Use when the user asks about a specific support case, a ticket
  status, a case ID like "CS-12345", or any question about past customer
  issues.

  Do NOT use for:
    - product documentation (use `search_product_docs` instead)
    - internal engineering tickets (use `search_jira` instead)
    - questions about customers' purchase history (use `search_orders`)

  Returns up to 10 tickets with id, summary, status, and last-update
  timestamp. For full ticket bodies, call `get_ticket(id=...)` after.
```
Why this works: scopes the noun, lists both positive and negative
selection cues, points at pairs, and previews the return shape so the
model can plan the next step.

Length tradeoffs: longer descriptions cost tokens on every call (every
rendered-tool-block hits the cache boundary in mod-106). A reasonable
rule is "use the shortest description that measurably moves selection
rate on your eval set." Chapter 03 adds the ablation; chapter 06 adds
the token-cost accounting.

### 3. JSON-schema `type`, `enum`, and `format`

The argument-level type field constrains what the model emits. The model
reads it both as a hint and (for strict / constrained decoding) as a
hard constraint.

High-leverage moves:

- **Use `enum` for small closed sets.** `status: {"type": "string",
  "enum": ["open", "in_progress", "closed"]}` is dramatically more
  reliable than `status: {"type": "string", "description": "one of
  open/in_progress/closed"}`. Constrained decoding will not even emit
  the wrong token.
- **Use `integer` over `number` when you mean integer.** Models will emit
  `1.0` under `number` surprisingly often. If the backend wants an int,
  type it as int.
- **Use `format: "date-time"` or `format: "email"` when the field has a
  standard format.** Provider decoders honour these as hints or as hard
  constraints.
- **Use `minimum` / `maximum` / `minLength` / `maxLength` sparingly but
  deliberately.** These constrain generation; they also serve as
  documentation the model reads.
- **Prefer explicit `required` lists over defaults for load-bearing
  arguments.** A model that *forgets* to pass `subject_id` is a scope-leak
  bug (cf. mod-104); making it `required` makes the mistake impossible to
  emit in strict mode and much rarer otherwise.

A note on `additionalProperties: false`: OpenAI strict mode requires it,
and it is good practice everywhere. The alternative — a schema that
tolerates extra properties — invites the model to invent argument names
when it is uncertain. Reject at the schema layer.

### 4. Argument names

The argument name is a token the model emits; models have strong priors
over short, conventional names.

Craft rules:

- **Describe the content, not the encoding.** `zip_code` beats
  `string_val`. `natural_language_query` beats `q`. `customer_id` beats
  `id`.
- **Match the domain vocabulary.** If the backend calls them "cases,"
  call the argument `case_id`. If users call them "tickets," use
  `ticket_id` consistently.
- **Prefer explicit units in the name.** `duration_seconds` beats
  `duration`. `max_results_per_page` beats `limit`. The model will emit
  values consistent with the implied unit.
- **Reserve one-letter names for genuine mathematical quantities.** `k`
  is fine for "number of neighbours in a k-NN"; `q` for a query is not
  — it is domain-vocabulary.

### 5. Per-argument `description`

The free-text prose at each argument field. The second-highest-leverage
field after the tool-level description.

Each argument description does three jobs:

1. **Say what the field means in one sentence.**
2. **Give one example value.**
3. **State the format or encoding constraint.**

Worked contrast:

**Under-engineered:**
```json
"zip_code": {"type": "string", "description": "zip code"}
```

**Engineered:**
```json
"zip_code": {
  "type": "string",
  "description": "The 5-digit US ZIP code, e.g. '94103'. Do NOT include country, region, or ZIP+4 extension. For non-US addresses, call `get_weather_international` instead."
}
```

Notice the "do NOT" line. Anti-patterns in argument values — leading
country codes, trailing extensions, concatenated with commas — are
model-frequent, and naming them explicitly removes most of the rate.

### 6. Tool-level docstring / examples (where supported)

Some surfaces — notably Anthropic's prompt-level docs and OpenAI's
`examples` conventions — allow or encourage example invocations alongside
the schema. Where not supported directly in the schema, the companion
system-slot block (chapter 01) is where examples live.

An example renders as a few-shot pair:

> *User:* "What's the weather in San Francisco today?"
> *Call:* `get_weather(zip_code="94103", units="imperial")`

Two or three such examples on the tool's hardest cases (ambiguous
inputs, boundary cases) are usually more valuable than another paragraph
of prose. Keep them under the token budget set by chapter 06.

## The companion system-slot wording

Slot 5 does not stand alone. Mod-101 put the *instructions about tools*
into slot 1 (system prompt), with a canonical shape:

```
You have access to the following tools:

- search_support_tickets: Find customer support tickets by natural-language query.
- get_ticket: Retrieve the full body of a ticket by id.
- send_followup_email: Send a follow-up email to a customer about a ticket.

Guidelines for tool use:
  - Prefer `search_support_tickets` when the user references a case by
    description; prefer `get_ticket` only when the user references a
    specific ticket id.
  - Do NOT send a follow-up email without first confirming the ticket id
    with the user.
  - If the user asks about a case but none is found, say so plainly — do
    not invent ticket ids.
```

This is not optional: the slot-5 JSON block has the *schema*; the
slot-1 block has the *policy over the set*. Behavioural ablation
(exercise 01) measures them together.

## The ablation methodology — measure, don't guess

The claim "description changed; selection improved" is only trustworthy
if you measured it. The methodology:

1. **Freeze a workload.** 20–100 user queries that exercise the catalog.
   Queries should be stable across runs — commit them as fixtures.
2. **Label expected tool calls.** For each query, the expected tool name
   and (for a stricter eval) the expected argument values. Label by hand;
   stability of labels across annotators is worth more than scale here.
3. **Freeze everything else.** Model, model parameters, system prompt,
   tool set. The only variable is the field under test.
4. **Run the baseline.** Record (a) **selection rate** — did the model
   call the expected tool, (b) **argument-grounding** — did the arguments
   match the expected values, (c) **unsafe-emit rate** — did the model
   emit an invalid or hallucinated argument, (d) **loop rate** — did the
   model call the same tool twice in a row with similar arguments, (e)
   **p50 and p95 latency**, (f) **tokens per call**.
5. **Change one field.** Rename `q` to `natural_language_query`. Add a
   negative-selection sentence to the description. Narrow `status` from
   string to enum. One field per run.
6. **Re-run on the same fixtures.** Record the same six metrics.
7. **Report the delta.** Even if the delta is "no measurable change,"
   that is the finding — ship the change for readability reasons or revert
   it.

Minimum table shape per ablation:

| Variant | Selection rate | Arg. grounding | Unsafe emit | Loop rate | p95 latency | Tokens/call |
|---|---|---|---|---|---|---|
| baseline | 0.72 | 0.81 | 0.04 | 0.02 | 1.8 s | 4280 |
| + negative-selection sentence | 0.84 | 0.86 | 0.04 | 0.02 | 1.9 s | 4340 |

A deliberate pattern: many of these metrics move only marginally per
field. The point of the table is that **you can tell when a change
regresses** the workload, not that every change is a big win. Exercise 01
is where you build this scaffold once; chapter 03 reuses it.

## A sketch of the behavioural-delta harness

A deliberately minimal harness, built on the chapter-01 interface:

```python
# tools/delta_harness.py
from dataclasses import dataclass
from typing import Callable

from tools.types import ToolDefinition, ToolSlot, ToolRegistry       # ch. 01

@dataclass(frozen=True)
class EvalCase:
    query: str
    expected_tool: str
    expected_args: dict | None = None     # optional for argument-grounding

@dataclass(frozen=True)
class CallResult:
    tool: str | None
    args: dict | None
    error: str | None
    latency_ms: int
    tokens_in: int
    tokens_out: int

@dataclass(frozen=True)
class Metrics:
    selection_rate: float
    arg_grounding: float
    unsafe_emit: float
    loop_rate: float
    p95_latency_ms: int
    mean_tokens_per_call: int

def run_variant(
    registry: ToolRegistry,
    model_call: Callable[[list[dict], list[dict]], CallResult],
    cases: list[EvalCase],
    tool_slot: ToolSlot,
    system_prompt: str,
) -> Metrics:
    results: list[CallResult] = []
    for case in cases:
        rendered = registry.render("anthropic", tool_slot)      # or openai / gemini
        results.append(model_call(
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": case.query},
            ],
            tools=rendered,
        ))
    return summarise(cases, results)
```

Three things to lock down when you build this:

- **Determinism.** Pin `temperature=0` (or the provider's "greedy" mode
  if exposed). Every behavioural-delta claim depends on the model output
  being the same for the same input.
- **Isolation.** One run, one field change. If you touch both the tool
  description *and* the companion system-slot wording in the same run,
  you cannot attribute the delta.
- **Tokens as a first-class metric.** Chapter 06 will come back to this
  when deciding what to ship; a 2-percentage-point selection-rate gain
  that triples your token-per-call is not necessarily a win.

Exercise 01 ships this harness against your feature.

## Pitfalls specific to tool-definition authoring

- **Writing the description for yourself, not the model.** "Note: this
  tool is deprecated internally but still works for X" is readable to a
  human reviewer and misleading to the model. Write the model-facing
  prose for the *model's decision*, and move engineering annotations
  elsewhere.
- **Overloaded tools.** A `do_thing` that takes an `action: "create" |
  "update" | "delete"` argument is three tools pretending to be one. The
  model's selection rate on the `action` argument is noticeably worse
  than its selection rate across three well-named tools. Split.
- **Argument explosion.** Once a tool accepts more than ~6 arguments,
  argument-grounding deteriorates. Factor into sub-tools or wrap
  compound arguments as objects with their own schema.
- **Inconsistent naming across the catalog.** If 80 % of tools take
  `customer_id` and 20 % take `user_id` for the same concept, the model
  mis-fills about that fraction of the time. Fix the naming, don't rely
  on the description to disambiguate.
- **Over-reliance on `strict: true`.** Strict / constrained decoding
  guarantees schema conformance, not semantic correctness. "The model
  emitted a 5-digit ZIP" and "the model emitted the *right* 5-digit ZIP"
  are different measurements. Use both strict mode *and* behavioural
  evals.
- **Not versioning.** When you change a `description`, the cache (mod-106)
  invalidates, the telemetry (mod-111) needs a new label, and downstream
  evals need re-running. The `version` field on `ToolDefinition`
  (chapter 01) makes this bookkeeping explicit.

## Summary

- Every field of a tool definition is context the model reads. The six
  surfaces are the tool `name`, the tool `description`, the per-argument
  schema (`type`, `enum`, `format`), argument names, per-argument
  `description`, and tool-level examples.
- The description does four jobs: what the tool does, when to use it,
  when NOT to use it, and what to use instead. Argument descriptions do
  three: meaning, example value, format constraint.
- Companion system-slot wording (slot 1) carries the *policy over the set*
  and co-moves with slot 5.
- Behavioural delta is measured, not inferred: freeze a workload, label
  expected calls, change one field at a time, record selection rate,
  argument grounding, unsafe emit, loop rate, latency, tokens.
- Pitfalls: writing descriptions for humans, overloaded tools, argument
  explosion, inconsistent naming, over-reliance on strict mode, missing
  version bumps.

Chapter 03 picks up the next question: given a catalog, which tools
should enter slot 5 on *this* call? That is tool selection and pruning.
