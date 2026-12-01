# What This Module Ships

## Motivation

Mod-108 named the context-shaped metric set (ch. 02), built the
variant-sweep harness (ch. 03), installed the long-context
pressure tests (ch. 04), tagged the envelope for attribution
(ch. 05), gated merges on a measured delta (ch. 06), and routed
the two peer handoffs (ch. 07).

This chapter is the "did we ship it" chapter. It names the five
concrete artefacts a peer can inspect, the quality bar on each,
the fourteen-hour pacing split, and the deferrals outward.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Ragas context-metric sheet on one corpus.** A per-row + aggregate sheet of context precision, context recall, faithfulness, and context sufficiency for your target workload's eval dataset. Model id, judge id, Ragas version, dataset tag captured. 25+ rows minimum; 100 preferred. Per-row CSV attached. | Exercise 01 | Baseline numbers cited in exercises 03 and 05; feeds the mod-108 CI gate. |
| 2 | **NIAH + RULER report.** A NIAH heatmap and a RULER effective-length-per-task table for your target model at your workload's p95 length and two waypoints. Three RULER tasks chosen by workload shape, with the choice defended. Capture date, model id, repo SHA on both harnesses. | Exercise 02 | Length-shaped claims in mod-107 design reviews; input to project-103's long-context sign-off. |
| 3 | **Promptfoo envelope-variant sweep.** A sweep over one envelope axis (chunker, ordering, ladder shape, tool-def length, few-shot `K`) with the ch. 02 metric set + at least one cheap assertion (contains / latency). Per-row comparison table + HTML report. The one-axis discipline (ch. 03) respected. | Exercise 03 | Design-review artefact for any envelope-slot change; feeds the CI gate's baseline. |
| 4 | **Phoenix trace-tag attribution walkthrough.** A narrated walkthrough of the slot-tag schema applied to one production-shape trace, with at least one of the three canonical queries executed (which chunk, lost-in-the-middle, which tool version). Screenshots or notebook output; the attribution reads back to a mod-slot and item. | Exercise 04 | The attribution protocol a context engineer runs when a CI delta points at a loss but not at a slot. |
| 5 | **Eval-gated CI job.** A working CI workflow (GHA / GLCI / equivalent) that runs the ch. 02 metric set against candidate envelope PRs, computes per-metric deltas against a re-run baseline, gates on a measured 2× stdev threshold band, and posts a sticky PR comment. Threshold table versioned alongside the dataset. Override mechanism in place with a follow-up-issue requirement. | Exercise 05 | The merge gate for every subsequent envelope change in the project. Core component of project-101 / project-103. |

Each deliverable is scoped so a peer who has read mod-101
through mod-108 can clone the repo, swap in a new workload, and
have the pipeline produce the same five artefacts end-to-end.

## Quality bar

Same shape as mod-106's / mod-107's quality bar, extended for
eval-specific hygiene:

- **Readable by a peer.** A reviewer who did not sit next to you
  can read deliverable 1 and name the weakest metric on your
  envelope; read deliverable 3 and name the winning variant
  and its row-level failure; read deliverable 5 and defend the
  threshold table.
- **Measured, not asserted.** No claim of "context recall went
  up" without a per-row CSV and a judge pinned next to it.
  Numbers from papers / vendors go in resources, not in the
  delivery claim.
- **Audit-dated and version-pinned.** Every result carries
  capture date, model id, judge id, Ragas / Promptfoo version,
  dataset tag, and repo SHA. A result without pins is not a
  measurement.
- **Baseline-aware.** Every delta cites the baseline it was
  computed against. A number without a baseline is a
  starting point, not a measurement.
- **Noise-band aware.** Thresholds and ship/no-ship claims cite
  a measured noise band, not a guessed one. The band-measurement
  run is itself an artefact (noise_band.csv) alongside the
  threshold table.
- **Attribution-tagged where it matters.** Deliverables 1 and
  3's call traces carry the ch. 05 slot-tag schema; a reviewer
  can jump from the number to the Phoenix query that explains
  it.
- **Peer-routed, not centralised.** Any claim that reaches
  outside the ship loop — a public number, an A/B-significance
  claim, a judge-calibration claim — is co-signed by the
  matching peer per chapter 07.

A self-check round-trip: give deliverables 1, 3, and 5 to a
peer. Have them (a) read the Ragas sheet and name the slot
each metric points at; (b) read the sweep and name the winning
variant along with the row that regressed; (c) read the CI gate
config and defend the threshold table. Twenty minutes, fresh
clone, each round-trip succeeds → the module is shippable.

## Pacing — the fourteen-hour split

| Hours | Activity | Deliverables touched |
|---|---|---|
| 0–2 | Read chapters 01 + 02. Set up Ragas + a judge; author the row shape against the chosen workload. | Prep for deliverable 1. |
| 2–4 | Run Ragas on 25+ rows; write up the per-metric reading (what each number says about which slot). | Deliverable 1 draft. |
| 4–6 | Read chapter 04. Install NIAH (Kamradt repo) and run at workload p95 length. | Deliverable 2 NIAH slice. |
| 6–8 | Install RULER (NVIDIA repo). Pick three tasks that match workload. Run at three lengths. | Deliverable 2 RULER slice. |
| 8–10 | Read chapter 03. Install Promptfoo; author one one-axis sweep with the Ragas bridge. | Deliverable 3. |
| 10–12 | Read chapter 05. Install Phoenix; wire the slot-tag schema into the mod-102 assembler; run one attribution query end-to-end. | Deliverable 4. |
| 12–14 | Read chapter 06. Measure the noise band on the baseline. Wire the CI workflow; defend the thresholds; add the override mechanism. | Deliverable 5. |

Three rules the split enforces:

- **Deliverable 1 first.** Everything else depends on the
  Ragas sheet existing. It is the anchor the sweep (3), the
  gate (5), and the attribution walkthrough (4) all read
  against.
- **The pressure tests (deliverable 2) run in parallel with the
  reading.** NIAH and RULER are mostly setup + wait; schedule
  them against the cheaper-model tier so the budget stays
  manageable.
- **The gate (deliverable 5) is last.** You cannot gate on
  thresholds you have not measured; the noise band comes from
  deliverable 1's dataset re-run.

## Not shipped by this module (and why)

Spelled out so the module does not creep into adjacent tracks:

- **Judge-vs-human calibration study.** The kappa evidence that
  a judge agrees with human raters is **deferred to**
  `ai-eval-engineer` (peer, level 30). Mod-108 picks a
  defensible judge (cross-family, pinned), documents the
  choice, and routes the calibration claim. Chapter 07 is the
  contract.
- **Eval-dataset authoring at scale.** Coverage-sampled
  dataset construction, adversarial-case generation,
  deprecation / refresh discipline, drift detection. **Deferred
  to** `ai-eval-engineer`. Mod-108 ships *one* workable
  dataset per deliverable and consumes the peer's maintained
  version downstream.
- **Online eval.** Running judges / rubrics on live traffic,
  sampling policies, quality SLOs. **Deferred to**
  `ai-eval-engineer`. Mod-108 ships *offline* gates and
  *attribution-ready* traces; the online posture reads from
  those traces, it is not built here.
- **Formal statistical methodology.** Bootstrap CIs, power
  analysis, Wilcoxon tests, benchmark-comparison statistics.
  **Deferred to** `model-evaluation-engineer` (peer, level 30,
  ML Engineering family). Mod-108 ships the engineering-grade
  2× stdev band and routes rigorous claims per chapter 07.
- **Model-benchmark gating.** HELM, MMLU, Arena, LMSys, etc.
  **Deferred to** `model-evaluation-engineer`. Mod-108 cites
  benchmarks (RULER, LongBench) as pressure tests on *this*
  model + envelope combination, not as leaderboard claims.
- **Full observability / replay.** Dashboards, SLOs, alerting,
  cost tracking at program scope, full trace replay. **Deferred
  to** `mod-111` within this same track. Mod-108 uses Phoenix
  for attribution; mod-111 picks up the broader posture.
- **Agent-trajectory evaluation.** Multi-step agent run
  scoring, cross-call attribution, agent-shaped quality
  metrics. **Deferred to** `mod-110` within this track.
  Mod-108's single-call attribution schema is the primitive
  mod-110 extends.
- **Prompt-text evaluation.** Changes to prompt *text*
  (wording, voice, few-shot content) are
  `prompt-engineer`'s territory. Mod-108 evaluates the
  *envelope shape*; the sweep across prompt-text variants is
  the prompt-engineer peer's lane.
- **Security-shaped eval (red-team, prompt injection probes).**
  **Deferred to** `mod-109` within this track and to
  `ai-risk-engineer` (peer, level 25). Mod-108 ships quality
  eval; mod-109 ships security eval. The two share the
  Promptfoo and Phoenix plumbing but have different pass
  criteria.

## Integration back into the track

Where mod-108 plugs into the rest of the Context Engineer
curriculum:

- **Backward (what mod-108 reads).** The twelve-slot inventory
  (mod-101), the typed assembler (mod-102) — where the slot
  tags are set, the retrieval contract (mod-103) — the chunks
  that go into `retrieved_contexts`, the memory tiers
  (mod-104), the tool-def slice (mod-105), the cache-boundary
  layout (mod-106), the long-context primitives (mod-107) —
  all of which ship into this module as the surfaces mod-108
  measures.
- **Forward (what mod-108 feeds).** Mod-109's security eval
  reuses the Promptfoo + Phoenix plumbing. Mod-110's agent
  eval extends the slot-tag schema across trajectories.
  Mod-111 picks up the full observability + replay posture on
  the same Phoenix traces. Mod-112 reads mod-108's thresholds
  and overrides as artefacts in the context design-review
  template.
- **Project integration.** Project-101 (context envelope for
  one feature) ships a Ragas sheet (deliverable 1) and a
  variant sweep (deliverable 3) as co-deliverables.
  Project-102 (memory + tools + retrieval agent) adds the
  slot-tag schema (deliverable 4) and the pressure tests
  (deliverable 2) for the agent's p95 length. Project-103
  (end-to-end context package) ships all five, with the CI
  gate (deliverable 5) as the merge discipline.

## Summary

- Five concrete deliverables: a Ragas context-metric sheet, a
  NIAH + RULER report, a Promptfoo variant sweep, a Phoenix
  attribution walkthrough, and an eval-gated CI job.
- Each deliverable is version-pinned, baseline-aware,
  noise-band-aware, and attribution-tagged. A result without
  pins is not a measurement.
- Fourteen hours split: Ragas first, pressure tests in
  parallel with reading, sweep and attribution mid-way, CI
  gate last.
- Six families of work are *not* shipped here and routed to
  peers: judge calibration + dataset lifecycle + online eval +
  drift (→ `ai-eval-engineer`), formal statistics + benchmark
  comparison (→ `model-evaluation-engineer`), broader
  observability / replay (→ mod-111), agent eval (→ mod-110),
  prompt-text eval (→ `prompt-engineer`), security eval
  (→ mod-109 / `ai-risk-engineer`).
- The mod-108 role: produce the envelope-shaped posture at
  engineering altitude, route rigorous claims to the matching
  peer, and gate every envelope PR on a measured delta.

With mod-108 shipped, mod-109 picks up the security surface over
the same envelope: prompt injection, sensitive-information
disclosure, excessive agency, system-prompt leakage, embedding
weaknesses. The Promptfoo + Phoenix plumbing from mod-108 is
reused; the pass criteria flip from "quality maintained" to
"injection surface closed".
