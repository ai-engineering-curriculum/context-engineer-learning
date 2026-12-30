# quiz-01: Window Management, Long Context, and Compression

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-107. The questions test whether you can *use* the empirical
floor from Liu et al. / RULER / LongBench, the sliding-window +
summarisation-ladder primitives, the map-reduce vs. refine
decision, the LLMLingua API contract and cache-boundary rule,
the three provider long-context layouts, the many-shot ICL
vs. fine-tune routing, and the module's quality bar — not
whether you can recall exact wording.

## Prerequisites

- All seven chapters read at least once:
  - `01-lost-in-the-middle-and-long-context-benchmarks.md`
  - `02-sliding-windows-and-summarisation-ladders.md`
  - `03-map-reduce-over-long-documents.md`
  - `04-llmlingua-prompt-compression.md`
  - `05-provider-long-context-layouts.md`
  - `06-many-shot-icl-vs-fine-tuning.md`
  - `07-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 10 / 12; if
you miss a question, re-read the chapter named in the
explanation before moving on. The answer key at the bottom cites
the chapter each answer comes from.

## Questions

### 1. A design review proposes shipping a 30-chunk RAG pipeline that concatenates retrieval output by relevance score (rank 1 at the top, rank 30 at the bottom) and sends the question at the top of the user turn. The chosen model advertises a 128k window and the whole envelope fits comfortably. Chapter 01's Liu et al. finding predicts a specific failure mode this layout will exhibit. Which is it?

- A. Zero hit-rate on the cache, because 30 chunks are too many to cache.
- B. The gold chunks at rank 8–20 land in the **U-shaped dead zone** of the context — the middle 20–60 % of the window — where accuracy sags whether or not the content "fits." The fix is to re-rank by position (top result at the very bottom, near the query; next few at the top), truncate to top-k, or push the rest through a chapter-03 map-reduce. The envelope fitting is not the same as the content being read evenly.
- C. The context length exceeds the advertised 128k, so the call will reject. The fix is to upgrade to a 1M-token model.
- D. The retrieval scores must be normalised; otherwise the model cannot compare chunks.

### 2. A teammate shipping a workload against a model advertised at 1M tokens cites "our model holds 1M, so we can paste the whole codebase." You have read chapter 01 and its RULER reference. Which of the following is the correct push-back and the recommended next step?

- A. Approve as-is — if the advertised length holds the bytes, the model will read them.
- B. Reject — RULER reports model scores only at single-NIAH, so no 1M claim is ever valid.
- C. **Effective length is usually a fraction of advertised length, and it is task-shape dependent.** Run RULER (or an in-house equivalent) at 128k / 256k / 512k on *the two or three task shapes that most resemble the workload* (e.g., multi-key NIAH and variable-tracking for a code workload, not single-NIAH) and record the longest length at which the model still passes threshold. That length — not the advertised 1M — is what any downstream chapter-02 / 03 / 04 design must cap steps at.
- D. Reject outright and rebuild on a short-context model; long context is always a mistake.

### 3. A RAG pipeline design cites "the model scored 92 % on single-needle NIAH at 128k" as the quality justification for pasting 30 retrieved multi-hop chunks into a 128k envelope. Chapter 01 names a specific disqualifier here. Which is it?

- A. 92 % is below the RULER pass threshold (usually ≥ 85 %), so the citation is noise.
- B. Needle-in-a-haystack scores are capped at 90 %; 92 % is impossible.
- C. **Task shape must match workload shape.** Single-needle NIAH says nothing about a multi-hop RAG workload — the same model that aces single-needle retrieval can collapse on multi-value or variable-tracking at the same length. Chapter 01 requires that benchmark citations in a design review name the RULER / LongBench *task*, not just the model and length, and that the chosen task resembles the workload. Multi-doc QA on LongBench or multi-value / VT on RULER are the right citations for this pipeline.
- D. 128k is above the attention budget of every model; use 64k instead.

### 4. You are classifying a session's turns into chapter-02 ladder tiers. Which of the following items most clearly belongs in **tier 1 (cold summary)** rather than tier 2 (warm) or tier 3 (hot window)?

- A. The last `strace` output the user pasted three turns ago and is still referencing.
- B. The in-flight hypothesis the assistant proposed on the previous turn.
- C. **The user's original ask and the explicit scope constraints agreed in the first few turns** ("Python 3.12 only; no production restarts; must not change the Kafka topic schema"). Chapter 02's keep-policy for tier 1 names these explicitly: user's original ask, agreed constraints, named entities, decisions made, deadlines — the facts that break the session if lost. The last-few-turn specifics belong in tier 2 / 3.
- D. The timestamp of the current user turn.

### 5. A ladder has drifted: the model has started asking for clarification on a service name that was unambiguous for the first fifty turns, and the cold summary now says "the service" where it used to say "the payment service". Chapter 02 names this failure mode and prescribes a specific primitive. Which pair is correct?

- A. "Ladder leak into the stable prefix." Fix: move the cold tier below tool definitions.
- B. **"Drift in named entities."** The incremental cold-tier rewrites have collapsed named entities into pronouns and then into generic nouns. Fix: run **primitive 3 — recursive summarisation** against a richer input (current cold + current warm + first few hot turns) with an explicit "resolve pronouns to named entities; flag unresolved references" instruction. Chapter 02 names this as the pronoun-resolution reset the recursive rewrite exists to perform.
- C. "Over-summarising recent turns." Fix: enlarge the hot window.
- D. "The cold summary grows." Fix: tighten the keep-policy on the warm tier.

### 6. You are placing the ladder in the envelope, top-to-bottom. Chapter 02 gives an explicit layout. Which of the following orderings matches it?

- A. Current user turn → hot turns → retrieval → cold summary → system preamble.
- B. System preamble → hot turns → warm summary → cold summary → retrieval → current user turn.
- C. System preamble → retrieval → cold summary → warm summary → hot turns → current user turn.
- D. **System preamble → cold summary → warm summary → tool definitions → retrieved corpus → hot turns (sliding window) → current user turn.** The load-bearing session memory (cold / warm) sits above tool definitions and retrieval so freshly-retrieved documents do not shadow user-established constraints, and the sliding window sits immediately above the current user turn — that end-of-context slot is the high-attention zone from chapter 01.

### 7. A workload needs a one-page summary of a 300-page policy document. Chunks are independent — no chunk depends on earlier chunks to be interpreted. The reduce step's concatenated map outputs will not fit the model's effective length in a single pass. Chapter 03 has a canonical pipeline for exactly this shape. Which is it?

- A. **Pipeline B — parallel `map` → `tree-reduce`.** Each chunk's map call runs in parallel, independent of the others; the reduce step pairs mapped outputs (and pairs of pairs, etc.) until a single pass fits inside the model's *effective* context, not its advertised context. Cost ≈ O(N) map + O(N) reduce calls; latency ≈ O(log N) once the map step is parallelised.
- B. Pipeline C — refine. Walk the chunks in order, carrying a running answer.
- C. Retrieval. Chunk the document, embed, retrieve the top three chunks, summarise those.
- D. Window-stuff. Paste the whole document at the advertised 1M window of whichever model is cheapest.

### 8. A chapter-03 pipeline extracts every clause that references data retention from a 400-page contract. After the map step emits a list of candidate clauses per chunk, the designer writes: "reduce = feed every candidate list to the model with 'merge these, dedup, and sort by page.'" Chapter 03 argues against this for exactly this task shape. What is the right call?

- A. Keep the model reducer but switch to tree-reduce.
- B. Run the reduce step at a higher temperature so it can be creative about merging.
- C. **Run the reduce in code, not with a model.** When reduce is a mechanical dedup + merge + sort (not a judgement task), a plain Python reducer is cheaper, deterministic, and higher-quality than a prompted reducer. Chapter 03's extract-clauses reference implementation makes this call explicit: "A plain Python dedup/merge handles this shape better than a reducer prompt would; the model is only good at reduce when reduce is a judgement task."
- D. Delete the reduce step; the map outputs are the answer.

### 9. A team installs LLMLingua for the first time and passes its *entire* prompt — system preamble, retrieval block, tool definitions, output schema, and the user question — as the `context` argument, with `rate=0.5`. First result: the model returns malformed JSON and sometimes answers a different question than the user asked. Chapter 04 names the specific contract violation here. Which is it?

- A. `rate=0.5` is too aggressive; drop to `rate=0.9` and the problem goes away.
- B. The compressor's small LM uses a different tokenizer than the target model; swap in LLMLingua-2.
- C. **Only `context` is pruned at the token level; `instruction` and `question` are preserved.** The compressor's API contract separates these on purpose — tool / output schemas and the user's question are protocol-bearing or answer-bearing and must not be pruned. The fix is to move the schema and instructions into `instruction`, the user question into `question`, and keep only the retrieved corpus (and possibly a long user document) in `context`.
- D. LLMLingua does not support JSON output; disable it for structured-output workloads.

### 10. You are deciding where to run LLMLingua in a workload that already has a healthy mod-106 cache hit-rate on a stable system preamble, tool definitions, and a stable per-tenant few-shot bank. The volatile portion of the envelope is the retrieved corpus and the current user turn. Chapter 04 gives a strong default and a rare exception. Which pairing is correct?

- A. Compress *everything*, including the system preamble, to maximise savings.
- B. **Default: compress *below* the mod-106 cache boundary** — only on the volatile retrieved corpus (and possibly a long user-provided document). The stable prefix stays byte-identical, so the hit-rate (and the already-earned write premium) is preserved. **Rare exception:** compression above the boundary pays back only when the compressed artefact is *deterministic* given a stable source — same bytes every time, smaller — so the compressed artefact itself becomes the cacheable prefix. Otherwise, compression above the boundary invalidates the prefix on every call and cost goes *up*.
- C. Compress above the boundary always; the cache does not know about compression.
- D. Compress the hot turns of the sliding window first; those are the highest-volume block.

### 11. You are deploying a workload against Anthropic Claude where a user-provided set of documents is the long content and the user asks questions about it. Chapter 05 names an explicit three-slot layout. Which arrangement matches it?

- A. Put the user's question first in the user turn, then the documents below; mark everything with `cache_control`.
- B. **`system` carries stable instructions and output format; the user turn carries `<documents>` (one `<document>` per retrieved item, with `<source>` and `<document_content>` sub-tags) followed by `<question>`; `cache_control` breakpoints sit at the end of each *stable* block (system; documents, if shared across calls). Tags are load-bearing: Anthropic's models are trained to recognise semantic boundaries at `<document>`, `<document_content>`, and `<question>`.** The question goes at the *end* of the user turn — the high-attention zone from chapter 01.
- C. Put the long content in the `system` block so it is always cached.
- D. Put each document in a separate `user` turn, interleaved with assistant turns, to force the model to read each one.

### 12. A workload against Gemini creates a fresh `cachedContents` resource on every incoming request, each with the long document as `contents` and a short TTL. The team is surprised that the per-call cost is strictly higher than not caching at all. Chapter 05 names this as the Gemini headline anti-pattern. Which statement correctly diagnoses *and* fixes it?

- A. The TTL is too long. Shorten the TTL to under one minute and the storage line disappears.
- B. **The `cachedContents` create cost dominates when the cache is only hit once;** the read discount never pays back the create cost (and the per-token-per-hour storage accrual) within a single-call lifetime. Chapter 05's fix: create long-TTL caches *ahead of time* and update (or share) rather than recreate per-call; size the TTL and shape to the workload (one-user / one-question → short TTL or no cache; corpus-wide / many-tenant → long TTL and invest in the create cost). Mod-106 chapter 03's budget-sheet is the decision aid.
- C. Gemini charges full input price regardless of `cachedContents`; stop using it.
- D. Mixing the question into the per-call `contents` invalidates the cache; put the question into `cachedContents` instead.

### 13. Your workload is a structured-extraction task over a schema with ~40 entity classes, a long-tailed label distribution, and an example bank that product authors are correcting weekly. A peer suggests fine-tuning a model on the current example bank. Chapter 06 routes this decision explicitly. Which of the following captures the chapter's recommendation most completely?

- A. Fine-tune immediately — classification over many classes is the paradigmatic fine-tune workload.
- B. Ship many-shot ICL and never consider fine-tuning again — Agarwal et al. 2024 showed ICL always wins.
- C. **Default toward many-shot ICL for this workload shape** — wide output space, long-tailed examples, and an example bank that churns weekly (so a fine-tune would have to be re-run weekly and its calendar cost dominates). Measure the **ICL curve** at `K = 5, 20, 50, 100, 500, …` on a held-out eval. **Still scope the fine-tune** with the `fine-tuning-engineer` peer (level 30, paired track) as a point estimate and co-author a short routed decision memo to product with the ICL curve, fine-tune point estimate, and cost-at-scale model on the table. Chapter 06 is explicit: the context engineer must not silently pre-empt the fine-tune decision by shipping many-shot alone.
- D. Pick ICL vs. fine-tune by flipping a coin; chapter 06 does not take a position.

### 14. A peer is reviewing your mod-107 delivery against the chapter-07 quality bar. Deliverable 4 (LLMLingua ablation) is accompanied by an impressive-looking "compressed 8.2×" headline with no pass-rate on a workload-shape probe, and the chosen compression ratio is pinned nowhere. The peer withholds sign-off and cites two specific bar items. Which pair is the peer correctly invoking?

- A. "Readable by a peer" and "Routed, not centralised."
- B. **"Measured, not asserted" and "CI-wired where it reduces drift."** Chapter 07's quality bar names both: *measured* means no claim of "compressed 10×" or "quality held" without a table and a task-matched probe (compression ratio alone is useless), and *CI-wired* names deliverable 4's compression-ratio threshold as a value a CI drift-check can guard. An 8.2× headline with no quality probe and no pinned threshold fails both bars.
- C. "Four-rule-compliant" and "Co-signed."
- D. "Effective-length-aware" and "Audit-dated."

## Answer key

1. **B.** Ch. 01's "U-shaped curve" section and the worked 30-doc RAG example name this exact failure. The dead zone is the middle 20–60 % of the context, and the design response is explicit: "put the top result at the very bottom (nearest the query) and the next few at the top, or truncate to top-5 and let chapter 03's map-reduce handle the rest." Fitting the envelope is a capacity claim, not a quality claim.

2. **C.** Ch. 01's RULER section is explicit: "Effective length is usually a fraction of claimed length" and "task shape matters more than length alone." The chapter's three-step runbook for context engineers is (a) pick the three RULER tasks that most resemble the workload — "single-NIAH is almost never the right one on its own"; (b) run at the target length *and* 50 % / 25 % to see cliff vs. slope; (c) record the shortest length at which the model falls below threshold as the budget chapters 02–04 must cap steps at.

3. **C.** Ch. 01's practical-reading section 3 ("Benchmark-task-shape should resemble workload-task-shape") names this directly: "When citing a long-context benchmark number in a design review, cite the RULER / LongBench *task*, not just the model." The LongBench-axes table pairs multi-doc QA (HotpotQA, 2WikiMultihopQA, MuSiQue) with multi-doc RAG workloads; synthetic retrieval / multi-value NIAH is the right RULER citation for a multi-hop RAG shape.

4. **C.** Ch. 02's per-tier keep/drop table names tier 1 (cold) as: "User's original ask. Agreed constraints. Named entities (names, IDs, paths, model ids). Decisions made. Deadlines." The last-tool-output and in-flight hypothesis belong in tier 2 (warm) / tier 3 (hot window); the current turn's timestamp is not session state at all.

5. **B.** Ch. 02's common-failure-modes list names "Drift in named entities" (failure mode 2) with exactly this signal — "the cold summary refers to 'the service', the hot window refers to the explicit name. The model is forced to reconcile the two" — and the fix: "recursive rewrite with 'resolve pronouns' instruction." The recursive-summarisation primitive is specifically designed to force pronoun → named-entity collapse against a richer input and to flag unresolved references.

6. **D.** Ch. 02's envelope-layout diagram shows exactly this ordering top-to-bottom: tier 0 (system preamble) → tier 1 (cold) → tier 2 (warm) → tool definitions → retrieved corpus → tier 3 (hot window, sliding window) → tier 4 (current user turn). The chapter states both rules explicitly: "Tier 1 / tier 2 sit above tool definitions and retrieval" (so freshly-retrieved documents do not shadow user-established constraints) and "The sliding window sits immediately above the current user turn" (end-of-context high-attention zone from chapter 01).

7. **A.** Ch. 03's "three canonical pipelines" section names Pipeline B — parallel map → tree-reduce — for exactly this case: "parallel map → tree-reduce. Same as A, but reduce is a tree because the concatenated map outputs do not fit the model's effective context." Independent chunks rule out refine; concatenated-fits-in-one-pass rules out single-pass reduce. The chapter is explicit that each reduce level's prompt must fit the model's *effective* context, not its advertised context (chapter 01's constraint).

8. **C.** Ch. 03's "Reference 1 — extract clauses from a long contract" implementation ships the reduce as plain Python dedup / merge / sort and comments on it explicitly: "A plain Python dedup/merge handles this shape better than a reducer prompt would; the model is only good at reduce when reduce is a judgement task. When a code reducer suffices, prefer it." The failure mode "over-trust of the reducer" (same chapter, failure modes) is the other half of this lesson.

9. **C.** Ch. 04's "The API, in sketch" section is explicit about the three-field contract: "`context` vs. `instruction` vs. `question`. The compressor treats them differently. Only `context` is pruned at the token level; `instruction` and `question` are preserved. **Do not** concatenate your entire prompt into `context` — you will lose your instructions." The failure-mode list names this as "Compressing the question or the output schema" and prescribes the same fix: respect the API contract.

10. **B.** Ch. 04's "Integration with the mod-106 cache boundary" section names "Below the cache boundary (preferred default)" and "Above the cache boundary (do not do this casually)" explicitly. The rare exception is quoted verbatim: "the compressed artefact is *deterministic given the source* and the source is also stable. Then the compressed artefact is *more* cacheable than the raw source (same bytes every time, smaller). This is almost the only time compression above the boundary pays back." The default — compress below the boundary on retrieval / long user documents — is what the chapter calls the production placement.

11. **B.** Ch. 05's Anthropic section ships this layout verbatim, including the four design decisions ("documents above the query, both inside the `user` role; XML-ish tags around each block; `cache_control` breakpoints at the end of each stable block; tools block *after* system, *before* messages"). The tags are described as "prompt structure the model reads reliably" (training-time recognition of `<document>`, `<document_content>`, `<question>`, `<example>`), and the question-at-end placement is the chapter's explicit mapping of chapter 01's U-shape onto Claude.

12. **B.** Ch. 05's Gemini anti-patterns list names "Recreating `cachedContents` on every call" first: "The create cost dominates; the discount never pays back. Create long-TTL caches ahead of time and update rather than recreate." The side-by-side comparison table's "Headline anti-pattern at length" row for Gemini is "Recreating the cache every call." The fix also matches chapter 05's "not sizing the cache to the workload" rule — short TTL for one-user / one-question shapes; long TTL for corpus-wide many-tenant shapes.

13. **C.** Ch. 06's "Favour many-shot ICL when" list names this workload shape explicitly: "The example set is small to moderate and changing" (weekly product-author corrections), "the task is a classification or extraction over many classes with long-tail examples" (Agarwal et al.'s strongest results), and "the quality bar can tolerate frequent iteration." But chapter 06's routing rule is also explicit — the context engineer "must not silently ship a many-shot layout that pre-empts a fine-tune decision"; the fine-tuning-engineer peer scopes the fine-tune option in parallel and both co-author the short decision memo for product. The measurement protocol (ICL curve + fine-tune point + cost-at-scale) is on the table.

14. **B.** Ch. 07's "Quality bar" names "Measured, not asserted" and "CI-wired where it reduces drift" explicitly: "No claim of 'compressed 10×' or 'quality held' without a table and a task-matched probe" and "Deliverable 4's compression ratio threshold [is a value] a CI drift-check can guard." The headline-without-probe pattern fails the first; the unpinned ratio fails the second. The other bar items (effective-length-aware, cache-boundary-aware, routed-not-centralised, audit-dated, readable-by-a-peer) are not the ones this specific gap invokes.
