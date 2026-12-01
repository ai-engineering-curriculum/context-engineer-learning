# exercise-04: Phoenix Trace-Tag Attribution Walkthrough

**Estimated effort:** 2–3 hours

## Objective

Produce the **attribution walkthrough** — the deliverable-4
artefact mod-108 ch. 05 names. Instrument your workload's
assembler with the chapter-05 slot-tag schema, pipe traces into
Arize Phoenix, run **one** of the three canonical attribution
queries end-to-end against **one** regression (real or
contrived), and walk the result back to a specific envelope
item.

This is the moment the ch. 02–03 numbers get connected to the
ch. 05 slot. A regression investigation that previously said
"recall dropped" should, after this exercise, say "recall
dropped because `corpus/42.md#chunk-7@chunker-v2` moved from
position 3 to position 11 and sat in the dead zone."

## Prerequisites

- Chapter `05-phoenix-and-trace-tag-attribution.md` read.
- Exercise 01 and exercise 03 complete — you need calls with
  Ragas scores and at least one variant comparison already in
  hand.
- The mod-102 assembler available in your workload (or a
  minimal substitute you can own for this exercise).
- Arize Phoenix running locally (`pip install
  arize-phoenix` and `phoenix.launch_app()`) or a hosted
  instance you have access to.
- OpenTelemetry Python SDK installed (`opentelemetry-sdk`,
  `opentelemetry-exporter-otlp`) and configured to point at
  Phoenix's OTLP collector.
- Budget: minimal — you are instrumenting and re-running
  existing calls, not sweeping. Phoenix itself is free
  (open-source).

## What to produce

```
notes/mod-108/
  phoenix-attribution/
    assembler_patch.py           # the mod-102 assembler, slot-tagged
    phoenix_bootstrap.py         # Phoenix + OTLP setup
    traces_export/               # exported trace(s) from the regression run
    attribution_notebook.ipynb   # the query walkthrough (screenshots or inline)
    walkthrough.md               # the headline deliverable (the narrated story)
    slot_schema.md               # the project's slot-tag schema (copy of ch. 05 + local notes)
    pins.yaml                    # Phoenix version, OTel version, assembler SHA
```

## The slot-tag schema — minimum required attributes

Chapter 05 proposes the schema; this exercise installs it.
Required on every `context.item.{i}.*` set:

| Key | Value | Required? |
|---|---|---|
| `context.item.{i}.slot` | `retrieval` / `memory` / `tool_def` / `system` / `shot` / `user` / `cache_boundary` / `compression` | Yes |
| `context.item.{i}.item_id` | Stable string id | Yes |
| `context.item.{i}.version` | Content version / hash | Yes |
| `context.item.{i}.position` | Integer position in envelope | Yes |
| `context.item.{i}.source` | Source system (retriever name, memory tier, MCP server id) | Where applicable |

Record in `slot_schema.md` which slots your workload actually
uses — the eight listed are the superset.

## Which attribution query to run

Pick **one** of the three canonical queries from chapter 05;
choose based on what the exercise-03 sweep (or your actual
production) surfaced:

| Query | When to pick it | Expected answer shape |
|---|---|---|
| **Q1 — which chunk did the regression hinge on** | Exercise-03 sweep showed a per-row loss; you want to know which retrieved chunk is responsible. | A chunk `item_id` + version and a position delta. |
| **Q2 — lost-in-the-middle materialised** | You suspect ordering (not content) is the problem; the retrieval set is unchanged between runs. | A position bucket where metric scores sag; the chapter-01 U-shape visible on *your* stack. |
| **Q3 — which tool version hurt tool-choice** | A tool definition or MCP server changed; tool-choice accuracy moved. | A tool-def `version` and the tool-choice correctness rate conditional on it. |

If none of the three fit your setup cleanly, pick the closest
and state the adjustment in `walkthrough.md`.

## Steps

1. **Install Phoenix + OTel.** Follow Phoenix's local-launch
   instructions. Verify the OTLP endpoint is reachable from
   your pipeline. Record versions in `pins.yaml`.
2. **Patch the assembler.** Add the slot-tag attributes to
   the current OpenTelemetry span at envelope-render time
   (chapter 05 shape). Keep this in `assembler_patch.py`.
3. **Pick (or contrive) the regression.** Two options:
   - **Natural:** take a sweep variant from exercise 03 that
     lost against the baseline. Re-run both envelopes with
     Phoenix instrumented; attribute the loss.
   - **Contrived:** add a known-bad change to the envelope
     (e.g., prepend 50 irrelevant chunks to shove the real
     answer into the dead zone; or change a tool version to
     a clearly-worse description). Re-run; attribute.
4. **Re-run the eval with Phoenix enabled.** Verify traces
   land. In the Phoenix UI, confirm that the
   `context.item.*` attributes are visible on the `llm.chat`
   span.
5. **Run the attribution query.** Use Phoenix's query UI (or
   its Python SDK) to group / filter / aggregate per
   chapter 05. Save screenshots or notebook output.
6. **Walk the result back to a mod-slot.** The headline
   output of the exercise: a specific envelope item (with
   id, version, position) named as the culprit, with a
   one-paragraph explanation of the mod-slot it belongs to
   and the mod-chapter the fix lives in.
7. **Write `walkthrough.md`** per the acceptance criteria.

## What to read before touching the editor

- Chapter 05 of this module.
- Arize Phoenix documentation — "Instrument your application
  with OpenTelemetry" and the Ragas evaluator integration.
- The OpenTelemetry GenAI semantic conventions (cite the
  stable version at your capture date).
- Your workload's mod-102 assembler source — the patch goes
  *inside* it, not after rendering.

## Acceptance criteria

- `pins.yaml` captures Phoenix version, OTel SDK version,
  model id (reused from exercises 01–03), capture date,
  assembler SHA.
- `assembler_patch.py` attaches the full slot-tag schema
  (`slot`, `item_id`, `version`, `position`, and `source`
  where applicable) **before** envelope rendering, on every
  item that goes into the envelope. Items that are
  synthesised at call time (summarised memory, compressed
  blocks) carry a version derived from their content hash.
- `slot_schema.md` documents the subset of the eight slots
  your workload uses.
- Phoenix is wired to receive traces; `traces_export/`
  contains at least two runs (baseline + regression) exported
  for reproducibility.
- `attribution_notebook.ipynb` (or an equivalent Markdown
  walkthrough) shows:
  1. **Baseline vs. regression trace summary.** The two runs
     side-by-side with their aggregate scores.
  2. **The chosen attribution query.** Which of Q1 / Q2 / Q3
     you ran; the Phoenix filter / groupby / aggregate.
  3. **The query output.** Screenshot or table. The culprit
     identified by `(slot, item_id, version, position)`.
- `walkthrough.md` contains:
  1. **Regression summary.** One paragraph: the loss, the
     per-row size, the suspected slot.
  2. **The attribution story in 3 steps:** metric points at
     a slot, Phoenix query points at an item, the item
     explains the loss.
  3. **The item's mod-slot and the fix's mod-chapter.** One
     sentence: *the regression traces to the mod-107 ch. 02
     ladder cold-tier rewrite dropping the acronym at
     turn 14; the fix is a keep-rule in the ladder config.*
  4. **Three attribution-hygiene bugs this walkthrough
     avoided.** Named from chapter 05 (tagging after
     rendering, unversioned items, scores without envelope
     snapshot); each with a sentence on *how* this run
     avoided it.
- At least one attribution query is executed **end-to-end** —
  not described, actually run — with the output in the
  notebook.
- The envelope item identified as the culprit is named with
  its stable `item_id` **and** its `version`. "Chunk 7" alone
  is insufficient; `corpus/42.md#chunk-7@chunker-v2` is the
  right shape.

## Stretch goals

- **Run all three canonical queries, not just one.** Even if
  only one fits the regression, the other two are useful
  dry runs. Save their outputs.
- **Wire the Phoenix Ragas evaluator.** Phoenix ships a
  `RagasEvaluator` that reads traces and writes Ragas scores
  back as attributes. Install it; verify the ch. 02 scores
  land on the trace. This is the natural precursor to the
  exercise-05 CI gate pulling scores directly from Phoenix
  rather than running Ragas standalone.
- **Session-scoped attribution.** Add a `session.id` span
  attribute and re-run across a multi-turn conversation.
  Attribute a session-level regression (across many calls)
  back to a memory entry that failed. This is the mod-110
  stepping stone.
- **Second observability backend.** Export the same traces
  to LangSmith or Langfuse. Verify the slot-tag schema
  survives the different backend. Confirms the schema is
  backend-agnostic, as it should be if OTel-shaped.
- **Attribution template.** Codify your workflow into a short
  playbook — "when a Ragas delta points at recall, open
  Phoenix with query Q1 at these filters". Three such
  playbooks (one per canonical query) is the artefact mod-110
  and mod-111 will consume.
