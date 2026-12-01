# The Retrieval-Into-Context Contract

## Motivation

Mod-102 shipped an assembler with a typed slot for *retrieved documents* (slot 6
in the mod-101 twelve-slot envelope). It accepted a list of chunks and placed
them in the payload — but it said nothing about *which* chunks, *in what order*,
*with what wrapper*, and *with what citation scaffold*. Those decisions are the
subject of mod-103.

They are also the single most common place where context-engineering work
collides with retrieval-pipeline work. Someone upstream is running an index, an
embedder, a chunker, a retriever, a reranker. Someone downstream is reading
tokens in a window. The boundary between those two sits at **the last mile** —
the step where a ranked list of candidate chunks becomes bytes inside a specific
system block on a specific provider.

This chapter draws that boundary explicitly. It is the contract your
`rag-engineer` peer reads when you negotiate who owns what. Every other chapter
in mod-103 is a sub-contract under this one.

## Two roles, one pipeline

A retrieval-augmented feature spans two distinct engineering surfaces:

```
┌──────────────────────── rag-engineer (level 30, peer) ────────────────────────┐
│  ingest → chunker → embedder → index → retriever → reranker → retrieval MLOps │
└───────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼           (ranked list of chunks)
┌──────────────────── context-engineer (level 30, this track) ─────────────────┐
│  last-mile = selection + ordering + formatting + citation scaffold + budget  │
│                                      │                                       │
│                                      ▼                                       │
│  envelope slot 6 bytes, on the specific provider, cache-aware                │
└───────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
                         the model, at inference time
```

`rag-engineer` owns the pipeline that *produces* ranked candidate chunks.
Context engineer owns what happens to those chunks between "ranked list" and
"tokens the model reads." The split exists for a real reason: retrieval quality
and context quality are different metrics evaluated against different ground
truths, and conflating them makes both un-measurable.

## The contract, slot by slot

| Decision | Owner | Why |
|---|---|---|
| Ingest / crawl / data acquisition | `rag-engineer` | Pipeline, not envelope. |
| Chunking strategy (size, boundary rules, parent/child) | `rag-engineer` | Chunk shape is a retrieval-quality knob. |
| Embedding model choice and versioning | `rag-engineer` | Index-side decision. |
| Index (pgvector, LanceDB, Weaviate, …) and ANN tuning | `rag-engineer` | Serving characteristic. |
| First-stage retriever (BM25, dense, hybrid fusion) | `rag-engineer` (primary); context engineer consumes | Context engineer must know the surface but does not own retrieval MLOps. |
| Rerank model (Cohere, Voyage, cross-encoder) | shared — context engineer picks *whether* to rerank at the last mile; `rag-engineer` picks the model | The *existence* of a rerank step is a context-quality lever; the *model* is a retrieval-engineering decision. |
| **Selection policy** (top-k, token-budget-greedy, MMR, …) | **context engineer** | Policy is about the shape of the context window, not retrieval. |
| **Order** of chunks in the window | **context engineer** | Ordering is a *Lost in the Middle* (Liu et al. 2023) concern that lives in the envelope. |
| **Dedup / diversity** constraints at the context layer | **context engineer** | Last-mile dedup against what the model will actually see, not against the index. |
| **Chunk formatting** (plain text, numbered, titled, XML/JSON wrapper) | **context engineer** | How the LLM reads chunks is an envelope question. |
| **Citation scaffold** (inline `[1]`, footnote tag, after-answer block) | **context engineer** | The model's *output* shape is an envelope design. |
| **Per-chunk metadata exposed to the model** (source, section, date) | **context engineer** | What the model sees about each chunk is envelope content. |
| Retrieval evaluation (precision@k, recall@k, nDCG) | `rag-engineer` | Pipeline-side metric. |
| Context evaluation (context precision, context recall, faithfulness-to-context) | **context engineer** (with `ai-eval-engineer` for methodology) | Envelope-side metric; see mod-108. |

The rule of thumb for a tie: **if the decision is about the *shape of the
payload the model receives*, it is context engineer's; if it is about the
*quality of the ranked list the retriever returns*, it is `rag-engineer`'s.**

## Where the two surfaces touch

The handoff is a single API. In code, it looks like this:

```python
# rag-engineer surface
class Retriever(Protocol):
    def search(self, query: str, k: int = 40) -> list[RetrievedChunk]: ...

@dataclass
class RetrievedChunk:
    id: str                      # stable id, usable as a citation key
    text: str                    # the chunk's text
    score: float                 # fused score from the retriever (higher = better)
    source: SourceMetadata       # title, url, path, section, date, version
    token_count: int             # pre-computed; context engineer owns the budget
```

The context engineer consumes this list and produces:

```python
# context-engineer surface
class ContextAssembler(Protocol):
    def assemble_retrieved_slot(
        self,
        ranked: list[RetrievedChunk],
        budget_tokens: int,
    ) -> RetrievedSlot: ...

@dataclass
class RetrievedSlot:
    chunks: list[FormattedChunk]       # the chunks that actually go in the window
    ordering_rationale: str            # why this order (lost-in-middle, cache, time)
    citation_scaffold: CitationShape   # the scaffold the model is told to emit
    tokens_used: int                   # what the slot actually cost
    dropped: list[str]                 # ids the policy dropped, for replay/debug
```

That boundary is the mod-103 contract. Everything upstream of `search(...)` is
pipeline engineering. Everything downstream of `assemble_retrieved_slot(...)` is
envelope engineering. Mod-103 teaches the downstream half at the depth this
role needs — enough to specify what you want upstream, author the last mile
yourself, and evaluate the whole thing on envelope-shaped metrics.

## Why this boundary (and not "context engineer owns retrieval")

Some teams compress these two roles into one person. That works until the
second retrieval source arrives. Once the feature has to pull from (a) a
product-docs index and (b) a customer-ticket index, a decision tree appears:
different chunkers, different embedders, possibly different rerankers,
different freshness policies. That tree is a full-time job; it is
`rag-engineer`'s. The context engineer stays at "given these two ranked lists,
how do I merge, select, order, format, and attribute them into one envelope."

The inverse mistake is also common: the retrieval team hands over a Python list
of strings and expects the context engineer to figure out "what is this and
where did it come from." Without the `RetrievedChunk.source` and `id` fields
the context layer has nothing to cite against, and the citation scaffold (ch.
05) collapses. The contract above is the minimum; negotiate up, not down.

## The three questions that decide ownership on a feature

For any retrieval-shaped decision, ask three questions in order:

1. **Does it change the ranked list?** If yes, it belongs with
   `rag-engineer` — chunker rules, embedding re-training, rerank-model
   swap-outs, index-layout rework.
2. **Does it change which chunks the model actually sees?** If yes, it is
   context engineer's — selection policy (ch. 03), dedup across sources,
   per-tenant diversity, token budget allocation.
3. **Does it change what the model *does* with those chunks?** If yes, it is
   context engineer's — chunk formatting (ch. 04), citation scaffold (ch. 05),
   per-chunk metadata exposure, order inside the window.

If a decision answers "yes" to both (1) and (2) — e.g., a reranker change that
also reshapes token counts — it is a *shared* decision that must have a design
note co-authored by both roles. Do not merge such changes silently.

## Where this contract lives in the envelope

Mod-101 named twelve envelope slots. The retrieval-into-context contract
touches a handful of them:

- **Slot 6 (retrieved documents).** The direct target. Everything in ch. 03–05
  shapes slot 6 bytes.
- **Slot 1 (system prompt).** The system block names the citation scaffold
  (ch. 05) and often names the format convention for slot 6 ("chunks appear
  between `<chunk id=...>` and `</chunk>` …").
- **Slot 10 (metadata).** Request-level cache markers surround slot 6; mod-106
  will care about the order of slot 6 relative to the cache boundary.
- **Slot 11 (formatting).** Chunk formatting (ch. 04) is literally slot 11 for
  slot 6's contents.
- **Slot 12 (compression).** When the budget tightens, compression drops or
  shortens slot 6 chunks first (ch. 03 + mod-107).

A finished mod-103 deliverable can point at each of these and name which
chapter decides what.

## The hand-off to `rag-engineer` in one paragraph

In design review, your side of the contract reads approximately:

> "I will consume a ranked list of `RetrievedChunk` objects on each call, up
> to 40 candidates. Your side owns `id`, `text`, `source`, `score`, and
> `token_count`. I own selection (policy and token budget), ordering,
> dedup/diversity at the last mile, chunk formatting, per-chunk metadata
> exposed to the model, and the citation scaffold the model emits. We
> co-own the rerank decision — I will tell you whether a rerank step
> changes my eval metrics; you will tell me which model to use. Retrieval
> precision/recall at k is your eval; context precision/recall and
> faithfulness-to-context is mine."

If your peer cannot repeat that back to you, exercise 01 is not done.

## Pitfalls that cost you a sprint

- **Inheriting a `list[str]` and no ids.** Citations collapse immediately and
  the model starts inventing source names. Insist on stable `id` at the
  contract.
- **Letting the retriever decide the token budget.** The retriever returns
  what it returns; the last mile owns the budget. See ch. 03.
- **Shipping a feature with retrieval evals green and context evals missing.**
  Precision@k at the retriever can be perfect while context precision in the
  envelope is 0.4 because the policy dropped the right chunks.
- **Mixing rerank order with lost-in-middle order.** Rerank gives you *best
  first*; the window may want *best in the middle* or *best at the end*.
  These are different concerns and both are context engineer's (ch. 03).
- **Hand-wiring the citation format in prompt wording only.** The scaffold
  must appear in both the slot-6 chunk format *and* the system instruction,
  and both must be versioned together. Ch. 05.

## Summary

- Retrieval-into-context is a shared pipeline with a sharp seam: the
  `RetrievedChunk → RetrievedSlot` boundary.
- `rag-engineer` (peer, level 30) owns ingest, chunker, embedder, index,
  retriever, reranker, retrieval MLOps, and retrieval-side evaluation.
- Context engineer owns selection policy, order, dedup/diversity at the last
  mile, chunk formatting, citation scaffold, per-chunk metadata exposed to
  the model, and context-side evaluation.
- The three ownership questions are: does it change the ranked list, does it
  change which chunks the model sees, does it change what the model does
  with those chunks.
- The contract is a typed interface — `RetrievedChunk` in, `RetrievedSlot`
  out — not a slack conversation. Author it in code and version it.

Chapter 02 picks up the retrieval side at the depth this role needs — enough
hybrid retrieval to run the last mile against a real pgvector index without
handing the entire job to the retrieval team.
