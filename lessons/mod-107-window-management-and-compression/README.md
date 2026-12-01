# mod-107-window-management-and-compression: Window Management, Long Context, and Compression

**Estimated effort:** 14 hours

The seventh module of the Context Engineer track. Picks up the
shape of the envelope *at length* — when the chapter-02 reorder
from mod-106 still does not fit the window, when the retrieval
output from mod-103 overflows, when a session's conversation
history grows past the model's effective length. Internalises
the empirical floor on long-context performance: *Lost in the
Middle* (Liu et al. 2023), *RULER* (Hsieh et al. 2024), and
*LongBench* (Bai et al. 2023). Installs three families of
editing primitives: sliding-window buffers, summarisation
ladders (incremental + recursive) for conversation-shaped input,
and map-reduce / refine composition for document-shaped input.
Applies LLMLingua / LongLLMLingua / LLMLingua-2 compression as a
token-span lever when editing has run out. Reconciles the
pruned envelope against each provider's preferred long-context
layout — Claude 200k+ with `<documents>`/`<question>`, GPT
128k+ with automatic prefix caching, Gemini 1M+ with
`cachedContents`. Routes the many-shot ICL vs. fine-tune
decision (Agarwal et al. 2024) with the `fine-tuning-engineer`
peer (level 30, paired track). Defers frontier long-context
architecture — YaRN / LongRoPE, ring attention, positional
encoding changes — to the `senior-ml-engineer` /
`principal-ml-engineer` tracks and names the seam.

## Learning objectives

- Internalise *Lost in the Middle* (Liu et al. 2023) and the
  RULER / LongBench long-context benchmarks — know empirically
  where and why long-context degrades.
- Engineer sliding-window buffers, summarisation ladders,
  recursive summarisation, and map-reduce composition over long
  documents and long conversations.
- Apply LLMLingua / LongLLMLingua prompt compression as a
  practical lever on cost / latency when the prompt cannot be
  shortened by editing.
- Compare provider long-context layouts — Claude 200k+, GPT
  128k+, Gemini 1M+ — and know which layout the provider is
  happiest with.
- Reason about many-shot in-context learning (Agarwal et al.
  2024) as a context budget trade-off — more examples vs. cost
  vs. tail-case coverage — and decide when it beats fine-tuning
  (route to `fine-tuning-engineer`, peer, level 30).
- Defer frontier long-context architecture research (positional
  encoding changes, YaRN, ring attention) to `senior-ml-
  engineer` / `principal-ml-engineer`.

## Chapters

- [`01-lost-in-the-middle-and-long-context-benchmarks.md`](01-lost-in-the-middle-and-long-context-benchmarks.md)
  — the empirical floor: the U-shaped lost-in-the-middle
  curve; RULER's effective-length probe across thirteen
  synthetic tasks; LongBench's naturalistic long-context
  tasks; the practical reading — prune first, cite task-matched
  scores, treat the window as a quality budget.
- [`02-sliding-windows-and-summarisation-ladders.md`](02-sliding-windows-and-summarisation-ladders.md)
  — conversation-shaped input: three primitives (sliding-window
  buffer; tiered summarisation ladder with cold / warm / hot
  layers; recursive summarisation); the per-tier keep/drop
  policy; cache-boundary placement; four failure modes; the
  four numbers to measure.
- [`03-map-reduce-over-long-documents.md`](03-map-reduce-over-long-documents.md)
  — document-shaped input: three task shapes (extract,
  summarise, aggregate); three pipeline shapes (map → single-
  pass reduce, map → tree reduce, refine); chunking as the
  step every pipeline rests on; how effective length (ch. 01)
  bites each step; cache economics for shared instructions.
- [`04-llmlingua-prompt-compression.md`](04-llmlingua-prompt-compression.md)
  — when editing runs out: LLMLingua / LongLLMLingua /
  LLMLingua-2 mechanics; the `context` / `instruction` /
  `question` API contract; where to insert compression in the
  envelope; the four-dimensional cost / quality / latency
  ablation; interaction with the mod-106 cache boundary.
- [`05-provider-long-context-layouts.md`](05-provider-long-context-layouts.md)
  — provider fit: Anthropic's `system → <documents> →
  <question>` layout with `cache_control`; OpenAI's automatic
  prefix caching and `prompt_cache_key`; Gemini's
  `cachedContents`; the side-by-side comparison; three
  cross-provider rules (question at end, stable above volatile,
  structure the long content).
- [`06-many-shot-icl-vs-fine-tuning.md`](06-many-shot-icl-vs-fine-tuning.md)
  — many-shot ICL (Agarwal et al. 2024) as a long-context
  lever; the cost model; when ICL beats fine-tuning and when
  fine-tuning beats ICL; the routed decision with the
  `fine-tuning-engineer` peer; the measurement protocol
  (curve, point estimate, cost-at-scale).
- [`07-what-this-module-ships.md`](07-what-this-module-ships.md)
  — the five concrete deliverables and the quality bar they
  must clear, the fourteen-hour pacing split, the deferrals
  (frontier architecture, KV cache depth, fine-tuning
  methodology, eval depth, injection surface, observability
  depth, program-scope FinOps).

## Exercises

- [`exercise-01`](exercises/exercise-01-reproduce-lost-in-the-middle-on-one-model.md)
  — reproduce the Liu et al. U-shape on your target model at
  your workload's typical context length; capture the dead-zone
  range as the evidence base for every later deliverable.
- [`exercise-02`](exercises/exercise-02-sliding-window-plus-summarisation-ladder.md)
  — install chapter-02's three primitives over the carried
  workload; produce a before/after delta table on session p95
  tokens, cache hit-rate, cost, and a task-shape quality probe.
- [`exercise-03`](exercises/exercise-03-map-reduce-over-long-document-pipeline.md)
  — build a map-reduce pipeline over a document exceeding
  effective length; measure against naïve window-stuff and
  single-pass truncation baselines.
- [`exercise-04`](exercises/exercise-04-llmlingua-compression-cost-quality-ablation.md)
  — install LLMLingua on one envelope block; run a four-point
  cost-quality grid; produce a ship / no-ship decision memo
  with rate, cost delta, latency delta, and quality signal.
- [`exercise-05`](exercises/exercise-05-many-shot-icl-vs-fine-tune-decision-memo.md)
  — run the many-shot ICL curve on the workload; scope the
  fine-tune option with the `fine-tuning-engineer` peer;
  co-author a short routing decision memo to product.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent
  content cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — the
Liu et al., Hsieh et al., Bai et al., Jiang et al., Pan et al.,
and Agarwal et al. papers; the RULER and LongBench repositories;
the LLMLingua package; each provider's long-context /
caching / models documentation; the frontier architecture
deferral reading (YaRN, LongRoPE, ring attention,
FlashAttention); and the peer-track links to
`fine-tuning-engineer-learning`,
`ai-infra-inference-engineer-learning`,
`ai-eval-engineer-learning`, and `rag-engineer-learning`.

## Next

Mod-108
([`../mod-108-context-evaluation-and-attribution`](../mod-108-context-evaluation-and-attribution))
picks up the eval posture that validates every mod-107
deliverable: Ragas, Promptfoo, needle-in-a-haystack harnesses,
RULER / LongBench at operational depth, and the attribution
pipelines that identify which envelope slot was responsible when
quality moves. Mod-107's probes are mod-108's leaf tasks.

Beyond mod-108: mod-109 picks up the injection surface over
compressed prompts and cached long-context prefixes. Mod-110
picks up long-context behaviour in the agent loop (long
trajectories are conversations with the same lost-in-the-middle
shape). Mod-111 consumes mod-107's compression ratios, ladder
budgets, chunker configs, and ICL `K` as context-trace spans.
Mod-112 picks up long-context cost at program scope — the
budget-sheet discipline from mod-106 extends here with the
compression and ladder lines mod-107 adds.

The discipline shipped here — probe effective length, prune by
editing before compressing, respect the cache boundary, route
fine-tune-adjacent decisions — is the long-context baseline
every subsequent module reads against.
