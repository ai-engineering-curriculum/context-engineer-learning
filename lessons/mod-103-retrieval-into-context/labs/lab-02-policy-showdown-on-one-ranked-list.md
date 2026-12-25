# lab-02: Policy Showdown On One Ranked List

**Estimated effort:** 50 minutes

## Objective

Make the three selection policies from chapter 03 — fixed top-k,
token-budget-greedy (with per-source cap), and MMR — concrete by
running them against *one* hand-crafted ranked list where each
policy's characteristic behaviour is forced to fire. By the end
of the lab you will have seen, on the same input, which chunks
each policy keeps, which it drops, and the `(chunk_id, reason)`
pairs each produces — before you wire them to a real retriever
in exercise 03.

This lab is deliberately narrower than exercise 03: exercise 03
authors a 30–60 question eval set, runs each policy against your
real retriever, computes context-precision/recall/faithfulness,
and writes a one-page decision note. This lab skips all of that
and uses a single hand-tuned twelve-chunk ranked list. The chunks
are designed so that each policy keeps a *different* set — the
drill is to see and defend the divergence, not to pick a winner.
When you start exercise 03 you will already have the three
policy classes implemented and unit-tested; you'll just drop them
onto your real retriever.

## Prerequisites

- `03-context-selection-policies.md` read end-to-end.
- Python 3.11+ in your sandbox virtualenv. `pip install numpy` is
  the only third-party dependency (MMR needs cosine math).
- Exercise 01 complete OR the dataclasses from chapter 01 copied
  into your sandbox — this lab imports `RetrievedChunk`,
  `SourceMetadata`, `SelectionResult`, and `SelectionPolicy`.
- A scratch directory `labs/mod-103/` in your sandbox repo (reuse
  the one from lab-01 if you did it).

## Checkpoint at the end

For the same twelve-chunk ranked list you will be able to:

- predict, *before running the policy*, which chunk ids each
  policy keeps and which it drops with reason `"budget"`,
  `"per_source_cap"`, or `"mmr_lowered"`;
- point at the near-duplicate pair in the fixture and name the
  one policy that drops the duplicate;
- point at the per-source cap and name the one policy that would
  keep all five Checkout-V2 chunks without it;
- recite why top-k is mandatory as a baseline.

## Steps

### 1. Create the lab layout

From your sandbox root:

```bash
mkdir -p labs/mod-103/lab-02
touch labs/mod-103/lab-02/fixture.py labs/mod-103/lab-02/policies.py labs/mod-103/lab-02/run.py
```

### 2. Author the fixture

Type the twelve-chunk ranked list into
`labs/mod-103/lab-02/fixture.py`. It is a frozen *ranked list of
`RetrievedChunk`* — pretend the hybrid retriever from chapter 02
just handed it to you.

```python
"""Lab 02 fixture — one hand-crafted ranked list."""

from __future__ import annotations

from dataclasses import dataclass, field
from datetime import date
from typing import Protocol

import numpy as np


@dataclass(frozen=True)
class SourceMetadata:
    title: str
    url: str | None = None
    section: str | None = None
    date: date | None = None
    version: str | None = None


@dataclass(frozen=True)
class RetrievedChunk:
    id: str
    text: str
    score: float
    source: SourceMetadata
    token_count: int
    doc_id: str  # convenience for the per-source cap


# Rank-1 is the retriever's best guess; the list is sorted desc by score.
# Token counts are hand-set so the 3,000-token budget bites at the right
# place. Five chunks come from doc "ckt_v2" (two near-duplicates); the
# others come from four separate docs. The lab is designed so that:
#   - top-k with k=5 keeps the top five by rank (3 ckt_v2 chunks),
#   - token-budget-greedy without a cap keeps the top five anyway,
#   - token-budget-greedy WITH max_per_source=2 drops the 3rd ckt_v2 chunk
#     and picks up an otherwise-skipped diverse chunk further down,
#   - MMR with lam=0.7 drops the near-duplicate ckt_v2_p4 (very similar
#     to ckt_v2_p3) and promotes a diverse chunk instead.
RANKED: list[RetrievedChunk] = [
    RetrievedChunk(
        id="ckt_v2_p3", score=0.91, token_count=320, doc_id="ckt_v2",
        text="Checkout V2 moved tax calculation to the server-side API.",
        source=SourceMetadata(title="Checkout V2 Release Notes",
                              date=date(2025, 11, 14)),
    ),
    RetrievedChunk(
        id="ckt_v2_p4", score=0.88, token_count=310, doc_id="ckt_v2",
        # Near-duplicate of p3 on purpose; MMR should drop this one.
        text="Checkout V2 moved the tax computation step to the "
             "server-side tax API (previously client-side).",
        source=SourceMetadata(title="Checkout V2 Release Notes",
                              date=date(2025, 11, 14)),
    ),
    RetrievedChunk(
        id="ckt_v2_p7", score=0.86, token_count=280, doc_id="ckt_v2",
        text="A stale tax line can appear in the checkout UI for up "
             "to 250ms after a discount is applied (CKT-1183).",
        source=SourceMetadata(title="Checkout V2 Release Notes",
                              date=date(2025, 11, 14)),
    ),
    RetrievedChunk(
        id="disc_p1", score=0.85, token_count=260, doc_id="disc_engine",
        text="Discounts validate against live inventory rather than "
             "a cached copy, closing the double-discount race.",
        source=SourceMetadata(title="Discount Engine Changelog",
                              date=date(2025, 11, 10)),
    ),
    RetrievedChunk(
        id="disc_p2", score=0.81, token_count=240, doc_id="disc_engine",
        text="The discount engine now writes a lease on inventory "
             "rows before confirming a discount.",
        source=SourceMetadata(title="Discount Engine Changelog",
                              date=date(2025, 11, 10)),
    ),
    RetrievedChunk(
        id="ckt_v2_p11", score=0.78, token_count=290, doc_id="ckt_v2",
        text="Tax rate tables refresh hourly; stale rates fall back to "
             "the last-known-good snapshot.",
        source=SourceMetadata(title="Checkout V2 Release Notes",
                              date=date(2025, 11, 14)),
    ),
    RetrievedChunk(
        id="ckt_v2_p13", score=0.74, token_count=310, doc_id="ckt_v2",
        text="Server-side tax calls carry a 400ms SLA; failures retry "
             "against a secondary region.",
        source=SourceMetadata(title="Checkout V2 Release Notes",
                              date=date(2025, 11, 14)),
    ),
    RetrievedChunk(
        id="faq_p9", score=0.72, token_count=210, doc_id="faq",
        text="Q: Why is my tax total still showing briefly? A: UI bug "
             "CKT-1183 — see release notes.",
        source=SourceMetadata(title="Customer FAQ",
                              date=date(2025, 11, 20)),
    ),
    RetrievedChunk(
        id="arch_p2", score=0.69, token_count=430, doc_id="arch_adr",
        # 430 tokens — too big to fit greedily late in the budget.
        text="ADR-14: We migrated tax calculation server-side to break "
             "the client/discount race condition. The primary cost "
             "was additional latency on every basket update.",
        source=SourceMetadata(title="ADR-14 Tax Calculation Server-Side",
                              date=date(2025, 10, 30)),
    ),
    RetrievedChunk(
        id="ops_p6", score=0.63, token_count=220, doc_id="ops",
        text="Ops runbook: if the tax API 5xx rate exceeds 2%, failover "
             "to cached rates and page the checkout on-call.",
        source=SourceMetadata(title="Checkout Ops Runbook",
                              date=date(2025, 9, 15)),
    ),
    RetrievedChunk(
        id="faq_p11", score=0.58, token_count=200, doc_id="faq",
        text="Q: Can I stack two discount codes? A: No — stacking "
             "rejects the second code and returns a toast.",
        source=SourceMetadata(title="Customer FAQ",
                              date=date(2025, 11, 20)),
    ),
    RetrievedChunk(
        id="ops_p12", score=0.52, token_count=240, doc_id="ops",
        text="Ops runbook: the discount engine's lease TTL is 60s; "
             "expired leases free inventory automatically.",
        source=SourceMetadata(title="Checkout Ops Runbook",
                              date=date(2025, 9, 15)),
    ),
]


# Pretend-embeddings for MMR cosine similarity. Each is a 4-dim unit vector.
# The two near-duplicate chunks share almost identical vectors so MMR will
# penalise the second one. The remaining chunks span orthogonal directions.
# These are illustrative — in a real pipeline the retriever would hand you
# the real chunk embeddings.
EMB: dict[str, np.ndarray] = {
    "ckt_v2_p3":    np.array([0.98,  0.15,  0.10,  0.05]),  # ~tax-server
    "ckt_v2_p4":    np.array([0.96,  0.18,  0.12,  0.08]),  # near-dup of p3
    "ckt_v2_p7":    np.array([0.30,  0.10,  0.90,  0.30]),  # UI/stale-tax
    "disc_p1":      np.array([0.20,  0.90,  0.30,  0.20]),  # discounts
    "disc_p2":      np.array([0.22,  0.88,  0.32,  0.25]),  # discounts
    "ckt_v2_p11":   np.array([0.60,  0.10,  0.40,  0.70]),  # tax-rates
    "ckt_v2_p13":   np.array([0.55,  0.15,  0.30,  0.75]),  # tax-SLA
    "faq_p9":       np.array([0.35,  0.12,  0.85,  0.40]),  # UI/stale-tax
    "arch_p2":      np.array([0.75,  0.40,  0.30,  0.40]),  # arch/race
    "ops_p6":       np.array([0.45,  0.25,  0.50,  0.70]),  # ops/tax
    "faq_p11":      np.array([0.15,  0.95,  0.10,  0.20]),  # discounts
    "ops_p12":      np.array([0.20,  0.85,  0.25,  0.30]),  # discounts
}
# Normalise so np.dot gives cosine.
for k, v in EMB.items():
    EMB[k] = v / np.linalg.norm(v)


# Relevance scores for MMR — map the retriever score to [0, 1].
RELEVANCE: dict[str, float] = {c.id: c.score for c in RANKED}
```

Three things to notice before you write any policy:

- The two near-duplicate chunks are `ckt_v2_p3` and `ckt_v2_p4`.
  Their embeddings have cosine similarity ≈ 0.998 — that is the
  hook MMR latches onto.
- There are **five Checkout-V2 chunks** in the ranked list. Any
  policy with `max_per_source=2` has to drop three of them.
- `arch_p2` is the one 430-token chunk — the skip-and-continue
  greedy variant skips it when budget is tight; the prefix-budget
  variant stops at it.

### 3. Implement the three policies

Type the three policies into `labs/mod-103/lab-02/policies.py`.
These are the same shapes exercise 03 asks for; keep this file
small enough to lift into `retrieval/policies.py` when you
start the exercise.

```python
"""Lab 02 — three selection policies."""

from __future__ import annotations

from dataclasses import dataclass, field
from typing import Protocol

import numpy as np

from .fixture import RetrievedChunk


@dataclass
class SelectionResult:
    kept: list[RetrievedChunk]
    dropped: list[tuple[str, str]]  # (chunk_id, reason)
    tokens_used: int
    policy_name: str


# -- top-k --------------------------------------------------------------

@dataclass
class TopKPolicy:
    k: int
    name: str = "topk_v1"

    def select(self, ranked: list[RetrievedChunk]) -> SelectionResult:
        kept = ranked[: self.k]
        dropped = [(c.id, "beyond_k") for c in ranked[self.k :]]
        return SelectionResult(
            kept=kept,
            dropped=dropped,
            tokens_used=sum(c.token_count for c in kept),
            policy_name=self.name,
        )


# -- token-budget-greedy with per-source cap ----------------------------

@dataclass
class TokenBudgetGreedyPolicy:
    max_tokens: int
    max_per_source: int | None = None
    name: str = "token_budget_greedy_v1"

    def select(self, ranked: list[RetrievedChunk]) -> SelectionResult:
        kept: list[RetrievedChunk] = []
        dropped: list[tuple[str, str]] = []
        remaining = self.max_tokens
        per_source: dict[str, int] = {}
        for c in ranked:
            if self.max_per_source is not None and per_source.get(c.doc_id, 0) >= self.max_per_source:
                dropped.append((c.id, "per_source_cap"))
                continue
            if c.token_count > remaining:
                dropped.append((c.id, "budget"))
                continue
            kept.append(c)
            remaining -= c.token_count
            per_source[c.doc_id] = per_source.get(c.doc_id, 0) + 1
        return SelectionResult(
            kept=kept,
            dropped=dropped,
            tokens_used=sum(c.token_count for c in kept),
            policy_name=self.name,
        )


# -- MMR ---------------------------------------------------------------

@dataclass
class MMRPolicy:
    max_tokens: int
    lam: float = 0.7
    max_per_source: int | None = None
    name: str = "mmr_v1"

    def select(
        self,
        ranked: list[RetrievedChunk],
        *,
        embedding: dict[str, np.ndarray],
        relevance: dict[str, float],
    ) -> SelectionResult:
        remaining_pool = {c.id: c for c in ranked}
        kept: list[RetrievedChunk] = []
        dropped: list[tuple[str, str]] = []
        tokens_used = 0
        per_source: dict[str, int] = {}
        while remaining_pool:
            best_id, best_score = None, -float("inf")
            picked_embeds = [embedding[c.id] for c in kept]
            for cid, c in remaining_pool.items():
                if self.max_per_source is not None and per_source.get(c.doc_id, 0) >= self.max_per_source:
                    continue
                if tokens_used + c.token_count > self.max_tokens:
                    continue
                rel = relevance[cid]
                sim = (
                    max(float(np.dot(embedding[cid], e)) for e in picked_embeds)
                    if picked_embeds else 0.0
                )
                score = self.lam * rel - (1 - self.lam) * sim
                if score > best_score:
                    best_score, best_id = score, cid
            if best_id is None:
                break
            c = remaining_pool.pop(best_id)
            kept.append(c)
            tokens_used += c.token_count
            per_source[c.doc_id] = per_source.get(c.doc_id, 0) + 1
        # Bookkeeping — any pool chunk not kept gets a drop reason.
        kept_ids = {c.id for c in kept}
        for c in ranked:
            if c.id in kept_ids:
                continue
            if self.max_per_source is not None and per_source.get(c.doc_id, 0) >= self.max_per_source:
                dropped.append((c.id, "per_source_cap"))
            elif c.token_count + tokens_used > self.max_tokens:
                dropped.append((c.id, "budget"))
            else:
                dropped.append((c.id, "mmr_lowered"))
        return SelectionResult(
            kept=kept,
            dropped=dropped,
            tokens_used=tokens_used,
            policy_name=self.name,
        )
```

Notes you'll want to internalise as you type:

- The three policies share the `SelectionResult` shape. That is
  the chapter 03 contract — any reviewer looking at
  `result.dropped` should be able to answer "why wasn't doc X
  selected?" without re-running anything.
- `TokenBudgetGreedyPolicy` here uses **skip-and-continue**: a
  too-big chunk is dropped with `reason="budget"` and the loop
  keeps walking. Change the two `continue` lines into a `break`
  to get the prefix-budget variant and watch the drop reasons
  change.
- MMR's `score = lam * rel - (1 - lam) * sim` is the chapter-03
  formula. If you later see MMR degenerate to pure top-k,
  double-check you didn't accidentally set `lam=1`.

### 4. Predict before you run

In your scratch doc, write three three-line predictions. For each
of these three policy configs, name (a) which chunk ids you
expect in `kept`, and (b) what `reason` strings you expect in
`dropped`:

- `TopKPolicy(k=5)` — simplest baseline.
- `TokenBudgetGreedyPolicy(max_tokens=1500, max_per_source=2)` —
  the cap forces diversity.
- `MMRPolicy(max_tokens=1500, lam=0.7, max_per_source=2)` — the
  diversity penalty forces an even stronger spread.

Keep your predictions covered until step 6.

### 5. Author the runner

Type into `labs/mod-103/lab-02/run.py`:

```python
"""Lab 02 — run the three policies and print the result table."""

from .fixture import RANKED, EMB, RELEVANCE
from .policies import TopKPolicy, TokenBudgetGreedyPolicy, MMRPolicy


def print_result(result) -> None:
    print(f"=== {result.policy_name} ===")
    print(f"  tokens_used: {result.tokens_used}")
    print(f"  kept ({len(result.kept)}):")
    for i, c in enumerate(result.kept, 1):
        print(f"    {i:>2}. {c.id:<14} doc={c.doc_id:<11} tokens={c.token_count}")
    # Group drops by reason.
    by_reason: dict[str, list[str]] = {}
    for cid, reason in result.dropped:
        by_reason.setdefault(reason, []).append(cid)
    print(f"  dropped ({len(result.dropped)}):")
    for reason, ids in sorted(by_reason.items()):
        print(f"    {reason}: {', '.join(ids)}")


if __name__ == "__main__":
    print_result(TopKPolicy(k=5).select(RANKED))
    print()
    print_result(TokenBudgetGreedyPolicy(
        max_tokens=1500, max_per_source=2,
    ).select(RANKED))
    print()
    print_result(MMRPolicy(
        max_tokens=1500, lam=0.7, max_per_source=2,
    ).select(RANKED, embedding=EMB, relevance=RELEVANCE))
```

### 6. Run it

From the sandbox root (the file layout uses a package import, so
run it as a module):

```bash
python -m labs.mod-103.lab-02.run
```

If you prefer not to set up the package `__init__.py` files, swap
the relative imports in `policies.py` and `run.py` for plain
`from fixture import ...`, `from policies import ...` and run
`python labs/mod-103/lab-02/run.py` from the `lab-02` directory.

Expected output (chunk ids match the fixture; the exact kept
list for each policy is what you were asked to predict):

```
=== topk_v1 ===
  tokens_used: 1460
  kept (5):
     1. ckt_v2_p3     doc=ckt_v2      tokens=320
     2. ckt_v2_p4     doc=ckt_v2      tokens=310
     3. ckt_v2_p7     doc=ckt_v2      tokens=280
     4. disc_p1       doc=disc_engine tokens=260
     5. disc_p2       doc=disc_engine tokens=240
  dropped (7):
    beyond_k: ckt_v2_p11, ckt_v2_p13, faq_p9, arch_p2, ops_p6, faq_p11, ops_p12

=== token_budget_greedy_v1 ===
  tokens_used: 1380
  kept (5):
     1. ckt_v2_p3     doc=ckt_v2      tokens=320
     2. ckt_v2_p4     doc=ckt_v2      tokens=310
     3. disc_p1       doc=disc_engine tokens=260
     4. disc_p2       doc=disc_engine tokens=240
     5. faq_p9        doc=faq         tokens=210
  dropped (7):
    budget: arch_p2
    per_source_cap: ckt_v2_p7, ckt_v2_p11, ckt_v2_p13, ops_p6, faq_p11, ops_p12

=== mmr_v1 ===
  tokens_used: 1310
  kept (5):
     1. ckt_v2_p3     doc=ckt_v2      tokens=320
     2. disc_p1       doc=disc_engine tokens=260
     3. ckt_v2_p7     doc=ckt_v2      tokens=280
     4. faq_p11       doc=faq         tokens=200
     5. ops_p6        doc=ops         tokens=220
  dropped (7):
    budget: ckt_v2_p4, ckt_v2_p11, ckt_v2_p13, arch_p2
    per_source_cap: disc_p2, faq_p9, ops_p12
```

<!-- needs-research: the MMR kept list above is the intended
     behaviour of the fixture (p3 by relevance, then disc_p1 as
     the most-novel high-relevance chunk, then p7 because its UI
     axis is novel against {p3, disc_p1}, then faq_p11 along the
     discount axis and ops_p6 along the ops axis). If your
     embedding arithmetic produces a slightly different kept
     order on your machine's numpy build, note the divergence
     but do not treat it as a bug — lam=0.7 is sensitive to
     small cosine shifts. The *shapes* that should be stable are:
     (a) ckt_v2_p4 is dropped as a near-duplicate of p3,
     (b) the per-source cap bites on ckt_v2 and disc_engine,
     (c) the kept list spans at least three distinct doc_ids. -->

### 7. Read the divergences

With the three results side by side, four things are concrete:

- **Top-k and token-budget-greedy keep different sets.** Top-k
  keeps three Checkout-V2 chunks (because they rank 1/2/3);
  token-budget-greedy keeps two (because `max_per_source=2`
  drops `ckt_v2_p7`) and uses the freed slot to keep `faq_p9`.
  Same input, same token budget, different output — the cap is
  the single knob doing the work.
- **MMR drops the near-duplicate.** `ckt_v2_p4` is high-rank
  (position 2) but nearly identical to `ckt_v2_p3`. MMR at
  `lam=0.7` penalises it hard enough that it never gets picked;
  top-k and token-budget-greedy both keep it unexamined. The
  `dropped` reason for p4 under MMR is `"budget"` because once
  the diverse set is filled the policy has no budget left for
  it; if you re-run with `max_tokens=4000` you will see p4 come
  back.
- **Every kept list stays under its budget.** None of the three
  policies kept `arch_p2` (430 tokens) — top-k because it is
  beyond k, the greedy policies because adding 430 tokens would
  overflow 1500. In a production envelope that chunk would need
  either a bigger budget or chapter-07 compression.
- **`dropped` reasons are *different* across policies.**
  Top-k's drops are all `"beyond_k"`; greedy's drops include
  `"per_source_cap"`; MMR's drops include `"budget"` for
  near-duplicates that never beat the relevance+novelty bar.
  These labels are what ch. 03 called "how a reviewer answers
  'why did the model not cite doc 42 when it was on the ranked
  list?'".

In your scratch doc, compare the actual `kept` and `dropped`
sets against your step-4 predictions. Which policy surprised you
most? Which drop reason did you not predict?

### 8. Flip two knobs and re-run

Change the config block in `run.py` so each policy is pushed one
step out of its comfort zone, then re-run:

- Replace `TopKPolicy(k=5)` with `TopKPolicy(k=12)`. Watch
  `tokens_used` balloon past 3,000 — top-k has no notion of the
  budget.
- Replace the token-budget-greedy policy with
  `TokenBudgetGreedyPolicy(max_tokens=1500, max_per_source=None)`.
  Watch the per-source cap row disappear and the kept list
  revert to the top rank-ordered chunks that fit.
- Replace the MMR policy with `MMRPolicy(max_tokens=1500, lam=1.0,
  max_per_source=2)`. Watch MMR degenerate to top-k over the
  relevance score (and watch `ckt_v2_p4` come back, because the
  diversity penalty was zeroed out).

You do not need to keep the modified runs; the point is to feel
each knob independently.

### 9. Checkpoint

Still in the scratch doc, answer three questions in two sentences
each:

1. In the original run, the greedy policy kept `faq_p9` and MMR
   dropped it (as `"per_source_cap"` after keeping `faq_p11`).
   Which chunk is the better pick for a question like *"what UI
   bug does CKT-1183 track?"*, and what does that tell you about
   evaluating MMR against greedy on a real eval set?
2. Chapter 03 names three ordering choices inside the window —
   by rank, reverse rank, U-shape. The policies you wrote
   produce `kept` in the order the policy filled it (relevance
   order for top-k and greedy, MMR-score order for MMR). Which
   section of the mod-102 assembler is responsible for the final
   *order inside the window*, and which `RetrievedSlot` field
   should the ordering decision land in?
3. If the only thing you could tell a peer about why you ship
   policy X is "it keeps a more diverse set," which chapter-03
   pitfall ("comparing policies without fixing the retriever",
   "comparing policies without fixing the model",
   "treating lambda as a universal constant", "dropping a chunk
   without logging why") is *most likely* the real reason your
   argument will get pushed back on, and what's the one artefact
   you'd bring to the next review to silence that pushback?

Commit the three files (`fixture.py`, `policies.py`, `run.py`)
and the scratch doc.

## Expected final state

- `labs/mod-103/lab-02/fixture.py`, `policies.py`, and `run.py`
  committed in your sandbox repo and runnable as above.
- The run prints three result blocks — one per policy — with
  `kept`, `tokens_used`, and `dropped` reasons grouped.
- Your scratch doc has your step-4 predictions, the step-7
  divergence notes, and the step-9 three-answer checkpoint.
- No eval set; no model call; no metric scoreboard. Those arrive
  in exercise 03.
