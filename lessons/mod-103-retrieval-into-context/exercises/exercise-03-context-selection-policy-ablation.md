# exercise-03: Context-Selection Policy Ablation

**Estimated effort:** 3 hours

## Objective

Implement the three selection policies from chapter 03 — fixed top-k,
token-budget-greedy (with a per-source cap), and diversity-aware MMR — and
run a frozen-retriever ablation on a small evaluation set for your feature.
Produce a one-page decision note that names the policy you ship, with
metric deltas.

The deliverable is not "I built MMR"; it is "I measured three policies on
my corpus and I can defend my choice to my `rag-engineer` peer and to
product."

## Prerequisites

- Chapters `03-context-selection-policies.md` and `02-hybrid-retrieval-minimal-stack.md`
  read.
- Exercise 02 complete — you have a `HybridRetriever` returning
  `list[RetrievedChunk]` against a committed corpus.
- Access to a chat-completion model (any one of Anthropic / OpenAI / Google
  is fine; pin one for the whole ablation).
- A short evaluation set: 30–60 question/reference pairs for your corpus.
  You will build this as part of the exercise; it does not need to be
  Ragas-grade.

## What to produce

```
retrieval/
  policies.py                # SelectionPolicy + three concrete policies
eval/
  mod-103/
    questions.jsonl          # 30-60 question/reference pairs
    runs/
      topk.jsonl             # per-question output for policy 1
      budget.jsonl           # per-question output for policy 2
      mmr.jsonl              # per-question output for policy 3
    metrics.py               # compute context precision / recall / faithfulness
    score.py                 # runs all three policies, writes metrics.csv
    metrics.csv              # final scoreboard
notes/mod-103/
  policy-ablation.md         # the one-page decision note
```

### `retrieval/policies.py`

Implement the `SelectionPolicy` and `SelectionResult` dataclasses from
chapter 03. Then three concrete subclasses:

- `TopKPolicy(k=10)`
- `TokenBudgetGreedyPolicy(max_tokens, max_per_source=2, skip_oversize=True)`
- `MMRPolicy(max_tokens, lam=0.7, embedder=<callable>, max_per_source=2)`

Each `select(ranked)` must return a `SelectionResult` with `kept`, `dropped`
(with reasons like `"budget"`, `"per_source_cap"`, `"dedup"`,
`"mmr_lowered"`), `tokens_used`, and `policy_name`. Make the policies pure:
no reads from a DB, no API calls — they take the ranked list and a query
embedding and return a decision.

### `eval/mod-103/questions.jsonl`

Each row:

```json
{
  "id": "q01",
  "question": "How do I create an HNSW index in pgvector?",
  "reference_answer": "You create an HNSW index with CREATE INDEX ON ... USING hnsw (embedding vector_cosine_ops);",
  "reference_chunks": ["pgvector-readme-p12", "pgvector-readme-p13"]
}
```

30–60 rows. The questions can be hand-written. A reasonable distribution:

- 50% straightforward retrieval (one chunk supports the answer).
- 25% multi-chunk (answer requires synthesising 2–3 chunks).
- 15% adversarial (near-duplicate top; policy matters).
- 10% refusal / "not in corpus" (tests over-answering).

### `eval/mod-103/metrics.py`

Compute at least:

- **Context precision** — of `kept` chunks, fraction present in
  `reference_chunks`.
- **Context recall** — of `reference_chunks`, fraction present in `kept`.
- **Faithfulness-to-context** — run the model with the kept chunks, score
  answer against `reference_answer` with an LLM-as-judge *or* a simple
  string-overlap heuristic if you want to keep the exercise cheap.
- **Tokens used** — from `SelectionResult`.
- **Chunks-per-source distribution** — a tiny histogram to spot cap
  effects.

LLM-as-judge is fine; document the judge prompt alongside `metrics.py`. The
exercise is not about producing publication-grade metrics — mod-108 picks
that up — it is about generating numbers good enough to make a defensible
choice.

### `eval/mod-103/score.py`

For each policy, for each question: fetch top-40 from `HybridRetriever`,
apply the policy, run the model with your chapter-04 wrapper (use *the
same* wrapper for all three policies — freeze it), score. Write per-run
outputs to `runs/<policy>.jsonl` and the scoreboard to `metrics.csv`.

### `notes/mod-103/policy-ablation.md`

A one-page note:

1. **Setup (5 lines).** Corpus, model, retrieval settings, policy settings,
   eval-set size, budget.
2. **Scoreboard table.** Three rows, columns `context_precision`,
   `context_recall`, `faithfulness`, `tokens_used_median`,
   `chunks_per_source_median`. Bold the winner per column.
3. **Verdict paragraph.** The policy you will ship, in one paragraph,
   stating the metric delta and the trade-off.
4. **What would change the verdict.** Two bullets: a corpus change and a
   distribution change that would flip the decision.
5. **Open seams.** Where this exercise's eval is weakest — items you want
   mod-108 to formalise.

## Steps

1. Implement the three policies in `policies.py`; unit-test on the stub
   retriever from exercise 01 (near-duplicate chunks exist in the stub for
   exactly this purpose).
2. Author the eval set. Reserve an hour for this; the quality of the
   ablation is bounded by the quality of the questions.
3. Write `metrics.py` and `score.py`. Run against the stub retriever first
   as a smoke test; confirm the scoreboard runs end-to-end.
4. Freeze model, retrieval settings, and wrapper. Run against the real
   retriever.
5. Produce `metrics.csv`. Read it; produce `policy-ablation.md`.
6. Commit everything, including the per-run `.jsonl` outputs (they are
   small and they are the audit trail).

## Acceptance criteria

- The three policy classes implement `SelectionPolicy` and return
  `SelectionResult` with populated `dropped` reasons.
- `python -m eval.mod-103.score` runs end-to-end and writes `metrics.csv`,
  `runs/topk.jsonl`, `runs/budget.jsonl`, `runs/mmr.jsonl`.
- `metrics.csv` has one row per policy and at least the five columns
  listed above.
- `notes/mod-103/policy-ablation.md` names the shipped policy with a
  verdict paragraph that references at least two metrics with concrete
  numbers.
- At least one policy's `dropped` reasons include `per_source_cap` on at
  least one question (proves the cap is engaging).
- Model, retrieval, and wrapper are frozen across the three runs; the
  only variable is the policy.

## Stretch goals

- Sweep the MMR `lambda` across `{0.3, 0.5, 0.7, 0.9}` and add a short
  appendix to `policy-ablation.md` with the sensitivity curve. Pick the
  best for the shipped policy if MMR wins.
- Add a fourth policy — token-budget-greedy with an MMR *penalty* that
  demotes rather than reorders — and include it in the scoreboard.
- Run the ablation on *two* models (e.g., Claude Haiku + Claude Sonnet) and
  note whether the policy winner is model-stable.
- Sweep the token budget across `{1k, 2k, 4k, 8k}` and report which policy
  dominates at each budget; this is the preview of mod-107 window-management
  decisions.
- Instrument the policy with `log()` calls for every dropped chunk and feed
  the log into a Jupyter table visualisation; a reviewer should be able to
  answer "why wasn't doc 42 selected for q17" in one click.
