# exercise-01: Instrument One App With OTel GenAI Conventions

**Estimated effort:** 2–3 hours

## Objective

Produce the **instrumented-app artefact** mod-111 ch. 03 names:
one real LLM-powered application wired end-to-end with
OpenTelemetry's GenAI semantic conventions *and* the mod-108
ch. 05 slot-tag schema, such that a single call emits a span
tree a reviewer can read, resolve to a rendered envelope, and
replay from. The backend (Phoenix, Langfuse, LangSmith, a
plain OTLP collector into Honeycomb or Datadog) is up to you;
the exercise is backend-neutral — the discipline it measures is
the *span shape*, not the UI.

This is not "a demo of OTel tracing". It is a committed
artefact: one real application (the agent or RAG or feature you
already own, or a minimal substitute), pinned at every version
layer that the spans' field names depend on, with a sample
trace tree rendered as text so the shape is readable without
the backend. The sample trace is the thing exercise 02
rehydrates from, exercise 03 diffs against, and mod-108 ch. 05's
Ragas attribution attaches to. Get the shape right once here
and the rest of the module compounds.

## Prerequisites

- Chapters `01-from-attribution-to-replay-the-observability-posture.md`,
  `02-otel-genai-conventions-and-the-backend-choice.md`, and
  `03-instrumenting-the-context-pipeline.md` read.
- Mod-108 ch. 05's slot-tag attribute schema committed to memory
  (`context.item.N.slot` / `item_id` / `version` / `position` /
  `source`). This exercise *uses* that schema; it does not
  redefine it.
- Mod-102's typed assembler (the real one from your pipeline, or
  a minimal substitute from the mod-102 exercises).
- An existing LLM-powered app — an agent, a RAG endpoint, a
  tool-calling loop. If you don't have one, carry mod-105's
  tool-calling scaffold from project-102. A one-shot
  single-prompt script is not enough; the shape needs a
  retriever, an assembler, and a model call.
- API credentials for the model your app runs under, plus an
  object-store bucket (S3, GCS, Azure Blob, or MinIO /
  localstack for local work) the assembler can write envelope
  snapshots to.
- A Python environment with OpenTelemetry SDK ≥ 1.30 and the
  GenAI semantic-conventions package pinned. Note versions
  explicitly in `pins.yaml`; the attribute namespaces have
  moved across pre-1.0 releases of the semconv package.
- A trace backend account (Phoenix local, Langfuse cloud or
  self-hosted, LangSmith, or a plain OTLP collector into
  anything). Pin which one in `pins.yaml`.

## What to produce

```
notes/mod-111/
  instrument/
    app/                       # the app itself, or a diff against your real app
    tracing.py                 # OTel + openinference setup, exporter pinned
    assembler.py               # mod-102-style assembler emitting the slot-tag span
    model_call.py              # model-call wrapper emitting the gen_ai.* span
    pins.yaml                  # pinned versions (sdk, instrumentation, backend)
    traces/
      sample-trace-tree.md     # the span tree of one real call, rendered as text
    writeup.md                 # one page: what the app does, which capture fields
                               # are there, which are missing
```

Rules for the file tree:

- **`app/` is the real thing**, not a toy. If your real app is
  too large to vendor, commit a diff / patch against it that
  shows exactly which modules you touched. The reviewer needs
  to see the instrumentation sitting *next to* real code.
- **`tracing.py` is a single file.** Resist the urge to spread
  OTel setup across six modules "for cleanliness". The whole
  point is that a reviewer can read the span-producing surface
  in one sitting.
- **`sample-trace-tree.md` is text, not a screenshot.** A
  reviewer should be able to `cat` it in a terminal and read
  the span names, attributes, and parent/child relationships.
  Screenshots belong in `writeup.md` as supporting context, not
  as the primary artefact.
- **`writeup.md` is one page.** Three sections: what the app
  does (one paragraph), which of the seven capture fields are
  present and where (one short table), and which are *missing*
  or stubbed, with the reason (one paragraph). Honesty about
  gaps is a graded field.

## Reproducibility pins

`pins.yaml` captures every version the span field names and
attribute namespaces depend on. OTel GenAI semconv is pre-1.0;
its attribute constants rename across minor releases. Pin
explicitly.

```yaml
# pins.yaml — part of the deliverable, not an afterthought.
capture_date: "2026-12-01"
app:
  name: "support-triage-agent"       # your app's name
  git_sha: "<git sha of the app at run time>"
otel:
  sdk: "1.30.0"                       # opentelemetry-sdk
  api: "1.30.0"                       # opentelemetry-api
  semconv: "0.57b0"                   # opentelemetry-semantic-conventions
  # <!-- needs-research: confirm the semconv package version that
  # ships the gen_ai.* incubating attributes at your capture date. -->
openinference:
  core: "0.1.x"                       # openinference-semantic-conventions
  instrumentor: "openinference-instrumentation-anthropic==0.1.x"
  # or: openai, bedrock, google-genai — pin the one you use
backend:
  name: "phoenix"                     # phoenix | langfuse | langsmith | otlp
  version: "<backend version>"
  endpoint: "http://localhost:6006"   # example
snapshot_store:
  kind: "s3"                          # s3 | gcs | azure | minio | local-fs
  bucket: "ce-replay-dev"
model_under_test:
  provider: anthropic
  id: "claude-sonnet-4-5"             # example
  temperature: 0
  max_tokens: 800
```

The pin file is the recovery kit. Missing a line here is a
reviewer blocker.

## Steps

1. **Pick the app.** Name it in one sentence in `writeup.md`.
   Name the pipeline stages: retrieval? memory? tool-calling?
   The stages drive which spans you emit.
2. **Pick the backend.** Phoenix is the fastest local path if
   you want Ragas attribution continuity into mod-108 ch. 05;
   Langfuse and LangSmith are the easiest hosted options;
   plain OTLP to a collector is the most backend-neutral.
   Record the choice in `pins.yaml`.
3. **Pick the snapshot store.** S3 or GCS for production; MinIO
   or a local filesystem is fine for the exercise. The URI
   scheme must round-trip: the reviewer reads
   `context.envelope.snapshot_uri` off a span and fetches the
   bytes with no additional tribal knowledge.
4. **Wire `tracing.py`.** Initialize the TracerProvider,
   configure the OTLP exporter to your backend, and install the
   openinference instrumentor for your provider (if you're
   using one). Keep it in one file; pin versions in
   `pyproject.toml` / `requirements.txt`.
5. **Instrument the assembler.** Open one span per
   `assemble()` call. Set the slot-tag attributes
   (`context.item.N.*`) *before* rendering. Write the rendered
   envelope to the snapshot store keyed by trace + span id.
   Attach `context.envelope.snapshot_uri` and
   `context.envelope.sha256` on the span.
6. **Instrument the model-call wrapper.** Open one `llm.chat`
   (or `gen_ai.chat`) span per call. Attach `gen_ai.request.*`
   for decoding config, `gen_ai.usage.*` for token counts,
   `gen_ai.response.model` for the resolved dated model id,
   `gen_ai.response.finish_reasons` for the stop reason, and
   any provider cache-accounting attributes.
7. **Instrument the retriever.** Open a `retriever.query` child
   span. Carry the raw query string, top-k, raw scores, index
   snapshot id, and chunker version. Duplicate the chunk ids
   onto the assembler span as `context.item.*` — intentional
   duplication; see mod-111 ch. 03.
8. **Run one real call end-to-end.** Issue one request through
   your app. Open the backend UI, verify the span tree looks
   right, verify `context.envelope.snapshot_uri` resolves.
9. **Render the trace tree to text.** Export the spans as a
   JSON tree (OTLP JSON, backend export, or SDK span processor
   dump) and reformat as the indented text block in
   `sample-trace-tree.md`. See the format sketch below.
10. **Write `writeup.md`.** One page. Follow the three-section
    structure named under "What to produce".

## A reference scaffold

Not a solution. The point of the exercise is wiring your real
app's stages to the shape; the snippets below are shape
reminders only.

### `tracing.py` — setup shape

```python
# Reference only. Pin versions in pins.yaml / pyproject.toml.
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.sdk.resources import Resource
from opentelemetry.exporter.otlp.proto.http.trace_exporter import (
    OTLPSpanExporter,
)
# Pick your provider's openinference instrumentor. Pin version.
# from openinference.instrumentation.anthropic import AnthropicInstrumentor

def configure_tracing(service_name: str, otlp_endpoint: str) -> None:
    resource = Resource.create({"service.name": service_name})
    provider = TracerProvider(resource=resource)
    provider.add_span_processor(
        BatchSpanProcessor(OTLPSpanExporter(endpoint=otlp_endpoint))
    )
    trace.set_tracer_provider(provider)
    # AnthropicInstrumentor().instrument()  # or your provider's instrumentor
```

### `assembler.py` — slot-tag span shape

```python
# Reference only. Match the full shape in mod-111 ch. 03.
import hashlib
from opentelemetry import trace

tracer = trace.get_tracer("context-engineer.assembler")

def assemble(question, chunks, tools, memory, shots, system_preamble) -> str:
    with tracer.start_as_current_span("context.envelope.assemble") as span:
        items = build_typed_items(
            question, chunks, tools, memory, shots, system_preamble,
        )
        for i, it in enumerate(items):
            # slot tags BEFORE render() — see mod-108 ch. 05 bug 1.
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

### `model_call.py` — gen_ai.* span shape

```python
# Reference only. Pin the semconv attribute namespace.
from opentelemetry import trace
# <!-- needs-research: confirm the module path for the incubating
# gen_ai_attributes constants at your capture date; the import has
# moved historically. -->
# from opentelemetry.semconv._incubating.attributes import (
#     gen_ai_attributes as ga,
# )

tracer = trace.get_tracer("context-engineer.model_call")

def chat(client, *, model, envelope, decoding, tools):
    with tracer.start_as_current_span("llm.chat") as span:
        span.set_attribute("gen_ai.system", "anthropic")
        span.set_attribute("gen_ai.request.model", model)
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.request.temperature",
                           decoding["temperature"])
        span.set_attribute("gen_ai.request.max_tokens",
                           decoding["max_tokens"])
        # top_p, top_k, stop, seed, response_format where applicable
        resp = client.messages.create(
            model=model,
            messages=[{"role": "user", "content": envelope}],
            tools=tools,
            **decoding,
        )
        span.set_attribute("gen_ai.response.model", resp.model)
        span.set_attribute("gen_ai.usage.input_tokens",
                           resp.usage.input_tokens)
        span.set_attribute("gen_ai.usage.output_tokens",
                           resp.usage.output_tokens)
        span.set_attribute("gen_ai.response.finish_reasons",
                           [resp.stop_reason])
        return resp
```

### `sample-trace-tree.md` — rendered-text shape

A span tree rendered as text. Not a screenshot. One real call.
Attribute values abbreviated where length demands; full values
live in the snapshot store.

```
agent.run                                    (trace_id=abc…ef)
  session.id=sess_2026_12_01_001
  user.id=u_472
  ├── retriever.query                        (span_id=…a1)
  │     retrieval.query="cancel my order #8841"
  │     retrieval.top_k=5
  │     retrieval.scores=[0.81, 0.78, 0.74, 0.71, 0.68]
  │     retrieval.index_snapshot_id=idx_2026_11_28
  │     retrieval.chunker_version=chunker@v3
  │
  ├── context.envelope.assemble              (span_id=…b2)
  │     context.item.0.slot=system
  │     context.item.0.item_id=system_preamble
  │     context.item.0.version=preamble@v7
  │     context.item.0.position=0
  │     context.item.1.slot=tool_def
  │     context.item.1.item_id=refund_tool@v2
  │     context.item.1.version=sha256:4f…
  │     …
  │     context.envelope.sha256=sha256:9c…
  │     context.envelope.snapshot_uri=s3://ce-replay-dev/abc…ef/b2/envelope.txt
  │     context.envelope.item_count=11
  │
  └── llm.chat                               (span_id=…c3)
        gen_ai.system=anthropic
        gen_ai.request.model=claude-sonnet-4-5
        gen_ai.request.temperature=0
        gen_ai.request.max_tokens=800
        gen_ai.response.model=claude-sonnet-4-5-20260815
        gen_ai.usage.input_tokens=3812
        gen_ai.usage.output_tokens=214
        gen_ai.response.finish_reasons=[end_turn]
        cache.read.input_tokens=3100
        cache.write.input_tokens=0
```

Keep the indentation simple — a reviewer reads this in a
terminal. Use real values from your captured call, not these
placeholders.

## What to read before touching the editor

- Chapters 02 and 03 of this module, start to finish. Chapter
  03 is the reference the exercise grades against.
- Mod-108 ch. 05 for the slot-tag schema. The attribute names
  are not negotiable; the exercise checks them literally.
- The OpenTelemetry GenAI semantic conventions page for your
  pinned version. Column names and attribute namespaces drift
  across pre-1.0 releases; cite the version in `pins.yaml`.
  The GenAI content moved to its own repository in mid-2026
  (first standalone release v0.1.0, November 2026); the live
  spec is at
  <https://github.com/open-telemetry/semantic-conventions-genai>.
- Your chosen backend's ingestion docs (Phoenix / Langfuse /
  LangSmith / plain OTLP collector). Each has a slightly
  different story about which attributes show up in the UI
  vs. which are searchable; a 30-minute read now saves a
  frustrated hour later.
- Your snapshot-store SDK's quickstart. The URI round-trip
  (write from the assembler, fetch from replay) must work on
  the first try; it's easier to debug now than during exercise
  02.

## Acceptance criteria

- **One real call ran end-to-end.** `sample-trace-tree.md`
  renders one real trace, not a composite or a mocked one.
  State the question / input that produced it in `writeup.md`.
- **GenAI semconv attributes present where applicable.** On the
  `llm.chat` (or `gen_ai.chat`) span: `gen_ai.request.model`,
  `gen_ai.request.temperature`, `gen_ai.request.max_tokens`,
  `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`,
  `gen_ai.response.finish_reasons`. All six must be present.
  (The current semconv registers `gen_ai.response.finish_reasons`
  as a `string[]`, one entry per returned choice; emit a list
  even for a single-choice response.)
- **Slot-tag attributes present for every envelope item.** On
  the `context.envelope.assemble` span, for each item
  `N in [0..item_count)`: `context.item.N.slot`,
  `context.item.N.item_id`, `context.item.N.version` (where
  the item has one), `context.item.N.position`, and
  `context.item.N.source` (where applicable). Missing items
  are a hard fail.
- **Envelope snapshot URI set and resolves.**
  `context.envelope.snapshot_uri` is on the assembler span and
  points to bytes a reviewer can fetch and read as the exact
  rendered envelope. `context.envelope.sha256` matches the
  bytes at the URI.
- **All seven ch. 03 capture fields appear somewhere.** System
  prompt (bytes via snapshot + hash on span), retrieved chunks
  (query, top-k, scores, chunker version, index snapshot id
  on the retriever span), tool catalog (one `context.item.*`
  entry per tool with per-tool version), memory snapshot (per
  call, in the envelope snapshot and as `context.item.*`
  entries), cache hit/miss (cache-accounting attributes on the
  model-call span or assembler span), model + provider +
  dated version (`gen_ai.system`, `gen_ai.request.model`,
  `gen_ai.response.model`), decoding config (`gen_ai.request.*`).
  `writeup.md` has a table saying where each one lives.
- **`pins.yaml` captures SDK, instrumentation, and backend
  versions.** OTel SDK, OTel semconv, openinference packages
  (if used), provider SDK, backend version, snapshot store.
  Nothing missing.
- **`sample-trace-tree.md` is text, not an image.** Rendered as
  indented span-name + attribute lines. A reviewer can `cat`
  it.
- **`writeup.md` is honest about gaps.** The "which fields are
  missing" paragraph is a graded field. "Memory snapshot is
  stubbed because my app has no memory tier yet" is a passing
  answer; silently omitting it is not.
- **Running the app a second time produces a second, distinct
  trace with the same shape.** The shape is stable across
  calls; only the ids, values, and bytes change. State this in
  `writeup.md` in one sentence.

## Stretch goals

- **openinference vs. raw-SDK comparison.** Run the same app
  twice: once with openinference's provider instrumentor
  enabled, once without — attaching `gen_ai.*` attributes by
  hand in `model_call.py`. Compare the two traces'
  attribute coverage. Report which fields openinference sets
  that your hand-wiring missed (and vice versa) in a short
  appendix to `writeup.md`. This is the mod-111 ch. 02
  "convenience vs. control" trade-off, made concrete.
- **Phoenix + Ragas continuity.** If Phoenix is the backend,
  wire the trace into Phoenix's Ragas evaluator so the
  mod-108 ch. 05 attribution scores land on the same span tree
  this exercise produced. Save the evaluated trace export as
  `traces/sample-trace-tree-evaluated.md`. This pre-loads
  mod-111 ch. 05's envelope-diffing exercise with slot-tagged,
  scored traces.
- **Prompt-cache attributes.** If your pipeline uses prompt
  caching (mod-106), add a cache-accounting attribute block on
  the assembler and model-call spans. The OTel GenAI semconv
  carries token-side accounting as `gen_ai.usage.cache_read.
  input_tokens` and `gen_ai.usage.cache_write.input_tokens`
  (and modality-specific variants); cache-point identifiers
  such as `cache.point.hash` / `cache.point.position` are
  *not* in the semconv and so sit in a project-local attribute
  namespace — pick a prefix (e.g. `context.cache.*`) and pin
  it in `pins.yaml`. Verify the hit rate matches what the
  provider returns on the response. This is the mod-106 →
  mod-111 continuity that makes "cache hit rate dropped"
  investigations one `group by` query.
- **Collector-side verification.** Dump the raw OTLP payloads
  the exporter sends (via a logging exporter or a tee to a
  file). Confirm that the attribute names on the wire match
  what shows up in the backend UI. Backends occasionally
  rename attributes on ingest; the wire bytes are ground
  truth. Save a short note in `writeup.md` if any rename
  occurred.
- **Second-provider swap.** Run the same app pointed at a
  second provider (Anthropic → OpenAI, or vice versa). Verify
  the `gen_ai.system` and `gen_ai.response.model` fields
  change as expected and no other attributes silently
  disappear. Different providers' SDKs expose different cache-
  accounting fields; note the delta.
