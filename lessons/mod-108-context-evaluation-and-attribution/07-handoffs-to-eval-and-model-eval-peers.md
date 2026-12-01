# Handoffs to the Eval-Engineer and Model-Evaluation Peers

## Motivation

Chapters 02–06 built the context-engineer's eval posture: the
metric set, the variant sweep, the pressure tests, the
attribution layer, and the CI gate. Every one of those chapters
had a short "what this chapter is *not* teaching" section that
pointed at a peer. This chapter is the one that makes the
routing explicit.

Two peers at level 30 sit on the other sides of this module's
seams:

1. **`ai-eval-engineer`** (peer, level 30, AI Engineering
   family). Owns the application-layer eval methodology at
   depth: judge-vs-human calibration, eval-dataset lifecycle,
   online eval posture, eval drift detection, the human-rating
   program. Mod-108 *uses* the methodology they own; they *do
   not* own the envelope.
2. **`model-evaluation-engineer`** (peer, level 30, ML
   Engineering family). Owns statistical methodology for eval
   claims at depth: Cohen's kappa for inter-rater agreement,
   bootstrap confidence intervals for metric deltas, power
   analysis for sample size, significance testing for A/B
   comparisons, the formal construction of model-evaluation
   benchmarks. Mod-108 *approximates* their statistics at
   engineering altitude; they *do not* own the envelope either.

The failure mode this chapter is designed to prevent is
*collapsing both seams into one*. A context engineer who tries
to own judge calibration *and* bootstrap CIs on top of
chapter 02–06's deliverables is doing three jobs badly. A
context engineer who routes both seams and never runs any
approximation of either is blind. The sweet spot is: the
chapter-02–06 posture at engineering altitude, with a documented
contract to each peer at their altitude.

## The two seams — what each peer actually owns

### `ai-eval-engineer` — application-layer eval methodology

This peer's track is the methodology side of what mod-108 only
scratches. Their deliverables, typed against mod-108's chapters:

| Mod-108 chapter | What mod-108 ships | What `ai-eval-engineer` ships at depth |
|---|---|---|
| Ch. 02 (Ragas metrics) | The four metrics run against one dataset with one pinned judge. | **Judge-vs-human calibration study.** A labelled rubric, N human raters, inter-rater agreement (Cohen's kappa or Fleiss's kappa if more than two raters), judge-vs-human agreement, a defended choice of judge model. The *claim* "the judge agrees with humans at kappa ≥ 0.75" is theirs, not ours. |
| Ch. 03 (Promptfoo sweeps) | A variant sweep producing a comparison table. | **Eval dataset design and curation.** Coverage sampling, adversarial-case generation, failure-mode taxonomy, dataset-refresh cadence, deprecation discipline for stale rows. The *claim* "this dataset is representative of production traffic" is theirs, not ours. |
| Ch. 04 (pressure tests) | NIAH + RULER + LongBench installed on your stack. | **Long-context benchmark methodology** — which benchmarks count for which claims, how benchmark scores transfer to workload behaviour, how a benchmark's limitations constrain its claims. The *claim* "LongBench HotpotQA at 10k is the right calibration for this workload" is theirs, not ours. |
| Ch. 05 (Phoenix attribution) | Slot-tagged traces + the three attribution queries. | **Online eval posture.** Running judges / rubrics / Ragas over live traffic as it flows, sampling policies, SLO alerts, the online-vs-offline eval contract. The *claim* "this quality SLO is monitored at 95 % of traffic" is theirs, not ours. |
| Ch. 06 (CI gate) | The 2× stdev threshold band and the gate workflow. | **Eval drift detection.** The ongoing posture that catches when the eval dataset itself is degrading (memorisation leakage, model releases eating adversarial rows, judge drift). The *claim* "the eval is still measuring what we think it measures" is theirs, not ours. |

Two readings of the table:

- **Mod-108 is the *producer side*; `ai-eval-engineer` is the
  *methodology side*.** A context engineer reads the
  methodology peer's calibration study and *configures* the
  judge against it; they do not re-run the study themselves.
- **Mod-108 ships the envelope-shaped posture; the eval peer
  ships the harness-shaped posture.** Both are necessary; both
  are different jobs.

### `model-evaluation-engineer` — statistical methodology

This peer's track covers the ML-engineering statistics that
turn an engineering delta into a defensible claim. Their
deliverables, typed against mod-108:

| Mod-108 chapter | What mod-108 ships | What `model-evaluation-engineer` ships at depth |
|---|---|---|
| Ch. 02 (Ragas metrics) | N ≥ 25 rows, means and deltas, a judge model id pinned. | **Formal uncertainty quantification.** Bootstrap confidence intervals on metric means, a power analysis for sample size, variance decomposition between judge noise / decomposition noise / content noise. |
| Ch. 03 (Promptfoo sweeps) | A per-row delta table, "variant B wins at +0.05". | **Significance testing for A/B deltas.** A Wilcoxon signed-rank test on paired per-row deltas, or a bootstrap CI on the delta, with a defended α and β. The *claim* "variant B beats variant A at α = 0.05" is theirs. |
| Ch. 04 (pressure tests) | Pass/fail at each length-and-task cell. | **Formal benchmark comparison.** Significance of two models' RULER / LongBench deltas, benchmark-construction statistics (item response theory, etc. where it applies), the statistics of leaderboard comparison. |
| Ch. 06 (CI gate) | The 2× stdev band as the gate threshold. | **A principled threshold.** Replace the engineering-grade 2× stdev heuristic with a bootstrap CI or a power-analysis-derived minimum detectable effect size. The gate retains its shape; the thresholds become statistically defended. |

The rule of thumb: **when a mod-108 claim must survive external
scrutiny** (a design review with a sceptical reviewer; a
regulatory artefact; a published benchmark number; a public
case study), the `model-evaluation-engineer` seam is engaged.
When the claim lives inside the team's ship-or-no-ship loop,
the engineering-grade heuristics are enough.

## The contract — what mod-108 hands over and what comes back

Clean seams require explicit contracts. Spelled out:

### Contract with `ai-eval-engineer`

**Mod-108 provides:**

- A *shortlist of judge candidates* for the LLM-judged metrics
  (chapter 02), with the context engineer's preference and
  rationale.
- A *rubric* for each metric that the eval peer can turn into a
  human-rating study. The Ragas defaults are a starting point,
  not the end.
- An *eval dataset v0* with the row shape (chapter 02) and the
  workload-shape cases the context engineer thinks adversarial.
- The *slot-tag schema* (chapter 05) so the online-eval stream
  can inherit the attribution layer.

**`ai-eval-engineer` returns:**

- A *calibrated judge recommendation* with kappa evidence
  against humans.
- An *authored and maintained eval dataset* with a refresh
  cadence and a deprecation policy. The dataset becomes a
  tracked artefact; versioning is theirs.
- A *failure-mode taxonomy* that the chapter-05 attribution
  queries can condition on.
- A *drift-detection posture* that the context engineer
  consumes as a signal: "re-measure the noise band because the
  judge drifted."

The exchange cadence is **per-quarter review**, with a flagged
re-engagement on any of: a new metric, a model release that
changes judge availability, a significant workload shift, or a
drift signal that the current dataset is aging out.

### Contract with `model-evaluation-engineer`

**Mod-108 provides:**

- The *per-row score artefact* from chapter 02 / 03 runs —
  not just the aggregates. Statistical methods want the
  distribution, not the mean.
- The *baseline and candidate* envelope definitions, so the
  peer can reason about paired vs. unpaired deltas.
- The *pinned versions* (model, judge, library, dataset).
  Statistics on an unpinned run are not statistics.
- The *noise-floor sample* used for the CI gate's 2× stdev
  threshold — the peer can audit it and replace it.

**`model-evaluation-engineer` returns:**

- *Formal CIs or significance tests* on specific claims the
  engineering gate elevated to a reviewable statement — e.g.
  "variant B strictly dominates variant A on recall".
- *Threshold revisions* with explicit rationale — e.g. "the
  minimum detectable effect size at N = 100 is 0.04, set the
  gate at ≥ −0.04".
- *Benchmark comparison methodology* for RULER / LongBench
  claims at the time they are elevated to a design-review
  artefact or an external claim.

The exchange cadence is **per-claim**, not per-quarter. The
context engineer engages the stats peer *when a claim is being
made to someone outside the eval loop* — a design review, a
partner team, an external publication.

## The three failure modes the contracts prevent

### Failure 1 — the context engineer owns everything

The engineer writes a kappa study against three human raters,
recomputes bootstrap CIs on every CI run, and authors a 300-row
eval set with adversarial coverage. They get good numbers.
They spend 60 % of their time on methodology; the envelope work
slows. **The fix:** route both seams; use the time saved on the
envelope itself.

### Failure 2 — the context engineer owns nothing

The engineer refuses to run Ragas because "that's the eval
peer's job". The envelope ships with no numbers, the
regression investigations have no evidence, and every quality
question routes to a committee. **The fix:** the chapter-02–06
posture at engineering altitude is this role's job, full stop.
"Kappa is the eval peer's job" does not relieve the context
engineer of running the Ragas number on the candidate
envelope.

### Failure 3 — the peers do the same work twice

The context engineer ships a Ragas sheet and the eval engineer
ships a parallel Ragas sheet using a different judge. The
numbers disagree; neither owns the resolution. **The fix:** the
contract above says the eval engineer returns the *calibrated
judge*; the context engineer uses that judge. There is one
judge model per eval surface; disagreement is a single
conversation, not a parallel universe.

## When to escalate to each peer

A short decision aid for the context engineer, framed as "if
this is true, engage the peer":

**Engage `ai-eval-engineer` when:**

- You are choosing or changing the judge for an LLM-judged
  metric.
- You are authoring, retiring, or materially expanding the
  eval dataset.
- You are moving a metric from offline to online.
- You suspect the eval is drifting (the same envelope scores
  differently today than it did a month ago, with no model
  change).
- You are standing up a long-running quality posture at team
  or program scope.

**Engage `model-evaluation-engineer` when:**

- You are about to publish a benchmark number externally or
  present it to a sceptical audience.
- The engineering 2× stdev heuristic produces a delta that is
  close to the band and the decision matters.
- You are claiming "A strictly dominates B" and the stakes
  reward formal evidence.
- You are being asked by product / leadership for a
  confidence interval or a p-value on a quality claim.
- You are being asked whether the sample size you are running
  is adequate for the claim you are making.

**Do not engage either when:**

- You are running the standard chapter-02–06 posture on a
  routine PR. That is the role's own job, every day.

## A short worked-example handoff

A team is shipping a new memory ladder (mod-104); the mod-107
ladder was already in place. The CI gate shows a +0.06 context
recall delta with a 2× stdev band of ±0.04. The gate says
"pass". Product asks: "is this move real, or is it luck?"

- The engineering-grade claim ("+0.06 > 2× stdev = 0.04,
  therefore likely real") is in-scope. Ship it; move on. No
  peer engagement needed.
- If leadership wants to include the +0.06 in a public blog
  post or a customer-facing case study, engage
  `model-evaluation-engineer` for a bootstrap CI and a
  Wilcoxon test. The engineering heuristic is adequate for
  the merge; the published claim deserves the formal
  statistic.
- If the judge for this metric is new (recently replaced by
  the eval peer), engage `ai-eval-engineer` to confirm the
  kappa against humans is still where it was calibrated. A
  judge swap invalidates prior comparisons.

The combination — one role running the gate, two peers on
specific escalations — is what "context evaluation and
attribution" looks like in a mature team.

## What this chapter is *not* teaching

- **Not the eval-engineer's curriculum.** The methodology
  depth is in `ai-eval-engineer-learning`'s own modules;
  mod-108 names the seam and the contract.
- **Not the model-evaluation-engineer's curriculum.** The
  statistical depth is in `model-evaluation-engineer-learning`'s
  own modules; mod-108 names the seam and the contract.
- **Not a political guide to "who outranks whom".** Both peers
  are at level 30, same tier as context engineer. The
  handoffs are specialisation-shaped, not hierarchy-shaped.
- **Not an exhaustive list of statistical techniques.** The
  mapping above (kappa, bootstrap CIs, power analysis,
  Wilcoxon) is the subset a context engineer should recognise
  by name; the peer owns the depth.

## Summary

- Two peer-level handoffs shape mod-108's altitude:
  `ai-eval-engineer` owns application-layer eval methodology
  depth; `model-evaluation-engineer` owns statistical
  methodology depth.
- Mod-108 produces the chapter-02–06 posture at engineering
  altitude; it does not centralise either peer's work.
- The contract with `ai-eval-engineer` is per-quarter plus
  trigger-based (new metric, dataset refresh, model release,
  drift). They return a calibrated judge, a maintained
  dataset, a failure-mode taxonomy, and a drift posture.
- The contract with `model-evaluation-engineer` is per-claim
  (external publication, design-review stakes, formal
  comparison). They return CIs, significance tests,
  benchmark-comparison methodology.
- The three failure modes the contracts prevent are
  "engineer owns everything", "engineer owns nothing", and
  "peers do the same work twice". Keep the seams clean.

Chapter 08 is the module's shipping chapter: the five
deliverables, the quality bar on each, the pacing split, and
the deferrals outward.
