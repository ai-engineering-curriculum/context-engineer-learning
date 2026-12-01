# exercise-02: Cross-Call Continuity and Compaction Policy

**Estimated effort:** 2 hours

## Objective

Produce the **continuity and compaction policy** for the workflow
from exercise 01 — the chapter-03 and chapter-04 deliverables as
one integrated spec.

Specifically:

1. A **scratchpad schema** adapted to your workflow (chapter 03).
2. A **tool-result tiering table** naming which tool calls go
   inline, which go by reference, and which go cold (chapter 03).
3. A **failed-step annotation schema** and the rendering shape
   the next actor envelope will read (chapter 03).
4. A **compaction policy** with triggers, inputs, outputs, and
   the validators that enforce trust-tag integrity and
   failed-step preservation (chapter 04).
5. A **sample trajectory walked end-to-end** showing a compaction
   firing on realistic data, with the resulting envelope deltas
   visible.

A reviewer should read this spec and know, for any step in your
workflow, what the scratchpad looks like, what gets persisted
where, and when / how it gets compacted.

## Prerequisites

- Chapters `03-cross-call-continuity-and-scratchpad-contract.md`
  and `04-step-summary-compaction-between-phases.md` read.
- Exercise 01 shipped: you have per-phase envelopes defined for
  your workflow.
- Access to at least one *realistic* sample trajectory for your
  workflow — either a stored production trace or a hand-crafted
  one that represents a typical multi-step run.
- The chapter-02 trust-tag flow spec from exercise 01 to read
  against.

## What to produce

```
notes/mod-110/
  continuity/
    scratchpad-schema.py         # ScratchpadTurn + Scratchpad for this workflow
    tool-result-tiering.md       # the inline/reference/cold table
    failed-step-annotation.md    # the FailedStepAnnotation schema + rendering
    compaction-policy.md         # triggers, inputs, outputs
    compaction.py                # the `compact_phase(...)` implementation
    validators.py                # the tag-inheritance / failed-step validators
    sample-trajectory.jsonl      # the sample trajectory used for the walk
    walkthrough.md               # the end-to-end walk with deltas
```

## Steps

1. **Adapt the scratchpad schema.** Copy the chapter-03
   `ScratchpadTurn` and `Scratchpad` dataclasses into
   `scratchpad-schema.py` and adapt as needed for your
   workflow:
   - Any workflow-specific fields (e.g., `user_session_id`,
     `product_sku`, domain-specific identifiers).
   - Any workflow-specific trust tags beyond the chapter-03
     defaults.
   - Any workflow-specific role or phase enums.

2. **Build the tool-result tiering table.** For each tool in
   your workflow's tool inventory (from ex. 01's slot 5), name:
   - Typical result size (token count, lines, etc.).
   - Tier for a typical call (inline / reference / cold).
   - The threshold that would push it to a different tier.
   - Where the by-reference and cold results are stored.
   - How the reference handle is encoded in the scratchpad
     entry.

   Table shape (one row per tool):

   ```
   | Tool | Typical size | Default tier | Escalation threshold | Storage | Handle shape |
   |---|---|---|---|---|---|
   | search_docs | ~1500 tokens | inline | >3k tokens → reference | scratchpad | n/a |
   | read_file | ~5k tokens | reference | <500 tokens → inline | S3://... | `tool_result:<id>` |
   | ... | ... | ... | ... | ... | ... |
   ```

3. **Author the failed-step annotation schema.** Copy the
   chapter-03 `FailedStepAnnotation` and specialise the
   `failure_kind` enum for your workflow's actual failure modes
   (tool timeouts, schema-validation errors, rate limits,
   permission denials, wrong-answer flags from reviewers,
   repeat-loop detection, etc.). Name the detector for each
   kind.

   In `failed-step-annotation.md`, also show the rendering —
   what a failed-step annotation looks like when it is in the
   actor envelope's slot 3 on the next step. Include the
   example from chapter 03 adapted to your workflow's shape.

4. **Author the compaction policy.** In
   `compaction-policy.md`, specify:
   - **Triggers.** Which of the three (phase boundary, step
     threshold, token-budget pressure) apply, with specific
     thresholds. For step threshold: `COMPACT_EVERY = ?` and
     `KEEP_RAW_RECENT = ?` for your workflow. For budget
     pressure: what percentage of window fills.
   - **Model choice.** Same model, smaller model, or
     deterministic templater. Justify.
   - **Output schema.** The `CompactedSummary` from chapter
     04 adapted — what `plan_steps_executed` entries look
     like, what counts as a `key_fact_learned` in your domain,
     what shapes `failed_attempts` take.
   - **Trust-tag inheritance rule.** Verbatim from chapter 04:
     every input tag appears in `tag_inheritance`; summary
     carries `trust=compacted_summary`.

5. **Implement `compact_phase(...)`.** In `compaction.py`,
   write the function. Use the chapter-04 sketch as the
   starting point. Make it callable; do not just paste the
   sketch unchanged.

6. **Implement the validators.** In `validators.py`, implement
   at least:
   - `validate_tag_inheritance(summary, input_turns)` — fails
     if any input tag is missing from `summary.tag_inheritance`.
   - `validate_failed_step_coverage(summary, input_turns)` —
     fails if any `outcome="failed"` input turn is not covered
     in `summary.failed_attempts`.
   - `validate_token_bound(summary, max_tokens)` — fails if
     the summary exceeds the budget.

   Any additional workflow-specific validators (e.g.,
   "`key_facts_learned` entries must be quotes from tool
   results") are a bonus.

7. **Prepare the sample trajectory.** In
   `sample-trajectory.jsonl`, write out at least 8–12 turns
   representing one realistic run that includes:
   - At least one tool call whose result would be
     reference-tiered.
   - At least one failed step with an annotation.
   - A phase transition if your workflow has one (otherwise,
     a step-threshold trigger worth at compaction time).

   Each line is one `ScratchpadTurn` JSON record.

8. **Walk the trajectory.** In `walkthrough.md`:
   - Show the scratchpad at step N-1 (just before compaction).
   - Show the compaction call — which turns were input, what
     the summary turn looked like (paste the JSON).
   - Show the scratchpad at step N+1 (after compaction, with
     the summary turn and the kept-raw tail).
   - Show the actor envelope deltas: what slot 3 looked like
     before vs. after compaction, with token counts.
   - Confirm each validator from step 6 passed.

## Acceptance criteria

- `scratchpad-schema.py` compiles; a `ScratchpadTurn` can be
  constructed, serialised to JSON, and deserialised without
  loss.
- `tool-result-tiering.md` has at least one row per tool in
  the workflow's slot-5 inventory.
- `failed-step-annotation.md` names at least four distinct
  `failure_kind` values appropriate to the workflow's real
  failure modes.
- `compaction-policy.md` sets `COMPACT_EVERY` and
  `KEEP_RAW_RECENT` with specific values for the workflow and
  explains the choice.
- `compaction.py`'s `compact_phase(...)` runs against the
  sample trajectory and returns a valid summary turn.
- `validators.py` implements at least the three validators
  listed in step 6; all three pass on the sample walkthrough.
- `walkthrough.md` shows:
  - At least one failed-step annotation flowing from the raw
    turns to the compacted summary's `failed_attempts` and
    then into the next actor envelope.
  - At least one trust-tag inheritance across the compaction
    boundary (a `trust=tool_result` input turn's tag appears
    in `summary.tag_inheritance`).
  - Token-count deltas for the envelope slot 3 before and
    after compaction.
- Trust tags are never dropped: a reviewer reading the
  walkthrough can see the chain of custody from retrieved /
  tool_result turn to summary to next envelope.

## Stretch goals

- **Run the validators with a bad summary.** Hand-craft a
  summary that strips a tag or drops an annotation and
  confirm the validators reject it. The evidence that
  validators *fail safely* is as important as the evidence
  that they pass.
- **Cost report.** Instrument the compaction call with token
  usage and compare "cost per compaction" vs. "estimated
  savings over the subsequent k steps". The Manus lesson 1
  (ch. 07) argues this is the right economics model; ship
  the number.
- **Cross-reference mod-107 editing primitives.** If your
  compaction uses prompted summarisation, name which mod-107
  primitive the summariser is applying.
- **Second trajectory at 2× length.** Run the compaction on a
  longer sample (20+ turns) and confirm the policy triggers
  at the right boundaries — not once at the end but
  continuously.
- **Deterministic compaction variant.** For structured parts
  of the scratchpad (tool_results with known schemas), write
  a Python `compact_tool_results_deterministic(...)` that
  produces the same `key_facts_learned` entries without an
  LLM call. Measure the reduction in compaction LLM cost.
- **Tiering handle fetcher.** Implement `fetch_prior_turn(handle)`
  so the agent can retrieve cold-tier content on demand.
  Wire it as a tool definition the actor can call.
