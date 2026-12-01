# The Cost / Latency / Quality Trade-Off — Routing The Decision

## Motivation

Chapter 01 read the cache semantics. Chapter 02 ordered the envelope
for hits. Chapter 03 produced the budget sheet. With those three in
hand you can answer *the cost side* of the next question product
asks. But product's actual question is almost always three-sided:

> *Can we make this cheaper, faster, or better — pick which of the
> three matters most this quarter?*

The four candidate moves available to you as a context engineer are
not equivalent. They sit on different cost / latency / quality
curves, with different coupling costs to other teams:

- **More context.** Bigger retrieval top-k, longer tool-definition
  descriptions, more prior-turn preservation.
- **Smarter retrieval.** Better chunker, better reranker, tighter
  selection policy — same byte budget, better bytes.
- **Fine-tune.** Hand some of the context off to the weights, ship
  a shorter prompt against a specialised model.
- **A different model.** Smaller / cheaper / faster model with a
  different quality profile; or a larger / more capable one.

This chapter teaches how to compare those four against your budget
sheet, how to get the data product needs to sign off, and how to
route the decision — because none of them are unilateral.

## The decision belongs to product; the recommendation is yours

A note on authority before anything else. The context-engineer
cannot swap models, change the retrieval posture, or commission a
fine-tune on their own. All four moves affect cost, user-visible
latency, and quality in ways product owns. Your job is to **ship
the recommendation plus the data product needs to sign off**:

- A budget sheet showing current-state and each proposed variant
  (chapter 03).
- A latency sheet showing current-state and each proposed variant
  (TTFT and E2E).
- A quality signal — eval-metric delta, or if mod-108 is not up
  yet, an observed-regression report against a smoke workload.
- A one-paragraph decision memo naming the trade-off and your
  recommendation.

The memo is the artefact. It needs to be readable in 10 minutes by
a product lead who did not sit next to you. Exercise 04 ships one.

## The four axes, on one grid

For a given workload, place each move on this grid before making a
recommendation. The signs are the typical direction; magnitudes are
workload-specific:

| Move | Cost | TTFT | E2E latency | Quality | Coupling cost |
|---|---|---|---|---|---|
| **More context** | ↑ (more input, more cache-write) | ↑ (prefill scales with prompt) | ↑ | ↑ if the added bytes are relevant; ↓ (Lost-in-the-Middle) if they dilute | Low — you own the envelope |
| **Smarter retrieval** | → or ↓ (same bytes, better bytes) | → | → | ↑ (tighter, better-ranked bytes) | Medium — depends on `rag-engineer` cadence |
| **Fine-tune** | ↓ at inference (shorter prompt possible); one-shot training cost; possibly specialty model price | ↓ (smaller prompt, specialised weights) | ↓ | ↑ on target workload; ↓ off-distribution | High — commits `fine-tuning-engineer` + data labelling |
| **Different model** | ↓ or ↑ (price per token, per direction) | ↓ or ↑ (model latency per direction) | ↓ or ↑ | ↓ or ↑ (per direction) | Low–medium — a code change, but product-visible |

Three things to notice before going further:

1. **"More context" and "smarter retrieval" are the two moves you
   own end-to-end.** You can decide them on your side with the
   mod-103 retrieval posture and the chapter-02 ordering rules.
   The other two require a peer's or product's commitment.
2. **Latency has two components.** Time-to-first-token (TTFT) is
   dominated by prefill — the length of the prompt and how much
   of it is on the cache. End-to-end latency adds the completion
   time, which is dominated by `max_tokens` and the model's decode
   rate. A cheaper model can lose on cost but win on TTFT, or
   vice versa. Report both; never collapse to one.
3. **Quality is not one number.** On a workload with a tool-use
   component, quality splits into selection rate, argument
   grounding, call success, and final-answer correctness. Your
   decision memo should name *which* quality axis is moving.

## Move 1 — More context

The cheapest move to try, because you own it. The question is not
"should we add more context" but "**what is the marginal quality per
marginal token for this workload?**"

How to test:

1. Pick one addition — e.g., `retrieval top_k: 5 → 10`, or
   `prior_turn_summary: 500 → 1000 tokens`.
2. Run the mod-105 workload on both variants, holding everything
   else constant.
3. Compare (quality, $, TTFT) for both. Chapter 03's sheet produces
   $ and TTFT; mod-108's eval posture produces quality.
4. If quality moved by > *your workload's acceptance threshold*
   and cost / latency moved by < *your workload's budget*, this is
   a win. If quality moved < threshold, do not ship the added
   bytes.

Known failure modes:

- **Lost-in-the-middle.** Liu et al. (2023) showed that content in
  the middle of a long context attends less reliably than content
  at the top or bottom. Adding tokens to the middle can *decrease*
  quality while increasing cost. Mod-107 picks up long-context
  layout; for this chapter, know that "more context" is not
  monotone in quality.
- **Cache-write amplification.** On Anthropic, the added bytes pay
  the write premium every TTL window. If the added bytes are above
  the cache boundary but not actually useful for every call, you
  are paying premium for noise.
- **Latency scaling.** Prefill time scales roughly linearly with
  prompt tokens. A doubling of prompt tokens roughly doubles TTFT
  on cold calls. On cached calls the scaling is milder (the cache
  removes the prefill work for the hit portion) but still visible.

Report in the memo: the marginal quality per thousand added
tokens, the marginal $ per call, and the marginal TTFT.

## Move 2 — Smarter retrieval

This is the move that trades a peer's attention for product's
budget. You are telling product: "we will keep the byte budget the
same but ask `rag-engineer` to put better bytes in it — better
chunker, better reranker, better selection policy."

Mod-103 covers the retrieval last mile; this chapter reads from it,
it does not re-teach it. The context-engineer side of the
recommendation:

- **Keep the prompt size constant.** The budget sheet from chapter
  03 should be unchanged in token counts. Only the *content* of
  the retrieved block changes.
- **Measure the quality delta.** The win here is quality per token.
  If quality moves while token count holds, this is the cheapest
  way to improve the product.
- **Get the roadmap commitment in writing.** If the retrieval
  improvement lives behind `rag-engineer`'s backlog, the memo
  needs their sign-off on cadence before you promise it to
  product.

Common shapes:

- **Add a reranker.** A second pass on top of first-stage retrieval,
  typically costing one extra call per retrieval. Quality usually
  improves; latency moves marginally because the rerank is small.
- **Shrink chunk size and raise `top_k` within the same budget.**
  More, smaller chunks sometimes win on faithfulness; sometimes
  lose on coherence. Workload-dependent.
- **Use retrieval metadata for filtering.** Pre-filter on structured
  fields (date, document class, author, language) before vector
  search. Often free quality.

Report in the memo: current retrieval configuration, proposed
retrieval configuration, quality delta, $ delta (usually ≈ 0),
latency delta, and the `rag-engineer` commitment for timeline.

## Move 3 — Fine-tune

Fine-tuning is the move your track **defers sideways** to
`fine-tuning-engineer`. Your job is to decide whether to route the
question there, not to answer it. The context-engineer-side signal
is:

> *Is there a stable, large piece of our current envelope that is
> teaching the model to behave in a way that would transfer to the
> weights?*

Signals that a fine-tune is worth asking about:

- **The stable preamble is large.** More than ~2k tokens of
  instructions and examples, referenced on nearly every call. The
  fine-tune would shorten the prompt.
- **The behaviour is specialised.** Industry-specific vocabulary,
  consistent output format, a specific tone that few-shot
  examples drive. Weights can hold this better than prompt bytes.
- **The quality ceiling is prompt-bound.** You have tried more
  context (move 1) and smarter retrieval (move 2) and the quality
  metric is stuck.
- **Volume justifies the capex.** Fine-tuning carries a one-shot
  training cost, labelling cost, and ongoing specialty-model unit
  prices. At low volume, prompt caching wins; at high volume,
  fine-tune amortises.

Signals that it is *not* worth asking about yet:

- The workload is in rapid iteration; the prompt changes weekly.
- The task is wide-domain enough that no single fine-tune
  distribution covers it.
- A smaller base model has not been tried (move 4 might be cheaper).

Report in the memo: current prompt bytes that would plausibly move
to weights, the expected prompt shrink, the expected $ / TTFT
delta from the shorter prompt against the specialty model's price,
and the `fine-tuning-engineer` capacity ask (ballpark). Do not
claim the quality delta; that is their work.

## Move 4 — A different model

The simplest move operationally — change a string — and the one
product review watches most carefully. You are swapping a known
cost / latency / quality profile for a different one. The analysis
has three stages:

1. **Pre-screen candidates against the budget sheet.** Fill in
   chapter 03's sheet for each candidate model with its unit
   prices and any changes in cache economics. Discard anything
   whose per-session cost exceeds budget.
2. **Measure quality against your workload.** Run the mod-108 eval
   posture against each surviving candidate. Hold the envelope
   constant (same ordering, same tool definitions, same
   retrieval). Record selection rate, argument grounding,
   call-success, final-answer correctness.
3. **Measure latency against your workload.** TTFT and E2E on a
   representative sample. A smaller model is often faster but not
   always; a cross-provider move can regress TTFT if the newer
   provider's cache behaviour is less favourable (chapter 01).

Decision shape:

```
┌──────────────┬───────┬──────────┬──────────┬────────────────┐
│ Model        │ $/sess│ TTFT p50 │ E2E p95  │ Quality (eval) │
├──────────────┼───────┼──────────┼──────────┼────────────────┤
│ current      │ $0.30 │  380 ms  │  2.4 s   │ 0.82           │
│ candidate A  │ $0.11 │  310 ms  │  1.9 s   │ 0.74           │
│ candidate B  │ $0.45 │  260 ms  │  1.8 s   │ 0.88           │
└──────────────┴───────┴──────────┴──────────┴────────────────┘
```

Numbers above are illustrative placeholders for the table shape —
real numbers come from your workload. The memo then has to name
which of the three dimensions matters most and recommend
accordingly:

- "Cost-dominant: ship candidate A. Accept quality regression of
  ~10%; product approves if below `support-tier` threshold."
- "Quality-dominant: ship candidate B. Accept 50% cost increase if
  conversion delta ≥ Y bps."
- "Latency-dominant: ship candidate B; cost increase acceptable
  because TTFT reduction unlocks a real-time feature."

Known traps:

- **Model-family routing.** On a multi-model surface (e.g., auto-
  routing between a small and large model) the numbers that
  matter are not the averages but the per-request routing
  decisions. Measure per-shape, not overall.
- **Cache portability.** Cache state does not move between
  providers or model families. A provider swap resets every cache
  entry you own. Count the cold-call rate for the first TTL
  window after rollout.
- **Tool-use subset coverage.** A smaller or cross-provider model
  may support a slightly different JSON-schema subset for tool
  arguments. Rerun the mod-105 behavioural-delta harness on each
  candidate before shipping.

Report in the memo: the three-column table above, the quality
threshold product cares about, and the shipping recommendation.

## The decision memo — a template

A single-page memo that routes the decision. Author it against
whatever template your org uses; this is the content shape:

```markdown
# Cost / Latency / Quality Decision — Workload X

**Owner:** <context-engineer>
**Approver:** <product-lead>
**Date:** 2026-12-01

## Status quo
Workload X currently runs on <provider/model>. Per-session cost
~$<X>. TTFT p50 ~<Y> ms. Quality on <eval-metric> = <Z>. Budget
sheet: `notes/mod-106/budget-X.md`. Cache ordering: chapter-02
rules applied; hit-rate measured at <HR%> on <date>.

## Pressure
<Where product is asking. One paragraph. Cost pressure, latency
pressure, or quality ceiling. Name the threshold explicitly: "we
need p50 TTFT under 300 ms" or "unit economics require per-session
cost under $0.15".>

## Candidates considered
1. **More context** — <specific addition>. Result: <quality delta
   / cost delta / latency delta>. Recommendation: <ship / do not
   ship / inconclusive>.
2. **Smarter retrieval** — <specific change>, requires
   `rag-engineer` capacity <X engineer-weeks>. Result: <delta>.
3. **Fine-tune** — <stable prompt bytes considered for transfer>,
   requires `fine-tuning-engineer` capacity <Y engineer-weeks>
   plus labelling. Expected prompt shrink: <Z%>. Routed to
   `fine-tuning-engineer` for scoping at <priority>.
4. **Different model** — <candidate A, candidate B>. See table
   below.

| Model | $/sess | TTFT p50 | E2E p95 | Quality (eval) |
|---|---|---|---|---|
| current | | | | |
| A | | | | |
| B | | | | |

## Recommendation
<One paragraph. Which move wins and why. Which dimension of the
three dominates. What product must sign off on explicitly: a
quality regression, a cost increase, a dependency on a peer's
backlog.>

## Rollout + rollback
<Two bullets. How we ship it. How we revert.>

## Review date
<Date for re-checking numbers, typically 30-90 days post-rollout.>
```

Three things the memo must have:

- **Each move is scored on all three dimensions.** Even moves you
  are not recommending need the dimensions filled in — product
  often asks "why not that one."
- **The numbers come from chapter 03's sheet and mod-108's eval
  posture, not from vibes.** A memo citing data that does not
  exist is unshippable.
- **The recommendation names *which dimension dominates*.** If it
  does not, product cannot approve it: they do not know what
  trade-off they are signing off on.

## Routing rules — who the decision needs to touch

Not every move is yours to make solo:

| Move | Approval needed | Peer capacity needed |
|---|---|---|
| More context (within budget) | Context engineer | None |
| More context (breaks budget) | Product | None |
| Smarter retrieval (within byte budget, uses existing retrieval infra) | Context engineer | None |
| Smarter retrieval (new chunker / reranker / provider) | Product + `rag-engineer` | `rag-engineer` roadmap |
| Fine-tune | Product + `fine-tuning-engineer` | `fine-tuning-engineer` capacity; data labelling |
| Model swap (within provider, same tier) | Product | None |
| Model swap (new provider or tier) | Product + security (data-residency) | Possibly `agentic-ai-engineer` for integration |
| Any move that changes warm-prefix working set on the inference server | Product + `ai-infra-inference-engineer` peer | Chapter 05's cooperation contract |

A memo that routes a decision upward without the right cross-team
approval attached is a memo that gets bounced back.

## Three worked examples (sketched)

Short sketches of the shape of answer each pressure produces.
Numbers are illustrative; your workload supplies the real ones.

**Cost-dominant pressure** — "we need unit economics under
$0.15 per session at steady-state."

- Move 1 (more context): rejected — cost goes up.
- Move 2 (smarter retrieval): maintained the ~$0.30 baseline but
  improved quality; does not help with cost pressure.
- Move 3 (fine-tune): deferred — not enough volume to amortise
  training cost at current traffic.
- Move 4 (smaller model): candidate A hits $0.11 per session with
  acceptable quality regression. **Recommendation: ship A, review
  in 60 days.**

**Latency-dominant pressure** — "TTFT must be < 300 ms for the
real-time overlay feature."

- Move 1 (more context): rejected — TTFT goes up.
- Move 2 (smarter retrieval): maintained the baseline; does not
  help with latency.
- Move 3 (fine-tune): would shrink prompt and help TTFT; deferred
  as too slow to deliver in current quarter.
- Move 4 (faster model): candidate B at $0.45 hits 260 ms TTFT
  with quality improvement. **Recommendation: ship B, accept 50%
  cost increase as justified by the real-time use case.**

**Quality-dominant pressure** — "support-tier quality is below
acceptance; conversion is regressing."

- Move 1 (more context): added session-corpus block; quality moved
  from 0.74 → 0.82. Cost moved +18%.
- Move 2 (smarter retrieval): add reranker, quality moved
  0.82 → 0.87 at ≈ 0 cost delta but latency +120 ms.
- Move 3 (fine-tune): routed to `fine-tuning-engineer` for scoping;
  likely 6-week deliverable.
- Move 4 (larger model): candidate B gets 0.88 at +50% cost.
- **Recommendation: move 1 + move 2 immediately. Route move 3 to
  fine-tuning. Revisit in 30 days to decide whether B is needed.**

The point of these sketches is the shape, not the numbers. Each
sketch picks a dominant dimension and lets it route the decision.

## What this chapter is *not* teaching

- **Not fine-tuning methodology.** SFT, DPO, data labelling,
  training recipes — all live in `fine-tuning-engineer`. This
  chapter teaches you when to *route* the question, not how to
  answer it.
- **Not full A/B experimentation methodology.** The eval tables
  here are directional. Running a real A/B against production
  traffic with power analysis is an eval / experimentation
  concern (mod-108 + the applied-AI-engineer peer).
- **Not model-selection as a function of the frontier.** The
  frontier moves. The method stays: budget sheet × quality eval ×
  latency measurement × memo. New models slot into the method.
- **Not inference-side latency optimisation.** The inference
  engineer peer owns speculative decoding, batching, continuous
  prefill, and GPU scheduling. Chapter 05 writes the cooperation
  contract.

## Summary

- Product's "can we make this cheaper, faster, or better" question
  has four moves on the table: more context, smarter retrieval,
  fine-tune, different model. They sit on different trade-off
  curves and have different coupling costs.
- The context engineer owns the recommendation; product owns the
  decision. The artefact is a memo with a budget-sheet number,
  a latency number, and a quality number for each candidate move.
- Report latency as TTFT and E2E separately; quality on the axis
  that actually matters for the workload; cost in per-session
  (not per-call) terms.
- The memo must name *which* of the three dimensions dominates.
  Without that, product cannot approve.
- Route to peers appropriately: `rag-engineer` for retrieval
  changes, `fine-tuning-engineer` for weight-side moves, product
  + security for model-swap, `ai-infra-inference-engineer` when
  the change touches the warm-prefix working set (chapter 05).

Chapter 05 picks up the cooperation contract with the
inference-engineer peer — the one decision that routes outside the
AI-engineering family.
