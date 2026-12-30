# LLMLingua and LongLLMLingua — Prompt Compression

## Motivation

Chapters 02 and 03 pruned by **editing**: a sliding window drops
old turns, a summariser rewrites them at lower resolution, a
reducer merges mapped outputs. All three operate at the *semantic*
level — they ask a model (or a human-authored policy) to decide
what matters.

Chapter 04 covers the primitive that activates when editing has
already run out:

> **The prompt cannot be shortened any further by editing, yet it
> is still too long or too expensive. Compress it at the
> token-span level with a small model that predicts which tokens
> carry the most information for the target model.**

This is **prompt compression**, and the family of techniques
that put it on the production map are Microsoft's LLMLingua
(Jiang et al. 2023) and its long-context sibling LongLLMLingua
(Jiang et al. 2024).

The two headline claims from those papers — verify current
numbers on the live repo / paper versions before citing them in a
shipped artefact:

The original LLMLingua paper (Jiang et al., arXiv:2310.05736)
reports up to 20× compression with roughly a 1.5-point drop on
GSM8K; subsequent LongLLMLingua and LLMLingua-2 releases
(arXiv:2310.06839, arXiv:2403.12968) report compression / quality
trade-offs across in-context learning, summarisation,
conversation, and multi-document QA. Consult the current paper
README for the exact numbers on the benchmark that matches the
workload.

- Compression ratios up to roughly 20× on specific benchmarks
  with "small quality loss" on the downstream task.
- Cost and latency reductions proportional to the compression
  ratio, minus the compressor's own small-model inference cost.

Those are **best-case benchmark numbers**. Production ratios are
usually 2–4×, with quality that you *have to measure*. Chapter 04
teaches when compression is the right lever, how the two
LLMLingua papers' primitives work, how to install the ratio /
quality instrumentation, and where compression interacts badly
with the rest of the envelope.

## When compression is the right lever

The decision belongs upstream of compression. Ask in order:

1. **Can I delete it?** If a chunk / tool / past turn is not
   load-bearing on this call, dropping it is strictly better
   than compressing it. Compression has a quality cost; deletion
   does not.
2. **Can I summarise it?** If content can be *rewritten* at lower
   resolution (chapter 02 ladder, chapter 03 reduce), a rewrite
   is usually higher-quality-per-token than a compressor. The
   rewrite is model-authored and can respect a keep/drop policy;
   a compressor is a token-span heuristic.
3. **Can I retrieve less?** If the retrieval layer is returning
   twenty chunks and the top three suffice, re-rank harder.
   Mod-103 is the right lever.
4. **Is the thing I can't edit actually unchangeable?**
   Third-party documents, user-provided context, long tool
   output schemas, pre-made few-shot banks. These are the
   natural domain of compression.

If 1–3 all come back as "no further gains available", chapter 04
is the right lever. If 1 or 2 has room, compression is a shortcut
that hides a design problem.

## What compression *is*, mechanically

LLMLingua's core observation: **tokens are not equally
informative.** A small language model can score every token's
contribution to predicting the next token and prune the
low-contribution ones. The remaining span is shorter and keeps
most of the signal. The pruned prompt is then fed to a *target*
(large) model, which answers from the compressed context.

Three primitives compose across the LLMLingua papers:

1. **Small-model perplexity scoring.** Use a small LM (GPT-2 or
   LLaMA-7B class) to compute conditional perplexity of each
   token; low-information tokens (high conditional probability
   given predecessors) are candidates for removal.
2. **Budget-controlled pruning.** Choose a target compression
   ratio or a target token budget; remove tokens up to that
   budget, prioritising lowest-information first.
3. **Structural awareness.** Prune at the token level inside
   "content" regions but preserve structure: the question, the
   instructions, specific extracted entities, and the output
   format should not be pruned.

LongLLMLingua (Jiang et al. 2024) adds three refinements
specifically for long context:

- **Position-aware re-ranking.** It integrates with the
  lost-in-the-middle finding from chapter 01 by reordering
  chunks before compression so that high-importance chunks land
  at positions the target model reads best.
- **Question-aware compression.** The compressor is conditioned
  on the downstream question; tokens that are informative *for
  that specific question* are preserved more aggressively.
- **Document-level budget allocation.** Across multiple retrieved
  chunks, more-relevant chunks get a larger budget (less
  compression); less-relevant chunks get compressed harder.

LLMLingua-2 (Pan et al. 2024) is a distilled, task-agnostic
variant: a small classifier trained on compression labels
from LLMLingua runs that is faster and does not require a
reference LM at inference. It is the shape most production
deployments use.

All three methods (LLMLingua, LongLLMLingua, LLMLingua-2) ship
in the single `llmlingua` package on PyPI
(<https://pypi.org/project/llmlingua/>); the central entry point
is the `PromptCompressor` class, and LLMLingua-2 is selected via
the `use_llmlingua2=True` constructor flag rather than a separate
package.

## The API, in sketch

The reference implementation ships as a small Python package. The
smallest useful call shape:

```python
from llmlingua import PromptCompressor

# Load the compressor with a small LM (CPU is viable for small models;
# GPU accelerates for production).
compressor = PromptCompressor(
    model_name="microsoft/llmlingua-2-xlm-roberta-large-meetingbank",
    use_llmlingua2=True,
    device_map="cuda",  # or "cpu"
)

compressed = compressor.compress_prompt(
    context=retrieved_chunks,           # list[str] — the content to compress
    instruction="Answer the question using the context below.",
    question=user_question,              # question-aware mode (LongLLMLingua)
    target_token=2000,                   # budget, or
    rate=0.5,                            # compression ratio (keep 50 % of tokens)
    condition_compare=True,              # question-aware scoring
    condition_in_question="after",       # position-aware
    reorder_context="sort",              # chapter-01 reorder before compression
)

# compressed["compressed_prompt"] is the pruned string, ready to send to the target model.
# compressed["origin_tokens"] and ["compressed_tokens"] let you measure the actual ratio.
```

Field-by-field, what to notice:

- **`context` vs. `instruction` vs. `question`.** The compressor
  treats them differently. Only `context` is pruned at the token
  level; `instruction` and `question` are preserved. **Do not**
  concatenate your entire prompt into `context` — you will lose
  your instructions.
- **`target_token` and `rate` are alternatives.** `target_token`
  sets a hard budget (useful when the window is the constraint);
  `rate` sets a proportional ratio (useful when cost is the
  constraint).
- **`condition_compare` and `condition_in_question` enable the
  LongLLMLingua long-context pathways.** Use them when the
  compressor is upstream of a RAG step and the question is
  known at compression time.
- **`reorder_context`.** Integrates the lost-in-the-middle
  reordering. Set to `"sort"` for retrieval-score-based reorder,
  or leave off if your retrieval layer has already handled this.
- **The compressor returns measurable origin / compressed
  token counts.** The design-review number (compression ratio
  achieved on real workloads) comes from these two fields.

## Where to insert compression in the envelope

Compression is a **per-block** operation. Apply it to specific
envelope slots, not to the whole prompt. A production placement:

```
[slot 0]  SYSTEM PREAMBLE               <- NEVER compress
[slot 1]  LADDER COLD / WARM SUMMARY    <- NEVER compress (already compressed)
[slot 2]  TOOL DEFINITIONS (mod-105)    <- NEVER compress (structure is load-bearing)
[slot 3]  RETRIEVED CORPUS (mod-103)    <- CANDIDATE for compression; question-aware
[slot 4]  LONG USER-PROVIDED DOCUMENT   <- CANDIDATE for compression; question-aware
[slot 5]  SLIDING WINDOW HOT TURNS      <- usually do NOT compress; hot turns are load-bearing
[slot 6]  CURRENT USER TURN             <- NEVER compress
```

Rationale:

- **System preamble, tool definitions, instructions, output
  schemas.** These are protocol-bearing. A compressor that
  removes a token from a JSON schema will produce invalid JSON
  from the target model. Compression is a content operation, not
  a protocol operation.
- **Retrieved corpus and long user documents.** These are the
  natural compression targets. They are high-volume, their
  informativeness is unevenly distributed, and they are
  routinely the single largest block in the envelope.
- **Hot turns in the sliding window.** Avoid compression here by
  default. Chapter 02 already argued these turns are the
  highest-quality-per-token region of the context; compressing
  them is the highest-cost-per-token quality hit.
- **Previously-compressed artefacts.** A cold summary from
  chapter 02 has already been rewritten at lower fidelity.
  Compressing it again is double-lossy with little gain.

## The cost / quality / latency ablation

A production decision to ship LLMLingua needs a four-dimensional
ablation. The exercise paired with this chapter (exercise 04)
runs it; the shape here:

| Dimension | What to measure |
|---|---|
| **Compression ratio** | `origin_tokens / compressed_tokens` on the workload. Report achieved mean and p95, not the paper's best-case headline. |
| **Target-model cost** | Per-call `input_tokens` before and after compression; dollars per call per mod-106's budget sheet. |
| **Target-model latency** | End-to-end latency before and after; especially p95 time-to-first-token, which input-token count dominates on most providers. |
| **Compressor cost and latency** | The compressor runs its own small-model inference. It is cheap, but it is not free. Count it in the budget sheet. |
| **Quality signal** | Task-matched quality on a probe matched to the workload shape (mod-108 methodology). The compression ratio is useless without this. |

Three interactions to design for ahead of time:

- **Compression ratio ≠ cost ratio.** Mod-106's cache economics
  distort the arithmetic: on a cached prefix hit, the "saved"
  tokens were already at the discounted read price. Compressing
  below the cache boundary saves pennies; compressing above it
  saves dollars but destroys the prefix stability. Prefer
  compression *below* the cache boundary.
- **Compression ratio ≠ latency ratio.** On many providers, output
  token latency dominates total latency for short-input,
  long-output calls. Compressing input tokens on a 100-token-in /
  2000-token-out call saves essentially nothing on latency.
  Measure before claiming latency wins.
- **Quality loss is task-shape-dependent.** Compression tends to
  preserve retrieval-style recall and lose summary-style
  coherence. A RAG workload that only needs to spot entities may
  survive 10× compression; a narrative-reasoning workload may
  break at 2×.

## Integration with the mod-106 cache boundary

Where compression sits relative to the cache boundary is a
first-order design decision.

**Below the cache boundary (preferred default).**

```
[  cacheable prefix  — stable across calls, cached by provider  ]
                      ───────── cache cut ─────────
[  compressed per-call content (retrieval, user doc)            ]
[  current user turn                                             ]
```

Compression runs on the volatile block. The cached prefix remains
stable, so the hit-rate (mod-106 chapter 02) is preserved. The
compression saves tokens on the uncached portion only.

**Above the cache boundary (do not do this casually).**

If you compress something that was inside the cacheable prefix,
you have just changed the stable prefix. Every subsequent call
with a different compression output invalidates the cache from
the first differing token onwards. On Anthropic you now pay the
write premium again. On Gemini you have to recreate the cached
content. On OpenAI the hit-rate drops without the invoice
showing you why.

The rare case where compression above the boundary is right: the
compressed artefact is *deterministic given the source* and the
source is also stable. Then the compressed artefact is *more*
cacheable than the raw source (same bytes every time, smaller).
This is almost the only time compression above the boundary pays
back.

## Instrumentation — three numbers per call

Three numbers belong on every call that uses compression, logged
alongside mod-106's hit / write / read totals:

```python
log.info("compression", extra={
    "origin_tokens": compressed["origin_tokens"],
    "compressed_tokens": compressed["compressed_tokens"],
    "compression_ratio": compressed["origin_tokens"] / max(1, compressed["compressed_tokens"]),
    "compressor_latency_ms": compressor_latency_ms,
    # paired with the mod-106 trio:
    "target_input_tokens": usage.input_tokens,
    "target_cache_read_tokens": getattr(usage, "cache_read_input_tokens", 0),
    "target_cache_write_tokens": getattr(usage, "cache_creation_input_tokens", 0),
})
```

These three numbers are mod-111's contract from this module. A
dashboard that plots "mean compression ratio" and "quality
probe pass-rate" side-by-side is how you catch a compressor that
has drifted into unsafe territory.

## Common failure modes

- **Compressing the question or the output schema.** Puts the
  question inside `context` instead of `question`; the compressor
  prunes question tokens; the target model answers the wrong
  question. **Fix:** respect the API contract — only `context`
  is pruned.
- **Running compression without a quality probe.** The compression
  ratio looks great; nobody notices the answer quality fell off a
  cliff. **Fix:** instrument a quality signal on a workload-shape
  probe; ship compression behind the signal, not ahead of it.
- **Compressing already-compressed content.** Compressing a cold
  summary from chapter 02 — double-lossy, cumulative drift.
  **Fix:** decide which block in the envelope is the compression
  target and compress only that block.
- **Compressing above the cache boundary.** Hit-rate collapses;
  cost goes *up* for all but the first call. **Fix:** the
  compression pass runs on volatile content only.
- **Picking a compressor on a mismatched LM.** The compressor's
  own small LM should share tokenizer family with the target
  model where possible. A mismatch in tokenizer means the
  compressor's informativeness scores do not transfer to the
  target. LLMLingua-2's distilled scorer avoids some of this.

## What this chapter is *not* teaching

- **Not model distillation.** Distilling the large target model
  to a smaller one is a fine-tuning topic. Compression here is
  prompt-side; the target model is unchanged.
- **Not quantisation or inference-time compression.** KV cache
  compression, weight quantisation, speculative decoding —
  deferred to `ai-infra-inference-engineer` (mod-106 chapter 05
  seam).
- **Not replacement for retrieval tuning.** If the prompt is long
  because the retrieval layer is returning too many irrelevant
  chunks, retrieve better. Compressing after bad retrieval is
  worse than retrieving better.
- **Not a fixed "always-on" preprocessor.** Compression is a
  conditional lever. Behind a feature flag, with a quality
  probe, scoped to specific envelope blocks.

## Summary

- Prompt compression is the primitive to reach for when editing
  has already pruned and the prompt is still too long or too
  expensive. Reach for it *after* deletion, retrieval tuning, and
  summary rewriting have run out.
- LLMLingua scores tokens by small-LM perplexity and prunes
  low-information tokens to a target budget. LongLLMLingua adds
  question-aware and position-aware compression for RAG-shaped
  long contexts. LLMLingua-2 distils the scorer for faster,
  task-agnostic inference.
- Compress at the *block* level — retrieved corpus, long
  user-provided document — not at the whole-prompt level.
  Instructions, tool definitions, output schemas, and the
  current user turn must be preserved.
- Compression sits *below* the mod-106 cache boundary by default.
  Above the boundary it destroys cache economics unless the
  compressed artefact itself is deterministic and stable.
- Four numbers belong on every design review of a compression
  pipeline: achieved compression ratio (mean + p95), target-model
  cost delta, target-model latency delta, and a task-matched
  quality signal. The compressor's own cost and latency count
  too.
- Compression is a conditional lever, instrumented and behind a
  quality probe. It is not an always-on preprocessor.

Chapter 05 picks up the per-provider long-context layout — Claude,
GPT, and Gemini — and the shape each provider is *happiest* with
when the envelope is long. The layout choices cash directly on
chapter 01's effective-length gap and chapter 02 / 03 / 04's
pruning primitives.
