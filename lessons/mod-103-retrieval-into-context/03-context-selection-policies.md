# Context-Selection Policies

## Motivation

The hybrid retriever from chapter 02 returns a ranked list of candidate chunks.
The window has a finite budget. Something has to decide: *given 40 candidates
and 4,000 free tokens, which chunks go in, in what order?* That decision is
the **selection policy**, and it is the first place in the retrieval-into-context
contract (chapter 01) where context engineering diverges sharply from retrieval
engineering.

This chapter presents three policies — fixed top-k, token-budget-greedy, and
diversity-aware (MMR) — and the eval posture you need to defend the choice.
The goal is not to pick a universal winner. The goal is to teach you to pick
*per feature*, against *your* eval set, and articulate the trade-off.

## Three canonical policies

| Policy | What it does | When it wins | When it hurts |
|---|---|---|---|
| **Fixed top-k** | Take the first k chunks from the ranked list; stop. | When chunks are roughly uniform size and the retriever is already well-tuned. The simplest baseline; always build it first. | Variable chunk sizes blow the token budget silently; redundant chunks crowd out diverse signal. |
| **Token-budget-greedy** | Walk the ranked list, keep each chunk if it fits in the remaining budget, stop when full. | When chunk sizes vary (code snippets, tables, long paragraphs) and the budget is the real constraint. | A single high-rank long chunk can lock in near-duplicate content; produces no diversity by itself. |
| **Diversity-aware (MMR)** | Trade off relevance against similarity to already-selected chunks via Maximal Marginal Relevance (Carbonell & Goldstein 1998). | Queries that admit multiple distinct supporting documents, or when the top of the ranked list is noisy near-duplicates. | A relevance signal that is already strong — e.g., after a cross-encoder rerank — gets diluted by diversity for no gain. Tuning `lambda` is its own job. |

The three are a ladder of expressiveness, and in practice production systems
combine two of them: *token-budget-greedy with an MMR penalty* is a common
shape.

## Fixed top-k

The simplest policy. From a ranked list, take the first k.

```python
def topk(ranked: list[RetrievedChunk], k: int) -> list[RetrievedChunk]:
    return ranked[:k]
```

Why build it even when you know you need something better: it is the baseline
every other policy's eval is scored against. If your fancier policy doesn't
beat top-k by a measurable margin on your eval set, you have added complexity
and not quality — a bad trade. Chapter 01's contract explicitly names the
ablation as context-engineer work.

**Failure modes.**

- Variable chunk size: k=10 can be 1,200 tokens or 9,000 tokens depending on
  the corpus. The envelope budget is not a function of k.
- Near-duplicate top: three snapshots of the same FAQ fragment in positions 1,
  2, 3 take three slots and give one signal.
- Rank sensitivity: the retriever's score margin between position k and
  position k+1 may be tiny; the policy ignores that.

Keep it. Every subsequent policy is justified by what it adds over this
baseline.

## Token-budget-greedy

Instead of a fixed count, walk the ranked list and keep each chunk whose
`token_count` fits in the remaining budget. Stop when nothing more fits.

```python
def token_budget_greedy(
    ranked: list[RetrievedChunk],
    budget_tokens: int,
) -> list[RetrievedChunk]:
    picked: list[RetrievedChunk] = []
    remaining = budget_tokens
    for chunk in ranked:
        if chunk.token_count <= remaining:
            picked.append(chunk)
            remaining -= chunk.token_count
    return picked
```

Why this is often the right default: the budget is the real constraint. The
provider cache boundary (mod-106) is a byte budget. The rest-of-envelope
competition (tools, memory, prior turns) is a byte budget. Token budget
greedy is directly about that constraint.

**Variants worth knowing.**

- **Prefix-budget.** Stop the first time a chunk doesn't fit (do not skip
  ahead). Gives a tight ranked prefix; cheap to cache.
- **Skip-and-continue** *(the version above).* Skip chunks too big to fit and
  keep walking. Better on average fill-rate but produces non-contiguous
  prefixes, which can confuse cache layout.
- **Per-source cap.** Add a `max_per_source` to avoid a single document
  monopolising the window.

In practice the per-source cap is almost always worth adding; it is the
cheapest form of diversity (see MMR below) and it is trivial to explain in a
design review.

## Diversity-aware: Maximal Marginal Relevance

MMR (Carbonell & Goldstein, *The Use of MMR, Diversity-Based Reranking for
Reordering Documents and Producing Summaries*, SIGIR 1998) formalises the
trade-off between keeping something relevant and avoiding what you already
have. The update rule, applied iteratively, is:

```
score(c) = λ · Rel(q, c) − (1 − λ) · max_{s ∈ S} Sim(c, s)
```

where `S` is the set of chunks already picked and `λ ∈ [0, 1]` controls how
much weight to put on relevance vs. novelty. `λ = 1` is pure relevance (and
reduces to top-k over the relevance score); `λ = 0` is pure novelty against
the selected set.

A readable sketch:

```python
import numpy as np

def mmr(
    ranked: list[RetrievedChunk],
    query_relevance: dict[str, float],   # chunk id -> relevance score
    embedding: dict[str, np.ndarray],    # chunk id -> normalised embedding
    *,
    budget_tokens: int,
    lam: float = 0.7,
) -> list[RetrievedChunk]:
    remaining = {c.id: c for c in ranked}
    picked: list[RetrievedChunk] = []
    tokens_used = 0
    while remaining:
        best_id, best_score = None, -float("inf")
        picked_embeds = [embedding[c.id] for c in picked]
        for cid, c in remaining.items():
            if tokens_used + c.token_count > budget_tokens:
                continue
            rel = query_relevance[cid]
            if picked_embeds:
                sim_to_picked = max(
                    float(np.dot(embedding[cid], e)) for e in picked_embeds
                )
            else:
                sim_to_picked = 0.0
            score = lam * rel - (1 - lam) * sim_to_picked
            if score > best_score:
                best_score, best_id = score, cid
        if best_id is None:
            break
        chunk = remaining.pop(best_id)
        picked.append(chunk)
        tokens_used += chunk.token_count
    return picked
```

The three knobs are `lam`, the scoring function for relevance, and the
similarity function between candidates. In practice:

- Relevance is the fused score from chapter 02 (RRF + optional rerank), mapped
  to `[0, 1]`.
- Similarity between chunks is the cosine of their embeddings (the same
  embedding model used for retrieval).
- `lam` defaults around `0.5–0.7` in the literature; this is a tunable, not a
  magic number. Treat it as such.

MMR shines when the query is under-specified ("what did we change about
checkout last quarter") and the top of the ranked list is near-duplicate
mentions of one change. It can *hurt* when the retriever is already strong and
chunks are legitimately redundant for a reason (e.g., legal text where you
want multiple phrasings to anchor the answer). **Always eval MMR against
token-budget-greedy; don't adopt it because it's clever.**

## Order inside the window

Selection is only half the policy. Having chosen 12 chunks, you still have to
decide what order they appear in inside slot 6.

Three orderings turn up in production:

- **By rank** (highest-scored first). Intuitive, easy to debug. But Liu et
  al.'s *Lost in the Middle* (arXiv:2307.03172, 2023) shows frontier models
  degrade on long inputs when critical information sits in the middle; the
  purest rank-order places the most important chunk in a position of
  relatively strong attention, which is fine, but the tail is weak.
- **Reverse rank** (highest-scored last). On models with recency-biased
  attention, this puts the strongest evidence closest to the question. Common
  in long-doc QA; see Ravaut et al., *On Context Utilization in Summarization
  with Large Language Models* (arXiv:2310.10570), and more recent
  long-context work.
- **U-shape / "sandwich"** (highest-scored at front and back, weakest in the
  middle). A heuristic response to lost-in-the-middle. Less reproducible
  across models and context lengths; evaluate before adopting.

Mod-107 treats long-context ordering as its own topic; here the point is that
ordering is a dial in the selection policy, not a detail of the renderer. Give
`RetrievedSlot` an `ordering_rationale: str` field (chapter 01 contract) and
make the choice explicit.

## Dedup and per-source caps at the last mile

The contract in chapter 01 reserved "dedup / diversity at the last mile" for
the context engineer. Two low-cost knobs that pay back in most features:

- **Exact-text dedup across candidates.** If two chunks (possibly from
  different sources) have identical or near-identical text, keep only one and
  surface the overlap in the `dropped` field for replay.
- **Per-source cap.** Enforce "no more than N chunks from any one `doc_id` in
  the final selection." Works even when MMR is off; cheap to explain.

Both are policy-level decisions that belong *outside* the retriever. The
retriever is a function from query to ranked list; it does not know how many
other chunks from the same document you have already decided to keep.

## Defending the choice against an eval set

A selection-policy choice without an eval is an aesthetic preference. Three
metrics are the minimum you need from mod-108 to defend a policy:

- **Context precision.** Of the chunks you selected, how many are relevant to
  the question? Ragas's `ContextPrecision` metric or a hand-labelled set.
- **Context recall.** Of the facts that should be supported by context, how
  many *are*? Ragas's `ContextRecall` metric against a gold.
- **Faithfulness-to-context.** Of the model's output, how much is grounded in
  the selected context vs. invented or drifted from model priors? Ragas's
  `Faithfulness` metric.

A sample defence-of-choice note looks like:

> "On eval set v3 (120 questions, two annotators), token-budget-greedy with
> `max_per_source=2` beats fixed top-k=10 on context precision (+0.14) with
> no regression on context recall or faithfulness. MMR with λ=0.7 does not
> beat token-budget-greedy on this corpus — context precision is within
> ±0.01 and faithfulness is unchanged. We ship token-budget-greedy with the
> per-source cap and revisit MMR on corpus v2 after the FAQs are
> deduplicated at ingest."

That paragraph is the minimum artefact exercise 03 produces.

## Policy as code, not prompt

A design smell: writing "select the most relevant chunks" in the system
prompt and letting the model infer the policy. The policy decision is yours;
the model should see the result, not the rule. Encode the policy in a Python
function that your mod-102 assembler calls; name it; version it; log the
`dropped` list for the observability layer in mod-111.

```python
@dataclass
class SelectionPolicy:
    name: str                             # "token_budget_greedy_v1"
    max_tokens: int
    max_per_source: int | None = None
    mmr_lambda: float | None = None       # None disables MMR

    def select(self, ranked: list[RetrievedChunk]) -> SelectionResult:
        ...

@dataclass
class SelectionResult:
    kept: list[RetrievedChunk]
    dropped: list[tuple[str, str]]        # (chunk_id, reason)
    tokens_used: int
    policy_name: str
```

With that in hand, exercise 03 is "run three instances of `SelectionPolicy`
against the same eval set and produce a decision note."

## Pitfalls that cost you a sprint

- **Comparing policies without fixing the retriever.** If you tune the
  policy *and* the retriever at the same time, you cannot attribute the
  delta. Freeze the retriever; vary the policy; freeze the policy; vary the
  retriever. Mod-108 will formalise this.
- **Comparing policies without fixing the model.** A regression in context
  precision at Haiku may not appear at Opus. Pin the model in your eval
  harness.
- **Token-counting with the wrong counter.** OpenAI's `tiktoken`, Anthropic's
  `messages.count_tokens`, and Google's Vertex counter disagree. Use the
  counter that matches your target provider; see mod-106 for the full story.
- **Treating `lambda` as a universal constant.** `0.5` is a reasonable prior,
  not a result. Sweep it on your own eval set.
- **Dropping a chunk without logging why.** The `dropped` list is not
  optional — it is how a reviewer answers "why did the model not cite doc 42
  when it was on the ranked list?"

## Summary

- The selection policy is the first slot of the last-mile contract where
  context engineering is independent of retrieval engineering.
- Top-k is the baseline; token-budget-greedy is the usual default;
  MMR adds diversity when the top of the ranked list is noisy.
- Order inside the window is part of the policy, not a renderer detail. Give
  `RetrievedSlot` an `ordering_rationale`.
- Dedup and per-source caps live at the last mile, not in the retriever.
- The policy is code; the policy defence is a short note against three
  Ragas-shaped metrics on an eval set.

Chapter 04 picks up the selected chunks and makes them readable by the model
— the formatting question that decides whether the model treats slot 6 as
documents or as background noise.
