# mod-108-context-evaluation-and-attribution: Context Evaluation and Attribution

**Estimated effort:** 14 hours

The eighth module of the Context Engineer track. Picks up the
*measurement* posture that validates every mod-101–107 deliverable
and that every later mod reads against. Installs the
context-shaped metric set (**context precision, context recall,
faithfulness, context sufficiency**) with Ragas on a RAG pipeline
and composes it with Promptfoo for envelope-variant sweeps.
Installs the long-context pressure tests — Kamradt's
Needle-In-A-Haystack, Hsieh et al.'s RULER, Bai et al.'s
LongBench — and names which test answers which failure mode.
Installs the attribution layer: Arize Phoenix traces + a
structured slot-tag schema (`(slot, item_id, version, position,
source)`) that lets a regression investigation name *which
retrieved chunk, which tool definition, which memory entry,
which few-shot example* moved the score. Wires the whole posture
into an eval-gated CI job that runs on every envelope-touching
PR, computes per-metric deltas against a re-run baseline, gates
on a measured 2× stdev noise band, and posts a sticky
comparison comment. Documents the two peer handoffs:
`ai-eval-engineer` (peer, level 30) for judge-vs-human
calibration, dataset lifecycle, online eval, and drift;
`model-evaluation-engineer` (peer, level 30, ML Engineering
family) for statistical methodology (Cohen's kappa, bootstrap
CIs, power analysis).

## Learning objectives

- Author the context-shaped metric set — context precision,
  context recall, context sufficiency, faithfulness-to-context
  — with Ragas on a RAG pipeline; add Promptfoo evals for
  prompt / envelope variants
- Run long-context pressure tests — Kamradt's
  Needle-In-A-Haystack, Hsieh et al.'s RULER (needle +
  multi-hop + aggregation), Bai et al.'s LongBench — and know
  which test to run for which failure mode
- Attribute wins and losses to specific context items — which
  retrieved chunk, which tool definition, which memory entry,
  which few-shot example — using Arize Phoenix traces and
  structured-trace tags
- Design eval-gated context changes — a CI job that runs the
  eval suite against a candidate envelope change and gates
  merge on delta — and defend the thresholds
- Hand off deep eval-engineering (judge-vs-human calibration,
  online eval, eval drift) to `ai-eval-engineer` (peer,
  level 30) and document the contract
- Hand off deep statistical methodology (Cohen's kappa,
  bootstrap CIs, power analysis) to
  `model-evaluation-engineer` (peer, level 30, ML Engineering
  family) where the eval claim demands it

## Chapters

- [`01-why-context-eval-needs-its-own-metric-set.md`](01-why-context-eval-needs-its-own-metric-set.md)
  — the altitude mismatch between end-task metrics and
  envelope-slot regressions; the four context-shaped questions
  (precision / recall / faithfulness / sufficiency); three
  failure stories mapped to envelope surfaces; where the
  metric set has gaps and why attribution is the bridge; the
  three altitudes of eval (smoke, metric run, pressure test).
- [`02-ragas-and-the-context-shaped-metric-set.md`](02-ragas-and-the-context-shaped-metric-set.md)
  — the four Ragas metrics one at a time (score range, inputs,
  mechanism, what a bad score points at); the dataset row
  shape (`question`, `retrieved_contexts`, `response`,
  `reference`, optional `reference_contexts`); judge choice
  discipline (cross-family, pinned, calibration handoff); the
  three noise sources (judge / decomposition / dataset) and
  how to read numbers against them.
- [`03-promptfoo-and-envelope-variant-sweeps.md`](03-promptfoo-and-envelope-variant-sweeps.md)
  — the three axes (variants × tests × assertions); the
  one-axis-per-sweep discipline; a minimal
  `promptfooconfig.yaml`; the assertion-type cost ladder
  (equals / contains / regex / latency < python < llm-rubric);
  the Ragas bridge shim; the row-level delta reading vs. the
  pass-rate trap; ordering sweeps (dead-zone materialised)
  and tool-def length sweeps as recurring patterns.
- [`04-long-context-pressure-tests.md`](04-long-context-pressure-tests.md)
  — why pressure tests answer a different question than the
  metric set; the mapping of failure modes to probes (NIAH /
  RULER-VT / RULER-multi-key / LongBench HotpotQA /
  LongBench summarisation / tool-choice-NIAH); install
  sequences for Kamradt NIAH and NVIDIA RULER; LongBench as
  the naturalistic calibrator; the "which test to run for
  which regression" runbook.
- [`05-phoenix-and-trace-tag-attribution.md`](05-phoenix-and-trace-tag-attribution.md)
  — OpenTelemetry GenAI semantic conventions as the span
  frame; the mod-108 slot-tag schema (`(slot, item_id,
  version, position, source)`); instrumenting the mod-102
  assembler before rendering; the three canonical
  attribution queries (which chunk, lost-in-the-middle, which
  tool version); the three attribution-hygiene failure modes
  (tagging after rendering, unversioned items, scores
  without envelope snapshot).
- [`06-eval-gated-context-changes.md`](06-eval-gated-context-changes.md)
  — the gate shape (path filter → pinned run → re-run
  baseline → per-metric delta → threshold-band gate →
  sticky PR comment); the 2× stdev noise-band method for
  defensible thresholds; the reference GitHub Actions
  workflow; cost control (baseline caching, cheap/expensive
  split, sample for huge datasets); the required override
  mechanism; what a good PR comment looks like.
- [`07-handoffs-to-eval-and-model-eval-peers.md`](07-handoffs-to-eval-and-model-eval-peers.md)
  — the `ai-eval-engineer` peer contract (judge
  calibration, dataset lifecycle, online eval, drift); the
  `model-evaluation-engineer` peer contract (statistical
  methodology, bootstrap CIs, power analysis, benchmark
  comparison); the three failure modes the contracts prevent
  (engineer owns everything / nothing / peers do the same
  work twice); the per-claim vs. per-quarter engagement
  cadences.
- [`08-what-this-module-ships.md`](08-what-this-module-ships.md)
  — the five concrete deliverables (Ragas sheet, NIAH+RULER
  report, Promptfoo sweep, Phoenix attribution walkthrough,
  eval-gated CI job), the quality bar on each, the fourteen-
  hour pacing split, and the deferrals outward (eval
  methodology, statistics, observability breadth, agent eval,
  prompt-text eval, security eval).

## Exercises

- [`exercise-01`](exercises/exercise-01-ragas-context-metrics-on-one-corpus.md)
  — Ragas context-metric sheet on one corpus for your target
  workload; the four metrics per-row + aggregate; pins,
  judge choice, dataset shape; three rows to open in Phoenix
  as the attribution lead.
- [`exercise-02`](exercises/exercise-02-needle-in-haystack-plus-ruler-run.md)
  — Kamradt NIAH + NVIDIA RULER on your target model; three
  tasks chosen by workload shape; the effective-length-per-
  task table that mod-107's ladder must cap against.
- [`exercise-03`](exercises/exercise-03-promptfoo-envelope-variant-sweep.md)
  — one-axis Promptfoo sweep over an envelope slot (chunker,
  ordering, ladder, tool-def length, few-shot `K`, or
  cache-boundary); row-level delta reading and winner
  defence; noise-band check.
- [`exercise-04`](exercises/exercise-04-phoenix-trace-tag-attribution-walkthrough.md)
  — Arize Phoenix wired to the mod-102 assembler with the
  slot-tag schema; one of the three canonical attribution
  queries executed end-to-end; the walk-back from "metric
  moved" to "this specific envelope item moved it".
- [`exercise-05`](exercises/exercise-05-eval-gated-context-change-ci-job.md)
  — the eval-gated CI workflow (GHA reference) with
  measured-noise-band thresholds, baseline caching,
  sticky-PR comment, and a documented override mechanism
  with follow-up-issue requirement.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent
  content cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — the
Ragas project + paper, Promptfoo docs, Kamradt NIAH repo,
Hsieh et al. RULER paper + NVIDIA repo, Bai et al. LongBench
paper + repo (v1 and v2), Arize Phoenix docs, OpenTelemetry
GenAI semantic conventions, and the peer-track links to
`ai-eval-engineer-learning`,
`model-evaluation-engineer-learning`, and
`rag-engineer-learning`.

## Next

Mod-109
([`../mod-109-context-security-and-governance`](../mod-109-context-security-and-governance))
picks up the security surface over the same envelope: prompt
injection (OWASP LLM01), sensitive-information disclosure
(LLM02), excessive agency (LLM06), system-prompt leakage
(LLM07), vector / embedding weaknesses (LLM08). The Promptfoo
and Phoenix plumbing from mod-108 are reused directly; the pass
criteria flip from "quality maintained" to "injection surface
closed". The peer handoff shape is similar (route deep
red-team program ownership to `ai-risk-engineer`); the
engineering altitude is the same.

Beyond mod-109: mod-110 picks up multi-step agent context and
reuses the mod-108 slot-tag schema across trajectories;
mod-111 picks up the full observability + replay posture on
the same Phoenix traces (mod-108 uses Phoenix for
attribution, mod-111 uses it for replay); mod-112 reads
mod-108's thresholds and override log as artefacts in the
context design-review template.

The discipline shipped here — measure every envelope change
against a re-run baseline, pin everything, attribute wins to
specific items, route rigorous claims to the matching peer —
is the eval posture every subsequent module reads against.
