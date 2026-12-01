# Resources for mod-103-retrieval-into-context

Primary documentation and specs for the topics covered in mod-103.
Curated reading and tooling links only — no second-hand summaries. Where
the live doc version matters (model ids, dimensions, pricing), the URL
points at the vendor's live page; verify before you ship.

## Framing (industry)

- Anthropic — *Effective context engineering for AI agents.*
  <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
- Anthropic — *Long context prompting tips.* The shape-of-retrieved-content
  guidance referenced in ch. 04.
  <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips>
- OpenAI — *Prompt engineering* guide. "Provide reference text" and "Use
  delimiters clearly" are the ch. 04 companion recommendations.
  <https://platform.openai.com/docs/guides/prompt-engineering>

## Retrieval foundations (ch. 02)

- Robertson & Zaragoza — *The Probabilistic Relevance Framework: BM25
  and Beyond.* The BM25 reference.
  <https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf>
- Karpukhin et al. — *Dense Passage Retrieval for Open-Domain Question
  Answering.* arXiv:2004.04906 (2020).
  <https://arxiv.org/abs/2004.04906>
- Cormack, Clarke, Büttcher — *Reciprocal Rank Fusion outperforms
  Condorcet and Individual Rank Learning Methods* (SIGIR 2009). The RRF
  reference.
  <https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf>
- Nogueira & Cho — *Passage Re-ranking with BERT.* arXiv:1901.04085
  (2019). The cross-encoder-rerank reference.
  <https://arxiv.org/abs/1901.04085>

## Retrieval tooling (ch. 02)

- pgvector — repository.
  <https://github.com/pgvector/pgvector>
- pgvector — Python bindings.
  <https://github.com/pgvector/pgvector-python>
- `rank_bm25` — BM25 variants in Python.
  <https://github.com/dorianbrown/rank_bm25>
- ParadeDB `pg_search` — BM25 inside PostgreSQL via Tantivy.
  <https://github.com/paradedb/pg_search>

## Embedding and rerank providers (ch. 02)

- OpenAI — embeddings guide (`text-embedding-3-*`).
  <https://platform.openai.com/docs/guides/embeddings>
- Voyage AI — docs (embeddings and rerank).
  <https://docs.voyageai.com/>
- Cohere — Rerank API reference.
  <https://docs.cohere.com/docs/rerank-overview>
- Cohere — Embed API reference.
  <https://docs.cohere.com/docs/embeddings>

## Selection policy (ch. 03)

- Carbonell & Goldstein — *The Use of MMR, Diversity-Based Reranking for
  Reordering Documents and Producing Summaries.* SIGIR 1998. The MMR
  reference.
  <https://www.cs.cmu.edu/~jgc/publication/The_Use_MMR_Diversity_Based_LTMIR_1998.pdf>
- Liu et al. — *Lost in the Middle: How Language Models Use Long
  Contexts.* arXiv:2307.03172 (2023). The in-window ordering reference.
  <https://arxiv.org/abs/2307.03172>
- Ravaut et al. — *On Context Utilization in Summarization with Large
  Language Models.* arXiv:2310.10570 (2023).
  <https://arxiv.org/abs/2310.10570>

## Chunk formatting and citation scaffold (ch. 04 and ch. 05)

- Anthropic — Citations (`document` content block, `citations` output).
  <https://docs.anthropic.com/en/docs/build-with-claude/citations>
- Anthropic — Messages API reference.
  <https://docs.anthropic.com/en/api/messages>
- OpenAI — Structured Outputs guide.
  <https://platform.openai.com/docs/guides/structured-outputs>
- Google — Gemini structured output / response schemas.
  <https://ai.google.dev/gemini-api/docs/structured-output>
- LlamaIndex — Response synthesisers (compact, refine, tree_summarize,
  simple_summarize).
  <https://docs.llamaindex.ai/en/stable/module_guides/querying/response_synthesizers/>
- LlamaIndex — `CitationQueryEngine`.
  <https://docs.llamaindex.ai/en/stable/examples/query_engine/citation_query_engine/>

## Evaluation (ch. 03 metrics referenced, deep coverage in mod-108)

- Ragas — evaluation framework.
  <https://docs.ragas.io/en/stable/>
- Ragas — Context precision / recall / faithfulness metric references.
  <https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/>
- Promptfoo — eval harness.
  <https://www.promptfoo.dev/>
- Arize Phoenix — LLM tracing and eval.
  <https://arize.com/docs/phoenix/>

## Related papers

- Lewis et al. — *Retrieval-Augmented Generation for Knowledge-Intensive
  NLP Tasks.* arXiv:2005.11401 (2020). The RAG origin paper.
  <https://arxiv.org/abs/2005.11401>
- Ma et al. — *Zero-Shot Listwise Document Reranking with a Large Language
  Model.* arXiv:2305.02156 (2023). Context for listwise rerank at the
  last mile.
  <https://arxiv.org/abs/2305.02156>
- Khattab et al. — *ColBERT: Efficient and Effective Passage Search via
  Contextualized Late Interaction over BERT.* arXiv:2004.12832 (2020).
  Late-interaction retrieval, referenced for depth beyond mod-103.
  <https://arxiv.org/abs/2004.12832>
- Gao et al. — *Retrieval-Augmented Generation for Large Language Models:
  A Survey.* arXiv:2312.10997 (2023). Useful ladder of techniques for
  linking out to `rag-engineer`.
  <https://arxiv.org/abs/2312.10997>

## Toolchain documentation (shared with mod-102)

- tiktoken.
  <https://github.com/openai/tiktoken>
- Anthropic token counting (Messages API — `count_tokens`).
  <https://docs.anthropic.com/en/api/messages-count-tokens>
- Pydantic (v2).
  <https://docs.pydantic.dev/latest/>
- psycopg (v3).
  <https://www.psycopg.org/psycopg3/>

## Internal references

- `../mod-101-context-engineering-foundations-and-position/` — the
  twelve-slot inventory this module refines for slot 6.
- `../mod-102-context-envelope-anatomy-and-assembly/` — the typed
  assembler this module plugs a retrieval source behind.
- `../mod-104-memory-and-state/` — the next module; picks up slot 7
  with the same contract pattern.
- `../mod-106-prompt-caching-and-context-economics/` — picks up the
  caching layout around slot 6 and the wrapper token overhead measured
  in ch. 04.
- `../mod-107-window-management-and-compression/` — picks up when the
  retrieved slot blows the budget.
- `../mod-108-context-evaluation-and-attribution/` — picks up context
  precision, context recall, and faithfulness-to-context as real evals.
- `../mod-109-context-security-and-governance/` — picks up the
  prompt-injection surface on retrieved content; wrapper-escape
  discipline in ch. 04 is defence-in-depth here.
- `../mod-111-context-observability-and-replay/` — picks up replay
  over `RetrievedSlot.dropped` and the parser from ch. 05.
- `../../CURRICULUM.md` — the role-level coverage map.
- `../../PREREQUISITES.md` — the assumed entry skills, including
  pointer to `rag-engineer-learning` for pipeline depth.
- `../../JOB_REQUIREMENTS.md` — the requirements-to-coverage map.

## External `rag-engineer` track (linked out for depth)

- `rag-engineer-learning` — the peer track at level 30 that owns the
  retrieval pipeline end-to-end (chunker design, embedding selection,
  index tuning, retrieval MLOps, retrieval-quality evaluation as a full
  system).
  <https://github.com/ml-engineering-curriculum/rag-engineer-learning>
