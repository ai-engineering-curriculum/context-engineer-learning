# Many-Shot In-Context Learning vs. Fine-Tuning

## Motivation

The previous chapters shaped the envelope at length. This chapter
asks a question long-context ability opens up: **when the model
can read tens of thousands of in-context examples, should you?**

Agarwal, Singh, Rad, et al. (2024), *Many-Shot In-Context
Learning* (arXiv:2404.11018), establish the claim empirically.
On a range of tasks — classification, code, translation,
mathematical reasoning — they show that **in-context learning
continues to improve as the number of examples grows from
few-shot (3–5) into the hundreds and thousands**, well past the
"diminishing returns" that older few-shot literature reported.
On some benchmarks many-shot ICL matches or approaches a
task-specific fine-tune.

The paper (arXiv:2404.11018, NeurIPS 2024) reports that
many-shot ICL delivers significant gains across a wide range of
generative and discriminative tasks relative to few-shot, is
effective at overriding pretraining biases, and performs
"comparably to fine-tuning" on some tasks; the per-task breakdown
in the paper is the source of truth for exact numbers.

That result shifts a decision the context-engineer and the
fine-tuning-engineer (peer, level 30) have historically carried
together. Two of the four moves from mod-106 chapter 04 collide
exactly here:

- **Move 1 — more context.** Put more examples in the prompt.
  Many-shot ICL is the extreme of this.
- **Move 3 — fine-tune.** Push examples into the weights.
  Deferred to the fine-tuning-engineer peer, same level.

The question this chapter answers:

> **Under what conditions does many-shot ICL beat a fine-tune,
> under what conditions does the fine-tune beat ICL, and what is
> the routed decision (and to whom)?**

This is a routing chapter in the same shape as mod-106 chapter 04
and mod-106 chapter 05 — the context engineer does not own the
fine-tune decision alone, and fighting over it is cheaper than
mis-routing it.

## The claim, stated precisely

Agarwal et al.'s core finding, as it should land in a design
review:

1. **The ICL curve does not flatten at 5 shots.** Across many
   tasks the accuracy continues to rise with 10, 50, 100, 500,
   even 1000+ shots — limited by context window, not by the
   model's ability to use the examples.
2. **The gains are largest on tasks with a wide output space or
   many tail cases.** Classification over tens of classes,
   translation into less-represented languages, structured
   extraction with many entity types — these tasks benefit most
   from more examples.
3. **Random-label and reinforced-ICL variants work.** The
   ability of the model to extract signal from many examples
   survives even when some labels are noisy, and improves when
   examples include "chain of thought" style reasoning.
4. **Many-shot can approach, but does not always match,
   fine-tuning.** On some tasks the two are competitive; on
   others (especially specialised domains or when the fine-tune
   corpus is large and clean) fine-tuning still wins.

That last bullet is where the routing lives. Many-shot ICL is a
real lever — but it is not a strict replacement for fine-tuning.

## The budget cost of many-shot

Before deciding, count the cost. A many-shot ICL prompt is a
long prompt, which means:

- **Input tokens go up proportionally to examples.** 500 examples
  at 200 tokens each is 100k tokens of input per call.
- **Time to first token goes up.** Input-token latency dominates
  TTFT on most providers.
- **Cache economics become the dominant lever.** If the example
  bank is stable and the user query is volatile, the example
  bank is a near-ideal cached prefix (mod-106). Without
  caching, many-shot ICL is prohibitively expensive at
  production rates.
- **Effective length (chapter 01) can still bite.** A 100k
  prompt of examples pushes the model into the length regime
  where some task shapes degrade. More shots are *not* always
  better; measure the curve rather than assume it.

A back-of-envelope cost model:

```
input_tokens_per_call ≈ system + K * mean_example_tokens + query
cost_per_call ≈ (
    cache_write_cost(system + examples)       # first call, or when cache cold
    + cache_read_cost(system + examples) * (M - 1)   # M-1 subsequent cached calls
    + input_cost(query)
    + output_cost(completion)
) / M
```

Two variables dominate:

- **`K`** — the number of examples. The variable you choose.
- **`M`** — the number of calls that share the same example
  bank within the cache TTL. The more calls amortise the write,
  the cheaper per-call many-shot becomes.

If `M` is small (bespoke per-session example banks, no shared
reuse) many-shot is expensive. If `M` is large (one example bank
serving all queries for a tenant across an hour or a day)
many-shot approaches "input the examples once, read-discount
forever."

Mod-106 chapter 01's break-even arithmetic reads directly here:
`break_even_N = (w - 1) / (1 - r)` tells you how many calls must
share the example bank before the cache write pays back.

## When many-shot ICL beats fine-tuning

Shape the decision as a routing checklist. Start with ICL
unless at least one fine-tune reason fires.

**Favour many-shot ICL when:**

- **The example set is small to moderate and changing.** You
  have hundreds or low thousands of examples, and the examples
  are being authored / corrected by product or domain experts
  weekly. A fine-tune would churn.
- **The task is a classification or extraction over many
  classes with long-tail examples.** Agarwal et al.'s
  strongest results. The model picks up the class structure
  from examples cheaply.
- **The quality bar can tolerate frequent iteration.** ICL
  iterates in minutes (update the example bank, flush the
  cache). Fine-tuning iterates in hours to days.
- **Deployment constraints disallow weight changes.** Hosted-
  model stack with no fine-tune endpoint for the chosen model,
  or the fine-tune is disallowed by a compliance review.
- **The example bank is well-cached across calls.** `M` in the
  cost model above is high; mod-106 cache economics are on
  your side.
- **You need to *attribute* behaviour to examples.** With ICL
  the examples are in the prompt; you can audit them and show
  them to the user ("we classified this way because of these
  N similar cases"). With fine-tuning the behaviour is in the
  weights; attribution is harder.

**Favour fine-tuning when:**

- **The example set is large and stable.** Tens of thousands of
  high-quality labelled examples that will not churn. Fine-tune
  amortises the labelling investment.
- **The task has a tight, consistent output format.** JSON
  schemas with many fields, DSL emission, stylistic
  conventions. Fine-tuning locks these in more reliably than
  ICL.
- **Latency is the dominant pressure.** Fine-tuning shrinks the
  prompt dramatically (no example bank in-context); TTFT drops
  proportionally. On latency-sensitive workloads this can be
  decisive.
- **The model-provider surface supports high-quality fine-tunes
  for the chosen model family.** The fine-tune mechanism and
  the fine-tune quality vary across providers / open models;
  the fine-tuning-engineer peer owns the viability call.
- **Serving-cost dominates and the example bank does not
  amortise.** When per-call cost at million-call-per-day scale
  dominates and `M` is low, the fine-tune's shorter prompt
  pays back fast.

**Both at once when:**

- **A small fine-tune handles the style / format, in-context
  examples handle the long tail.** Fine-tune on the schema;
  put a handful (or many) exemplars in-context for the
  specific tail cases the fine-tune under-represents. This is
  the most common production shape.

## The routed decision — who signs off

The decision does not belong to the context engineer alone, and
the context engineer must not silently ship a many-shot layout
that pre-empts a fine-tune decision. The routing shape, modelled
after mod-106 chapter 04:

| Decision | Primary owner | Co-signers |
|---|---|---|
| **Can we try many-shot ICL for this workload?** | Context engineer (this track) | Product (quality / cost expectations), `ai-eval-engineer` peer (quality harness) |
| **Can we try a task-specific fine-tune?** | `fine-tuning-engineer` (peer, level 30) | Context engineer (prompt shape after fine-tune), product (budget / timeline), ML platform (hosting / serving) |
| **Which to pick, given both measured?** | Product | Both engineers; `ai-infra-inference-engineer` (if serving cost is a tie-breaker) |
| **Hybrid fine-tune + ICL** | `fine-tuning-engineer` + context engineer, co-authored | Product, eval engineer |

Two routing failures to avoid:

- **Context engineer silently drops the fine-tune option** by
  shipping a many-shot prompt before the fine-tune has been
  scoped. Even if ICL wins, the decision has to be made with
  both numbers on the table.
- **Fine-tuning engineer silently drops ICL** by fine-tuning
  a model whose many-shot ICL baseline was never run. A
  fine-tune that merely matches many-shot ICL is a waste of
  calendar time.

The co-signed artefact the two tracks produce is a short
decision memo in the same shape as mod-106 chapter 04's: current
numbers, task-shape probes, example-set stability, serving-cost
model, chosen move, rollout + rollback plan.

## The measurement protocol

Before the decision is signed off, three measurements belong on
the table:

1. **ICL curve.** Accuracy at `K = 5, 20, 50, 100, 500, 1000`
   (as many as the window / budget allows) on a held-out
   eval set. This is the Agarwal et al. curve for *your*
   workload, not theirs.
2. **Fine-tune-approximation point estimate.** If fine-tuning
   is on the table, a fine-tune run on a representative subset
   (via the fine-tuning-engineer peer) with the same held-out
   eval. One point, not a curve.
3. **Cost-at-scale model.** For both options: per-call cost at
   projected traffic, accounting for cache amortisation on ICL
   and serving cost on the fine-tuned variant. mod-106's
   budget-sheet is the right shape.

Interpretation rules:

- **If the ICL curve has not plateaued inside the window,**
  more shots are still available and the decision between ICL
  and fine-tune should defer until the plateau is found.
- **If the ICL curve plateaus below the fine-tune point,**
  fine-tuning likely wins on quality.
- **If the ICL curve approaches the fine-tune point at a `K`
  whose amortised cost beats the fine-tune's per-call cost,**
  ICL likely wins on cost / iteration speed.
- **If fine-tuning is categorically unavailable** (compliance,
  provider surface, model licensing), many-shot ICL is the
  default and the chapter-01 effective-length probe is the
  only gate.

## Integration with the other mod-107 primitives

- **Chapter 02 ladder + many-shot example bank.** The example
  bank sits in the stable prefix, above the ladder's cold
  summary. The ladder's warm / hot tiers rotate; the examples
  do not. Keep the two blocks separated so the cache boundary
  lives between them cleanly.
- **Chapter 03 map-reduce + many-shot.** When the task is
  per-chunk classification / extraction, add the examples to the
  *map* step's prompt. Each map call pays one cache-read for
  the example block and reuses it across chunks.
- **Chapter 04 compression and the example bank.** Do *not*
  compress the example bank with LLMLingua. The examples'
  value is in the specific tokens (entity names, labels, format
  details) — compression's token-pruning is exactly the wrong
  operation here.
- **Chapter 05 provider fit.** The example bank is a stable
  prefix; each provider's cache surface handles it cleanly.
  Gemini's `cachedContents` is particularly well-suited to
  long-lived example banks shared across tenants.

## What this chapter is *not* teaching

- **Not fine-tuning methodology.** Loss shapes, data curation,
  LoRA vs. full fine-tune, hyperparameter sweeps — all the
  fine-tuning-engineer peer's territory. The paired track
  `fine-tuning-engineer-learning` is the destination.
- **Not reinforcement-learning from human / AI feedback.**
  RLHF / RLAIF are fine-tune-family techniques; same peer.
- **Not model distillation.** Distilling the large model to a
  smaller one — also fine-tune-family.
- **Not prompt-engineering style.** The *content* of a good
  exemplar is a mod-108 (quality signal) and mod-103 (retrieval
  of relevant exemplars) matter; the many-shot *decision* is
  what this chapter covers.

## The hand-off paragraph

In the same shape as mod-106 chapter 05, for a design review
spanning the ICL / fine-tune boundary:

> "I will own the many-shot ICL design: the example-bank
> construction, the chapter-05 provider layout for the example
> block, the cache-economics (mod-106) that make many-shot
> affordable, the ICL-curve measurement, and the compression
> and ordering around the example bank. The fine-tuning-engineer
> peer owns the fine-tune option: data curation, training
> protocol, hyperparameters, the fine-tuned model's eval.
> Product owns the decision, informed by both our numbers and by
> the chapter-04 (mod-106) cost / latency / quality framing.
> ML platform owns serving the fine-tuned variant if chosen.
> If the chosen path is hybrid, we co-author the prompt shape
> post-fine-tune."

If the fine-tuning-engineer peer cannot mirror that back, the
exercise on this chapter is not done.

## Summary

- Agarwal et al. 2024 established that in-context learning
  continues to improve from few-shot into the hundreds and
  thousands of examples, up to window limits. Many-shot ICL is
  a real lever, especially on wide-output-space and long-tail
  tasks.
- Many-shot ICL's cost is dominated by input tokens; mod-106's
  cache economics are the primary lever that makes it
  affordable. Without cache amortisation, many-shot is
  prohibitive at production scale.
- Favour many-shot ICL when the example set is small-to-
  moderate and churning, the task benefits from long-tail
  examples, iteration speed matters, deployment forbids
  fine-tunes, or the example bank is well-cached.
- Favour fine-tuning when the example set is large and stable,
  latency is the dominant pressure, the output format is
  tight, or per-call serving cost dominates at scale.
- The decision is routed, not unilaterally held: context
  engineer owns the ICL side, `fine-tuning-engineer` peer owns
  the fine-tune side, product signs off, both co-author a
  short decision memo with the three measurements (ICL curve,
  fine-tune point, cost-at-scale) on the table.
- Mod-107's other primitives compose cleanly with many-shot
  ICL: ladder above the example bank, map-reduce reuses the
  example bank per map call, do not compress the bank, cache
  it via the provider-specific surface from chapter 05.

Chapter 07 names the deliverables this module ships and the
deferrals to the ML-engineering tracks on the frontier
long-context architectures.
