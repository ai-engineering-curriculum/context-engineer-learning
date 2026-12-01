# exercise-04: Cost / Latency / Quality Trade-Off Decision Memo

**Estimated effort:** 2 hours

## Objective

Write the chapter-04 decision memo for the workload you have been
carrying. Score all four candidate moves — more context, smarter
retrieval, fine-tune, different model — against your workload on
cost, latency (TTFT and E2E), and quality. Name which dimension
dominates. Route each move to the right approver per the chapter-04
routing table. Deliver a one-page memo a product lead can read in
10 minutes.

The deliverable is not "the best move for this workload." It is "I
measured the four moves against three dimensions, routed the
decision to the right peers, and gave product the data they need
to sign off on *one* of them."

## Prerequisites

- Chapter `04-cost-latency-quality-tradeoff.md` read.
- Exercise 02 complete (reorder delta table).
- Exercise 03 complete (budget sheet).
- Access to a second candidate model from your target provider
  (cheaper or more capable tier), and ideally one from a
  different provider.
- Some quality signal available — either a mod-108 eval posture
  started, or a smoke-pass/fail workload from earlier modules.

## What to produce

```
notes/mod-106/
  decision-memo.md
experiments/
  move1_more_context/
    variant.py                # specific added bytes (e.g., larger retrieval top_k)
    results.jsonl             # cost + latency + quality on same workload
  move2_smarter_retrieval/
    variant.py
    results.jsonl
  move4_different_model/
    variant_a.py              # cheaper / faster model
    variant_b.py              # larger / more capable model
    results.jsonl
scripts/
  run_move_experiments.py
```

(Move 3 — fine-tune — is a routing deliverable, not an
experiment you run in this module. See acceptance criteria.)

### `notes/mod-106/decision-memo.md` — the memo

Follow the chapter-04 template exactly. Required sections:

1. **Owner / approver / date.** Owner = you. Approver = the
   product lead (name a real person if you can; otherwise
   "$feature-lead").
2. **Status quo.** Current provider / model, per-session cost
   (from exercise 03), p50 TTFT and p95 E2E (from exercise 02's
   logs), current quality (mod-108 posture or smoke pass rate).
   One paragraph.
3. **Pressure.** Name which dimension product is asking about
   this quarter and the specific threshold ("p50 TTFT under
   300 ms"; "per-session cost under $0.15"; "quality on
   `<eval>` above 0.85"). One paragraph.
4. **Four candidate moves.** For each move, a short block:
   - What the move is (specific, not abstract).
   - Delta on cost, TTFT, E2E, quality (as measured, or routed
     per the routing table).
   - Peer / capacity required.
5. **Table.** Reproduce and fill in:

   | Move | $/session | TTFT p50 | E2E p95 | Quality | Coupling |
   |---|---|---|---|---|---|
   | current | | | | | — |
   | more context | | | | | you |
   | smarter retrieval | | | | | `rag-engineer` |
   | fine-tune | — | — | — | — | `fine-tuning-engineer` |
   | model A (cheaper / faster) | | | | | product |
   | model B (larger / more capable) | | | | | product |

   For "fine-tune," do not fill in numbers — the deliverable is
   a routing paragraph to `fine-tuning-engineer` with the
   signals the chapter-04 "Move 3" section lists.

6. **Recommendation.** One paragraph: which move wins, which
   dimension dominates, what product must sign off on
   explicitly.
7. **Rollout + rollback.** Two bullets.
8. **Review date.** 30-90 days out.

### `experiments/move*/` — the data behind the memo

For moves 1, 2, and 4, run a real experiment against the same
frozen workload from exercise 02:

- **Move 1 (more context):** Pick one concrete addition —
  `retrieval top_k: 5 → 10`, or `prior_turn_summary: 500 → 1000
  tokens`. Run the workload with and without.
- **Move 2 (smarter retrieval):** Add a reranker or tighten the
  selection policy. Keep byte budget constant. Run the workload
  both ways.
- **Move 4 (different model):** Pick two alternative models (one
  cheaper / faster, one larger / more capable). Run the workload
  on each. Keep the envelope and tool definitions constant.

Each experiment emits `results.jsonl` with one record per call:

```json
{"call_id": "...", "variant": "move1_more_context",
 "input_tokens": 12840, "cache_read_tokens": 10300,
 "cache_write_tokens": 0, "output_tokens": 820,
 "ttft_ms": 340.1, "e2e_ms": 2250.4, "cost_usd": 0.021,
 "quality_signal": {"selection_rate": 0.93, ...}}
```

### `scripts/run_move_experiments.py`

A single script that:

1. Loads `fixtures/<feature>_sessions.jsonl` from exercise 02.
2. Runs each variant end-to-end with the same determinism
   constraints as exercise 02.
3. Emits `experiments/move*/results.jsonl`.
4. Produces the memo's table by reading the jsonls.

## Steps

1. Read chapter 04. Pick the dimension product is asking about
   this quarter. If you do not know, ask them — the memo cannot
   be written without this.
2. Define each move concretely before running anything. Vague
   moves ("better retrieval") do not produce useful experiments;
   specific moves ("add Cohere Rerank as a second-stage pass")
   do.
3. Run moves 1, 2, and 4 against the frozen workload.
4. Produce the table. Fill in the memo sections in order.
5. For move 3, write the routing paragraph with the chapter-04
   signals: stable preamble size, whether behaviour is
   specialised, whether quality is prompt-bound, whether volume
   justifies capex.
6. Name the dominant dimension in the recommendation paragraph.
   Without naming it, the memo cannot be approved.
7. Have one peer read the memo and mirror the recommendation
   back in their own words.

## Acceptance criteria

- `notes/mod-106/decision-memo.md` contains all eight required
  sections.
- The table has real numbers for moves 1, 2, 4a, 4b. Move 3 is a
  routed paragraph, not numbers.
- Each numeric column of the table has a unit named in the
  header (`$/session`, `ms`, etc.).
- The "recommendation" paragraph explicitly names which of cost /
  latency / quality dominates and names the move that wins.
- "Rollout + rollback" bullets are concrete (e.g., "ship behind
  a feature flag at 10% for 48 hours, roll back by flipping
  flag"), not vague.
- The routing-to-peers list is consistent with the chapter-04
  routing table: `rag-engineer` is tagged if move 2 is
  recommended; `fine-tuning-engineer` is tagged for move 3's
  scoping; `ai-infra-inference-engineer` is tagged if any move
  materially changes the warm-prefix working set (chapter 05).
- Experiments are deterministic in the same sense as exercise 02.

## Stretch goals

- **Confidence interval, not point estimate.** Run each variant
  enough times to produce a 95% CI on cost and TTFT. Decisions
  made on single-trial numbers have bitten every team at some
  point.
- **Second quality signal.** If your mod-108 posture only reports
  one metric, pick a second (e.g., selection rate vs. argument
  grounding) and show that both move in the right direction.
  Quality is never one number.
- **Fine-tune routing memo.** Draft the actual email or document
  routing move 3 to the `fine-tuning-engineer` peer: the stable
  prompt bytes to transfer, the expected shrink, the capacity
  ask. Even if you do not send it, having it written is
  practice for when you do.
- **Variant 4c: multi-provider swap.** Add a candidate from a
  different provider. Note the cache-reset implication from
  chapter 01 — the first TTL window is all cold calls.
- **Append-mode memo.** When you revisit in 30-90 days, append
  an update rather than editing the original. The memo becomes
  a decision log over time.
