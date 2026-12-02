# Instrumenting the Context Pipeline

## Motivation

Chapters 01 and 02 defined the posture: *every production call
must be replayable from its trace alone*, and OpenTelemetry's
GenAI semantic conventions are the standard span shape the
industry has converged on. Both chapters stopped short of the
mechanical question a context engineer actually has to answer
on Monday morning:

> *What, exactly, do I capture on every model call, and where in
> the pipeline do I capture it?*

This is the hands-on chapter. It names the seven mandatory
capture fields, pins each one to a point in the pipeline that
owns the capture, and shows the Python shape that writes them
out as OTel spans tagged with the mod-108 ch. 05 slot-tag
schema. By the end, a reader has a checklist and the code shape
to turn an un-instrumented pipeline into a replayable one.

The chapter assumes mod-102's typed assembler, mod-108 ch. 05's
slot-tag attribute schema (`context.item.N.slot` /
`item_id` / `version` / `position` / `source`), and ch. 02's
mapping of GenAI spans (`gen_ai.*`) onto the retrieve → assemble
→ cache → call pipeline. It does *not* re-teach the OTel SDK,
collector topology, or trace-context propagation across
microservice boundaries — those are general OTel territory and
the `ai-eval-engineer` peer's deployment problem.

## The seven capture fields

Every production call must emit a trace that contains *at least*
these seven fields. Fewer than seven, and some class of replay
or regression investigation becomes impossible without a code
change. The table is the summary; the per-field paragraphs are
why each one is mandatory.

| # | Field | Where it lives on the span tree | Why mandatory for replay |
|---|---|---|---|
| 1 | System prompt (full bytes + content hash) | `context.system.sha256` + envelope snapshot | Hash keys the cache; bytes are the replay payload. |
| 2 | Retrieved chunks (query, top-k, scores, chunker, index snapshot) | `retriever.query` child span | Replay must re-run retrieval deterministically. |
| 3 | Tool catalog (per-tool name + hash + version) | `context.tools[].{name,version,sha256}` | A single tool-def edit is a silent regression source. |
| 4 | Memory snapshot (items actually read into this envelope) | `context.memory[].{tier,item_id,version}` | Memory evicts between calls; snapshot is per-call. |
| 5 | Cache hit/miss (prefix, cache-point boundary, token counts) | `cache.read.*` / `cache.write.*` on assembly span | Cost attribution and prefix-stability debugging. |
| 6 | Model + provider + dated version | `gen_ai.request.model` + `gen_ai.system` + `gen_ai.response.model` | Provider version strings drift under aliases. |
| 7 | Decoding config (temperature, top-p, top-k, max tokens, seed, stop, format) | `gen_ai.request.*` | Config drifts; the trace must stand alone. |

### 1. System prompt — full rendered bytes and content hash

The rendered system prompt is the cache key for the prefix and
the ground truth for replay. Store the full bytes (as an
envelope snapshot, see below) *and* a `sha256` of those bytes as
a span attribute. The hash is cheap, searchable, and sufficient
to detect "did the system prompt drift between two calls" without
fetching the bytes. The bytes are what replay actually feeds
back to the model. Capturing only one of the two is a trap:
hashes without bytes cannot replay; bytes without hashes cannot
be grouped or deduped at query time.

### 2. Retrieved chunks — query, top-k, scores, chunker version, index snapshot id

Chunk ids alone are not enough. Deterministic replay of
retrieval requires the *input* to the retriever (the exact query
string, including any rewrites), the retrieval configuration
(top-k, filters, rerank model + version), the raw scores the
retriever returned, the chunker version that produced the
chunks, and an index snapshot id that pins which version of the
corpus was searched. Without the query, the chunker version,
and the index snapshot, "re-run retrieval" is a guess. Mod-108
ch. 05's `context.item.*.version` attribute carries the chunker
version per chunk; the retriever query and index snapshot belong
on the retriever child span.

### 3. Tool catalog — one entry per tool, each with name + hash + version

Capture the tool catalog *as a list of typed entries*, not as a
flat string. Each entry needs the tool name (used by the model
to call it), the semantic version (the human-readable `@v3`
suffix), and the content hash of the full tool definition (the
drift detector). A single parameter-description edit on a tool
changes behavior; if the trace only stored the tool names, that
regression is invisible until someone diffs the MCP server by
hand. Mod-105 ch. 05's "tool-def as cached prefix" posture
depends on this capture: without per-tool hashes, "the cache
missed because a tool def changed" is a conclusion you cannot
reach from the trace.

### 4. Memory snapshot — items actually read into this envelope

Memory is the hardest field to capture correctly, because memory
systems (mod-104) *rewrite themselves between calls*. A memory
item that existed on call N may be evicted, compressed, or
rewritten before call N+1. Capturing a reference like "episodic
tier, item 42" is insufficient; by replay time the referent may
no longer exist, or may have mutated. Capture, per call: the
memory tier the item came from, the item id, the content
version at read time, and ideally the content itself in the
envelope snapshot. The snapshot is per-call, not per-session.

### 5. Cache hit/miss — prefix, cache-point boundary, token counts

Mod-106's prompt-caching posture lives or dies on being able to
see, per call, which prefix was cached, which cache-point
boundary was hit, how many tokens were on the cached side, and
how many on the fresh side. Providers return this on the call
response (Anthropic exposes `cache_creation_input_tokens` and
`cache_read_input_tokens`; other providers have analogues).
Attach them as attributes on the envelope-assembly or call span.
Without them, "cache hit rate dropped 40 %" is an aggregate with
no pinpointable cause; with them, the cause is one
`group by cache_point_hash` query away.

### 6. Model + provider + version

`gen_ai.request.model = "claude-sonnet-4-5"` is *not enough*.
Provider-side model ids are often aliases that resolve to a dated
snapshot, and the snapshot rotates. Capture three fields
distinctly: the provider (`gen_ai.system`, e.g. `anthropic`), the
requested model id (`gen_ai.request.model`), and the
provider-returned dated response model id
(`gen_ai.response.model`, defined in the OTel GenAI semconv
as the name of the model that generated the response) —
Anthropic, OpenAI, and Google all return a dated or
snapshot-qualified id on the response.
The dated snapshot is what replay must pin against; the alias
drifts under you.

### 7. Decoding config — temperature, top-p, top-k, max tokens, seed, stop sequences, response format

Decoding config is the most-skipped capture because teams
"already set it in config, not per call". Config drifts. A
deploy rolls the default temperature from 0.0 to 0.2; six weeks
later a replay from a historical trace rehydrates the envelope
exactly and still produces a different answer, because the
decoding config is now different and the trace does not record
what it *was*. Capture per call: `temperature`, `top_p`,
`top_k`, `max_tokens`, `seed` (if the provider supports it),
`stop` sequences, and `response_format` (JSON schema id and
version, if any). The GenAI semconv names most of these under
`gen_ai.request.*`.

## Where to instrument

Four instrumentation points. Each owns a subset of the seven
fields; together they cover the pipeline.

```
                       ┌──────────────────────────────┐
                       │  agent.run (parent span)     │
                       │  session.id, user.id         │
                       └──────────────┬───────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          │                           │                           │
          ▼                           ▼                           ▼
┌──────────────────────┐   ┌────────────────────────┐   ┌────────────────────┐
│ retriever.query      │   │ context.envelope.      │   │ llm.chat           │
│ (retriever)          │   │ assemble (assembler)   │   │ (model wrapper)    │
│                      │   │                        │   │                    │
│ retrieval.query      │   │ context.item.N.slot    │   │ gen_ai.request.*   │
│ retrieval.top_k      │   │ context.item.N.item_id │   │ gen_ai.response.*  │
│ retrieval.scores     │   │ context.item.N.version │   │ gen_ai.usage.*     │
│ retrieval.index_     │   │ context.item.N.position│   │ cache.read.tokens  │
│   snapshot_id        │   │ context.envelope.      │   │ cache.write.tokens │
│ retrieval.chunker_   │   │   snapshot_uri         │   │                    │
│   version            │   │ context.envelope.      │   │                    │
│                      │   │   sha256               │   │                    │
└──────────────────────┘   └────────────────────────┘   └────────────────────┘
```

- **The mod-102 assembler** owns the envelope-assembly span. It
  emits one span per `assemble()` call, attaches the mod-108
  ch. 05 slot-tag attributes (`context.item.N.slot`,
  `item_id`, `version`, `position`, `source`), writes the
  rendered envelope to object storage, and attaches the snapshot
  URI and content hash as span attributes. This is the only
  span with access to the *typed* items.
- **The retriever** emits a child retrieval span whose parent is
  either the assembler span or the agent span (either works;
  pick one and be consistent). The retriever span carries the
  raw query string, top-k, raw scores, index snapshot id, and
  chunker version. The chunk ids and chunker versions are
  *duplicated* onto the assembler span as `context.item.*`
  attributes — the assembler needs them to tag the items; the
  retriever span needs them for retrieval attribution. The
  duplication is intentional.
- **The cache layer** does not usually own a span of its own;
  it attaches `cache.read.*` and `cache.write.*` attributes to
  the assembler span (for cache-point boundary detection) and
  the model-call span (for the provider-returned read/write
  token counts).
- **The model-call wrapper** emits the `llm.chat` span
  (OTel GenAI operation `chat`). It attaches provider and model
  ids, decoding config, token usage, and finish reason. It does
  *not* set slot tags — the slot tags are the assembler's job.

## A concrete Python example

Two short modules. Pin the OpenTelemetry SDK, the
`opentelemetry-semantic-conventions` package (which carries
`gen_ai_*` constants under its incubating namespace), and the
openinference instrumentors you plan to use
(`openinference-semantic-conventions`,
`openinference-instrumentation-anthropic`, or whichever
provider). Version-pin in `pyproject.toml`; do not float —
both the GenAI semconv (still Development-status) and the
openinference instrumentors ship breaking changes between
minor releases.

### `context_engineer/trace/assembler.py`

```python
# Instrumented mod-102 assembler. Pin OTel SDK + openinference.
import hashlib
from dataclasses import dataclass
from typing import Optional

from opentelemetry import trace

from .snapshot_store import write_envelope_snapshot  # object-store client

tracer = trace.get_tracer("context-engineer.assembler")

@dataclass
class SlotItem:
    slot: str            # retrieval | memory | tool_def | system | shot | user
    item_id: str
    version: Optional[str]
    content: str
    source: Optional[str] = None
    position: int = -1   # set at assembly time

def assemble(question: str,
             chunks, tools, memory, shots, system_preamble) -> str:
    with tracer.start_as_current_span("context.envelope.assemble") as span:
        items: list[SlotItem] = []

        # System preamble first; tool defs next (cache prefix);
        # then memory, retrieval, shots, user turn. (See mod-102.)
        items.append(SlotItem("system", "system_preamble",
                              system_preamble.version,
                              system_preamble.text))
        for t in tools:
            items.append(SlotItem("tool_def", f"{t.name}@{t.version}",
                                  t.content_hash, t.spec,
                                  source=f"mcp:{t.server_id}"))
        for m in memory:
            items.append(SlotItem("memory", m.id, m.version, m.text,
                                  source=f"mem_tier:{m.tier}"))
        for c in chunks:
            items.append(SlotItem("retrieval", c.chunk_id,
                                  c.chunker_version, c.text,
                                  source=c.retriever_name))
        for s in shots:
            items.append(SlotItem("shot", s.id, s.bank_version, s.text))
        items.append(SlotItem("user", "user_turn", None, question))

        for i, it in enumerate(items):
            it.position = i
            span.set_attribute(f"context.item.{i}.slot", it.slot)
            span.set_attribute(f"context.item.{i}.item_id", it.item_id)
            if it.version is not None:
                span.set_attribute(f"context.item.{i}.version", it.version)
            span.set_attribute(f"context.item.{i}.position", i)
            if it.source is not None:
                span.set_attribute(f"context.item.{i}.source", it.source)

        envelope = render(items)
        env_bytes = envelope.encode("utf-8")
        env_hash = hashlib.sha256(env_bytes).hexdigest()

        # Write snapshot to object storage keyed by trace + span.
        ctx = span.get_span_context()
        uri = write_envelope_snapshot(
            trace_id=f"{ctx.trace_id:032x}",
            span_id=f"{ctx.span_id:016x}",
            payload=env_bytes,
        )
        span.set_attribute("context.envelope.sha256", env_hash)
        span.set_attribute("context.envelope.snapshot_uri", uri)
        span.set_attribute("context.envelope.item_count", len(items))

        return envelope
```

Four things this shape makes concrete:

1. **One span per `assemble()`.** The span is opened before any
   item is produced and closed after the envelope is rendered
   and snapshotted. All slot tags live on this span.
2. **Slot tags are set *before* rendering.** Mod-108 ch. 05's
   bug-1 warning applies verbatim — once the envelope is a
   string, slots are gone. The code sets the attributes inside
   the `for i, it in enumerate(items)` loop, not after.
3. **The envelope snapshot is written to object storage, not
   onto the span.** OTel attributes have per-value size limits
   and per-span count limits; a rendered envelope will blow
   past them. The span carries the URI and the hash.
4. **The content hash lives on the span.** Drift between two
   calls is a `sha256` diff at query time, no fetch required.

### `context_engineer/trace/model_call.py`

```python
# Model-call wrapper. Pin Anthropic SDK + openinference-anthropic.
from opentelemetry import trace
from opentelemetry.semconv._incubating.attributes import gen_ai_attributes as ga

tracer = trace.get_tracer("context-engineer.model_call")

def chat(client, *, model: str, envelope: str, decoding: dict, tools: list):
    with tracer.start_as_current_span("llm.chat") as span:
        # Provider + requested model (dated id recorded post-call).
        span.set_attribute(ga.GEN_AI_SYSTEM, "anthropic")
        span.set_attribute(ga.GEN_AI_REQUEST_MODEL, model)
        span.set_attribute(ga.GEN_AI_OPERATION_NAME, "chat")

        # Decoding config — capture every knob the call used.
        span.set_attribute(ga.GEN_AI_REQUEST_TEMPERATURE,
                           decoding["temperature"])
        span.set_attribute(ga.GEN_AI_REQUEST_TOP_P, decoding["top_p"])
        span.set_attribute(ga.GEN_AI_REQUEST_MAX_TOKENS,
                           decoding["max_tokens"])
        if "top_k" in decoding:
            span.set_attribute(ga.GEN_AI_REQUEST_TOP_K, decoding["top_k"])
        if "stop_sequences" in decoding:
            span.set_attribute(ga.GEN_AI_REQUEST_STOP_SEQUENCES,
                               decoding["stop_sequences"])
        if "seed" in decoding:
            span.set_attribute("gen_ai.request.seed", decoding["seed"])
        if "response_format" in decoding:
            span.set_attribute("gen_ai.request.response_format",
                               decoding["response_format"])

        resp = client.messages.create(
            model=model, messages=[{"role": "user", "content": envelope}],
            tools=tools, **decoding,
        )

        # Post-call: resolved dated id, usage, cache accounting.
        span.set_attribute(ga.GEN_AI_RESPONSE_MODEL, resp.model)
        span.set_attribute(ga.GEN_AI_USAGE_INPUT_TOKENS,
                           resp.usage.input_tokens)
        span.set_attribute(ga.GEN_AI_USAGE_OUTPUT_TOKENS,
                           resp.usage.output_tokens)
        # Anthropic-specific cache accounting; mirror for other providers.
        if getattr(resp.usage, "cache_read_input_tokens", None) is not None:
            span.set_attribute("cache.read.input_tokens",
                               resp.usage.cache_read_input_tokens)
        if getattr(resp.usage, "cache_creation_input_tokens", None) is not None:
            span.set_attribute("cache.write.input_tokens",
                               resp.usage.cache_creation_input_tokens)
        span.set_attribute(ga.GEN_AI_RESPONSE_FINISH_REASONS,
                           [resp.stop_reason])
        return resp
```

The `GEN_AI_*` constants are exported from
`opentelemetry.semconv._incubating.attributes.gen_ai_attributes`
in current beta releases of `opentelemetry-semantic-conventions`
(e.g. 0.65b0); the entire module is flagged incubating and every
constant carries a deprecation notice pointing at the move to
`semantic-conventions-genai` — recheck the import path when you
upgrade.

The wrapper owns fields 6 and 7 (model + provider + decoding
config) and co-owns field 5 (cache accounting) with the
assembler. It does *not* own slot tags — if slot tags show up
on the `llm.chat` span, the pipeline is instrumented in the
wrong place.

## The envelope snapshot URI pattern

The rendered envelope is too large to be a span attribute.
OTel SDKs cap attribute value sizes (often 4 KB or 32 KB
depending on exporter config) and cap attribute counts per span
(default 128). A realistic envelope is tens to hundreds of KB.
The pattern that works:

1. **Write the rendered envelope to object storage** (S3, GCS,
   Azure Blob — whichever the platform already uses). Key by
   `{trace_id}/{span_id}/envelope.txt`, using the hex-encoded
   OTel trace and span ids. The key scheme makes "fetch the
   envelope for this span" a single lookup from the trace id in
   the UI.
2. **Attach the URI as a span attribute**:
   `context.envelope.snapshot_uri = "s3://ce-replay/…"`. Replay
   fetches by URI.
3. **Attach the content hash separately**:
   `context.envelope.sha256 = "…"`. Drift detection across two
   calls is a hash equality check at query time, no fetch.
4. **Store retention policy with the bucket, not the span.**
   Compliance retention, GDPR deletion, and cost-aging lifecycle
   rules belong on the object store (mod-109 depth). The span
   only carries the pointer.
5. **Write the snapshot *atomically*, before the span ends.**
   A span that closes before its snapshot is uploaded leaves a
   dangling URI. If the upload fails, surface it as a span
   event + error status so the trace is explicitly marked
   un-replayable; do not silently drop.

Three sibling artifacts travel in the same bucket under the same
key prefix: the rendered envelope (`envelope.txt`), the typed
item list as JSON (`items.json`, carrying the full slot metadata
for structured replay), and the provider raw response body
(`response.json`, for post-hoc re-evaluation with new judges).
A full replay package is three files; the span carries three
URIs.

## Four instrumentation bugs a context engineer should not commit

Four recurring failure modes. Each one is an un-replayable
trace, which is the whole point to avoid.

### Bug 1 — tagging after rendering

The assembler renders the envelope string and the model-call
wrapper tries to recover slot information by parsing the
rendered text. This is the mod-108 ch. 05 warning verbatim.
Parsing is lossy, format-fragile, and completely blind to
compressed items (mod-107 ch. 04). **Tag in the typed
assembler, before `render()`, every time.**

### Bug 2 — dropping the raw retriever query

The retriever runs, returns chunk ids and texts, and only the
chunks are written to the trace. The *query* the retriever ran
against — including any rewriting, HyDE expansion, or
multi-query decomposition — is dropped. Replay cannot re-run
retrieval, because replay does not know the input. **Capture
the raw retriever query string(s) on the retriever child span,
along with any pre-rewrite user query.**

### Bug 3 — tool catalog as a flat string

The pipeline stores the tool catalog as a single JSON blob or
concatenated string on one attribute. When a single tool
definition changes, the whole blob's hash changes, and
attribution cannot say *which tool* drifted. Mod-108 ch. 05's
group-by-version query (`context.item.*.version where slot ==
"tool_def"`) requires per-tool capture. **Emit one entry per
tool**, each with name, semantic version, and content hash.

### Bug 4 — "decoding config is set in config, not per call"

A team argues that capturing temperature, top-p, etc. per call
is redundant because they're set in a shared config file. Six
weeks later, a deploy changes the config and the historical
traces cannot be distinguished from current traces by decoding
config alone. The replay is wrong and silently so.
**Decoding config is call-local. Capture it on every span.**
The trace is the single source of truth for what that call
actually ran with.

## What this chapter is *not* teaching

- **Not trace-context propagation across microservice
  boundaries.** W3C traceparent / tracestate headers, gRPC
  metadata propagation, async-task context carriers — all
  general OTel territory. Read the OTel docs. The context
  engineer's job starts once the span is open on the right
  service.
- **Not collector topology.** OTel collector deployment models
  (agent, gateway, sampling, tail-based sampling, batching) are
  `ai-eval-engineer`'s infrastructure problem. This chapter
  assumes a collector exists and spans reach it.
- **Not exporter choice.** Phoenix, Langfuse, LangSmith,
  Honeycomb, Datadog, and a generic OTLP backend will all
  ingest the shape this chapter emits. Pick the backend in
  mod-108 ch. 05 and mod-111 ch. 06; this chapter's shape is
  backend-agnostic.
- **Not sampling policy.** Which traces to keep, at what rate,
  with what tail-sampling rules — that's mod-111 ch. 07 and a
  cost/retention conversation with ops. Instrument first;
  sample later.

## Summary

- Every production model call must emit a trace with seven
  mandatory capture fields: system prompt (bytes + hash),
  retrieved chunks (query, top-k, scores, chunker version, index
  snapshot), tool catalog (per tool + hash + version), memory
  snapshot (per call, not per session), cache hit/miss, model +
  provider + dated version, and decoding config. Missing any
  one makes some class of replay impossible.
- The capture is split across four instrumentation points: the
  mod-102 assembler (slot tags + envelope snapshot), the
  retriever (query + scores + index snapshot), the cache layer
  (cache-point attrs on the assembler span), and the model-call
  wrapper (`gen_ai.*` plus decoding config).
- Slot tags follow mod-108 ch. 05's schema (`context.item.N.
  slot` / `item_id` / `version` / `position` / `source`) and
  are set in the typed assembler *before* rendering. The code
  shape is small; the discipline is what matters.
- The rendered envelope is too large to be a span attribute.
  Write it to object storage keyed by trace + span id and
  attach the URI; attach the content hash on the span for
  cheap drift detection.
- Four instrumentation bugs stand between an un-replayable
  pipeline and a replayable one: tagging after rendering,
  dropping the retriever query, flat-string tool catalogs, and
  skipping per-call decoding config. All four are avoidable by
  owning the instrumentation at the right point in the pipeline.
- Chapter 04 picks up the replay mechanics themselves — how to
  rehydrate the envelope from the snapshot URI, re-issue the
  call deterministically, and compare the replay response
  against the stored original to catch provider drift and
  envelope-change regressions before they ship.
