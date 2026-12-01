# Phoenix and Trace-Tag Attribution

## Motivation

Chapters 02–04 built the measurement side of the module:
Ragas metrics for the four context-shaped questions, Promptfoo
sweeps for envelope variant comparisons, long-context pressure
tests for length-shaped regressions. Every one of those
produces *scores*. None of them, on their own, answers the
question a regression investigation really wants:

> *Which specific item in the envelope — this chunk, that tool
> definition, that memory entry, that few-shot example — was
> responsible for the win or the loss?*

This is the **attribution** question, and it is the question the
context engineer uniquely owns. Retrieval engineers attribute
to the retriever; model-eval engineers attribute to the model;
prompt engineers attribute to the prompt text. A context
engineer attributes to a *slot and item* of the envelope.

Chapter 05 is the chapter that installs the tooling. Arize
Phoenix — the open-source LLM-observability platform from Arize
— is the reference implementation. It supports OpenTelemetry's
GenAI semantic conventions (mod-111 picks that up at depth),
ships Ragas evaluators natively, and lets you tag every context
item with the mod-slot it belongs to. The combination — the
ch. 02 metric set on top of Phoenix traces tagged by slot — is
what makes "which item moved the score" a query, not a guess.

## The attribution question, concretely

Two framings for the same question:

**End-task framing.** "The agent gave the wrong answer on this
call. The Ragas recall score is 0.42 (low). Which specific
chunk, memory entry, or tool definition missing or present in
the envelope caused the recall to drop?"

**Variant-sweep framing.** "Variant v3 of the envelope beat
variant v0 by 7 points of context recall. What specifically about
v3 did the work — the new rerank, the new ladder, or the
reordered tool-definition block?"

Both framings reduce to: *given the per-call scores and the
per-call envelope contents, which envelope item correlates with
the score change?* The pieces required to answer this:

1. **A trace of every call** that captures the full envelope,
   the response, and the scores.
2. **A tag on every context item** marking which mod-slot it
   came from (retrieval, memory, tool-def, system, shot, cache
   boundary, compression).
3. **A query interface** that can group by tag and compute
   score deltas conditioned on item presence / absence /
   order / version.

Phoenix provides (1) via OTel-shaped spans, (3) via its query
UI and SDK, and gives you the hook for (2) — the tags are your
job to populate, following a schema this chapter proposes.

## OpenTelemetry GenAI conventions, in one picture

Phoenix (and LangSmith / Langfuse) all converge on OpenTelemetry's
GenAI semantic conventions: a standard set of span names and
attribute keys for LLM calls. The convention names the shapes
you will tag against:

```
                         span: agent.run
                         │
                         │  session.id, user.id
                         │
   ┌─────────────────────┴───────────────────────┐
   │                                             │
   span: retriever.query                   span: llm.chat
   │  gen_ai.operation: retrieval          │  gen_ai.operation: chat
   │  retrieval.query                      │  gen_ai.request.model
   │  retrieval.documents.count            │  gen_ai.usage.input_tokens
   │                                       │  gen_ai.usage.output_tokens
   │  ┌────────────────────┐               │
   │  │ embedded docs      │               │  ┌─────────────────────┐
   │  │ (per-doc attrs)    │               │  │ messages (per-role) │
   │  │   retrieval.       │               │  │   role, content     │
   │  │   document.id      │               │  │   tool_calls        │
   │  │   retrieval.       │               │  └─────────────────────┘
   │  │   document.score   │
   │  └────────────────────┘
```

The convention gives you a stable place to hang everything a
mod-108 attribution query will later group on: `session.id`,
`gen_ai.request.model`, token usage, retrieval document ids,
scores. The convention does *not* give you mod-slot tags
(retrieval vs. memory vs. tool-def vs. shot) — those are a
mod-108 extension layered on top.

<!-- needs-research: confirm the current OTel GenAI semantic
conventions attribute namespace against the live spec on
capture date. The namespace moved from `gen_ai.*` to
`gen_ai.*` final between 2024 and 2025; cite the stable
version. -->

## The mod-108 slot-tag schema

Every context item that enters the envelope should carry a tag
that identifies its mod-slot and enough metadata to attribute
against. The schema this module proposes is a small, reusable
set of attribute keys:

| Attribute key | Values | What it answers |
|---|---|---|
| `context.slot` | `retrieval` / `memory` / `tool_def` / `system` / `shot` / `user` / `cache_boundary` / `compression` | Which of the twelve mod-slots this item fills. |
| `context.slot.item_id` | string | A stable identifier for *this specific item* (chunk id, memory id, tool name + version, shot id). |
| `context.slot.version` | string | A version / hash for the item's content. Changes when the content changes. |
| `context.slot.position` | int | Position in the assembled envelope (0-indexed). Enables lost-in-the-middle analysis. |
| `context.slot.source` | string | Where this item came from (retriever name, memory tier, MCP server id, few-shot bank name). |

Rendered against the OTel span tree:

```
span: llm.chat
├─ gen_ai.request.model = claude-sonnet-4-5
├─ gen_ai.usage.input_tokens = 18400
├─ context.item[0].slot = "system"
├─ context.item[0].item_id = "system_preamble"
├─ context.item[0].version = "sha256:abcd…"
├─ context.item[0].position = 0
├─ context.item[1].slot = "tool_def"
├─ context.item[1].item_id = "list_files@v3"
├─ context.item[1].version = "sha256:1234…"
├─ context.item[1].position = 1
├─ context.item[4].slot = "retrieval"
├─ context.item[4].item_id = "corpus/42.md#chunk-7"
├─ context.item[4].version = "chunker-v2:tokens-200-400"
├─ context.item[4].position = 11
├─ context.item[4].source = "bm25+dense-rerank"
└─ …
```

Two things the schema enforces:

1. **Every context item is addressable by `(slot, item_id,
   version)`.** You can ask: "all calls where
   `corpus/42.md#chunk-7@chunker-v2` was present, grouped by
   position, with p50 and p10 context recall." That is the
   attribution query. Without the schema, that question is a
   data-cleaning project.
2. **Position is first-class.** Lost-in-the-middle regressions
   (mod-107 ch. 01) are attribution queries conditioned on
   `context.slot.position`. The schema makes them trivial.

## Instrumenting the envelope — where to add the tags

The tags should be set in the **assembler**, not downstream of
it. Mod-102's typed assembler is the natural home. Pseudocode
shape:

```python
# In the mod-102 assembler. Pin OTel + Phoenix SDK versions.
from opentelemetry import trace

tracer = trace.get_tracer("context-engineer")

def assemble(question: str, chunks: list[Chunk], tools: list[ToolDef],
             memory: list[MemoryItem], shots: list[Shot],
             system_preamble: SystemPreamble) -> Envelope:
    items = []  # ordered list of context items

    # 1. system
    items.append(SlotItem(slot="system", item_id="system_preamble",
                          version=system_preamble.version,
                          content=system_preamble.text))

    # 2. tool definitions
    for t in tools:
        items.append(SlotItem(slot="tool_def", item_id=f"{t.name}@{t.version}",
                              version=t.content_hash, content=t.spec,
                              source="mcp:" + t.server_id))

    # 3. memory (ordered by mod-104 ladder)
    for m in memory:
        items.append(SlotItem(slot="memory", item_id=m.id,
                              version=m.version, content=m.text,
                              source=f"mem_tier:{m.tier}"))

    # 4. retrieval (ordered after mod-107 ladder)
    for c in chunks:
        items.append(SlotItem(slot="retrieval", item_id=c.chunk_id,
                              version=c.chunker_version, content=c.text,
                              source=c.retriever_name))

    # 5. few-shot examples
    for s in shots:
        items.append(SlotItem(slot="shot", item_id=s.id,
                              version=s.bank_version, content=s.text))

    # 6. user turn
    items.append(SlotItem(slot="user", item_id="user_turn",
                          version=None, content=question))

    envelope = render(items)

    # Tag the current span with the full slot inventory.
    span = trace.get_current_span()
    for i, it in enumerate(items):
        span.set_attribute(f"context.item.{i}.slot", it.slot)
        span.set_attribute(f"context.item.{i}.item_id", it.item_id)
        if it.version is not None:
            span.set_attribute(f"context.item.{i}.version", it.version)
        span.set_attribute(f"context.item.{i}.position", i)
        if it.source is not None:
            span.set_attribute(f"context.item.{i}.source", it.source)

    return envelope
```

Three things the instrumentation makes concrete:

1. **Tags happen in the assembler, not the model-call wrapper.**
   The assembler is the only place with access to the *typed*
   items. By the time the string envelope exists, the slot
   information is gone.
2. **`version` is the attribution primitive.** Ragas scores
   conditioned on `context.item.*.version` is how you catch "the
   tool-definition shortening regressed tool-choice"-shaped
   bugs. Without versions, each regression is a bisect.
3. **The attributes are flat `.{i}.slot` keys, not nested
   lists.** OTel SDKs serialise flat attributes cleanly; nested
   data has worse support across backends. Phoenix handles
   both; many others only handle flat.

## Phoenix — the attribution queries you will actually run

Phoenix exposes a trace store and a query UI. Three attribution
queries that cover most of the mod-108 workflow:

### Query 1 — "which chunk did the regression hinge on"

Scenario: context recall dropped from 0.78 to 0.69 between two
envelope versions. The question: which chunk was the dominant
culprit?

Shape:

- Filter: calls between timestamps T0 and T1 (the regression
  window).
- Group by: `context.item.*.item_id` where `slot == "retrieval"`.
- Aggregate: delta in `ragas.context_recall` conditional on
  item presence / absence.

Reading: the item with the largest *negative* delta when
*absent* is the chunk that used to carry the signal. The item
with the largest *positive* delta when *present* is the noise
chunk that got added.

### Query 2 — "lost in the middle, materialised"

Scenario: a design-review wants to know whether the retrieval
block's ordering sits in the dead zone.

Shape:

- Group by: `context.item.*.position` where `slot == "retrieval"`.
- Aggregate: mean `ragas.faithfulness` per position bucket.
- Compare: positions 0–20 %, 20–40 %, 40–60 %, 60–80 %, 80–100 %.

Reading: the U-shape (or absence thereof) is right there as a
Phoenix chart. The mod-107 ch. 01 dead-zone claim becomes a
measurement on your stack.

### Query 3 — "which tool version hurt tool-choice"

Scenario: tool-choice accuracy dropped on an MCP server update.

Shape:

- Filter: calls where a tool was called.
- Group by: `context.item.*.version` where `slot == "tool_def"
  and item_id startswith "list_files"`.
- Aggregate: tool-choice correctness (custom eval), count of
  calls.

Reading: the version column tells you whether the regression
hits the old def, the new def, or both. If it is only the new
def, the version diff is the answer.

Three rules the queries share:

1. **Every attribution query is `group by (slot, item_id,
   version, position)` + aggregate a score.** Internalising
   that shape makes new attribution questions trivial to
   formulate.
2. **Phoenix's Ragas evaluator attaches scores to the trace
   natively.** Phoenix ships a `RagasEvaluator` that reads
   traces, runs Ragas, and writes the scores back into the
   trace as attributes. The Ragas numbers live next to the
   envelope that produced them.
3. **Session-scoped queries need `session.id`.** Attribution
   across multi-step agent runs (mod-110) requires session-level
   grouping; the ch. 05 schema puts it on the parent span.

## The two-step attribution workflow

A context engineer investigating a regression using the full
mod-108 posture:

1. **Step 1 — localise to a slot.** Read the Ragas scores
   (ch. 02) and the Promptfoo sweep deltas (ch. 03). Use the
   chapter-01 mapping — precision → retrieval/chunker, recall →
   retrieval/ladder, faithfulness → preamble/ordering,
   sufficiency → corpus/memory. Rule *in or out* each slot.
2. **Step 2 — localise to an item.** Open Phoenix. Run the
   matching attribution query from the three above. The item
   id and version are the answer; the position and source are
   the "why".

Steps 1 and 2 together compress a regression investigation from
"spend a day bisecting" to "an hour, with evidence". Chapter 06
is the automation that catches the regression before merge;
chapter 05 is the investigation protocol for when it slips
through.

## Attribution hygiene — the most common failure modes

Three recurring attribution-hygiene bugs a context engineer
should not commit:

### Bug 1 — tagging after rendering

The assembler renders the envelope string, then the model-call
wrapper tries to recover the slot of each item by parsing. This
is *lossy* — formatting changes make the parsing unreliable, and
compressed items (mod-107 ch. 04) often cannot be parsed back
to slots at all. **Always tag before rendering.**

### Bug 2 — unversioned items

An item has `item_id = "corpus/42.md#chunk-7"` with no `version`.
When the chunker changes, the id stays the same, so the trace
store conflates two different items under one id. Aggregates
look clean but mean different things. **Always include a
content version.**

### Bug 3 — scores without their envelope snapshot

The Ragas score lives on the span; the envelope that produced
it does not. When a judge is upgraded or a new metric is
added, rerunning the eval on the historical trace is
impossible. **Store the rendered envelope on the span** (or in
an object store with a span-referenced URI). Mod-111 picks up
the full replay posture; mod-108 needs at least the envelope
reference.

## What this chapter is *not* teaching

- **Not the full observability stack.** Dashboards, SLOs, alert
  rules, cost tracking at program scope — mod-111 (context
  observability and replay) is where the broader posture
  lives. Mod-108 uses Phoenix for *attribution*; mod-111
  uses it for *replay and regression capture*.
- **Not the online eval posture.** Running judges / rubrics on
  live traffic as it flows is `ai-eval-engineer`'s online-eval
  deliverable. Phoenix supports it; the methodology depth is
  the peer handoff.
- **Not a Phoenix feature tour.** Phoenix ships prompt
  playgrounds, dataset management, experiment UIs, and more;
  the mod-108 slice is traces + Ragas evaluators + the query
  UI. Cite the Phoenix docs for the rest.
- **Not agent-trajectory attribution.** Attributing a
  multi-step agent run to a specific step is mod-110's
  territory, building on this chapter's single-call schema.

## Summary

- Attribution answers the question the metric set and the
  pressure tests can't: *which specific envelope item was
  responsible for the win or the loss.*
- The attribution primitive is a tag schema: `(slot, item_id,
  version, position, source)` on every context item in every
  trace. Tags happen in the assembler, before rendering.
- OpenTelemetry's GenAI semantic conventions provide the span
  shape; the mod-108 slot tags extend it with envelope-shaped
  attribution keys.
- Arize Phoenix is the reference backend: it ingests OTel
  traces, ships a native Ragas evaluator, and supports
  group-by-attribute queries. The three attribution queries
  (which chunk, lost-in-the-middle, which tool version) cover
  the bulk of the workflow.
- Attribution hygiene has three recurring failure modes —
  tagging after rendering, unversioned items, scores without
  the envelope snapshot. All three are avoidable by
  instrumenting the assembler, not the call wrapper.

Chapter 06 picks up the automation side: wiring the ch. 02–05
posture into a CI job that gates envelope changes on a measured
delta, defends the thresholds, and surfaces regressions before
merge rather than after.
