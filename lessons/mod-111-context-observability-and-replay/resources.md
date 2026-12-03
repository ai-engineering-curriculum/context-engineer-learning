# Resources for mod-111-context-observability-and-replay

Primary documentation, specs, and tooling for the topics
covered in mod-111. Curated primary sources only — no
second-hand summaries. The OpenTelemetry GenAI conventions,
vendor SDKs, and observability backends drift quickly; cite
the live page with capture date when authoring a deliverable,
and prefer the official spec or vendor docs over any
third-party write-up.

## Framing (ch. 01)

- Anthropic — *Effective context engineering for AI agents.*
  The framing document the context-engineer track reads
  against; names observability and replay as context-
  engineering responsibilities and justifies mod-111's
  position after attribution (mod-108) and before program
  work (mod-112).
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>

## OpenTelemetry GenAI semantic conventions (ch. 02, 03, 04)

The stabilising span and attribute spec mod-111 instruments
against. The GenAI conventions are an actively developing
area of the OpenTelemetry semantic-conventions project; as of
the first standalone release (v0.1.0, November 2026) every
GenAI attribute family is still marked **Development**
stability. Verify the current version and stability level on
the live spec at capture date before shipping instrumentation.

- OpenTelemetry — *Semantic conventions for generative AI
  systems.* The canonical span names and attribute keys
  mod-111's instrumentation layer emits. In mid-2026 the
  GenAI content moved out of the main semantic-conventions
  repo into its own repository; the live spec is now hosted
  there.
  <https://github.com/open-telemetry/semantic-conventions-genai>
- OpenTelemetry — semantic-conventions-genai repository, model
  directory. The source of truth for the spec; open pull
  requests here show attribute changes in flight.
  <https://github.com/open-telemetry/semantic-conventions-genai/tree/main/model>
- OpenTelemetry — main documentation. Concept overview
  (traces, spans, attributes, context propagation, exporters)
  the GenAI conventions are a specialisation of.
  <https://opentelemetry.io/docs/>
- OpenTelemetry — Python SDK docs. The SDK the reference
  instrumentation in ch. 03 is set on; covers tracer
  providers, span processors, OTLP exporters, sampling.
  <https://opentelemetry.io/docs/languages/python/>

## Arize Phoenix (ch. 02, 03, 05 default backend)

The default observability backend the module instruments
against; vendor-neutral because it ingests OpenInference /
OTel-shaped spans from any LLM SDK.

- Arize AI — Phoenix documentation. Local-first LLM
  observability app with trace, dataset, and evaluator views.
  <https://docs.arize.com/phoenix>
- Arize AI — Phoenix GitHub repository. The reference
  implementation, Docker image, and Python client.
  <https://github.com/Arize-ai/phoenix>
- Arize AI — OpenInference repository. Vendor-neutral OTel
  instrumentation for LLM SDKs (OpenAI, Anthropic, LangChain,
  LlamaIndex, Bedrock, Vertex, LiteLLM, DSPy, and more);
  produces OTel-shaped spans compatible with Phoenix,
  LangSmith, and Langfuse.
  <https://github.com/Arize-ai/openinference>
- Arize AI — Phoenix evaluators. Ragas integration and
  LLM-as-judge wrappers that run over captured traces to
  back-feed ch. 06's eval-fixture pipeline.
  <https://docs.arize.com/phoenix/evaluation/evaluators>

## Langfuse (ch. 02)

Open-source LLM observability backend; the ch. 02 alternative
when the team prefers a self-hosted OSS stack over the Arize
hosted / local Phoenix split.

- Langfuse — official documentation. Tracing, prompt
  management, dataset and eval workflows.
  <https://langfuse.com/docs>
- Langfuse — GitHub repository. Self-host reference, SDKs,
  OpenAPI schema.
  <https://github.com/langfuse/langfuse>
- Langfuse — OpenTelemetry ingest.
  <https://langfuse.com/integrations/native/opentelemetry>

## LangSmith (ch. 02)

LangChain's hosted tracing + eval platform; the ch. 02
alternative when the team already runs on LangChain /
LangGraph and prefers the native backend over OpenInference.

- LangSmith — docs home. Entry point for the SDK, concepts,
  and how-to guides.
  <https://docs.smith.langchain.com/>
- LangSmith — tracing / observability concepts. The trace,
  run, and project data model mod-111 maps onto.
  <https://docs.smith.langchain.com/observability>
- LangSmith — evaluation and datasets. The regression-to-
  fixture pipeline ch. 06 integrates with when the chosen
  backend is LangSmith instead of Phoenix.
  <https://docs.smith.langchain.com/evaluation>

## Replay and determinism (ch. 04)

The APIs ch. 04's trace shape captures so a replay can
reproduce a generation bit-for-bit (or admit that the
provider does not expose the surface). Seed availability and
determinism guarantees move between model versions; verify
on the live reference at capture date.

- OpenAI — advanced usage guide (seed parameter,
  reproducible outputs). The reference for OpenAI's `seed` +
  `system_fingerprint` replay posture. The reproducible-
  outputs content moved out of its own page into the
  Advanced usage guide; verify the anchor at capture date.
  <https://developers.openai.com/api/docs/guides/advanced-usage>
- Anthropic — Claude API reference. The parameter surface
  (model, temperature, top_p, top_k, tools, system, messages,
  stop_sequences) ch. 04's trace shape captures. The
  Messages API does not expose a public `seed` parameter, so
  ch. 04's Anthropic replay posture is parameter-capture +
  low-temperature, not bit-exact reproduction; re-check the
  live reference at capture date.
  <https://platform.claude.com/docs/en/api>
- Google — Gemini API reference. The generation parameters
  (model, temperature, top_p, top_k, candidateCount,
  `seed`, safety settings) ch. 04's trace shape captures for
  Gemini. The Gemini API accepts a `seed` field under
  `generationConfig` but the determinism is best-effort —
  some models (e.g. gemini-2.5-pro) have been reported to
  drift even with seed + fixed temperature; verify the live
  reference for your target model at capture date.
  <https://ai.google.dev/gemini-api/docs>
- Anthropic — prompt caching docs. Cache-hit vs cache-miss
  affects both economics (mod-106) and the bytes a replay has
  to reconstruct; ch. 03 captures the cache-key inputs the
  spans need to attribute hits.
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching>

## Eval back-feed (ch. 06)

The pipeline that turns a captured regression trace into a
repeatable eval fixture. Reuses the mod-108 Ragas and
Promptfoo plumbing; this section lists the primary sources
the ch. 06 workflow calls into.

- Ragas — official documentation. Metric suite (context
  precision, context recall, faithfulness, context
  sufficiency, answer relevancy) the replayed fixture is
  scored against.
  <https://docs.ragas.io/>
- Ragas — GitHub repository. Reference implementation; pin
  the version — schemas changed between v0.1 and v0.2.
  <https://github.com/explodinggradients/ragas>
- Promptfoo — *CI/CD* integration docs. Reference patterns
  for wiring Promptfoo into GitHub Actions / GitLab CI; ch.
  06's gating workflow is built on this shape.
  <https://www.promptfoo.dev/docs/integrations/ci-cd/>
- GitHub — Actions documentation. `paths` filter, `cache`
  action, `concurrency`, custom outputs; the CI primitives
  the ch. 06 workflow is set on.
  <https://docs.github.com/en/actions>

## Adjacent observability stacks (ch. 02 alternatives)

Not the mod-111 reference, but a context engineer should
know they exist and share the OTel shape so an envelope
instrumentation is portable across backends.

- Weights & Biases — Weave. LLM tracing and eval inside the
  W&B platform; the ch. 02 alternative when the team already
  runs W&B for model training telemetry.
  <https://weave-docs.wandb.ai/>
- Datadog — LLM Observability (now also marketed under
  "Agent Observability"). The ch. 02 alternative when the
  team already runs Datadog for infra and wants LLM traces
  in the same pane.
  <https://docs.datadoghq.com/llm_observability/>
- Honeycomb — documentation home. Honeycomb's wide-event /
  trace model is a natural fit for the slot-tagged spans
  mod-111 emits; its Agent Observability / Agent Timeline
  work is aligned with the OTel GenAI conventions.
  Honeycomb's dedicated GenAI docs page is not stably URL-
  addressable yet — start from the docs home and the
  Agent Observability use-case page below.
  <https://docs.honeycomb.io/>
  <https://www.honeycomb.io/use-cases/agent-observability>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/`
  — the twelve-slot inventory mod-111's span attributes are
  keyed on so a trace reads as an envelope, not a flat blob.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the
  typed assembler whose per-slot assembly events the
  ch. 03 instrumentation emits spans around.
- `../mod-103-retrieval-into-context/` — the retrieval slot
  whose candidate set, filter decisions, and dedup are
  captured as structured events on the retrieval span.
- `../mod-104-memory-and-state/` — the memory tiers whose
  reads and writes mod-111 traces as separate spans so the
  attribution schema can land on `tier`-aware item ids.
- `../mod-105-tool-definitions-and-mcp-context/` — the
  tool-def slot whose version and schema hash the ch. 04
  replay posture pins so a tool-contract drift is auditable.
- `../mod-106-prompt-caching-and-context-economics/` — the
  budget sheet whose latency and token thresholds the
  ch. 05 envelope-diffing workflow reads against when
  deciding whether a regression is economic or quality.
- `../mod-107-window-management-and-compression/` — the
  compression and eviction primitives mod-111 traces as
  explicit decisions on the window-management span.
- `../mod-108-context-evaluation-and-attribution/` — the
  attribution schema and Ragas metric set mod-111's spans
  carry so a replayed trace plugs straight back into the
  mod-108 eval pipeline.
- `../mod-109-context-security-and-governance/` — the
  security-shaped eval and audit log that mod-111's trace
  retention, scrubbing, and access-control posture serves.
- `../mod-110-context-for-agents-and-workflows/` — the
  agent trajectory that mod-111's per-turn spans stitch
  into a replayable session trace.
- `../mod-112-context-program-and-cross-functional-collaboration/`
  — the design-review template that consumes mod-111's
  observability + replay posture as a program artefact.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage
  map.

## External peer tracks (linked out)

- `ai-eval-engineer-learning` — peer track at level 30; owns
  application-layer eval methodology (judge calibration,
  dataset lifecycle, online eval, drift detection). The
  ch. 07 primary handoff — mod-111 ships traces + replay
  fixtures that the eval-engineer picks up as a dataset.
  <https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning>
- `model-evaluation-engineer-learning` — peer track at
  level 30 (ML Engineering family); owns statistical
  methodology (kappa, bootstrap CIs, power analysis,
  benchmark comparison statistics). The ch. 07 secondary
  handoff for when a regression surfaced by mod-111 needs
  significance testing before it is called a regression.
  <https://github.com/ml-engineering-curriculum/model-evaluation-engineer-learning>
- `rag-engineer-learning` — peer track at level 30; the
  retrieval pipeline whose output ch. 03's retrieval-span
  instrumentation captures (candidate set, filter trace,
  dedup trace, final selection).
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
- `prompt-engineer-learning` — lower, Workforce family;
  model-side regression debugging (prompt-text sweeps on a
  fixed envelope) lives there, not in mod-111. The ch. 08
  deferral for prompt-shaped follow-up on a traced
  regression.
  <https://github.com/ai-workforce-curriculum/prompt-engineer-learning>
- `ai-risk-engineer-learning` — peer track at level 25
  (Governance family); red-team and adversarial trace
  analysis (jailbreak replay, prompt-injection forensics,
  policy-violation triage) lives there. The ch. 08 deferral
  for security-shaped follow-up on a traced regression.
  <https://github.com/ai-governance-curriculum/ai-risk-engineer-learning>
- `agentic-ai-engineer-learning` — peer track; agent-
  trajectory replay at scale (multi-turn session replay,
  tool-call rewind, counterfactual branch exploration)
  lives there. The ch. 08 deferral and the mod-110
  reference for when mod-111's single-session replay needs
  to generalise to a fleet.
  <https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning>
