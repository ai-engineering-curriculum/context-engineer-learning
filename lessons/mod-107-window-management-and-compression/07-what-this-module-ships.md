# What This Module Ships

## Motivation

Mod-107 shaped the envelope at length: the empirical floor
(chapter 01), two editing primitives for conversations and for
documents (chapters 02 and 03), a token-span compression lever
(chapter 04), per-provider layout (chapter 05), and the many-shot
ICL vs. fine-tune routing decision (chapter 06).

This chapter is the "did we ship it" chapter. It names the five
artefacts a peer can inspect to confirm the module is done, the
quality bar on each, the twelve-hour pacing split, and the
deferrals to the ML-engineering tracks.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Reproduction of Lost-in-the-Middle on your target model.** A short notebook / report that places a "needle" at N positions along a fixed-length context, measures recall at each position, and plots the curve. Captures model id, context length, task shape, and date. Confirms *for your stack* that the U-shape holds, and establishes the dead-zone you will design around. | Exercise 01 | Baseline evidence cited in exercises 02 / 03 / 04 and in the chapter-01 claim for design reviews. |
| 2 | **Sliding-window + summarisation-ladder for the carried workload.** The chapter-02 ladder installed over the mod-103 / mod-104 / mod-105 / mod-106 workload. Three tiers (cold / warm / hot), explicit keep/drop policy per tier, recursive-rewrite cadence, cache-boundary placement. Baseline (no ladder) vs. shipped (ladder) numbers on session p95 tokens, cache hit-rate, and task-shape quality probe. | Exercise 02 | Baseline for deliverables 3 and 4. Input to project-102 / project-103. |
| 3 | **Map-reduce pipeline over a long document.** The chapter-03 pipeline for a document-shaped workload. Chunker config (boundary, size, overlap) tuned to the target model's effective length. Map and reduce prompts explicit; reduce is code-or-model with the choice justified. Numbers on model calls per document, p95 latency, token totals per step, and a task-matched quality probe. | Exercise 03 | Component that project-102 / project-103 reuses for any document-scale task. |
| 4 | **LLMLingua compression ablation on one block.** The chapter-04 compression applied to one envelope block (retrieved corpus or long user document) across a cost-quality grid. Compression ratios measured (not quoted from paper), cost delta from mod-106 budget sheet, latency delta, quality signal on task-matched probe. Decision: ship at ratio X, or do not ship, with reasoning. | Exercise 04 | Conditional component in project-103. |
| 5 | **Many-shot ICL vs. fine-tune decision memo.** The chapter-06 routed decision for the workload. ICL curve at `K = 5, 20, 50, 100, 500, ...` on a held-out eval. Fine-tune point estimate from the `fine-tuning-engineer` peer (if the fine-tune is viable). Cost-at-scale model from mod-106's budget sheet. Recommendation. Co-signed by the peer; routed to product for final sign-off. | Exercise 05 | Routing artefact used in project-103 and in any future ICL / fine-tune conversation. |

Each deliverable is scoped so a peer who has read mod-101
through mod-107 can clone the repo, swap in a new workload, and
have the pipeline produce the same five artefacts end-to-end.

## Quality bar

Same shape as mod-106's quality bar:

- **Readable by a peer.** A reviewer who did not sit next to
  you can read deliverable 1 and name the dead-zone position
  range on your model; read deliverable 2 and mirror the ladder
  tiers back; read deliverable 5 and name the chosen move with
  the measurement that justified it.
- **Measured, not asserted.** No claim of "compressed 10×" or
  "quality held" without a table and a task-matched probe.
  Numbers from the vendor's docs or from a paper go in a
  references block, not in the delivery claim.
- **Audit-dated.** Every claim that cites a model id, a
  benchmark score, a pricing multiplier, or a paper's
  headline number carries a capture date and the URL / paper
  reference it was pulled from. The RULER / LongBench
  leaderboards and provider docs drift.
- **Effective-length-aware.** Deliverables 2 and 3 cap each step's
  prompt at the *measured effective length* from deliverable 1,
  not the advertised maximum.
- **Cache-boundary-aware.** Deliverables 2, 3, and 4 respect
  mod-106 chapter 02's four ordering rules. Compression and
  ladder rewriting happen below the boundary unless the design
  explicitly earns the exception.
- **Routed, not centralised.** Deliverable 5 carries the
  `fine-tuning-engineer` peer's co-signature. The memo that
  silently absorbs a fine-tune commitment without their
  sign-off is not done.
- **CI-wired where it reduces drift.** Deliverable 2's ladder
  budgets (per-tier token caps), deliverable 3's chunker
  config, and deliverable 4's compression ratio threshold are
  values a CI drift-check can guard. Mod-106 established the
  pattern.

A self-check round-trip: give deliverables 1, 2, and 5 to a
peer. Have them (a) read the LITM reproduction plot and point
at the dead zone; (b) read the ladder tiers and name which tier
each piece of session state belongs in; (c) read the many-shot
memo and name the chosen move and the measurement that
justified it. Twenty minutes, fresh clone, each round-trip
succeeds → module is shippable.

## Not shipped by this module (and why)

Spelled out so the module does not creep into adjacent tracks:

- **Frontier long-context architecture research.** Positional
  encoding modifications (YaRN, LongRoPE, NTK-aware scaling),
  ring attention, blockwise / striped attention, infinite
  attention, Mamba / SSM hybrids. **Deferred to** `senior-ml-
  engineer` and `principal-ml-engineer`. The context engineer
  needs to know *that these exist* and when a workload-level
  problem needs to escalate to them; the context engineer does
  not pick RoPE parameters.

- **KV cache, batching, and prefix-sharing internals.**
  `ai-infra-inference-engineer` (peer, level 30) — see mod-106
  chapter 05's cooperation contract. The compression and
  ladder work in this module changes the *billable* prefix;
  the serving-side KV cache sits downstream of that.

- **Fine-tuning methodology.** `fine-tuning-engineer` (peer,
  level 30) — see chapter 06. Chapter 06 routes the decision;
  the technique is the peer's.

- **Eval harness depth.** Running RULER / LongBench end-to-end
  with proper versioning, failure attribution across layers,
  and quality-regression gates — all `ai-eval-engineer` and
  mod-108. This module runs RULER / LongBench *tasks* as
  probes; it does not ship the harness.

- **The injection surface over compressed or cached long
  contexts.** A compressed block or a cached example bank
  that contains untrusted content inherits a mod-109 attack
  surface. Mod-109 covers the threat model.

- **Observability stack at depth.** Mod-111 ships the context-
  trace schema and the OpenTelemetry GenAI conventions. This
  module names *which numbers* to export (origin / compressed
  tokens, ladder tier budgets, chunker config, ICL `K`),
  not the transport.

- **FinOps at program scope.** Mod-112. The per-call budget
  sheet from mod-106 feeds mod-112 directly; this module adds
  the compression and ladder lines to that sheet without
  re-doing the governance.

The point of the deferral list: mod-107 is deliberately narrow.
It is the module that engineers the *shape* of the envelope at
length, with a short set of named primitives. It is not the
module that invents long-context architecture, nor the one that
governs the resulting cost at program scope.

## How to pace the fourteen hours

A workable split:

- **Hours 1–2.** Read chapter 01. Do exercise 01 — reproduce
  lost-in-the-middle on your target model at your workload's
  typical length. Capture the dead-zone range and model id.
- **Hours 3–6.** Read chapters 02 and 03. Do exercise 02 (ladder
  over the carried workload). Do exercise 03 (map-reduce over
  a long document from the same or a related workload).
- **Hours 7–9.** Read chapter 04. Do exercise 04 — install
  LLMLingua on one envelope block, run the cost-quality
  ablation, make the ship/no-ship decision with numbers.
- **Hours 10–11.** Read chapter 05. Reconcile the deliverable-2
  and deliverable-3 artefacts against your provider's
  recommended long-context layout. This is a review step, not
  a new artefact — if the layout is wrong, go back to
  exercise 02 / 03 and fix it.
- **Hours 12–14.** Read chapter 06. Do exercise 05 — run the
  many-shot ICL curve on your workload, scope the fine-tune
  option with the `fine-tuning-engineer` peer (or
  peer-equivalent in your deployment), co-author the decision
  memo.

If the pacing slips, the cuts in priority order are: shrink
deliverable 3 to the minimum map-reduce (one task shape);
shrink deliverable 4 to a single compression ratio (two points,
not the full grid); defer deliverable 5's full fine-tune
scoping to a follow-up conversation with the peer, keeping the
ICL curve.

## Reading forward

By the end of mod-107 you have:

- an empirical demonstration that lost-in-the-middle holds on
  your target model, with the dead-zone range captured,
- a sliding-window + summarisation-ladder shipped over the
  carried workload, with cache-boundary placement that
  preserves mod-106's hit-rate,
- a map-reduce pipeline over a document-shaped workload that
  fits inside the model's *effective* length at each step,
- a measured LLMLingua compression ablation on one envelope
  block, with a ship / no-ship decision and the reasoning,
- and a routed many-shot ICL vs. fine-tune decision memo,
  co-signed by the fine-tuning-engineer peer.

The next module (`mod-108-context-evaluation-and-attribution`)
picks up the eval posture that validates every one of those
deliverables: Ragas, Promptfoo, needle-in-a-haystack harnesses,
RULER / LongBench at operational depth, and the attribution
pipelines that identify which envelope slot was responsible when
quality moves. Mod-107's probes are mod-108's leaf tasks.

Beyond mod-108: mod-109 picks up the injection surface over
compressed and cached long contexts. Mod-110 picks up long-
context behaviour in the agent loop (long trajectories are
conversations with the same lost-in-the-middle shape). Mod-111
consumes the compression and ladder metrics as context-trace
spans. Mod-112 picks up long-context cost governance at program
scope.

The discipline shipped here — probe effective length, prune by
editing before compressing, respect the cache boundary, route
fine-tune-adjacent decisions — is the baseline every subsequent
module that touches long context reads against.

## Summary

- Mod-107 ships five concrete artefacts: a lost-in-the-middle
  reproduction, a sliding-window + summarisation ladder, a
  map-reduce pipeline, an LLMLingua compression ablation, and
  a many-shot ICL vs. fine-tune decision memo.
- The quality bar is "a peer can clone the repo, read the
  LITM plot and name the dead-zone, mirror the ladder tiers
  back, and name the chosen many-shot / fine-tune move —
  inside 20 minutes."
- The module is deliberately scoped. Frontier architecture,
  KV cache internals, fine-tuning methodology, eval depth,
  injection surface, observability depth, and program-scope
  FinOps are all downstream.
- The discipline shipped here — probe, prune, compress,
  layout, route — is the long-context baseline every
  downstream module reads against.
