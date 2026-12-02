# Trace Shape for Exact Reproducibility

## Motivation — forensic traces vs diagnostic traces

Chapter 03 named the instrumentation surface: the spans, the
`gen_ai.*` attributes, the envelope-bytes URI, the per-slot tags.
That chapter answered *what fields are on the span*. This
chapter answers a narrower, harder question: *given a span, can
a reviewer rebuild the call?*

Two altitudes of trace are in common use and they are not the
same artefact:

| Altitude | What it answers | Who reads it | Freshness |
|---|---|---|---|
| **Diagnostic trace** | "What was roughly going on in this call?" — latency, token counts, which retrieval ran, which tool was called. | On-call, dashboarding, SRE. | Minutes. |
| **Forensic trace** | "Can I reproduce this call byte-for-byte and bisect the regression?" | Context engineer, eval engineer, root-cause reviewer. | Hours to weeks after the fact. |

A diagnostic trace is sufficient to spot a regression. It is
not sufficient to fix one. The forensic trace is the artefact
this chapter specifies, and the contract it must satisfy is the
**replayability bar**.

The rest of mod-111 — envelope diffing (chapter 05), regression-
to-fixture promotion (chapter 06), the handoff to
`ai-eval-engineer` (chapter 07) — all assume the trace shape
defined here. If this bar is not met, those downstream steps
degrade from "mechanical" to "forensic archaeology".

## The replayability bar — a contract

**The bar:** given a `trace_id`, a reviewer can

1. Fetch the same envelope bytes that were sent to the model,
2. Re-run retrieval against the same index snapshot,
3. Invoke the same model with the same decoding config, and
4. Obtain an output that is either **identical** to the stored
   output or **differs only in bounded, measurable ways**.

Not every trace is bit-exact replayable — some providers do not
expose a seed, some tool results are time-sensitive, some
rerankers are not seedable. But every trace must be replayable
*to the limits of what the provider and pipeline support*, and
those limits must be captured on the span, not left implicit.

Said differently: the replayability bar is a contract between
the chapter 03 instrumentation and the chapter 05 diff tooling.
Instrumentation promises the pins; diff tooling consumes them.
A trace that cannot be replayed is a trace the diff tooling
cannot reason about.

Three readings of the contract:

- **Replay is a pure function of (trace + corpus-snapshot +
  provider-state).** The trace carries the pins; the corpus
  snapshot and the provider state are external inputs the
  reviewer brings. If replay depends on anything else — ambient
  config, local env var, the mood of a feature flag — the trace
  is under-pinned.
- **"Replayable" is a per-trace boolean, not a pipeline-wide
  claim.** A given pipeline may emit mostly-replayable traces
  with a known fraction of bounded-replay traces. That is fine,
  if the bound is captured.
- **The contract is defensive.** It exists because the
  regression you want to replay will be weeks old by the time
  you need to replay it, long after the aliases moved, the
  index was rebuilt, and the config drifted.

## The three layers that must be pinned

Three layers. Each one has a short list of attributes that
must be captured on the span (or linked from it) for the
replayability bar to hold.

```
                    ┌─────────────────────────────────┐
                    │        MODEL LAYER              │
                    │  provider + dated snapshot id   │
                    │  + decoding config + seed       │
                    └──────────────┬──────────────────┘
                                   │ reads
                                   ▼
                    ┌─────────────────────────────────┐
                    │       ENVELOPE LAYER            │
                    │  full rendered bytes @ URI      │
                    │  + content hash                 │
                    │  + per-slot tag schema          │
                    └──────────────┬──────────────────┘
                                   │ built from
                                   ▼
                    ┌─────────────────────────────────┐
                    │      RETRIEVAL LAYER            │
                    │  retriever version              │
                    │  + index snapshot id            │
                    │  + embedder version             │
                    │  + original query               │
                    └─────────────────────────────────┘
```

### 1. Model layer

The model is the thing being invoked; pinning it is the first
and most commonly under-done layer.

| Attribute | Why it matters |
|---|---|
| **Provider** | Determines the API contract, the tokenizer, the seed semantics. |
| **Dated model snapshot id** | *Not* the alias. Aliases get silently rebound to newer snapshots; a trace that captures only `claude-sonnet-4` cannot be replayed six weeks later when the alias points at a newer weights build. Capture the dated form — Anthropic uses `{family}-{major}-{minor}-{YYYYMMDD}` (e.g. `claude-sonnet-4-5-20250929`); OpenAI uses `{model}-{YYYY-MM-DD}` (e.g. `gpt-4o-2024-08-06`); Google's Gemini snapshots use suffixes like `-002` or dated builds per release notes. |
| **Decoding config** | `temperature`, `top_p`, `top_k`, `max_tokens`, `stop_sequences`, `response_format`, plus any provider-specific knobs (thinking budget, verbosity). |
| **Seed** | Where the provider supports it. OpenAI exposes `seed` with best-effort determinism (track `system_fingerprint` for drift); Gemini exposes `seed` with the same best-effort caveat; Anthropic's Claude API does not currently expose a seed parameter at all, so Claude traces are distribution-level replayable only — capture that limitation explicitly. |
| **Stored output + stop reason** | Required to diff replay against the original. Stop reason distinguishes "model finished" from "we truncated" from "safety-stopped". |

Why "claude-sonnet-4" is not enough: aliases are a provider
convenience, not a reproducibility guarantee. The weights behind
an alias change on the provider's schedule, not yours. A model
regression attributed to an alias is attributable to a build you
can no longer invoke.

### 2. Envelope layer

The envelope layer pins the *bytes the model actually read* —
the full, post-assembly, post-compression, post-cache-boundary
string (or message array) that was sent over the wire.

| Attribute | Why it matters |
|---|---|
| **Envelope URI** | A pointer to immutable blob storage (S3, GCS, object store with versioning). Not inlined on the span — spans are not the right storage for multi-KB payloads. |
| **Envelope content hash** | SHA-256 (or equivalent) of the rendered bytes. Lets the reviewer verify the URI fetch returned the right bytes. |
| **Slot tag schema** | The per-slot breakdown from chapter 03 — `slot=system`, `slot=retrieved_chunks[]`, `slot=tool_defs[]`, `slot=memory`, `slot=shot[]`, etc. — captured as a structured sub-document or a side-car JSON next to the envelope URI. Lets the reviewer inspect *which bytes came from which slot* without re-parsing the full envelope. |
| **Assembler version** | The version of the typed assembler from mod-102 that built the envelope. A re-assembly mismatch under the same inputs is a signal that the assembler itself regressed. |

The envelope URI is the single most load-bearing pin. If it is
missing, nothing downstream works. If it is present and the
hash verifies, the model-layer replay is unblocked regardless
of what else drifted.

### 3. Retrieval layer

Retrieval is captured so the reviewer can *re-run* it, not just
read its output. The output is captured too (it is part of the
envelope) but the inputs to retrieval are what let you detect
whether a retrieval-side change caused the regression.

| Attribute | Why it matters |
|---|---|
| **Retriever version** | The code/model version of the retriever itself — the ranker, the hybrid policy, the filter rules. |
| **Index snapshot id** | An immutable pointer to the corpus state at query time. Vector DBs usually expose this as a snapshot or namespace version. If the index is mutable, the trace is retrieval-replay bounded. |
| **Embedder version** | The embedding model version used to encode the query. Cross-version embedder drift is a common silent regression. |
| **Original query** | The literal query string (or structured query) sent to the retriever, *before* any pre-processing. Not the rewritten query, not the final retrieved chunks — the raw input. Both the raw and the rewritten should be captured if a rewrite step runs. |
| **Reranker version + seed** | If a reranker runs, pin its model version and seed. If the upstream fuzzy-match is unseedable, flag the trace as `retrieval_replay=bounded`. |

Replay semantics for the retrieval layer: re-running retrieval
with all pins matched should return the same ranked chunk list.
If it does not, the regression is a retrieval-side regression
(index drift, embedder drift, reranker non-determinism) and the
fix lives in mod-103 territory.

## The pin inventory as a span attribute block

The three layers above are a shopping list; here they are as
concrete span attributes a chapter-03-style instrumentation
should emit. Field names follow the OpenTelemetry GenAI
semantic conventions where they exist (`gen_ai.request.*`,
`gen_ai.response.*`) and extend them where they do not
(`context.envelope.*`, `context.retrieval.*`). The `gen_ai.*`
attributes remain at Development stability — none are stable
yet, and the GenAI conventions were moved into the
`semantic-conventions-genai` repo in 2026 — so re-check the
exact names when you pin a semconv version.

```yaml
# Span attributes for a single model-invocation span.
# All keys are flat; array fields are JSON-encoded strings.

# --- MODEL LAYER ---
gen_ai.system: "anthropic"
gen_ai.request.model: "claude-sonnet-4-5"                # alias (for routing)
gen_ai.response.model: "claude-sonnet-4-5-20250929"      # dated snapshot (for replay)
gen_ai.request.temperature: 0.2
gen_ai.request.top_p: 1.0
gen_ai.request.max_tokens: 4096
gen_ai.request.stop_sequences: '["</answer>"]'
gen_ai.request.seed: 42                                  # null if unsupported
gen_ai.response.finish_reason: "end_turn"
gen_ai.usage.input_tokens: 8421
gen_ai.usage.output_tokens: 312

# --- ENVELOPE LAYER ---
context.envelope.uri: "s3://ctx-traces/2026/11/30/env-9f3b...bytes"
context.envelope.sha256: "9f3bda4c...e71"
context.envelope.slot_schema_uri: "s3://ctx-traces/2026/11/30/env-9f3b...slots.json"
context.envelope.assembler_version: "assembler@2.4.1"
context.envelope.byte_length: 34218

# --- RETRIEVAL LAYER ---
context.retrieval.retriever_version: "hybrid-retriever@1.7.0"
context.retrieval.index_snapshot_id: "pgvec:prod-kb@snap_2026_11_30_0600"
context.retrieval.embedder_version: "voyage-3.0"
context.retrieval.query_raw: "what is our refund window for enterprise?"
context.retrieval.query_rewritten: "refund policy enterprise tier"
context.retrieval.reranker_version: "bge-reranker-v2@seed=17"
context.retrieval.replay_mode: "exact"                   # exact | bounded | distribution

# --- OUTPUT LAYER (for diffing replay vs stored) ---
gen_ai.response.output_uri: "s3://ctx-traces/2026/11/30/out-9f3b...txt"
gen_ai.response.output_sha256: "7ac1...b2"

# --- TRACE-LEVEL METADATA ---
context.trace.id: "01JEX7..."
context.trace.replay_contract: "model=exact;envelope=exact;retrieval=exact"
```

Read the block as a checklist, not a schema proposal. The
specific key names will vary by vendor (LangSmith, Langfuse,
Phoenix, OTel-native) but the *inventory of pins* is the same.
The pins are enough that `replay(trace_id)` is a pure function
of `(trace, corpus-snapshot, provider-state)` where the corpus
snapshot is reachable via `context.retrieval.index_snapshot_id`
and the provider state is reachable via
`gen_ai.response.model` plus `gen_ai.request.seed`.

## The replay checklist

A reviewer with a trace id walks this list. Each item is a yes
or a no; a "no" turns into an instrumentation ticket.

| # | Check | Pass criterion | Fail mode |
|---|---|---|---|
| 1 | Can I fetch the envelope bytes? | `context.envelope.uri` fetch succeeds; `sha256` matches. | URI missing / hash mismatch → instrumentation ticket on chapter 03. |
| 2 | Can I inspect per-slot content? | `context.envelope.slot_schema_uri` returns a valid schema; slot tags cover 100 % of bytes. | Slot schema missing or partial → chapter 03. |
| 3 | Can I re-run retrieval? | Retriever + index snapshot + embedder + raw query all pinned. | Any pin missing → chapter 03. If re-run differs, chapter 05 diff tooling applies. |
| 4 | Can I invoke the same model? | Dated snapshot id (not alias), decoding config, seed-if-supported all pinned. | Only alias captured → instrumentation ticket. |
| 5 | Can I diff replayed output against stored output? | Output URI + stop reason captured; diff tool from chapter 05 runs. | Output not stored → cannot close the replay loop. |
| 6 | Is the replay mode explicit? | `context.trace.replay_contract` is one of `exact`, `bounded`, `distribution`, per layer. | Implicit replay mode → reviewer cannot tell *why* a diff appeared. |

Checks 1–2 are envelope-layer gates; check 3 is retrieval-layer;
checks 4–5 are model-layer; check 6 is the honesty check.

A pipeline passes the replayability bar when checks 1–6 pass on
every non-sampled span, not just happy-path spans. The
tempting optimisation — "we only pin dated snapshot when
temperature > 0" — breaks the bar and should be rejected at
chapter 06's review.

## Where determinism breaks — four caveat patterns

The replay contract has to acknowledge non-determinism, or it
becomes a lie. Four recurring caveat patterns, with the
capture strategy for each:

### 1. Seed-unsupported providers

Some provider APIs do not expose a seed (Anthropic's Claude
API, at the time of writing), and the ones that do — OpenAI,
Gemini — document their seed as best-effort rather than a
determinism contract. In that case, replay is
distribution-level, not exact.

**Capture:** set `context.trace.replay_contract` to
`model=distribution`, record how many samples a distribution-
level replay should draw (`context.replay.sample_n: 20`), and
set a tolerance band on the diff tool. The replay checklist
item 4 passes; the replay semantics are just weaker.

### 2. Time-sensitive tool calls

A tool that queries search, weather, news, pricing, or any
other mutable external surface is non-deterministic by
construction. Re-running the tool at replay time will not
return the same result as at capture time.

**Capture:** pin the *tool result*, not the *tool call*. The
tool span records `tool.input`, `tool.output`,
`tool.output_sha256`, and a timestamp. At replay time, the
reviewer substitutes the captured tool output into the
envelope and skips the live tool call. The tool result is the
pin; the live call is explicitly not replayable. Mark it as
`context.retrieval.replay_mode: "tool_result_pinned"`.

### 3. Non-deterministic re-rank

Many rerankers are seedable; some pipelines put a fuzzy-match
or approximate-nearest-neighbour step upstream that is not.
The rank order on replay may differ from the rank order at
capture.

**Capture:** pin reranker model + seed + input ordering. If
the upstream ANN or fuzzy match is unseedable, mark the trace
`context.retrieval.replay_mode: "bounded"` and record the
top-N IDs that *did* make it into the envelope. Replay then
verifies set membership (same IDs in, possibly different
order) rather than exact ordering.

### 4. Provider silently changing weights under a stable id

Model aliases get rebound. A model marketed under a stable
family name may receive a weights refresh without a public
version bump — provider policies on in-place weights updates
vs. versioned snapshots differ by provider and drift over
time, so treat the alias as a routing hint, not a pin.

**Capture:** always record the dated snapshot id returned on
the *response* (`gen_ai.response.model`), not just the alias
sent on the request (`gen_ai.request.model`). The response-
side field is the canonical pin. If a provider does not return
a dated snapshot on the response, flag the trace
`model=bounded` and treat regressions under a stable alias as
provider-state drift rather than pipeline drift.

Summary table:

| Pattern | Replay mode | What is pinned instead |
|---|---|---|
| No seed support | `distribution` | N-sample distribution + tolerance |
| Time-sensitive tool | `tool_result_pinned` | Tool output bytes, not tool call |
| Non-deterministic re-rank | `bounded` | Top-N set membership, not order |
| Alias rebinding | `bounded` | Dated snapshot from response, or flag |

Each of these is a weakening of the bar, not an abandonment of
it. The explicit capture is what keeps them honest.

## The non-replayable trace is a design smell

A trace that cannot be replayed under *any* of the four modes
above is not a one-off; it is a signal. Two root causes and
two fixes:

- **(a) Instrumentation missed a pin.** The pipeline is fully
  deterministic (or determinism-adjacent) but the span is
  under-attributed. Fix at chapter 03: add the missing
  attribute. This is the common case in early pipelines.
- **(b) Pipeline uses a non-deterministic component without
  explicit capture.** There is a step (a rewriter, a planner,
  an undocumented background retrieval, a cache with hidden
  TTLs) whose output varies between runs and whose output is
  not pinned. Fix at the pipeline: either make the component
  deterministic, or capture its output as a pin the same way
  tool results are pinned. Pushing a non-deterministic step
  into an unpinned corner of the pipeline is how observability
  silently rots.

Either way, a non-replayable trace is a bug ticket, not an
acceptable operating condition. The design review in mod-101
chapter 07 and the chapter 06 CI gate both should reject
pipelines whose traces do not meet the bar on a sampled
baseline.

## What this chapter is *not* teaching

Spelled out so the chapter sits at the right altitude:

- **Not proving model-side determinism.** Whether a given
  provider's seed semantics actually produce bit-identical
  outputs across serving fleets is a `model-evaluation-engineer`
  (peer, level 30) concern. This chapter captures the seed and
  the dated snapshot; it does not certify the provider's
  determinism guarantees.
- **Not building a replay runner at scale.** A production
  replay service that fetches traces, hydrates envelopes, re-
  invokes models, and reports diffs is an infra deliverable
  (storage, cost, rate-limit handling) that belongs to the
  observability platform team. This chapter specifies the
  *trace shape* such a runner would consume.
- **Not statistical replay comparison.** Confidence intervals
  on distribution-level replay deltas, power analysis for
  bounded-replay diffs, and the methodology of "is this diff
  significant" is `model-evaluation-engineer` territory. Mod-
  108 chapter 07 documents that seam.
- **Not data-retention policy.** How long envelope bytes and
  outputs are stored, which jurisdictions they can cross,
  whether PII is scrubbed before snapshotting — all policy
  questions owned by the security / governance surface (mod-
  109). This chapter assumes the storage exists; mod-109
  decides what can live in it.

## Summary

- The replayability bar is the contract chapter 03's
  instrumentation must satisfy: given a trace id, a reviewer
  can fetch the envelope bytes, re-run retrieval, invoke the
  same model, and diff the output to the limits the provider
  supports.
- Three layers must be pinned on every span — **model** (dated
  snapshot, decoding config, seed), **envelope** (URI, hash,
  slot schema, assembler version), **retrieval** (retriever,
  index snapshot, embedder, raw query). The pin inventory is
  the span attribute block; the specific key names vary by
  vendor, the inventory does not.
- Four caveat patterns weaken the bar in bounded ways — seed-
  unsupported providers, time-sensitive tool calls, non-
  deterministic re-rank, alias rebinding. Each has an explicit
  capture strategy and a `replay_contract` value. The
  weakening is acceptable; hiding it is not.
- A non-replayable trace is a design smell: either
  instrumentation missed a pin (fix chapter 03) or the pipeline
  uses an uncaptured non-deterministic step (fix the pipeline).
  Neither is an acceptable operating condition on a shipped
  pipeline.
- The context engineer owns the trace shape; peer handoffs —
  provider determinism proof (`model-evaluation-engineer`),
  replay-runner infrastructure (observability platform), eval-
  dataset lifecycle (`ai-eval-engineer`), retention policy
  (mod-109 / security) — are explicit and route out of this
  module.
- Chapter 05 picks up the diff tooling that consumes this
  trace shape: given two replayable traces (one good, one
  bad), it localises *which pin moved* and feeds the delta
  into the regression-to-fixture promotion of chapter 06.
