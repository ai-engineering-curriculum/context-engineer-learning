# mod-103-retrieval-into-context: Retrieval Into Context — The Last-Mile Contract

**Estimated effort:** 14 hours

The third module of the Context Engineer track. Picks up slot 6 (retrieved
documents) of the mod-101 twelve-slot envelope and plugs a working
retrieval pipeline behind the typed `RetrievedSlot` field the mod-102
assembler exposes. Draws the ownership line against `rag-engineer` (peer,
level 30); engineers hybrid retrieval at just the depth this role needs;
authors defended selection policies; measures chunk-format behavioural
delta; and ships a citation scaffold the application can parse.

## Learning objectives

- Diagram the retrieval-into-context contract — what this role owns
  (which chunks, in what order, with what formatting, with what citation
  scaffold, with what dedup / diversity constraint) vs. what
  `rag-engineer` (peer, level 30) owns (ingest, chunker, embedder,
  index, retriever, reranker, retrieval MLOps).
- Engineer a hybrid retrieval step (BM25 + dense + optional rerank) at
  just the depth this role needs, using pgvector + OpenAI / Voyage
  embeddings + Cohere Rerank; link out to `rag-engineer` for pipeline
  depth.
- Author context-selection policies — top-k vs. token-budget-greedy vs.
  diversity-aware (MMR) — and defend the choice against an eval set.
- Design the chunk formatting the LLM actually reads — numbered chunks,
  titled chunks, structured XML / JSON wrappers vs. plain text — and
  measure the behavioural delta.
- Design the citation scaffold — inline tags, footnote tags, after-answer
  citation block — the application needs the model to produce, grounded
  in LlamaIndex response-synthesiser patterns.

## Chapters

- [`01-the-retrieval-into-context-contract.md`](01-the-retrieval-into-context-contract.md)
  — the ownership split against `rag-engineer`, the `RetrievedChunk →
  RetrievedSlot` interface, and the three ownership questions.
- [`02-hybrid-retrieval-minimal-stack.md`](02-hybrid-retrieval-minimal-stack.md)
  — BM25 + dense + optional rerank at the depth a context engineer
  needs; pgvector schema; a runnable sketch; what *not* to build here.
- [`03-context-selection-policies.md`](03-context-selection-policies.md)
  — fixed top-k vs. token-budget-greedy vs. MMR; order inside the
  window; dedup and per-source caps; defending the choice against an
  eval set.
- [`04-chunk-formatting-the-model-reads.md`](04-chunk-formatting-the-model-reads.md)
  — plain, numbered, titled, XML, JSON wrappers; what each changes;
  companion system-slot instructions; measuring the behavioural delta.
- [`05-citation-scaffold-design.md`](05-citation-scaffold-design.md)
  — inline tags, footnote tags, after-answer structured block; LlamaIndex
  response-synthesiser patterns; the parser contract; evaluating a
  scaffold on emission rate and precision.
- [`06-what-this-module-ships.md`](06-what-this-module-ships.md)
  — the five concrete deliverables and the quality bar they must clear.

## Exercises

- [`exercise-01`](exercises/exercise-01-retrieval-to-context-contract-with-rag-engineer.md)
  — write the retrieval-into-context contract for one real feature
  against your `rag-engineer` peer, with the typed `RetrievedChunk →
  RetrievedSlot` interface in code.
- [`exercise-02`](exercises/exercise-02-hybrid-retrieval-into-context-minimal-stack.md)
  — build the minimal hybrid stack (pgvector + BM25 + optional Cohere
  rerank) behind the `Retriever` protocol from exercise 01.
- [`exercise-03`](exercises/exercise-03-context-selection-policy-ablation.md)
  — implement top-k, token-budget-greedy, and MMR; run a
  frozen-retriever ablation on your eval set; write the decision note.
- [`exercise-04`](exercises/exercise-04-chunk-formatting-behavioural-delta-measurement.md)
  — measure the behavioural delta across five wrapper formats with
  everything else frozen; ship the wrapper plus its companion system-slot
  instruction.
- [`exercise-05`](exercises/exercise-05-citation-scaffold-design-and-eval.md)
  — pick a scaffold (inline, footnote, after-answer block); ship the
  scaffold, the parser, and the eval on emission rate, precision, and
  recall.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent content
  cycles.
- `quizzes/` — knowledge checks land here on subsequent content
  cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — BM25 / dense /
RRF / rerank papers, pgvector and provider docs, LlamaIndex
response-synthesiser references, and the Anthropic / OpenAI / Google
chunk-formatting and citation surfaces.

## Next

Mod-104 ([`../mod-104-memory-and-state`](../mod-104-memory-and-state))
picks up slot 7 (memory) using the same contract pattern this module
established for slot 6. Mod-106 picks up the caching layout around slot
6 and reads the token-overhead numbers from exercise 04. Mod-108 picks
up context precision, context recall, and faithfulness-to-context as
real evaluations. Mod-109 picks up the prompt-injection surface on
retrieved content. Mod-111 picks up replayable observability over
`RetrievedSlot.dropped` and the citation parser from exercise 05.
