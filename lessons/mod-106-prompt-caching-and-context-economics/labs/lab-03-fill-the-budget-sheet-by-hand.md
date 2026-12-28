# lab-03: Fill the Per-Call Budget Sheet By Hand

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-03 per-call budget sheet by taking a
pre-canned set of token counts (as if returned by
`messages.count_tokens`) against a pinned mock `prices.yaml`
and computing every cell of the sheet by hand — then verifying
your answers against a ~70-line Python renderer. By the end of
the lab you will be able to read a budget sheet and point at
any cell and say "this is `tokens × multiplier × unit_price`,
and the multiplier came from *this* row of the price file,"
without re-reading the chapter. You will have a
`budget_fixture.py` + `render_sheet.py` pair you can lift into
exercise 03 so the full sheet renders from a counting-endpoint
result and a `prices.yaml`.

This lab is deliberately narrower than exercise 03. Exercise
03 counts tokens with the provider's real tokenizer or
counting endpoint, reconciles against a smoke batch of recent
`usage` objects, and wires a CI drift-check. This lab skips
the counting endpoint (hand-provided token counts) and the
smoke reconciliation (no live calls) and drills only the
chapter-03 layout and arithmetic — the single piece exercise
03 is most likely to get subtly wrong (confusing the write
multiplier with the "first call" cell for an *un*-cached
component, forgetting that the per-session row integrates one
cold call plus N hits, and omitting the output rows entirely
because "they don't move with cache").

## Prerequisites

- `03-token-budget-sheet.md` read end-to-end, in particular
  "The four line items," "Counting tokens before you pay," the
  per-call budget-sheet example table, and "Three sheet
  variants product usually wants."
- `01-provider-cache-semantics.md` read — you can recite
  Anthropic's write and read multipliers at the time of
  writing (`w = 1.25` for 5-minute TTL, `w = 2.0` for 1-hour
  TTL, `r = 0.10` for reads).
- Lab 01 complete — you have `amortise.py` and know
  `break_even_N` for the Anthropic 5-minute TTL is `~0.28`
  (pays back from the first hit).
- Python 3.11+. Standard library only.
- A scratch directory `labs/mod-106/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the four invoice line items (prompt / completion /
  cache write / cache read) and explain why each row of the
  sheet mirrors one of them;
- point at a per-call sheet cell and name the two inputs that
  produced it (tokens × multiplier at a given unit price);
- state the integration formula from "per call" to "per
  session" (`1 × cold + (N-1) × hit`) and apply it to one
  worked session shape;
- state the no-cache baseline (the same session × full input
  price on every call) and compute the savings percentage; and
- lift `BudgetFixture` + `render_sheet(...)` into exercise 03's
  `budget/render_sheet.py`.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-106
touch labs/mod-106/lab-03-budget-sheet.py
```

### 2. Author the fixture

Type (do not paste) the fixture below into
`labs/mod-106/lab-03-budget-sheet.py`. The envelope matches the
chapter-03 example: a Workload-X support agent on Anthropic
with a 5-minute ephemeral TTL, four cached components (system
preamble / tool definitions / session corpus / prior-turn
summary) and two uncached tails (recent verbatim turns /
current user turn). The token counts stand in for a
`messages.count_tokens` result; the prices stand in for a
pinned `prices.yaml`.

```python
"""Lab 03 — fill the per-call budget sheet by hand.

Pre-canned token counts + pinned mock prices.yaml. No live
tokenizer, no live model. Produces the chapter-03 per-call
sheet, the per-session row, the no-cache baseline, and the
savings percentage.
"""

from dataclasses import dataclass, field


# -- Pinned mock prices.yaml --------------------------------------------
# Verify these against the provider's live pricing page before
# shipping a real sheet; chapter 01 names the values at the time
# of writing.

# The chapter-03 sheet expresses every line as a multiplier
# against *base input price*. "output 5.0" means "output
# tokens cost 5× base input" (not 5× base output). This
# lets every cell be `tokens × multiplier × base_input_unit`.
INPUT_USD_PER_MILLION = 3.00     # Anthropic Sonnet-class illustrative; verify live
MULT = {
    "input":        1.00,   # base input multiplier
    "cache_write":  1.25,   # 5-minute TTL write premium (chapter 01)
    "cache_read":   0.10,   # read discount (chapter 01)
    "output":       5.00,   # output / input = 15.00 / 3.00 = 5.0
}


# -- Pre-canned component token counts (would come from
#    messages.count_tokens in exercise 03) ----------------------------

@dataclass(frozen=True)
class Component:
    name: str
    tokens: int
    cached: bool          # True = above cache boundary; False = below


COMPONENTS = [
    Component("System preamble",            tokens=1_800, cached=True),
    Component("Tool definitions",           tokens=3_400, cached=True),
    Component("Session corpus",             tokens=4_200, cached=True),
    Component("Prior-turn summary",         tokens=  900, cached=True),
    Component("Recent verbatim turns",      tokens=1_200, cached=False),
    Component("Current user turn",          tokens=  180, cached=False),
]

# Completion rows: p95 from a hypothetical mod-105 workload (would
# come from exercise 02's logs in real life).
COMPLETION_P95 = {
    "tool_call":    60,       # tool_use emits a few dozen tokens
    "final_answer": 800,
}

# Session integration: 14 turns, 5-minute TTL comfortably covers
# the whole session. Expected mix: 1 cold call + 13 cache hits.
TURNS_PER_SESSION = 14
```

Before you write the renderer, *pause and predict*. In a
scratch doc, draw a six-column table —
`component | tokens | multiplier (first) | $ (first) | multiplier (hit) | $ (hit)` —
and fill in each row by hand. Three cells to think hardest
about:

- **System preamble, first call.** Is the multiplier `1.00`
  (base input), `1.25` (cache write), or `0.10` (cache read)?
  Chapter 03's example table has this cell at `write 1.25 /
  read 0.10` for cached components — the first call pays the
  write premium.
- **Recent verbatim turns, first call AND hit.** Both columns
  are the same number. Why? Because the verbatim turns live
  below the cache boundary — they pay base input every call.
- **Completion rows (tool-call turn / final-answer turn).**
  Does cache affect output pricing at all? Chapter 03 is
  explicit: "output tokens and cache-write tokens do not get
  the discount." Both the first-call and hit columns for
  completion rows are *the same*.

A $-per-token ratio to internalise before you start:
`3.00 / 1_000_000 = 0.000003` per token at base input. So a
1,800-token system preamble at the `cache_write` multiplier
of `1.25` costs `1800 × 1.25 × 0.000003 = 0.00675 ≈ $0.0068`.
At the `cache_read` multiplier of `0.10` it costs
`1800 × 0.10 × 0.000003 = 0.00054 ≈ $0.0005`. Those are the
two cells for the "System preamble" row in the chapter-03
example sheet.

Fill in every row of the prediction table before step 3.

### 3. Implement the renderer

Append the renderer below to the same file. Type it out — the
cell-by-cell arithmetic is the drill.

```python
def _cost(tokens: int, mult: float) -> float:
    """tokens × multiplier × (base-input unit $ per token).

    Every line of the chapter-03 sheet — including output — is
    expressed as a multiplier against base input price. See the
    MULT dict for how `"output": 5.0` captures `output / input`.
    """
    unit_price = INPUT_USD_PER_MILLION / 1_000_000.0
    return tokens * mult * unit_price


def render_sheet() -> str:
    lines: list[str] = []
    lines.append("### Per-call budget — Workload X (anthropic / 5-minute ephemeral TTL)")
    lines.append("")
    lines.append("Mock prices.yaml (capture date: labs — not a real capture).")
    lines.append(f"Base input: ${INPUT_USD_PER_MILLION}/1M tokens; "
                 f"output = {MULT['output']}× base input.")
    lines.append("")
    lines.append("| Component | Tokens | Multiplier | $ per call (first) | $ per call (cache hit) |")
    lines.append("|---|---:|---|---:|---:|")

    input_subtotal_first = 0.0
    input_subtotal_hit   = 0.0

    for c in COMPONENTS:
        if c.cached:
            first = _cost(c.tokens, MULT["cache_write"])
            hit   = _cost(c.tokens, MULT["cache_read"])
            mult_col = f"write {MULT['cache_write']} / read {MULT['cache_read']}"
        else:
            first = _cost(c.tokens, MULT["input"])
            hit   = first        # below the boundary — no discount, no premium
            mult_col = f"input {MULT['input']}"
        input_subtotal_first += first
        input_subtotal_hit   += hit
        lines.append(f"| {c.name} | {c.tokens:,} | {mult_col} | ${first:.4f} | ${hit:.4f} |")

    lines.append(f"| **Input subtotal** | {sum(c.tokens for c in COMPONENTS):,} | | "
                 f"**${input_subtotal_first:.4f}** | **${input_subtotal_hit:.4f}** |")

    # Completion rows — same $ in both columns (output is uncached).
    for turn_shape, out_tokens in COMPLETION_P95.items():
        out_cost = _cost(out_tokens, MULT["output"])
        label = {"tool_call": "Completion — tool-call turn (p95)",
                 "final_answer": "Completion — final-answer turn (p95)"}[turn_shape]
        lines.append(f"| {label} | {out_tokens:,} | output {MULT['output']} | "
                     f"${out_cost:.4f} | ${out_cost:.4f} |")

    # Call totals — one per turn shape.
    for turn_shape, out_tokens in COMPLETION_P95.items():
        out_cost = _cost(out_tokens, MULT["output"])
        total_first = input_subtotal_first + out_cost
        total_hit   = input_subtotal_hit   + out_cost
        lines.append(f"| **Call total ({turn_shape} turn)** | | | "
                     f"**${total_first:.4f}** | **${total_hit:.4f}** |")

    # Per-session integration: 1 cold + (N-1) hits, final-answer shape.
    out_final = _cost(COMPLETION_P95["final_answer"], MULT["output"])
    cold = input_subtotal_first + out_final
    hot  = input_subtotal_hit   + out_final
    N = TURNS_PER_SESSION
    per_session_with_cache    = cold + (N - 1) * hot
    # Baseline: caching turned off entirely — every component at
    # base input, every completion at its output rate.
    per_session_no_cache_call = _cost(sum(c.tokens for c in COMPONENTS), MULT["input"]) + out_final
    per_session_no_cache      = N * per_session_no_cache_call
    savings_pct = (per_session_no_cache - per_session_with_cache) / per_session_no_cache * 100.0

    lines.append("")
    lines.append(f"**Per-session estimate (p95, final-answer shape, N = {N} turns).**")
    lines.append(f"1 cold call × ${cold:.4f}  +  "
                 f"{N - 1} cache hits × ${hot:.4f}  =  ${per_session_with_cache:.4f}")
    lines.append(f"No-cache baseline: {N} × ${per_session_no_cache_call:.4f}  =  ${per_session_no_cache:.4f}")
    lines.append(f"Savings vs. no-cache baseline: ~{savings_pct:.0f}%")
    return "\n".join(lines)


if __name__ == "__main__":
    print(render_sheet())
```

Three invariants worth saying out loud as you type:

- Cached components have **two different $-per-call cells**;
  uncached components have **the same $-per-call cell twice**.
  The first-call column for a cached row pays
  `write_mult = 1.25`; the hit column pays
  `read_mult = 0.10`. Chapter 03 names this directly: "If you
  sum 'prompt + cache read + cache write + output' you should
  get back to the total billed input + output tokens for the
  call."
- The **per-session row integrates `1 × cold + (N-1) × hit`**,
  not `N × some_average`. Averaging hides the cold-call write
  premium, which is the whole point chapter-01's `break_even_N`
  guards against.
- The **no-cache baseline** for the same workload is `N × (all
  components at full input × 1.0) + N × completion`. Chapter
  03's "Common sheet mistakes" names the pitfall "Baselining
  against 'no envelope,' not 'no cache.' The chapter-02
  ordering delta is the right baseline: same envelope, caching
  turned off."

### 4. Run it

```bash
python labs/mod-106/lab-03-budget-sheet.py
```

Expected output (numbers at four decimals; expect a
trailing-cent rounding of ~$0.0001 depending on your
platform's floating-point implementation):

```
### Per-call budget — Workload X (anthropic / 5-minute ephemeral TTL)

Mock prices.yaml (capture date: labs — not a real capture).
Base input: $3.0/1M tokens; output = 5.0× base input.

| Component | Tokens | Multiplier | $ per call (first) | $ per call (cache hit) |
|---|---:|---|---:|---:|
| System preamble | 1,800 | write 1.25 / read 0.1 | $0.0068 | $0.0005 |
| Tool definitions | 3,400 | write 1.25 / read 0.1 | $0.0128 | $0.0010 |
| Session corpus | 4,200 | write 1.25 / read 0.1 | $0.0158 | $0.0013 |
| Prior-turn summary | 900 | write 1.25 / read 0.1 | $0.0034 | $0.0003 |
| Recent verbatim turns | 1,200 | input 1.0 | $0.0036 | $0.0036 |
| Current user turn | 180 | input 1.0 | $0.0005 | $0.0005 |
| **Input subtotal** | 11,680 | | **$0.0428** | **$0.0072** |
| Completion — tool-call turn (p95) | 60 | output 5.0 | $0.0009 | $0.0009 |
| Completion — final-answer turn (p95) | 800 | output 5.0 | $0.0120 | $0.0120 |
| **Call total (tool_call turn)** | | | **$0.0437** | **$0.0081** |
| **Call total (final_answer turn)** | | | **$0.0548** | **$0.0192** |

**Per-session estimate (p95, final-answer shape, N = 14 turns).**
1 cold call × $0.0548  +  13 cache hits × $0.0192  =  $0.3048
No-cache baseline: 14 × $0.0470  =  $0.6586
Savings vs. no-cache baseline: ~54%
```

Compare this against your step-2 prediction table. The rows
to pay attention to:

- The **System preamble** cells (`$0.0068` / `$0.0005`) match
  the chapter-03 example table to four decimals. Good.
- The **Recent verbatim turns** cells are identical
  (`$0.0036` / `$0.0036`). That is the chapter-03 "Rule 3"
  reality: verbatim turns live below the cache boundary and
  pay input price on every call.
- The **savings percentage** lands near 54% against the
  true no-cache baseline (every call at base input, no write
  premium, no read discount). Chapter 03's worked example
  cites ~61%; that figure uses the *cold-call* cost as the
  no-cache baseline, which is a shortcut (the cold-call cost
  already pays the write premium). This lab uses the stricter
  "caching turned off entirely" baseline. Both answer the
  same question — "how much does the cache save?" — with the
  same sign and the same order of magnitude; the lab's number
  is the one you reproduce from first principles.

### 5. Break it — drop the output rows

In `render_sheet()`, comment out the two `for turn_shape, …`
loops that emit the completion rows and the call-total rows.
Leave everything else intact. Re-run.

The sheet now reports per-call input subtotals only
(`$0.0428` / `$0.0072`) with no sense of what a full call
actually costs. The chapter-03 "Common sheet mistakes" names
this pitfall by name: "**Omitting output pricing.** Output is
almost always the biggest unit cost. A sheet without an output
row is a vanity exercise." On the fixture above, the
final-answer completion contributes `$0.0120` per call — more
than the entire *hit* input subtotal and nearly a quarter of
the cold call. A product lead reading an output-free sheet
would compute per-session as `1 × $0.0428 + 13 × $0.0072 =
$0.1364` and underestimate the true per-session cost of
`$0.3048` by roughly 55% on this workload.

Restore the completion loops before continuing.

### 6. Break it — use the hit column multiplier on the cold column

In the `if c.cached:` branch, change the `first` line from
`MULT["cache_write"]` to `MULT["cache_read"]` (i.e. pretend
the first call also pays the read price — a common mistake
when someone forgets that the first call *writes* the cache,
not reads it). Re-run.

The "first call" column on every cached row collapses onto
the "cache hit" column (because `read_mult = 0.10` is now
being applied in both places), the cold-call total per call
drops from `$0.0548` to `$0.0192`, and the per-session total
drops from `$0.3048` to `14 × $0.0192 = $0.2688`. The sheet
now silently tells product "the cache is already paid for on
call 1 — no amortisation needed" and reports apparent savings
of `(0.6586 - 0.2688) / 0.6586 ≈ 59%` against the no-cache
baseline, vs. the true `~54%`. This is chapter-01's break-even
math inverted: the first call *always* pays the write premium
on Anthropic (or full input on OpenAI); the hit discount
applies *only* to subsequent calls within the TTL. A sheet
that charges the first call at `read_mult` under-reports cold
cost, under-reports break-even N, and over-reports savings.

Restore `MULT["cache_write"]` before continuing.

### 7. Break it — compute per-session as N × mean instead of 1 × cold + (N-1) × hit

Edit the per-session row in `render_sheet()` to compute
`N × ((cold + hot) / 2)` instead of `cold + (N-1) × hot`.
Re-run.

Per-session cost moves up sharply. On this fixture
`14 × ((0.0548 + 0.0192) / 2) = 14 × $0.0370 = $0.5180`,
versus the correct `$0.3048` — a ~70% over-report. Apparent
savings versus the no-cache baseline collapse from `~54%` to
`(0.6586 - 0.5180) / 0.6586 ≈ 21%`.

Chapter 03's per-session example line is explicit on this:
"Per-session estimate (p95). 1 × $0.055 + 13 × $0.019 = $0.30."
`1 × cold + (N-1) × hit` is the *correct* amortisation
accounting because the cold call happens exactly once per TTL
window and the hits happen `N-1` times. Any "mean" or
"typical-call" shortcut weights the cold call as if it
happened on `N/2` calls — in reality it happens on one — and
destroys the cold-call separation that `break_even_N` from
chapter 01 and lab 01 guards against.

Restore `cold + (N - 1) * hot` before continuing.

### 8. Prepare the exercise-03 fixture

Copy the `PRICES_USD_PER_MILLION`, `MULT`, `Component`,
`COMPONENTS`, `COMPLETION_P95`, `TURNS_PER_SESSION`, `_cost`,
and `render_sheet` symbols into a fresh file
`labs/mod-106/budget_fixture.py`. When you start exercise 03,
replace the hard-coded `PRICES_USD_PER_MILLION` and `MULT`
with a loader for the real `prices.yaml` (committed in
exercise 01), replace `COMPONENTS` with a call into
`count_envelope(...)`, and replace `COMPLETION_P95` with the
p95 numbers measured from exercise 02's logs. The
`render_sheet(...)` function body does not need to change.

Also commit a tiny `tests/test_budget_fixture.py` that
asserts, against the fixture-level numbers:

- `_cost(1_800, MULT["cache_write"])` is within `$0.0001` of
  `$0.00675`;
- `_cost(1_800, MULT["cache_read"])` is within `$0.0001` of
  `$0.00054`;
- `_cost(800, MULT["output"])` is within `$0.0001` of
  `$0.0120` (the output row — `800 × 5.0 × 3e-6`);
- the per-session total at 14 turns is within `$0.005` of
  `$0.3048`;
- the savings percentage is between 50% and 60%.

You now have an API-free regression test that protects the
chapter-03 arithmetic from silent drift and matches the
chapter-06 quality bar "Measured, not asserted."

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate proposes adding a seventh component — a 2,400-
   token observability block (mod-111-style trace) that sits
   *above* the cache boundary and does not change between
   calls. Compute the first-call and hit costs for this new
   row by hand using the fixture's prices and multipliers,
   and name one chapter-06 quality-bar item that would fail
   if the sheet omitted it.
2. The chapter-03 "Three sheet variants product usually wants"
   section names per-call, per-session, and per-feature-
   monthly cuts. On this fixture, assuming 10,000 sessions /
   day at 14 turns each, compute the per-feature *monthly*
   cost and the per-feature *monthly* savings vs. no-cache.
   One sentence naming the assumption the monthly cut depends
   on (chapter 03's "name the assumption" rule).
3. Your platform peer proposes extending the TTL to 1-hour
   (write multiplier `2.0`) on the grounds that "the session
   lasts longer than 5 minutes anyway." Recompute the cold
   call under `MULT["cache_write"] = 2.0` and decide whether
   the per-session total goes up, down, or stays flat on this
   14-turn workload — citing your lab-01 `break_even_N` for
   the 1-hour TTL.

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-106/lab-03-budget-sheet.py` exists, runs, and
  prints the per-call sheet with per-session row and ~61%
  savings. Step-5, step-6, and step-7 breakages were tried,
  observed, and reverted.
- `labs/mod-106/budget_fixture.py` exists and is ready to be
  imported by exercise 03's `budget/render_sheet.py`.
- Your scratch doc has your step-2 prediction table, your
  actual run observations across the three breakages, and the
  three-answer checkpoint from step 9.
