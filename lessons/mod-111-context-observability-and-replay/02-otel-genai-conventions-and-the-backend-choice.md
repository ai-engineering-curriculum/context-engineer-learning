# OpenTelemetry GenAI Conventions and the Backend Choice

## Motivation — one trace shape, many viewers

Chapter 01 framed observability and replay as the pair of
capabilities a context engineer needs for post-hoc investigation
and pre-merge regression capture. It left the actual wire
format open. This chapter closes it.

The wire format decision has two parts:

1. **The span shape.** What goes on a span, under what names,
   for an LLM call, a tool call, a retriever call. If this is
   the same everywhere, instrumentation is portable.
2. **The backend.** Where the spans land and the UI that queries
   them. Backends disagree on hosting model, feature mix, and
   price. They largely agree on span shape — because OpenTelemetry
   gives them a convention to agree on.

The posture mod-111 recommends: **pick the instrumentation
first, the backend second.** Instrument with OpenTelemetry's
GenAI semantic conventions (plus the openinference layer where
available), then route the traces to LangSmith, Langfuse, or
Arize Phoenix. If the backend choice changes, the instrumentation
does not. If the instrumentation choice is wrong, every backend
is downstream of the mistake.

This chapter walks the convention, names the three reference
backends, and gives you an opinionated decision frame. Deeper
collector topology (OTel collector pipelines, exemplar linking,
dashboard fan-out) is chapter 07's handoff.

## The GenAI semantic conventions — span types and attribute families

OpenTelemetry's semantic conventions are a community-maintained
registry of stable span names and attribute keys. The GenAI
conventions are the slice covering LLM and agent workloads. The
`gen_ai.*` attribute namespace is the stable spine; the
operation types name the span kinds you will emit.

<!-- needs-research: verify the current operation enum values in
the OTel GenAI semconv at capture date — the registry is still
stabilising and the enum has evolved between drafts. -->

### Primary span / operation types

The convention groups LLM work into a small set of operations.
The names a context engineer encounters most often:

| Operation | What it covers | Typical span name |
|---|---|---|
| `chat` | Chat-completion calls (messages in, message out). | `gen_ai.chat` or vendor-specific (e.g. `anthropic.messages.create`) |
| `text_completion` | Legacy text-in / text-out completions. | `gen_ai.text_completion` |
| `embeddings` | Vector embedding generation. | `gen_ai.embeddings` |
| `tool_execution` | A tool / function invocation inside the model loop. | `gen_ai.execute_tool` |

<!-- needs-research: confirm the exact `gen_ai.operation.name`
values currently published by the OTel GenAI semconv — these are
the enum values most prone to drift. -->

Agent-level and retrieval spans are not uniformly owned by the
GenAI semconv — many backends emit `retriever.query` and
`agent.run` spans with vendor-specific attributes. Treat the
`gen_ai.*` operations as the stable core and the
agent / retrieval spans as an extension layer that each backend
documents independently.

### Stable attribute families

The attributes you will attach, grouped by family:

| Family | Example keys | What they capture |
|---|---|---|
| Request descriptors | `gen_ai.request.model`, `gen_ai.request.temperature`, `gen_ai.request.max_tokens`, `gen_ai.request.top_p` | What the call asked the model to do. |
| Response descriptors | `gen_ai.response.model`, `gen_ai.response.id`, `gen_ai.response.finish_reasons` | What came back and why generation stopped. |
| Usage | `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` | The numbers mod-106 accounting needs. |
| System descriptor | `gen_ai.system` | The provider / vendor (`anthropic`, `openai`, etc.). |
| Message payloads | `gen_ai.prompt.*`, `gen_ai.completion.*` (or events) | The actual messages — the envelope snapshot for replay. |

<!-- needs-research: the message-payload shape is the single
most volatile part of the semconv — it has moved between span
attributes, span events, and log records across drafts. Verify
against the current spec before pinning a specific key. -->

Two framings worth internalising:

- **Request / response / usage are stable.** Model name,
  temperature, max tokens, finish reasons, token counts have been
  in the `gen_ai.*` namespace from the start. These are safe to
  write dashboards against.
- **Payload capture is stabilising.** Where the prompt and
  completion text live (span attributes vs. span events vs.
  log records) has moved more than once. Instrument via a
  library (openinference) so the library carries the churn, not
  your envelope code.

### Rendered against a trace

A single-turn LLM call instrumented to the convention, flat:

```
span: gen_ai.chat
├─ gen_ai.system         = "anthropic"
├─ gen_ai.operation.name = "chat"
├─ gen_ai.request.model  = "claude-sonnet-4-5"
├─ gen_ai.request.temperature = 0.2
├─ gen_ai.request.max_tokens  = 4096
├─ gen_ai.response.model = "claude-sonnet-4-5-20250929"
├─ gen_ai.response.finish_reasons = ["end_turn"]
├─ gen_ai.usage.input_tokens  = 18400
├─ gen_ai.usage.output_tokens = 412
└─ (prompt / completion payload — via events or attributes)
```

The mod-108 ch. 05 slot-tag schema (`context.item.{i}.slot`,
`.item_id`, `.version`, `.position`, `.source`) is a
backend-neutral extension on top of this core. The stable
`gen_ai.*` attributes drive the viewer's model / cost / latency
panels; the `context.item.*` attributes drive the attribution
queries from mod-108.

## The openinference layer — automatic instrumentation on top of OTel

OpenTelemetry's GenAI semconv names the attributes; it does not
by itself auto-instrument your SDK calls. That is where
**openinference** enters.

Openinference is a set of OTel-compatible instrumentation
libraries maintained in Arize's GitHub organisation. Install the
instrumentor for your SDK, configure an OTel exporter, and spans
show up automatically.

<!-- needs-research: confirm the current list of officially
supported openinference instrumentors and their coverage —
the instrumentation matrix changes faster than the semconv. -->

Commonly covered integrations:

- OpenAI Python / TypeScript SDKs.
- Anthropic Python SDK.
- LangChain / LangGraph.
- LlamaIndex.
- DSPy, Haystack, Vercel AI SDK, and more.

Two properties of openinference worth being explicit about:

1. **Vendor-neutral despite the org.** Openinference lives in
   Arize's GitHub, but the spans it emits are OTel spans. Every
   OTel-compatible backend — LangSmith, Langfuse, Phoenix, a
   generic Grafana Tempo — can ingest them. The library is not
   locked to Phoenix.
2. **Convention-aligned, not convention-identical.** Openinference
   predates parts of the OTel GenAI semconv and has its own
   attribute vocabulary (`llm.*`, `input.value`, `output.value`,
   etc.). The projects are converging. Expect both namespaces
   in a trace today; pin a translator in your collector if your
   dashboards need a single vocabulary.

<!-- needs-research: verify the current state of openinference ↔
OTel GenAI semconv alignment — specifically whether openinference
emits `gen_ai.*` attributes natively or still primarily under
`llm.*`. -->

ASCII of the stack:

```
   your app code
        │
        │  (model SDK calls — no manual tracing)
        ▼
   openinference instrumentor
        │
        │  emits OTel spans
        ▼
   OpenTelemetry SDK
        │
        │  OTLP export
        ▼
   backend: LangSmith / Langfuse / Phoenix
```

The practical consequence: **manual `tracer.start_span(...)`
is for the envelope-tagging layer (mod-108 ch. 05) and the
agent-level spans (mod-110), not for the LLM call itself.** The
instrumentor handles the LLM call.

## LangSmith vs Langfuse vs Arize Phoenix — a side-by-side

Three mainstream backends, picked because they cover the
realistic self-host / hosted / framework-native axes. All three
ingest OTel-shaped traces.

<!-- needs-research: feature deltas across these three move
quarterly. Verify the comparison below against each backend's
current docs before shipping. -->

| Dimension | LangSmith | Langfuse | Arize Phoenix |
|---|---|---|---|
| Vendor | LangChain | Langfuse (independent) | Arize |
| License | Proprietary (hosted-first; self-host behind enterprise tier) | Open source (MIT) + hosted cloud | Open source (Elastic v2) + hosted cloud (Arize AX) |
| Ingest | Native LangChain + OTel ingest | OTel-first ingest; also native SDKs | OTel-first; openinference-native |
| Framework affinity | LangChain / LangGraph deepest | Framework-agnostic | Framework-agnostic; openinference-native |
| Native evaluators | LLM-as-judge, custom, dataset-driven | LLM-as-judge, custom, dataset-driven | Ragas native (continuity with mod-108 ch. 05), LLM-as-judge, custom |
| Dataset / experiment UI | Strong | Strong | Strong |
| Replay from trace | Yes (run-on-dataset, prompt playground) | Yes (prompt playground, dataset replay) | Yes (prompt playground, dataset-driven replay) |
| Self-host posture | Enterprise tier only | First-class self-host (Docker / k8s) | First-class self-host (Phoenix OSS) |
| Attribution-query ergonomics | Trace-list filter + eval scores | Trace-list filter + eval scores + SQL | Trace-list filter + Phoenix SDK group-by (used in mod-108 ch. 05) |

Three usage patterns the table hides:

- **LangSmith** is the obvious choice when the app is already
  a LangChain or LangGraph application and the team is on
  hosted infrastructure. The LangChain callback plumbing is the
  deepest integration of any backend; you get rich spans
  without touching a tracer. Trade-off: self-host is gated.
- **Langfuse** is the obvious choice when you need to own the
  trace store — on-prem, data-residency constraints,
  high-volume. OTel-first ingest means openinference and raw
  OTel SDKs both land cleanly. The OSS build has feature parity
  with hosted for the mod-111 posture.
- **Arize Phoenix** is the obvious choice when attribution and
  replay should live next to the traces. The native Ragas
  evaluator is continuity with mod-108 ch. 05 — the slot-tag
  queries in that chapter run unchanged. Hosted Arize AX adds
  production-scale features; OSS Phoenix covers the context
  engineer's workflow.

The honest summary: **all three ingest the same OTel spans; the
UI, the evaluator plumbing, and the hosting model are the real
decision.**

## Picking the backend — three decision axes

Three axes, each with a default:

### Axis 1 — hosted vs self-host

- **Hosted.** Lower ops burden, faster to first trace, trades
  against data-residency and per-trace pricing. LangSmith
  (hosted-first), Langfuse Cloud, Arize AX.
- **Self-host.** Owns the data, scales with the infra budget,
  trades against operational load. Langfuse OSS and Phoenix OSS
  are the honest options here.

Default for an internal mod-111 reference stack: **Phoenix OSS
or Langfuse OSS**. Both self-host cleanly, both ingest OTel,
both hand off to a hosted tier if scale demands it.

### Axis 2 — eval / attribution native vs framework-native

- **Eval / attribution native.** You want the Ragas scores, the
  slot-tag group-by queries, and the trace viewer in one place.
  Phoenix is the straightest line to mod-108 ch. 05 continuity.
- **Framework-native.** You want the viewer to know about
  LangChain chains, LangGraph nodes, agent handoffs out of the
  box. LangSmith is the deepest here for LangChain stacks.

Default when mod-108 continuity matters: **Phoenix**. The
Ragas-on-trace workflow carries over without re-plumbing.

### Axis 3 — existing stack

- **Already on LangChain / LangGraph, hosted.** LangSmith is
  the path of least resistance.
- **Already on OpenAI / Anthropic SDKs, framework-light.**
  Phoenix or Langfuse via openinference — both will trace
  without you writing instrumentation.
- **Already running an OTel collector in prod.** Langfuse or
  Phoenix slot in as another OTLP destination; LangSmith can
  too, with more configuration.

The axes are not orthogonal — a LangChain app that needs self-host
and Ragas evaluators lands on Phoenix. A greenfield OpenAI app
with a dedicated observability team lands on Langfuse. Use the
axes to rule options out, not to pick winners.

## Backend-neutral patterns a context engineer should write

Regardless of backend, three instrumentation patterns are the
context engineer's job to own. They are the same patterns in
every backend because the OTel span shape is the same.

### Pattern 1 — one span per envelope assembly

The mod-102 assembler is the natural parent span for a call. It
owns the `context.item.*` tags from the mod-108 ch. 05 schema.
Downstream LLM spans are children.

```
span: envelope.assemble            <-- your manual span
├─ context.item.0.slot = "system"
├─ context.item.1.slot = "tool_def"
├─ context.item.*                   (mod-108 ch. 05 schema)
│
└─ span: gen_ai.chat                <-- openinference auto-span
   ├─ gen_ai.request.model
   ├─ gen_ai.usage.input_tokens
   └─ …
```

The parent span is where attribution queries filter; the child
span is where cost and latency queries filter. Neither replaces
the other.

### Pattern 2 — rendered envelope as a span attribute or linked blob

Mod-108 ch. 05's "scores without their envelope snapshot" bug
reappears here as a replay hygiene bug. The rendered envelope
must be either:

- An attribute on the envelope-assembly span (cheap, bounded
  size, searchable), or
- A URI into object storage, referenced by an attribute like
  `envelope.snapshot.uri` (scales, requires an extra fetch at
  replay time).

Chapter 04 formalises replay from a stored envelope; this
chapter just names the obligation.

### Pattern 3 — session-id on the root span, propagated

Multi-turn conversations and agent runs (mod-110) require
session-level grouping. The convention:

- Set `session.id` on the root span.
- Propagate it to every child span via the active context, not
  by re-setting it on each span.

Backends disagree on the exact session attribute name; most
accept `session.id` and treat it as a first-class filter in
the trace list.

<!-- needs-research: verify the stable attribute name for session
id across the three backends — LangSmith uses `session_id`
historically; Phoenix and Langfuse accept `session.id`. -->

## What this chapter is *not* teaching

- **Not the full OTel collector topology.** Collector pipelines,
  tail-sampling, exporter fan-out, exemplar linking, dashboard
  stack integration (Grafana, Datadog) — chapter 07 is the
  handoff for the collector / pipeline posture.
- **Not vendor pricing.** Hosted-tier pricing moves quarterly;
  the backend comparison here is on capability, not cost.
  Resources list cites each vendor's current pricing page.
- **Not a backend feature tour.** Each backend ships prompt
  playgrounds, dataset UIs, experiment runners, cost dashboards.
  The mod-111 slice is traces + replay + regression capture.
- **Not the evaluation methodology.** Ragas metric definitions,
  judge rubrics, and attribution queries are mod-108's
  territory. Mod-111 inherits them; it does not re-derive them.
- **Not instrumentation for non-LLM parts of the stack.** HTTP,
  DB, queue instrumentation are standard OTel; the chapter
  stays inside the `gen_ai.*` and `context.item.*` namespaces.

## Summary

- OpenTelemetry's GenAI semantic conventions give LLM spans a
  stable shape: `gen_ai.*` attributes for model / usage /
  finish reasons, a small enum of operation types (chat,
  text completion, embeddings, tool execution). The payload
  layer is still stabilising; the request / response / usage
  layer is safe to build on.
- Openinference is the OTel-compatible auto-instrumentation
  layer for the major SDKs (OpenAI, Anthropic, LangChain,
  LlamaIndex). It is vendor-neutral despite living in Arize's
  org; every OTel backend ingests its spans.
- The three reference backends — LangSmith, Langfuse, Arize
  Phoenix — differ on hosting model, framework affinity, and
  evaluator plumbing, not on span shape. Pick instrumentation
  first, backend second.
- Three decision axes carry most of the choice: hosted vs
  self-host, eval-native vs framework-native, existing-stack
  fit. For mod-111 continuity with mod-108 ch. 05, Phoenix is
  the straightest line.
- Backend-neutral patterns a context engineer always writes:
  one envelope-assembly parent span, rendered envelope stored
  or linked, `session.id` on the root. These are the same in
  every backend because the OTel span shape is the same.
- Chapter 03 picks up where the shape ends: the full
  per-call trace record — envelope, retrieval, model call,
  scores, identifiers — and the schema that makes a trace
  replay-ready.
