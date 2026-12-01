# mod-111-context-observability-and-replay: Context Observability and Replay

**Estimated effort:** 10 hours

The eleventh module of the Context Engineer track. Takes the
attribution traces installed in
`../mod-108-context-evaluation-and-attribution` and raises them
to a **replay** bar: a trace is not finished when it is readable
— it is finished when a production regression can be *reproduced
from the trace payload alone*. mod-108 traces are diagnostic
("which slot moved the score"); mod-111 traces are forensic
("rerun this exact failure, bit-for-bit, from the trace").

Installs the three-step observability workflow that this module
ships against: **instrument** the context pipeline against the
OpenTelemetry GenAI semantic conventions (`gen_ai.*` span
attributes) with LangSmith / Langfuse / Arize Phoenix as the
backend; **diff** a pinned good envelope against a pinned bad
envelope to localise the regression to one envelope field; and
**back-feed** that regression into mod-108's eval dataset as a
fixture with full lineage metadata, so the next PR that would
reintroduce it fails the CI gate.

Names the `ai-eval-engineer` (peer, level 30) handoff for the
broader observability program — dashboards, alerts, cost
tracking, online eval, drift — which the Context Engineer does
not own but *does* produce the trace-shape and fixture
contracts against.

## Learning objectives

- Instrument the context pipeline — per-call traces capturing
  system prompt, retrieved chunks, tool catalog, memory
  snapshot, cache hits, model version, decoding config — using
  LangSmith / Langfuse / Arize Phoenix, following the
  OpenTelemetry GenAI semantic conventions (`gen_ai.*`
  attributes)
- Design the trace shape so a production regression can be
  reproduced from the trace alone — pinned provider, pinned
  model version, pinned decoding config, full envelope,
  deterministic retrieval re-run
- Diff envelopes between runs — a pinned good run vs. a pinned
  bad run — and pinpoint which envelope field drove the
  regression
- Drive reviews from observability data — regressions fed back
  into the eval suite as fixtures (mod-108), context changes
  gated behind the eval suite before shipping
- Hand off the broader observability program (dashboards,
  alerts, cost tracking) to `ai-eval-engineer` (peer, level 30)
  and document the contract

## Chapters

- [`01-from-attribution-to-replay-the-observability-posture.md`](01-from-attribution-to-replay-the-observability-posture.md)
  — the observability-vs-attribution altitude distinction;
  mod-108 traces as diagnostic vs. mod-111 traces as forensic;
  the three-step workflow (instrument → diff → fixture
  back-feed); the replayability bar; "a non-replayable trace
  is a design smell".
- [`02-otel-genai-conventions-and-the-backend-choice.md`](02-otel-genai-conventions-and-the-backend-choice.md)
  — OpenTelemetry GenAI semantic conventions as the portable
  spine (`gen_ai.*` span attributes); openinference as
  automatic instrumentation on top of OTel; LangSmith vs.
  Langfuse vs. Arize Phoenix side-by-side; picking the
  backend against hosting / cost / OSS posture.
- [`03-instrumenting-the-context-pipeline.md`](03-instrumenting-the-context-pipeline.md)
  — the seven mandatory capture fields (system prompt,
  retrieved chunks, tool catalog, memory snapshot, cache
  hit/miss, model + provider + version, decoding config);
  where to instrument (assembler, retriever, cache layer,
  model-call wrapper); the envelope-snapshot URI pattern for
  large payloads.
- [`04-trace-shape-for-exact-reproducibility.md`](04-trace-shape-for-exact-reproducibility.md)
  — the replayability bar as a contract; the three pinned
  layers (model / envelope / retrieval); the pin inventory;
  the replay checklist signed off line by line; four
  determinism-caveat patterns (sampling, tool side-effects,
  provider drift, cache warmth).
- [`05-envelope-diffing-and-regression-localisation.md`](05-envelope-diffing-and-regression-localisation.md)
  — the two-trace setup (pinned good vs. pinned bad);
  structural diff vs. content diff; the localisation workflow;
  three worked examples (retrieval-side, tool-definition-side,
  model-side regressions); four diffing anti-patterns.
- [`06-regression-to-eval-fixture-pipeline.md`](06-regression-to-eval-fixture-pipeline.md)
  — the back-feed workflow from mod-111 trace into mod-108
  dataset; the fixture format with mod-111 lineage metadata
  (trace id, envelope snapshot, pin inventory);
  lineage-is-non-negotiable; anonymisation at the fixture
  boundary; three back-feed anti-patterns.
- [`07-handoff-to-ai-eval-engineer-the-observability-program.md`](07-handoff-to-ai-eval-engineer-the-observability-program.md)
  — the ownership line against `ai-eval-engineer` (peer,
  level 30); the four-field handoff contract (trace shape,
  fixture lineage, replay checklist, cost envelope); three
  failure modes the contract prevents; per-PR / per-incident
  / per-quarter engagement cadence; the
  `model-evaluation-engineer` secondary peer.
- [`08-what-this-module-ships.md`](08-what-this-module-ships.md)
  — the five concrete deliverables (instrumented app,
  replay-checklist-pass trace, envelope-diff writeup,
  regression-to-fixture PR, handoff doc), the ten-hour pacing
  split, and the deferrals outward (dashboard design, alert
  routing, cost analytics, online eval, drift).

## Exercises

- [`exercise-01`](exercises/exercise-01-instrument-one-app-with-otel-genai-conventions.md)
  — instrument one real app end-to-end with the OTel GenAI
  conventions + mod-108 ch. 05 slot-tag schema; any backend
  (LangSmith / Langfuse / Arize Phoenix) acceptable; the
  seven mandatory fields all captured.
- [`exercise-02`](exercises/exercise-02-trace-shape-for-exact-reproducibility.md)
  — capture one trace against the ex. 01 app that is
  demonstrably replayable from the trace alone; the ch. 04
  replay checklist signed off line by line; a reproduced
  output attached as evidence.
- [`exercise-03`](exercises/exercise-03-envelope-diff-workflow-good-vs-bad-run.md)
  — take a pinned good trace and a pinned bad trace from the
  same app, walk the ch. 05 localisation workflow, pinpoint
  the regression field, and confirm via minimal-pair replay
  that the named field is the mover.
- [`exercise-04`](exercises/exercise-04-regression-to-eval-fixture-back-feed.md)
  — convert the ex. 03 regression into a permanent fixture in
  mod-108's eval dataset with full lineage metadata; mod-108
  CI gate passing on main and failing on a simulated
  reintroduction.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent
  content cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — the
OpenTelemetry GenAI semantic conventions, openinference
instrumentation, LangSmith docs, Langfuse docs, Arize Phoenix
docs, the mod-108 slot-tag schema reference, and peer-track
links to `ai-eval-engineer-learning` and
`model-evaluation-engineer-learning`.

## Next

Mod-112
([`../mod-112-context-program-and-cross-functional-collaboration`](../mod-112-context-program-and-cross-functional-collaboration))
picks up the program altitude: the context design-review
template, the cross-functional ownership map, and the
engineering-handoff contracts with `ai-eval-engineer`,
`ai-risk-engineer`, `rag-engineer`, and
`model-evaluation-engineer`. Mod-112 consumes mod-111's handoff
doc directly as one input to the design-review template —
specifically the trace-shape, fixture-lineage, and replay
checklist contracts shipped here.
