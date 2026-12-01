# exercise-01: Tool Definition Authoring With Behavioural Delta

**Estimated effort:** 3 hours

## Objective

Author at least three tool definitions for the feature you've been
carrying since mod-103 exercise 01. Build the behavioural-delta harness
from chapter 02. Run it against at least one field-level change
(baseline → variant). Commit the delta table and a short decision note
explaining which variant ships and why.

The deliverable is not "the perfect tool definitions." It is "I built
the authoring interface from chapter 01, I measured a field-level
change with real metrics, and I can explain the tradeoff in a decision
note."

## Prerequisites

- Chapter `01-tool-definitions-as-a-context-slot.md` read — the
  `ToolDefinition` / `ArgumentSpec` / `ToolSlot` / `ToolRegistry` types
  committed to your sandbox repo (typically under `tools/types.py`).
- Chapter `02-field-level-behavioural-delta.md` read.
- Access to one chat-completion provider SDK with tool-use support
  (Anthropic Messages API, OpenAI Chat Completions / Responses API,
  Google Gemini). Pin one for the whole exercise.
- A tokeniser for your chosen provider.
- The same feature / workload you used in mod-103 and mod-104.

## What to read

Before touching the editor, read:

- Your provider's current tool-use documentation (linked from
  `../resources.md`).
- The chapter-02 "best-practices" section, plus one vendor
  best-practices page.

## What to produce

```
notes/mod-105/
  tool-authoring-note.md
tools/
  types.py                      # ch. 01 types (if not already there)
  <feature>_tools.py            # your three+ tool definitions
  renderer.py                   # provider-specific rendering
  delta_harness.py              # ch. 02 harness
  fixtures/
    <feature>_eval_cases.yaml   # the frozen workload
scripts/
  run_delta_ablation.py         # one ablation run end-to-end
```

### `notes/mod-105/tool-authoring-note.md` — the authoring note

Required sections:

1. **The feature + its tools, in one paragraph.** Name the three
   tools you authored. State for each one what it does, who calls
   its backend, and what the expected use is. ≤ 150 words.
2. **The ownership split.** One bullet per tool answering: who owns
   the function behind it, where the schema lives, which field
   changes require a version bump. Mirror the chapter-01
   hand-off paragraph.
3. **The ablation table.** The chapter-02 metrics (selection rate,
   argument grounding, unsafe emit, loop rate, p95 latency,
   tokens / call) for baseline vs. your chosen variant.
4. **The decision.** One paragraph: which variant shipped, which did
   not, which trade-off matters most for your feature. ≤ 200 words.

### `tools/<feature>_tools.py` — the tool definitions

At least three tools. For each:

- Instantiate `ToolDefinition` with every field populated — `name`,
  `description`, `arguments` (as `ArgumentSpec` list), `category`,
  `callable`, `version`, `cost_class`.
- Write the `description` to the chapter-02 four-job rubric: what it
  does, when to use, when NOT to use, pair / alternative. At least
  one tool must have a non-trivial negative-selection sentence.
- Write per-argument `description` strings to the three-job rubric:
  meaning, example value, format constraint.
- At least one tool must use `enum` on a small closed set. At least
  one must use a constrained type (`integer`, `format: email`, or
  similar).

Example seed (adapt to your feature, do not copy verbatim):

```python
from tools.types import ToolDefinition, ArgumentSpec

search_tickets = ToolDefinition(
    name="search_support_tickets",
    description="...",       # four-job description per ch. 02
    arguments=[
        ArgumentSpec(name="natural_language_query", json_schema={
            "type": "string", "description": "..."}, required=True),
        ArgumentSpec(name="status", json_schema={
            "type": "string", "enum": ["open", "in_progress", "closed"],
            "description": "..."}, required=False),
    ],
    category="retrieval",
    callable=search_tickets_impl,
    version="1.0.0",
    cost_class="cheap",
)
```

### `tools/renderer.py` — provider rendering

A function `render_for_provider(slot: ToolSlot, provider: str) ->
list[dict]` that converts the provider-agnostic `ToolSlot` into the
provider's native shape (Anthropic `tool_use`, OpenAI function, or
Gemini `function_declarations`). Supporting one provider is enough;
structure it so adding a second provider is trivial.

### `tools/delta_harness.py` — the measurement harness

Implement the chapter-02 harness:

- `EvalCase(query, expected_tool, expected_args=None)`.
- `CallResult(tool, args, error, latency_ms, tokens_in, tokens_out)`.
- `Metrics(selection_rate, arg_grounding, unsafe_emit, loop_rate,
  p95_latency_ms, mean_tokens_per_call)`.
- `run_variant(registry, model_call, cases, tool_slot, system_prompt)
  -> Metrics`.

Lock the provider parameters down for determinism: `temperature=0`,
same seed if the provider accepts one.

### `tools/fixtures/<feature>_eval_cases.yaml` — the workload

At least 20 cases. Each case has:

- `query` — the user turn as a string.
- `expected_tool` — the tool name the model should call (or `null`
  for "no tool needed; model should respond directly").
- `expected_args` — optional argument values for argument-grounding
  measurement.

Spread the cases across:

- happy-path calls for each tool,
- at least 2 cases that should produce "no tool" (the model should
  answer directly),
- at least 2 cases that are ambiguous between two tools and test
  selection,
- at least 2 cases with values that stress argument encoding (ZIP
  with ZIP+4, timestamps in weird formats, etc.).

### `scripts/run_delta_ablation.py` — the ablation run

One script that:

1. Instantiates the registry with the three tools.
2. Runs the baseline (everything as-shipped).
3. Runs the variant (one field changed — e.g., add negative-selection
   sentence to one tool's description, or rename an argument from
   `q` to `natural_language_query`).
4. Prints the metrics table for both variants.
5. Emits a JSONL log of every call for replay.

## Steps

1. Pick the three tools. If your feature does not obviously have
   three, invent plausible ones — the exercise is about the
   authoring and measurement, not the specific domain.
2. Author the three `ToolDefinition` objects. Write the descriptions
   deliberately; do not stub.
3. Write the `fixtures/<feature>_eval_cases.yaml` *before* you tune
   the descriptions. The cases are the ground truth; tuning
   descriptions against metrics you have not committed is cheating.
4. Implement `delta_harness.py` and `render_for_provider(...)` enough
   to run the baseline end-to-end on a handful of cases.
5. Run the baseline on all cases. Commit the baseline metrics.
6. Change exactly one field on one tool. Run the variant. Commit the
   variant metrics.
7. Write the decision note. If the delta is tiny, say so — "no
   measurable change, shipping for readability" is a valid outcome.

## Acceptance criteria

- `notes/mod-105/tool-authoring-note.md` contains all four required
  sections. The ablation table has real numbers from your workload.
- `tools/<feature>_tools.py` instantiates at least three
  `ToolDefinition` objects. Every one has a populated `description`,
  per-argument `description`s, a `category`, a `callable`, and a
  `version`.
- `tools/fixtures/<feature>_eval_cases.yaml` contains ≥ 20 cases
  covering the four scenario types above.
- `tools/delta_harness.py` computes the six chapter-02 metrics. Each
  metric has a unit test over a fixture pair of expected vs. actual
  call records.
- `scripts/run_delta_ablation.py` prints a baseline and a variant
  table on the same workload. Running it twice produces the same
  numbers (determinism).
- Every tool has a non-empty `version` string. Changing the
  description of a tool bumps the version (spot-check: a stale version
  is a lint failure).

## Stretch goals

- Add a second provider's render path. Confirm the same three tools
  render to a valid tool block in both. Note any schema differences.
- Run the ablation on two model tiers (e.g., a small + a large model
  from the same provider). Note whether the field change moves the
  smaller model more.
- Instrument the harness to also report the per-case breakdown so you
  can see *which* cases regressed under the variant, not just the
  aggregate.
- Add a lint: a `check_tool_defs.py` that fails if any `description`
  is < 40 characters or has no negative-selection sentence.
- Measure the tool-block token cost on the full catalogue and feed it
  into `ToolDefinition.tokens`. Mod-106 will want this.
