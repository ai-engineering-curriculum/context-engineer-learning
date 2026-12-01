# Hybrid Retrieval, at the Depth This Role Needs

## Motivation

The contract from chapter 01 draws a clean boundary: your `rag-engineer` peer
owns the retrieval pipeline. But to author the last mile — selection, order,
formatting, citations — you have to be able to *drive* a retriever yourself.
If you cannot run a hybrid retrieval query and read its output in a REPL,
you cannot write the ablations in exercises 03 and 04, and you cannot
intelligently argue with your peer about what to change upstream.

This chapter builds the smallest useful retrieval stack: PostgreSQL + pgvector
for dense retrieval, a BM25 keyword index, and an optional Cohere Rerank pass.
That is also the stack most commonly found in production LLM applications
before a team migrates to a dedicated vector DB. The chapter is deliberately
*shallow*. When you hit a depth question — chunker boundary rules, index
tuning, embedding selection trade-offs, retrieval evaluation as a system —
the answer is "that is `rag-engineer`'s module, not this one," and the right
move is to link out to [`rag-engineer-learning`](https://github.com/ml-engineering-curriculum/rag-engineer-learning).

## The three retrieval modes, in one page

| Mode | What it computes | Good at | Bad at |
|---|---|---|---|
| **Lexical / BM25** | Sparse ranking over exact tokens with BM25 scoring (term frequency, inverse doc frequency, length norm). | Rare tokens, codes, SKUs, names, exact-phrase queries. | Paraphrase, synonymy, abstraction. |
| **Dense / embedding** | Cosine (or inner-product) similarity between a query embedding and chunk embeddings in a vector index. | Semantic matches, paraphrase, cross-lingual within one embedding family. | Rare tokens that didn't survive subword tokenisation; exact-match queries where lexical would be precise. |
| **Hybrid** | Combines the two, usually by score fusion (Reciprocal Rank Fusion is the common default) or by union-then-rerank. | Both failure modes compensate for each other at modest extra cost. | Needs a tunable weight or RRF constant; adds a step to the critical path. |
| **Rerank (cross-encoder)** | A dedicated model takes `(query, chunk)` pairs and scores them jointly; much more accurate than embedding similarity on the top-N re-ranking slice. | Precision on the top handful of chunks that will actually enter the window. | Latency and per-call cost; reranks only the shortlist you hand it (usually 20–100 chunks). |

The canonical primary references for each are:

- **BM25.** Robertson & Zaragoza, *The Probabilistic Relevance Framework: BM25
  and Beyond* (2009). PostgreSQL ships BM25 via the
  [`pg_search`](https://github.com/paradedb/pg_search) extension (ParadeDB) or
  via application-side libraries like `rank_bm25`.
- **Dense retrieval.** Karpukhin et al., *Dense Passage Retrieval for
  Open-Domain Question Answering* (arXiv:2004.04906) is the field-opening
  paper; current production practice uses general-purpose embedders from
  OpenAI (`text-embedding-3-small/large`), Voyage AI (`voyage-3`, `voyage-3-lite`,
  `voyage-code-3`), or Cohere (`embed-v4.0` family). Consult each vendor's
  live model page for current model ids and dimensions.
- **RRF (Reciprocal Rank Fusion).** Cormack et al., *Reciprocal Rank Fusion
  outperforms Condorcet and Individual Rank Learning Methods* (SIGIR 2009).
  The standard low-config way to combine ranked lists.
- **Rerank.** Nogueira & Cho, *Passage Re-ranking with BERT* (arXiv:1901.04085),
  is the original. Current managed reranker APIs include Cohere's `rerank-v3.5`
  and Voyage's `rerank-2`; `rag-engineer` owns the choice.

A context engineer does not need to re-derive these; they need to be
comfortable *calling* each surface from Python and reading its output shape.

## The minimal stack

Here is a stack that is small enough to run on a laptop and big enough to
exercise the rest of the module. Every component maps to a cell in the
contract table from chapter 01.

- **Store:** PostgreSQL with the `vector` extension (pgvector).
- **Dense embeddings:** OpenAI `text-embedding-3-small` *or* Voyage
  `voyage-3-lite`. Pick one for the module; both have adequate quality on
  general English at modest cost. Verify the current model id, dimensions,
  and pricing on the vendor's live docs before you commit.
- **Keyword retrieval:** `rank_bm25` running in-process over the same corpus,
  or `pg_search` if you have it installed. For a small, static corpus the
  in-process BM25 is fine; for production this becomes a `rag-engineer`
  decision.
- **Fusion:** RRF (Reciprocal Rank Fusion) with k=60 as the common default
  constant from the 2009 paper.
- **Rerank (optional):** Cohere `rerank-v3.5` on the top ~30 fused chunks.
  Toggleable; exercise 02 measures the delta.

```
   query ───┬─▶ BM25 (rank_bm25 over chunks)       ──┐
            │                                         ├─▶ RRF fuse ─▶ top-N ─▶ [optional] Cohere rerank ─▶ final ranked list ─▶ (your last-mile layer)
            └─▶ dense (pgvector cosine on embeds) ──┘
```

## Schema sketch

A pgvector table that is enough to drive the whole module. The shape mirrors
the `RetrievedChunk` contract from chapter 01.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
    id              TEXT PRIMARY KEY,                -- stable citation key
    doc_id          TEXT NOT NULL,
    section         TEXT,
    chunk_index     INTEGER NOT NULL,
    text            TEXT NOT NULL,
    token_count     INTEGER NOT NULL,                -- pre-computed with tiktoken or provider counter
    source_url      TEXT,
    source_title    TEXT,
    source_date     DATE,
    embedding       vector(1536)                      -- dim matches your embedder
);

CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);
```

Choice of index (HNSW vs IVFFLAT), HNSW parameters, vacuum frequency, and the
rebuild policy are `rag-engineer`'s territory; the context engineer just needs
*a* working index. The pgvector README's "Indexing" section is the
authoritative reference.

## A runnable sketch

The code below is illustrative. It is not a full feature; it is the smallest
thing that makes the rest of mod-103 concrete.

```python
# pip install pgvector psycopg openai voyageai cohere rank-bm25
import os
import psycopg
from pgvector.psycopg import register_vector
from rank_bm25 import BM25Okapi
from openai import OpenAI
import cohere

openai = OpenAI()
coh = cohere.Client(os.environ["COHERE_API_KEY"])

DSN = os.environ["PG_DSN"]

def embed_query(q: str) -> list[float]:
    r = openai.embeddings.create(model="text-embedding-3-small", input=q)
    return r.data[0].embedding

def dense_search(conn, q: str, k: int) -> list[tuple[str, float]]:
    emb = embed_query(q)
    with conn.cursor() as cur:
        cur.execute(
            "SELECT id, 1 - (embedding <=> %s) AS score "
            "FROM chunks ORDER BY embedding <=> %s LIMIT %s",
            (emb, emb, k),
        )
        return [(r[0], float(r[1])) for r in cur.fetchall()]

def bm25_search(bm25: BM25Okapi, ids: list[str], q: str, k: int) -> list[tuple[str, float]]:
    scores = bm25.get_scores(q.lower().split())
    ranked = sorted(zip(ids, scores), key=lambda r: r[1], reverse=True)
    return ranked[:k]

def rrf_fuse(
    rankings: list[list[tuple[str, float]]],
    rrf_k: int = 60,
) -> list[tuple[str, float]]:
    scores: dict[str, float] = {}
    for ranking in rankings:
        for rank, (chunk_id, _score) in enumerate(ranking):
            scores[chunk_id] = scores.get(chunk_id, 0.0) + 1.0 / (rrf_k + rank + 1)
    return sorted(scores.items(), key=lambda x: x[1], reverse=True)

def rerank_cohere(q: str, chunk_texts: list[tuple[str, str]], top_n: int) -> list[tuple[str, float]]:
    # chunk_texts is [(id, text), ...]
    docs = [t for _id, t in chunk_texts]
    resp = coh.rerank(
        model="rerank-v3.5",
        query=q,
        documents=docs,
        top_n=top_n,
    )
    out = []
    for r in resp.results:
        out.append((chunk_texts[r.index][0], float(r.relevance_score)))
    return out

def hybrid_retrieve(
    conn,
    bm25: BM25Okapi,
    bm25_ids: list[str],
    q: str,
    *,
    first_stage_k: int = 40,
    use_rerank: bool = True,
    final_k: int = 10,
) -> list[tuple[str, float]]:
    dense = dense_search(conn, q, k=first_stage_k)
    lex = bm25_search(bm25, bm25_ids, q, k=first_stage_k)
    fused = rrf_fuse([dense, lex])[: first_stage_k]
    if not use_rerank:
        return fused[:final_k]
    # Fetch texts for the fused shortlist, then rerank.
    ids = [i for i, _ in fused]
    with conn.cursor() as cur:
        cur.execute("SELECT id, text FROM chunks WHERE id = ANY(%s)", (ids,))
        text_map = {r[0]: r[1] for r in cur.fetchall()}
    chunk_texts = [(i, text_map[i]) for i in ids if i in text_map]
    return rerank_cohere(q, chunk_texts, top_n=final_k)
```

Points worth understanding when you run this:

- **The query embedder must match the chunk embedder.** Different OpenAI /
  Voyage / Cohere models produce vectors in different spaces. Mixing them is a
  silent accuracy bug.
- **BM25 tokenisation is its own decision.** The toy `q.lower().split()` works
  for the English toy corpus in exercise 02; real BM25 setups apply stemming,
  stop-word lists, and language-specific tokenisers. That is `rag-engineer`'s
  work. Call the simplicity out.
- **RRF constant.** The `k=60` default is the paper's recommendation and the
  common field default. Treat it as a tunable from eval, not a magic number.
- **Rerank narrows the shortlist.** You usually fuse to ~40–100 candidates and
  rerank down to ~10–20. Reranking the entire corpus is cost-prohibitive and
  unnecessary.

## What *not* to build in this module

A list of things that look like context-engineer work but are actually
`rag-engineer`'s, and should be linked out:

- A chunker. Fixed-token-window with overlap is fine for the module corpus; if
  your real corpus needs semantic chunking, parent/child chunks, or
  late-chunking, that is an upstream decision.
- An embedding evaluation. If you need to decide between `text-embedding-3-small`
  and `voyage-3-lite` on your real corpus, `rag-engineer` owns that bakeoff
  with proper evaluation methodology.
- Index tuning. HNSW's `m` and `ef_search`, IVFFLAT's `lists` and `probes`,
  partial indexes, and vacuum tuning live with whoever runs the database.
- Retrieval drift dashboards. Monitoring recall@k over time is the retrieval
  side's SRE responsibility.

Mod-103 exercise 02 builds the stack above but *stops at* "I can call it from
Python and get a ranked list back." Depth of each component is explicitly
deferred.

## Where this plugs into your mod-102 assembler

```python
# from mod-102:
#   envelope.models.RetrievedSlot
#   envelope.assemble.assemble_anthropic(ctx: EnvelopeContext) -> dict

def build_envelope_for_query(q: str, ctx_base: EnvelopeContext) -> EnvelopeContext:
    ranked_pairs = hybrid_retrieve(conn, bm25, bm25_ids, q, use_rerank=True, final_k=12)
    chunks = fetch_chunks([cid for cid, _ in ranked_pairs])
    retrieved_slot = LAST_MILE.build(chunks, budget_tokens=4_000)  # ch. 03
    return ctx_base.copy(update={"retrieved": retrieved_slot})
```

Chapter 03 defines `LAST_MILE.build(...)` — the selection policy. Chapters 04
and 05 define how `retrieved_slot` is rendered inside `assemble_anthropic`.
This chapter is the step that comes just before all three.

## Pitfalls that cost you a day

- **Embedding model drift.** Rotating the chunk embedder without re-embedding
  the corpus silently destroys recall. The embedder id is part of your
  provenance (chapter 01 contract).
- **BM25 against unnormalised text.** Case, punctuation, and stop-words
  decide the ranking; inconsistent normalisation between indexing and query
  time is the single most common lexical-retrieval bug.
- **Mixing cosine distance and cosine similarity in SQL.** `embedding <=>
  query` returns distance on pgvector; `1 - distance` is similarity. Returning
  distance where similarity is expected flips your ranking.
- **Reranking without preserving ids.** Rerank APIs return re-indexed results.
  Round-tripping through string indexes loses the `id` the citation scaffold
  needs; always carry the id alongside the text into the reranker call.
- **Fusing already-reranked lists.** RRF across a reranker output and a dense
  output is a smell; usually one or the other is the right final step. If you
  really want both signals, apply rerank to the fusion output, not the other
  way around.

## Summary

- Hybrid retrieval = BM25 + dense + optional rerank, fused by RRF or by the
  reranker itself.
- Context engineer runs this stack at the depth required to drive it from a
  REPL; deep-pipeline decisions defer to `rag-engineer`.
- A working minimal stack is PostgreSQL + pgvector + an OpenAI or Voyage
  embedding model + `rank_bm25` + an optional Cohere rerank pass.
- The embedder must match end to end; the rerank step must preserve ids; the
  BM25 tokeniser must be the same at index and query time.
- The output of this chapter is a `list[RetrievedChunk]` ready to feed the
  last-mile selection policy of chapter 03.

Chapter 03 picks up the ranked list and turns "I have 40 candidates" into "I
have the 12 chunks that go in the window, in this order, with 2,800 tokens
spent."
