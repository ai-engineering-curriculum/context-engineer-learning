# exercise-03: Token Budget Sheet Authoring

**Estimated effort:** 2 hours

## Objective

Author the per-call token-budget sheet for the workload you
reordered in exercise 02, following the chapter-03 layout. Count
tokens with the provider's own tool (`tiktoken` for OpenAI, the
Anthropic `messages.count_tokens` endpoint, or Gemini
`countTokens`). Pin unit prices in a checked-in file (building on
exercise 01's `prices.yaml`). Wire a CI check that catches drift
between the sheet's estimate and the actual billed tokens observed
in smoke runs.

The deliverable is not "a spreadsheet with lots of numbers." It is
"a one-page markdown sheet product can read in a meeting, with
every number traceable to a tokenizer, a pricing page, and a real
`usage` object."

## Prerequisites

- Chapter `03-token-budget-sheet.md` read.
- Exercise 01 complete; `notes/mod-106/prices.yaml` committed.
- Exercise 02 complete; `logs/ordering-delta/` has real `usage`
  objects from recent calls.
- Provider tokenizer reachable: `tiktoken` installed, or Anthropic
  / Gemini SDK auth working for the counting endpoint.

## What to produce

```
notes/mod-106/
  budget-sheet.md
  prices.yaml                  # may already be from exercise 01
budget/
  count_envelope.py            # unified counting interface
  render_sheet.py              # emits budget-sheet.md
  smoke_reconcile.py           # compares sheet estimate vs. observed
tests/
  test_budget_sheet.py         # drift-check unit test
.github/workflows/             # or your equivalent CI config
  budget-sheet.yml             # weekly / per-PR drift job
```

### `notes/mod-106/budget-sheet.md` — the per-call budget sheet

Required sections, in this order:

1. **Header.** Workload name, provider / model, capture date,
   envelope reference (link to the reordered layout from exercise
   02).
2. **Per-call budget table.** The chapter-03 layout: one row per
   envelope component (system preamble, tool definitions,
   retrieved corpus, prior-turn summary, recent verbatim turns,
   current user turn), with token count, multiplier, and $-per-
   call in cold-call and cache-hit columns. Input subtotal.
   Completion rows for tool-call turn and final-answer turn
   (p50 / p95 from exercise 02's logs). Per-call total.
3. **TTL / cache policy.** Which TTL, how many breakpoints, where
   the summary rolls.
4. **Per-session estimate.** Mean turns per session (from exercise
   02), expected mix of cold vs. hit calls, per-session total.
5. **No-cache baseline.** The same workload without caching, to
   show the savings percentage.
6. **Three sheet cuts.** Below the per-call sheet, one short
   paragraph each for the per-session and per-feature-monthly
   cuts (chapter 03 "three sheet variants" section). The
   monthly cut uses an assumed sessions / day figure; name the
   assumption.
7. **Verified-against line.** Link to the reorder-delta table
   (exercise 02) and the smoke-reconcile output (see below).

### `budget/count_envelope.py` — unified counting interface

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class TokenCount:
    provider: str
    model: str
    input_total: int
    cache_read_expected: int        # tokens above a known cache boundary
    cache_write_expected: int       # tokens marked for cache write on this call

def count_envelope(
    provider: str, model: str, envelope: dict, cache_boundary: int
) -> TokenCount: ...
```

Implementations dispatch to `tiktoken` for OpenAI, to
`messages.count_tokens` for Anthropic, to `countTokens` for Gemini.
The `cache_boundary` argument is the token offset after which the
envelope is considered volatile (the last `cache_control` marker
on Anthropic, or the end of `cachedContents` on Gemini).

### `budget/render_sheet.py` — sheet renderer

Reads `prices.yaml`, runs `count_envelope` on a canonical envelope
for the workload, and emits the `budget-sheet.md` markdown. Does
not take any live SDK calls at render time — purely a function of
the pinned prices, the pinned envelope shape, and the pre-call
tokenizer / counting endpoint.

### `budget/smoke_reconcile.py` — observed-vs-estimate check

Reads a recent batch of `usage` objects (from exercise 02's
`logs/ordering-delta/`), sums input / cache-read / cache-write /
output per call, averages over calls, and compares against the
sheet's estimate. Emits a one-paragraph verdict:

```
Reconciliation for Workload X on 2026-12-01:
  Estimated input tokens / call: 11,680
  Observed mean input tokens / call: 11,820 (Δ +1.2%)
  Estimated cache_read tokens / call (steady-state): 10,300
  Observed mean cache_read / call: 10,210 (Δ -0.9%)
  Verdict: within ±5% drift threshold. No regeneration needed.
```

### `tests/test_budget_sheet.py` — CI drift test

A test that:

1. Imports the renderer and produces the sheet in memory.
2. Reads observed-usage data from a stable fixture (snapshotted
   from exercise 02).
3. Asserts `|observed_mean_input - estimated_input| /
   estimated_input < 0.05`.
4. Fails loudly with the actual delta if drift exceeds 5%.

Wire into your CI config so it runs on any change to `envelope/`,
`prices.yaml`, or `budget/`.

## Steps

1. Finalise `prices.yaml` from exercise 01 if you have not.
   Double-check the capture date.
2. Write `count_envelope.py`. Smoke-test it on one envelope
   render against the provider's counting endpoint; confirm the
   number matches the post-call `usage.prompt_tokens` for the
   same request within a small margin.
3. Write `render_sheet.py`. Produce a first draft of
   `budget-sheet.md`.
4. Run `smoke_reconcile.py` against exercise 02's logs. If drift
   is > 5%, debug (usually one of: wrong tokenizer encoding, cache
   boundary misidentified, a `cache_creation_input_tokens` row
   wasn't accounted for in the per-call-cost formula).
5. Add the three sheet cuts; add the `max_tokens` ceiling you
   are enforcing (chapter 03).
6. Wire `tests/test_budget_sheet.py` to CI.

## Acceptance criteria

- `notes/mod-106/budget-sheet.md` contains all seven required
  sections, with real numbers measured against your workload.
- Every token count in the sheet traces to the output of
  `count_envelope` (not hand-counted).
- Every $ figure traces to `prices.yaml`.
- `smoke_reconcile.py` prints a verdict with observed vs.
  estimated deltas; the deltas are within ±5%.
- `tests/test_budget_sheet.py` passes on current `main` and fails
  if you artificially increase the preamble token count by 15%
  without updating the sheet (spot-check: run it locally with a
  perturbed `prices.yaml` and confirm it fails).
- `prices.yaml` has a capture date in ISO format and a URL for
  each price field.
- The per-session row (not just per-call) is present. The
  monthly-cut assumption is named explicitly.

## Stretch goals

- **Two-provider sheet.** Produce the sheet for a second provider
  (the one you did *not* pick in exercise 01). Exercise 04's
  memo will thank you.
- **Per-tenant variance.** If your workload has multiple tenant
  classes with different envelope sizes, produce one sheet per
  class. The per-class breakdown often exposes which tenants
  are near the edge of the budget.
- **Cache-write amortisation chart.** Plot the per-call cost vs.
  cache-hit number over a full session. The slope of the curve
  shows how quickly a session reaches amortisation; useful for
  the exercise 04 memo.
- **Drift scraper.** Extend the exercise-01 stretch scraper to
  pull live prices into `prices.yaml.generated` and diff against
  the committed `prices.yaml`. Run weekly in CI; file an issue
  when the diff is non-zero.
- **Include observability tokens.** If your envelope has a
  mod-111-style trace / observability block, count those tokens
  too so the sheet is not systematically underestimating.
