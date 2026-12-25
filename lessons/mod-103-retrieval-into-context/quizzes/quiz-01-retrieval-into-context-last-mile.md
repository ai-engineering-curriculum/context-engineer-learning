# quiz-01: Retrieval Into Context — The Last-Mile Contract

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-103. The questions test whether you can *use* the
ownership contract, the hybrid-retrieval minimal stack, the
selection policies, the chunk-format wrappers, and the
citation scaffold — not whether you can recall exact wording.

## Prerequisites

- All six chapters read at least once:
  - `01-the-retrieval-into-context-contract.md`
  - `02-hybrid-retrieval-minimal-stack.md`
  - `03-context-selection-policies.md`
  - `04-chunk-formatting-the-model-reads.md`
  - `05-citation-scaffold-design.md`
  - `06-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 10 / 12; if you
miss a question, re-read the chapter named in the explanation
before moving on. The answer key at the bottom cites the chapter
each answer comes from.

## Questions

### 1. In design review, your `rag-engineer` peer proposes swapping the reranker model from Cohere `rerank-v3.5` to Voyage `rerank-2`. Under the chapter 01 contract, who owns this decision?

- A. Context engineer alone — any model that changes slot 6 bytes is theirs.
- B. `rag-engineer` alone — the reranker is a retrieval-pipeline concern.
- C. Shared — the *existence* of a rerank step is the context engineer's call because it is a context-quality lever, but the choice of *which* rerank model is the `rag-engineer`'s.
- D. The `ai-eval-engineer`, because only an eval can decide between the two.

### 2. A proposed change swaps the chunker from a 300-token fixed window to a semantic chunker. It changes the ranked list the retriever produces *and* it changes which chunks the model ends up seeing (because the retriever now returns longer chunks and the token-budget policy fits fewer of them). Under the three ownership questions in ch. 01, this is:

- A. Pure `rag-engineer` work — the chunker is theirs.
- B. Pure context engineer work — it changes what the model sees.
- C. A **shared** decision that must have a design note co-authored by both roles, because it answers "yes" to both "does it change the ranked list?" and "does it change which chunks the model sees?"
- D. Not a decision anyone has to document — the eval set will catch any regression.

### 3. Ch. 02's table of retrieval modes contrasts BM25 and dense embedding. For which of the following queries is **BM25 likely to beat a single dense embedder outright**?

- A. "What did we change about checkout last quarter?"
- B. "find the ticket for `CKT-1183`"
- C. "how do customers feel about the new onboarding flow?"
- D. "summarise the policy for travel reimbursements"

### 4. Ch. 02's pitfalls call out a specific SQL-level bug with pgvector. Which of the following is the bug?

- A. Using HNSW with `vector_cosine_ops` when the index should be `vector_l2_ops`.
- B. Writing `SELECT ... ORDER BY embedding <=> query` and treating the result as a **similarity** score, when `<=>` returns **distance** — the ranking is inverted.
- C. Forgetting to `CREATE EXTENSION IF NOT EXISTS vector` in a migration.
- D. Using 1536-dimensional vectors with `text-embedding-3-small`.

### 5. You are implementing MMR (chapter 03) and your `lam` (lambda) is set to `1.0`. What behaviour does this reduce to, and why?

- A. Pure novelty — the policy picks chunks maximally different from those already selected, ignoring the query.
- B. Pure relevance — the diversity penalty is zeroed out, so MMR degenerates into top-k over the relevance score.
- C. An error — `lam=1.0` is out of the valid `[0, 1]` interval.
- D. Random selection, because the two score terms cancel.

### 6. The team argues that MMR should be adopted as the default selection policy "because it's more sophisticated than top-k." Ch. 03 rejects this argument. Which reason does the chapter actually give for keeping top-k as the mandatory baseline?

- A. Top-k runs faster at retrieval time.
- B. MMR cannot be combined with a token budget.
- C. Every subsequent policy has to be justified by a measurable win over top-k on the eval set; without the baseline, you have added complexity but cannot prove it bought quality.
- D. MMR requires a cross-encoder reranker to work.

### 7. Ch. 03 warns against writing "select the most relevant chunks" in the system prompt and letting the model infer the selection policy. Why?

- A. The system prompt is cached, so the instruction would be stale.
- B. The selection policy is a decision you own and must encode in code (so you can log `dropped`, version the policy, and feed observability) — the model should see the *result*, not the *rule*.
- C. Models refuse instructions containing the word "select."
- D. Prompt wording cannot be evaluated.

### 8. Chapter 04 recommends XML wrappers as the default on frontier models. Which of the following behavioural effects does the chapter attribute to structured wrappers (as opposed to plain concatenation)?

- A. They reduce model latency because fewer tokens need to be decoded.
- B. They increase faithfulness-to-context, make per-chunk citation easier, help the model name conflicts when metadata disagrees, and make it clearer that inner content is *data* rather than *instructions*.
- C. They allow the retriever to skip the reranker step.
- D. They are required by Anthropic's Messages API — plain-text chunks are rejected.

### 9. Ch. 04's reference formatter HTML-escapes chunk text before interpolating it inside `<content>` and `<title>`. What specific class of bug does this prevent?

- A. UTF-8 encoding errors on the HTTP wire.
- B. A retrieved chunk that contains `<` or `>` (or `&`) breaking the XML wrapper, confusing the model about where one chunk ends and the next begins — and, as a defence-in-depth measure, blunting the simplest forms of stored prompt-injection via tag confusion.
- C. Markdown rendering issues in a downstream UI.
- D. Pydantic rejecting the slot payload during validation.

### 10. You ship a citation scaffold that scores emission rate 0.95 and citation precision 0.4 on your eval set. Chapter 05 gives a specific verdict on this situation. What is it?

- A. Ship it — a 0.95 emission rate is best-in-class and will delight users.
- B. Ship it provisionally and let users self-correct the citations.
- C. **Worse** than a scaffold that scores emission 0.6 and precision 0.9, because 0.4 precision teaches users to trust wrong citations; precision is the first-class metric.
- D. Acceptable if citation recall is above 0.8.

### 11. Ch. 05's parser for inline citations deliberately **raises** when the model emits an index the wrapper did not render (for example, `[7]` when only `[1]`–`[5]` were in `<documents>`). Why not silently drop the unknown citation?

- A. Because provider SDKs charge extra per unparsed citation.
- B. Because the model occasionally invents indexes that were not in the rendered wrapper, and silently dropping them would mask a hallucinated-citation failure mode the application needs to surface (and later feed into mod-108's citation-precision eval and mod-111's replay).
- C. Because a `ValueError` is required by LlamaIndex's `CitationQueryEngine` contract.
- D. Because dropping a citation would require re-numbering the remaining ones.

### 12. Ch. 06 names five concrete deliverables mod-103 ships. Which of the following is **not** one of them (and is explicitly on the "not shipped by this module" list)?

- A. A retrieval-into-context contract note resolving the chapter 01 ownership table for one real feature.
- B. A runnable hybrid retrieval minimal stack (pgvector + BM25 + optional Cohere Rerank).
- C. A selection-policy ablation comparing top-k, token-budget-greedy, and MMR on your eval set.
- D. A production retrieval-drift dashboard monitoring recall@k over time.

## Answer key

1. **C.** Ch. 01's ownership table calls the rerank cell "shared — context engineer picks *whether* to rerank at the last mile; `rag-engineer` picks the model." The same chapter restates it in prose: the *existence* of a rerank step is a context-quality lever; the *model* is a retrieval-engineering decision.

2. **C.** Ch. 01's three ownership questions name this case directly: "If a decision answers 'yes' to both (1) and (2) — e.g., a reranker change that also reshapes token counts — it is a *shared* decision that must have a design note co-authored by both roles. Do not merge such changes silently." A chunker rework that reshapes the ranked list *and* the token-greedy policy's output is the same pattern.

3. **B.** Ch. 02's modes table lists BM25 as good at "Rare tokens, codes, SKUs, names, exact-phrase queries" and dense retrieval as *bad* at "rare tokens that didn't survive subword tokenisation; exact-match queries where lexical would be precise." `CKT-1183` is exactly that case; A, C, and D are paraphrase-heavy queries that favour dense retrieval.

4. **B.** Ch. 02's pitfalls name this verbatim: "Mixing cosine distance and cosine similarity in SQL. `embedding <=> query` returns distance on pgvector; `1 - distance` is similarity. Returning distance where similarity is expected flips your ranking." A, C, and D are either not bugs the chapter calls out or are correct configuration.

5. **B.** Ch. 03 spells it out: "`λ = 1` is pure relevance (and reduces to top-k over the relevance score); `λ = 0` is pure novelty against the selected set." The lambda interval is valid at both endpoints; `1.0` is not an error.

6. **C.** Ch. 03 states this explicitly for top-k: "Why build it even when you know you need something better: it is the baseline every other policy's eval is scored against. If your fancier policy doesn't beat top-k by a measurable margin on your eval set, you have added complexity and not quality — a bad trade." The same chapter's MMR section echoes: "Always eval MMR against token-budget-greedy; don't adopt it because it's clever."

7. **B.** Ch. 03's "Policy as code, not prompt" section is explicit: "The policy decision is yours; the model should see the result, not the rule. Encode the policy in a Python function that your mod-102 assembler calls; name it; version it; log the `dropped` list for the observability layer in mod-111." The `dropped` list (ch. 01 contract, ch. 03 pitfalls) is the specific reason the rule cannot live in prompt wording.

8. **B.** Ch. 04's "What the format actually changes" table names four behavioural effects of structured wrappers: scope anchoring (faithfulness up), citation accuracy (per-chunk labels make citation easier), conflict handling (metadata-rich wrappers nudge the model to name the conflict), and injection resistance (explicit wrappers make it clearer that inner content is *data*, not *instructions*). A and D are not claims the chapter makes; C conflates layers.

9. **B.** Ch. 04's reference-formatter properties call out HTML-escape inside XML as a two-for-one: "A retrieved chunk that contains `<`, `>`, or `&` must not break the wrapper. Escape it; mod-109 will treat this as defence-in-depth against stored prompt-injection." The pitfalls on the same chapter also warn against triple-backtick-in-markdown for the related "chunk content breaks the wrapper" failure mode.

10. **C.** Ch. 05 is explicit: "A scaffold that scores 0.95 emission but 0.4 precision is worse than one that scores 0.6 emission and 0.9 precision — the first one teaches users to trust wrong citations, which is strictly worse than missing citations. Treat precision as the first-class metric."

11. **B.** Ch. 05's parser properties state this directly: "**Reject unknown indexes.** The model occasionally invents a citation index that was not in the rendered wrapper. Raise, don't ignore." Ch. 06's quality bar echoes it — deliverable 5's parser "raises on invalid citation indexes rather than silently dropping them; the invariant is tested." The downstream use is mod-108's citation-precision eval and mod-111's replayable observability.

12. **D.** Ch. 06's "Not shipped by this module (and why)" lists retrieval drift dashboards (monitoring recall@k over time) as `rag-engineer`'s SRE responsibility, not mod-103's. A, B, and C are three of the five named deliverables (the other two are the chunk-format behavioural delta and the citation scaffold + parser).
