# exercise-02: Hybrid Retrieval Into Context — Minimal Stack

**Estimated effort:** 4 hours

## Objective

Build the minimal hybrid retrieval stack sketched in chapter 02: PostgreSQL +
pgvector + an embedding model (OpenAI or Voyage) + BM25 + optional Cohere
Rerank. Wire it behind the `Retriever` protocol from exercise 01 so later
exercises can plug it into your mod-102 assembler.

This exercise is not a RAG-engineer bakeoff. The goal is "I can run a query
and get a ranked `list[RetrievedChunk]` back" — scoped exactly to what the
last mile needs.

## Prerequisites

- Chapter `02-hybrid-retrieval-minimal-stack.md` read end-to-end.
- Exercise 01 complete — you need `retrieval/types.py` and the ownership
  contract.
- A local PostgreSQL 15+ with the `vector` extension available (Docker
  image `pgvector/pgvector:pg16` or equivalent works).
- An API key for at least one of OpenAI, Voyage AI, or Cohere (for
  embeddings). A Cohere key additionally if you plan to run rerank.
- The mod-101 toolchain installed (`psycopg[binary]`, `pgvector`, provider
  SDKs, `rank-bm25`, `tiktoken`).

## What to produce

A small Python package added to your sandbox repo. A suggested shape:

```
retrieval/
  types.py                   # (from exercise 01)
  conftest.py                # (from exercise 01)
  corpus/
    README.md                # what the corpus is, where it came from, license
    chunks.jsonl             # the committed small corpus
  ingest.py                  # one-shot: chunks.jsonl -> embedded rows in pgvector
  hybrid.py                  # dense_search, bm25_search, rrf_fuse, rerank
  retriever.py               # HybridRetriever implementing the Retriever protocol
tests/
  test_retriever_shape.py    # smoke tests
  test_retriever_rank.py     # ranking-sanity tests with a toy query set
scripts/
  demo.py                    # CLI: python -m scripts.demo "query here"
```

### Corpus

A small, licence-safe, **committed** corpus. Options:

- 50–200 chunks from a public technical doc (pgvector README, pytest docs,
  Jinja docs, Pydantic docs, FastAPI docs, LlamaIndex docs). Pick one.
- A permissively-licensed Wikipedia extract on a well-scoped topic.
- Public release notes or changelogs from an OSS project.

Pre-chunk to 150–300 tokens with ~20 token overlap. Store each chunk as a
JSONL row:

```json
{"id": "pgvector-readme-p12", "doc_id": "pgvector-readme", "section": "Indexing",
 "chunk_index": 12, "text": "...", "source_url": "https://...", "source_title": "pgvector README",
 "source_date": "2025-06-11"}
```

Chunking depth is `rag-engineer`'s territory — do the simplest thing that
works and move on.

### `ingest.py`

A one-shot script: read `chunks.jsonl`, compute embeddings in batches
against your chosen embedder, write `(id, doc_id, …, embedding)` rows to the
`chunks` table defined in chapter 02. Must be idempotent (re-running on the
same corpus does not duplicate rows).

### `hybrid.py`

The four functions from chapter 02: `dense_search`, `bm25_search`, `rrf_fuse`,
and `rerank_cohere`. Each should be pure (no hidden global state); each
should be unit-testable with a fake embedder/reranker.

### `retriever.py`

A `HybridRetriever` class implementing the `Retriever` protocol from exercise
01. Constructor takes a DB connection, a BM25 index (the `rank_bm25` instance
+ the parallel id list), an embedder, and an optional reranker. `search(q,
k=40)` fuses dense + BM25, optionally reranks the top shortlist, and returns
`list[RetrievedChunk]` with populated `score`, `source`, and `token_count`.

### `tests/`

- `test_retriever_shape.py` — smoke tests: `search` returns a non-empty
  list; every `RetrievedChunk` has a non-empty `id`, `text`, and
  populated `source`. Run against the committed corpus.
- `test_retriever_rank.py` — a small fixture of three query→expected-id
  pairs that your corpus should get right. (E.g., for the pgvector-README
  corpus, "how do I create an HNSW index" should return a chunk whose
  text mentions HNSW in the top 3.)

### `scripts/demo.py`

A tiny CLI so you can `python -m scripts.demo "how do I create an HNSW index"`
and see the top five results printed with id, score, title, and the first
120 chars of text. Not production; design-review-friendly.

## Starter guidance

- **Start from the stub retriever** (exercise 01's `conftest.py`). Write the
  tests against the stub *first*; then the real retriever has to match
  the same protocol.
- **Pin your embedding model and dimensions.** `text-embedding-3-small` is
  1536 dims; Voyage `voyage-3-lite` is 512; sizes are checked at the
  pgvector `vector(N)` type. Changing models is re-ingestion, not config.
- **Batch embedding requests.** 100 chunks per request is a reasonable
  batch size for OpenAI; Voyage and Cohere have their own limits — check
  the vendor docs.
- **Normalise BM25 tokenisation.** Lowercase, strip punctuation, split on
  whitespace is fine for an English toy corpus. Document the choice in the
  corpus README and accept that `rag-engineer` would do more.
- **Pre-compute `token_count`.** Call `tiktoken.encoding_for_model(...)`
  during ingest and store the count. Mod-103 chapter 03 needs it; do not
  defer.
- **Carry ids through rerank.** Cohere rerank returns `index` into the
  input docs list; map back to your `chunk_id` immediately, do not pass
  bare indexes around.
- **Make it debuggable.** `scripts/demo.py` printing a readable table is
  worth more than a slightly faster retriever.

## Acceptance criteria

- `pip install -e .` (or your project's equivalent) succeeds on a fresh
  clone of the repo.
- `python -m retrieval.ingest` populates the `chunks` table from
  `chunks.jsonl` without error, and re-running does not duplicate rows.
- `pytest tests/` runs green against the committed corpus with the ranking
  fixture of at least three query→expected-top-3 pairs.
- `HybridRetriever` implements the `Retriever` protocol: `search(q, k)`
  returns `list[RetrievedChunk]` and every field on every chunk is
  populated (no `None` on required fields; `source_date` may be `None` if
  genuinely unknown and that is called out in the fixture).
- The rerank step is toggleable via a constructor flag or a second method
  (`search_with_rerank`); exercise 03 needs to compare the two.
- The corpus README documents origin, licence, chunking parameters, and
  embedder.
- `scripts/demo.py` prints the top-5 for an arbitrary query with id,
  score, title, and a text snippet.

## Stretch goals

- Replace `rank_bm25` with `pg_search` / ParadeDB (BM25 inside PostgreSQL)
  and measure the latency delta.
- Add a second embedding model (OpenAI *and* Voyage) behind a strategy
  switch. Keep the index tables separate (`chunks_oai`, `chunks_voy`);
  running both re-ingests and doing a three-way comparison (dense-oai vs
  dense-voy vs hybrid) is a good preview of exercise 03.
- Swap RRF for a weighted linear combination (`alpha * dense + (1-alpha) *
  lexical`) and run the same ranking fixtures. Which does better on your
  corpus? Note: this is a retrieval-side change — treat it as the
  "shared decision" cell of the exercise-01 contract and note the trade-off.
- Add a managed reranker from a second vendor (Voyage `rerank-2`) and a
  flag to switch between them. Observe latency and top-N agreement on 20
  shared queries.
- Instrument `HybridRetriever.search` with OpenTelemetry trace spans
  (dense step, lexical step, fuse step, rerank step) — this is a preview of
  mod-111 observability.
