# lab-01: RRF By Hand

**Estimated effort:** 45 minutes

## Objective

Internalise Reciprocal Rank Fusion (RRF) from chapter 02 by running
it on two tiny hand-crafted ranked lists — a BM25 ranking and a
dense ranking — and reading the fused output off the page before
you implement it in code. By the end of the lab you will be able
to answer "why did chunk X end up fused at position 3?" without
re-reading the chapter, and you will have a reusable six-line
Python helper you can lift into exercise 02.

This lab is deliberately narrower than exercise 02: exercise 02
builds the full minimal stack — pgvector, BM25 index, embedder,
reranker, CLI, tests. This lab skips every one of those and
drills only the fusion step, which is the single operation
exercise 02 is most likely to get subtly wrong (off-by-one on
`rank`, flipping the sort, forgetting the `rrf_k` constant). It
also produces a fixture you can paste into exercise 02's
`test_retriever_rank.py` as an RRF-only unit test.

## Prerequisites

- `02-hybrid-retrieval-minimal-stack.md` read end-to-end, in
  particular the "A runnable sketch" section and the `rrf_fuse`
  function.
- Python 3.11+ in your sandbox virtualenv. No third-party packages
  are required.
- A scratch directory `labs/mod-103/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the RRF scoring formula from memory
  (`score(c) += 1 / (rrf_k + rank + 1)` per ranked list);
- explain why the default `rrf_k = 60` dampens the influence of
  position-1 compared to position-10;
- point at a specific chunk id and say "it is ranked position N in
  BM25 and position M in dense, and that is why its fused score is
  X"; and
- lift the six-line `rrf_fuse` helper into exercise 02 without
  looking at chapter 02's code sketch.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-103
touch labs/mod-103/lab-01-rrf.py
```

### 2. Author the two hand-crafted rankings

Type (do not paste) the fixture below into
`labs/mod-103/lab-01-rrf.py`. The scenario is the running
checkout-V2 example from mod-103: ten chunks with mnemonic ids,
one query (`"did checkout V2 fix the discount race?"`), and two
ranked lists.

The rankings are hand-tuned to exhibit three things on purpose:

- A chunk BM25 ranks #1 but dense does not see at all
  (`cfg_sku_lookup` — a config snippet that keyword-matches the
  query's rare tokens).
- A chunk dense ranks #1 but BM25 ranks far down
  (`ckt_v2_discount_race_paraphrase` — a paraphrase of the answer
  with none of the query's tokens).
- Two chunks that appear in the top-5 of both lists — the fusion
  should lift them to the top (`ckt_v2_release_notes_p3`,
  `ckt_v2_release_notes_p4`).

```python
"""Lab 01 — Reciprocal Rank Fusion by hand.

Two hand-crafted ranked lists, one query, one fusion.
Read the output; argue with it; then convince yourself.
"""

QUERY = "did checkout V2 fix the discount race?"

# BM25 ranking — ten (chunk_id, raw_bm25_score) pairs.
# Note: raw BM25 scores are on an unbounded scale; RRF only looks at
# rank, so the absolute score value does not matter for this lab.
BM25: list[tuple[str, float]] = [
    ("cfg_sku_lookup",                   14.9),  # rare-token keyword match
    ("ckt_v2_release_notes_p3",          12.4),
    ("ckt_v2_release_notes_p4",          11.1),
    ("ckt_v1_legacy_tax_logic",           9.8),
    ("ckt_v2_tax_notes",                  8.2),
    ("faq_double_discount",               7.0),
    ("ui_bug_ckt_1183",                   5.5),
    ("discount_engine_changelog_p1",      4.1),
    ("discount_engine_changelog_p2",      3.9),
    ("ckt_v2_discount_race_paraphrase",   1.2),  # BM25 misses the paraphrase
]

# Dense ranking — ten (chunk_id, cosine_similarity) pairs.
DENSE: list[tuple[str, float]] = [
    ("ckt_v2_discount_race_paraphrase", 0.91),   # dense catches the paraphrase
    ("ckt_v2_release_notes_p3",         0.88),
    ("discount_engine_changelog_p1",    0.87),
    ("discount_engine_changelog_p2",    0.86),
    ("ckt_v2_release_notes_p4",         0.84),
    ("faq_double_discount",             0.83),
    ("ckt_v2_tax_notes",                0.80),
    ("ui_bug_ckt_1183",                 0.77),
    ("ckt_v1_legacy_tax_logic",         0.70),
    ("cfg_sku_lookup",                  0.55),   # dense ignores keyword hit
]
```

Before you touch the fusion code, pause and *predict*: if you
fuse these two rankings with RRF at `rrf_k=60`, which chunk ends
up at fused position 1? Which keyword-only chunk falls out of the
top 5? Jot your guess in a scratch doc — step 6 compares it
against the actual output.

### 3. Implement `rrf_fuse` yourself

Append the fusion helper to the same file. Type it out — the
exercise is the muscle memory, not the clipboard.

```python
def rrf_fuse(
    rankings: list[list[tuple[str, float]]],
    rrf_k: int = 60,
) -> list[tuple[str, float]]:
    """Reciprocal Rank Fusion (Cormack et al., SIGIR 2009).

    Each input ranking is a list of (chunk_id, raw_score) pairs
    already sorted by raw_score descending. Raw scores are
    IGNORED by RRF — only the rank position matters.
    """
    scores: dict[str, float] = {}
    for ranking in rankings:
        for rank, (chunk_id, _raw) in enumerate(ranking):
            scores[chunk_id] = scores.get(chunk_id, 0.0) + 1.0 / (rrf_k + rank + 1)
    return sorted(scores.items(), key=lambda row: row[1], reverse=True)
```

Three invariants worth saying out loud as you type:

- `rank` is **0-based** inside the enumerate, so the first
  element contributes `1 / (rrf_k + 1)`, not `1 / rrf_k`.
- Every input ranking contributes **additively**; a chunk that
  appears in only one list is not penalised — its missing-list
  contribution is simply zero.
- Raw scores are **not read**. BM25 and cosine are on different
  scales; RRF deliberately throws them both away and uses only
  rank. This is why ch. 02 names RRF as "the standard low-config
  way to combine ranked lists."

### 4. Print the fused table

Add a `__main__` block that prints the fused ranking as a
side-by-side table so each chunk's BM25 rank, dense rank, and
fused position are all visible.

```python
def _rank_of(chunk_id: str, ranking: list[tuple[str, float]]) -> int | None:
    for i, (cid, _s) in enumerate(ranking):
        if cid == chunk_id:
            return i + 1  # 1-based for the table
    return None


if __name__ == "__main__":
    fused = rrf_fuse([BM25, DENSE], rrf_k=60)

    print(f"query: {QUERY}")
    print(f"fused  bm25  dense  rrf_score   chunk_id")
    print("-" * 72)
    for fused_pos, (chunk_id, rrf_score) in enumerate(fused, start=1):
        bm25_pos = _rank_of(chunk_id, BM25)
        dense_pos = _rank_of(chunk_id, DENSE)
        print(
            f"{fused_pos:>5}  "
            f"{bm25_pos if bm25_pos is not None else '-':>4}  "
            f"{dense_pos if dense_pos is not None else '-':>5}  "
            f"{rrf_score:>9.5f}   "
            f"{chunk_id}"
        )
```

### 5. Run it

```bash
python labs/mod-103/lab-01-rrf.py
```

Expected output (RRF scores to 5 decimal places; ordering is
deterministic because `sorted(..., reverse=True)` is stable and
Python dicts preserve insertion order):

```
query: did checkout V2 fix the discount race?
fused  bm25  dense  rrf_score   chunk_id
------------------------------------------------------------------------
    1     2      2    0.03226   ckt_v2_release_notes_p3
    2     3      5    0.03126   ckt_v2_release_notes_p4
    3     1     10    0.03068   cfg_sku_lookup
    4    10      1    0.03068   ckt_v2_discount_race_paraphrase
    5     8      3    0.03058   discount_engine_changelog_p1
    6     5      7    0.03031   ckt_v2_tax_notes
    7     6      6    0.03030   faq_double_discount
    8     4      9    0.03012   ckt_v1_legacy_tax_logic
    9     9      4    0.03012   discount_engine_changelog_p2
   10     7      8    0.02963   ui_bug_ckt_1183
```

The exact per-chunk `rrf_score` depends only on the two rank
columns; if your numbers disagree you have an off-by-one in
`rank + 1`. (Typical bug: writing `1.0 / (rrf_k + rank)` and
giving the 0-based position-0 chunk a `1/60` contribution
instead of `1/61`.)

Two pairs tie *exactly* on score — fused 3/4
(`cfg_sku_lookup` vs `ckt_v2_discount_race_paraphrase`) and
fused 8/9 (`ckt_v1_legacy_tax_logic` vs
`discount_engine_changelog_p2`). In both cases the ranks are
symmetric (`(1, 10)` vs `(10, 1)`, and `(4, 9)` vs `(9, 4)`), so
the RRF arithmetic is identical. The tie-breaker is dict
insertion order: because the fuse loop walks BM25 first, the
chunk with the smaller BM25 rank gets inserted first and
therefore wins the stable sort. This is a property of the
implementation, not the algorithm — note it, and if your real
retriever ever surfaces a tie in production you should either
break it explicitly or document which rank wins.

### 6. Read the table against your step-2 prediction

Three observations the output makes concrete:

- **Fused #1 is `ckt_v2_release_notes_p3`** — it is #2 in both
  BM25 and dense. Neither signal alone put it on top, but the
  additive RRF contribution did. This is the characteristic win
  of hybrid retrieval: chunks that are *consistently good across
  both signals* beat chunks that are *excellent in one signal
  and absent from the other*.
- **`cfg_sku_lookup`** (BM25 rank 1, dense rank 10) and
  **`ckt_v2_discount_race_paraphrase`** (BM25 rank 10, dense rank
  1) tie exactly at fused rank 3/4. RRF effectively "punished"
  each for being near-missing from the other list — neither
  makes it to top-2. This is the correct behaviour for a user
  whose query has both lexical and semantic shape; adopt it or
  argue your way out of it, but don't silently prefer one signal.
- **The score gaps are tiny.** The spread between fused rank 1
  and fused rank 10 is on the order of `0.003`. That is a
  *feature* of RRF at `rrf_k=60`: position effects are dampened
  so that rank-15 in one list and rank-1 in the other produce
  similar contributions. The chapter calls `rrf_k=60` "the
  paper's recommendation and the common field default"; do not
  treat it as magic — treat it as a tunable.

In your scratch doc, write one line per observation above with
your own gloss, then compare to your step-2 prediction. Which
chunk surprised you most?

### 7. Sensitivity sweep on `rrf_k`

Still in the same file, add a small loop that re-fuses at three
`rrf_k` values and prints the top-3 at each:

```python
    print("\nrrf_k sensitivity (top-3 at each setting):")
    for k in (1, 10, 60):
        fused_k = rrf_fuse([BM25, DENSE], rrf_k=k)
        tops = ", ".join(cid for cid, _ in fused_k[:3])
        print(f"  rrf_k={k:>2}: {tops}")
```

Expected output:

```
rrf_k sensitivity (top-3 at each setting):
  rrf_k= 1: ckt_v2_release_notes_p3, cfg_sku_lookup, ckt_v2_discount_race_paraphrase
  rrf_k=10: ckt_v2_release_notes_p3, ckt_v2_release_notes_p4, cfg_sku_lookup
  rrf_k=60: ckt_v2_release_notes_p3, ckt_v2_release_notes_p4, cfg_sku_lookup
```

Two points worth saying out loud:

- At `rrf_k=1`, position effects are *amplified* — the position-1
  contribution is `1/2` and the position-10 contribution is only
  `1/11`, a 5.5× spread. The position-1-only winners
  (`cfg_sku_lookup`, `ckt_v2_discount_race_paraphrase`) climb
  into the top 3, pushing `ckt_v2_release_notes_p4` (position
  3 / 5) out. This is the regime where RRF collapses toward
  "take position 1 from each list" — exactly the opposite of
  what you want for hybrid retrieval.
- At `rrf_k=10` and `rrf_k=60`, position effects are *dampened*.
  The spread between position 1 and position 10 shrinks
  (1/11 vs 1/20 at `k=10`, 1/61 vs 1/70 at `k=60`), so the
  "consistently good in both lists" chunks (`p3`, `p4`) win over
  the "excellent in one list, missing from the other" chunks.
  That is the regime the 2009 paper argued for and the regime
  chapter 02 defaults to.

The sweep is the one-paragraph intuition for the
"treat `rrf_k` as a tunable from eval, not a magic number"
pitfall in chapter 02.

### 8. Prepare the exercise-02 fixture

Copy the fixture block (just `QUERY`, `BM25`, `DENSE`, and a
`FUSED_TOP3_AT_K60` constant listing the expected top-3 ids) to a
fresh file `labs/mod-103/rrf_fixture.py`. When you start exercise
02, import this fixture in `tests/test_retriever_rank.py` and
assert that your real `rrf_fuse` returns the same top-3 at
`rrf_k=60`. You now have a unit test that is independent of
embeddings, BM25 tokenisation, or the database — it tests the
fusion math alone.

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences each:

1. If you were debugging a hybrid retriever that returned
   "BM25-only winners always on top," which of `rrf_fuse`'s two
   rank-arithmetic details would you suspect first?
2. Ch. 02 warns against "fusing already-reranked lists." Using
   this fixture, explain in one sentence why applying RRF to
   `(rerank_output, dense_output)` would be a smell.
3. Your `rag-engineer` peer proposes switching from RRF to a
   weighted linear combination (`alpha * dense + (1 - alpha) *
   bm25`). Which row of chapter 01's ownership table does that
   change land in, and what is the one thing *you* owe the
   conversation as the context engineer?

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-103/lab-01-rrf.py` exists, runs, and prints the fused
  table plus the `rrf_k` sensitivity sweep.
- `labs/mod-103/rrf_fixture.py` exists and is ready to be
  imported by the exercise-02 ranking tests.
- Your scratch doc has the three-answer checkpoint from step 9,
  and your step-2 prediction next to the actual fused output.
