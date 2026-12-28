# lab-01: Break-Even N and Amortisation By Hand

**Estimated effort:** 40 minutes

## Objective

Internalise the chapter-01 "is this cache worth paying for"
rule-of-thumb by computing break-even N for Anthropic's
5-minute and 1-hour TTLs on paper, then verifying your
prediction against a ~40-line Python calculator — no API keys,
no live model. By the end of the lab you will be able to answer
"given this stable-prefix size, this write multiplier, and this
read multiplier, how many hits before the cache pays back?"
without re-reading the chapter, and you will have a reusable
`amortise.py` helper you can lift into exercise 03's budget
sheet.

This lab is deliberately narrower than exercise 01. Exercise 01
reads the three provider docs, pins real `prices.yaml`
multipliers, and picks a provider to ship against. This lab
skips the provider-docs reading and drills only the amortised-
cost arithmetic — the single piece exercise 03 is most likely
to get subtly wrong (confusing the write-premium multiplier
with the first-call input multiplier, forgetting that reads are
a *fraction* of base input, and claiming savings for a workload
that only hits once at `w = 2.0`).

## Prerequisites

- `01-provider-cache-semantics.md` read end-to-end, in
  particular "The 'is this cache worth paying for' rule-of-
  thumb" and the published Anthropic multipliers
  (`w = 1.25` for 5-minute TTL, `w = 2.0` for 1-hour TTL,
  `r = 0.10` for reads, at the time of writing) and the OpenAI
  cache-read multiplier (`r = 0.5`). Verify the live pricing
  page before shipping real numbers.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-106/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the break-even formula from memory
  (`break_even_N = (w - 1) / (1 - r)`);
- point at a specific `(w, r)` pair and say "break-even sits
  near N = X.YZ, so the cache pays back from the Nth hit
  onwards";
- explain why the 5-minute TTL on Anthropic pays back from the
  *first* hit while the 1-hour TTL needs roughly *two* hits;
- explain why the same arithmetic on OpenAI (`w = 1.0`, i.e.
  no explicit write premium) means **any** reuse is a win and
  the operational risk of a bad reorder is "zero hit-rate,"
  not "negative savings";
- name why the Anthropic / OpenAI two-number shape does not
  apply to Gemini `cachedContents` without the per-hour
  storage line added back; and
- lift the `amortise(...)` and `break_even_N(...)` helpers
  into exercise 03 as the kernel of the per-call budget sheet.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-106
touch labs/mod-106/lab-01-amortise.py
```

### 2. Predict break-even on paper

Open a scratch doc. Fill in three rows of a table *before* you
touch any code. Use the chapter-01 formula
`break_even_N = (w - 1) / (1 - r)`.

| Policy                        | w (write mult) | r (read mult) | `break_even_N` | Pays back from … hit |
|---|---|---|---|---|
| Anthropic 5-minute TTL        | 1.25           | 0.10          |                |                      |
| Anthropic 1-hour TTL          | 2.00           | 0.10          |                |                      |
| OpenAI (automatic caching)    | 1.00           | 0.50          |                |                      |

Three things to think hardest about:

- For **Anthropic 5m** the numerator `w - 1 = 0.25` is small
  and `(1 - r) = 0.9` is close to 1. What does that say about
  where `break_even_N` lands relative to zero?
- For **Anthropic 1h** the numerator doubles to `w - 1 = 1.0`.
  How many hits do you now need?
- For **OpenAI**, chapter 01 says there is no explicit write
  premium (`w = 1.0`). What does the formula return, and what
  does that *mean* for a workload whose reorder accidentally
  dropped hit-rate to zero — is the cost higher, equal to, or
  lower than the no-cache baseline?

A fourth row to think about but deliberately NOT fill in:
Gemini `cachedContents`. Chapter 01 says "Gemini has three
moving parts, not two — a one-shot create cost, a per-token-
per-hour storage accrual, and a read discount." The two-number
`break_even_N` formula does not cover Gemini without the
storage line added back; the chapter is explicit that
"Chapter 03's budget sheet must break Gemini out into those
three lines explicitly; the Anthropic / OpenAI shape (write +
read) is not sufficient to model Gemini cost."

Write down your three `break_even_N` values. Step 5 compares
them against the actual calculation.

### 3. Implement `amortise()` and `break_even_N()`

Type (do not paste) the helpers below into
`labs/mod-106/lab-01-amortise.py`. The functions are a direct
translation of the chapter-01 and chapter-02 formulas.

```python
"""Lab 01 — break-even N and amortisation by hand.

Pure arithmetic from chapter 01's "is this cache worth paying
for" rule-of-thumb. No API keys, no live model. Prints a table
of per-call amortised cost over N hits for three TTL shapes;
shows where each one crosses the no-cache baseline.
"""

from dataclasses import dataclass


@dataclass(frozen=True)
class CachePolicy:
    """The two numbers that drive the chapter-01 arithmetic.

    Gemini's cachedContents model has a third line (per-hour
    storage) that this two-number shape does not cover — see
    chapter 01 and chapter 03.
    """
    label: str
    write_mult: float     # cache-write price vs. base input (e.g. 1.25 for Anthropic 5m)
    read_mult: float      # cache-read price vs. base input (e.g. 0.10 for Anthropic)


def break_even_N(policy: CachePolicy) -> float:
    """Minimum cache hits within the TTL window for the write
    premium to pay back versus the no-cache baseline."""
    # (w - 1) / (1 - r). If w == 1.0 the numerator is zero and
    # the cache pays back from the zeroth hit — any reuse is a win.
    return (policy.write_mult - 1.0) / (1.0 - policy.read_mult)


def amortise(stable_tokens: int, N: int, policy: CachePolicy) -> tuple[float, float]:
    """Return (with_cache_total, no_cache_total) over 1 cold call
    + N hits, measured in base-input-token equivalents for the
    stable prefix only.

      with_cache = stable * write_mult  +  stable * read_mult * N
      no_cache   = stable * 1.0 * (N + 1)     # all N+1 calls pay full input
    """
    with_cache = stable_tokens * policy.write_mult + stable_tokens * policy.read_mult * N
    no_cache   = stable_tokens * 1.0 * (N + 1)
    return with_cache, no_cache


POLICIES: list[CachePolicy] = [
    CachePolicy("Anthropic 5-minute TTL", write_mult=1.25, read_mult=0.10),
    CachePolicy("Anthropic 1-hour TTL",   write_mult=2.00, read_mult=0.10),
    CachePolicy("OpenAI (automatic)",     write_mult=1.00, read_mult=0.50),
]


if __name__ == "__main__":
    print("break-even N (writes vs. reads, chapter 01):\n")
    print(f"  {'policy':<28}  {'w':>5}  {'r':>5}  {'break_even_N':>14}")
    print("  " + "-" * 56)
    for p in POLICIES:
        print(f"  {p.label:<28}  {p.write_mult:>5.2f}  {p.read_mult:>5.2f}  "
              f"{break_even_N(p):>14.3f}")
```

Three invariants worth saying out loud as you type:

- `break_even_N` is **zero** when `w == 1.0` — there is no
  write premium to amortise. OpenAI sits on this line in the
  table above because its write side carries no explicit
  premium; the cost model is "pay full input once, pay the
  discounted read price thereafter," and any reuse is a net
  win.
- `break_even_N` is a **fractional number of hits**, not an
  integer. A result of `0.28` means the cache pays back
  somewhere on the way from zero hits to one hit — in
  practice, from the first hit onward. A result of `1.11`
  means you need at least two hits before savings beat the
  no-cache baseline.
- The formula uses the *stable-prefix* arithmetic only. It
  deliberately ignores the volatile tail, the output tokens,
  and (for Gemini) the per-hour storage cost. Chapter 03 adds
  those back when you turn the rule-of-thumb into a real
  budget sheet.

### 4. Run it

```bash
python labs/mod-106/lab-01-amortise.py
```

Expected output:

```
break-even N (writes vs. reads, chapter 01):

  policy                           w      r    break_even_N
  --------------------------------------------------------
  Anthropic 5-minute TTL        1.25   0.10           0.278
  Anthropic 1-hour TTL          2.00   0.10           1.111
  OpenAI (automatic)            1.00   0.50           0.000
```

Compare these against your step-2 prediction. The two
Anthropic rows match chapter 01's worked numbers verbatim:
"With `w = 1.25` and `r = 0.10`, break-even sits at about
`0.28` — the cache pays back from the *first* hit. With
`w = 2.0` (1-hour TTL) and `r = 0.10`, break-even sits near
`1.1` — you need at least roughly two hits for the 1-hour TTL
to be worth the write premium over base."

### 5. Plot the amortised-cost curve

Append the loop below to the same file to see, for a 3,000-token
stable prefix, where each policy's per-call amortised cost drops
below the no-cache baseline as `N` grows.

```python
    stable_tokens = 3000
    print(f"\namortised cost per call, stable_tokens = {stable_tokens}:")
    print(f"('<' marks a policy that beats no-cache at this N)\n")
    header = f"  {'N':>2}  "
    for p in POLICIES:
        header += f"  {p.label[:22]:>22}"
    header += f"   {'no_cache':>10}"
    print(header)
    print("  " + "-" * (len(header) - 2))
    for N in range(0, 6):
        line = f"  {N:>2}  "
        no_cache_total    = stable_tokens * (N + 1)
        no_cache_per_call = no_cache_total / (N + 1)
        for p in POLICIES:
            with_cache, _no_cache = amortise(stable_tokens, N, p)
            per_call = with_cache / (N + 1)
            marker = "<" if with_cache < no_cache_total else " "
            line += f"  {per_call:>21.1f}{marker}"
        line += f"   {no_cache_per_call:>10.1f}"
        print(line)
```

Expected shape (per-call token-equivalents; the `<` marker
flags "beats no-cache at this N"):

```
amortised cost per call, stable_tokens = 3000:
('<' marks a policy that beats no-cache at this N)

   N    Anthropic 5-minute TTL    Anthropic 1-hour TTL      OpenAI (automatic)     no_cache
   -------------------------------------------------------------------------------------------
   0                   3750.0                    6000.0                  3000.0        3000.0
   1                   2025.0 <                  3150.0                  2250.0 <      3000.0
   2                   1450.0 <                  2200.0 <                2000.0 <      3000.0
   3                   1162.5 <                  1725.0 <                1875.0 <      3000.0
   4                    990.0 <                  1440.0 <                1800.0 <      3000.0
   5                    875.0 <                  1250.0 <                1750.0 <      3000.0
```

Three points worth saying out loud:

- **Anthropic 5-minute** at `N = 0` is `3000 × 1.25 = 3750`,
  more expensive than the no-cache `3000`. At `N = 1` the
  per-call average is `(3750 + 300) / 2 = 2025`, already below
  `3000`. The crossover happens between `N = 0` and `N = 1`,
  consistent with `break_even_N = 0.28`.
- **Anthropic 1-hour** at `N = 0` is `3000 × 2.00 = 6000`. At
  `N = 1` the per-call average is `(6000 + 300) / 2 = 3150`,
  still above `3000`. At `N = 2` it drops to
  `(6000 + 600) / 3 = 2200`, below `3000`. Crossover between
  `N = 1` and `N = 2`, consistent with `break_even_N = 1.11`.
- **OpenAI** at `N = 0` is `3000 × 1.00 = 3000` — exactly the
  no-cache baseline, no premium paid. At `N = 1` it falls to
  `(3000 + 1500) / 2 = 2250`. This is the chapter-01 point:
  on providers with no explicit write premium, the only risk
  of a wasted cache is *operational* — a reorder that breaks
  prefix stability drops your hit-rate, but it does not make
  calls cost more than the no-cache baseline. On Anthropic it
  can.

### 6. Break it — assume OpenAI's no-write-premium shape on Anthropic

In `POLICIES`, change `Anthropic 1-hour TTL`'s `write_mult`
from `2.00` to `1.00`. Re-run step 4 and step 5.

```
  Anthropic 1-hour TTL          1.00   0.10           0.000
```

The `break_even_N` collapses to zero and the amortised-cost
column for the 1-hour policy starts at `3000` and drops below
immediately. That is the OpenAI arithmetic grafted onto
Anthropic numbers — and it is *wrong*. Chapter 01 names
Anthropic's write premium specifically: "A cache write costs
more than a normal input token, because the provider has to
allocate the prefix entry in addition to running the call. The
1-hour TTL costs more than the 5-minute TTL per cached token."
A budget sheet that silently assumes `w = 1.0` on Anthropic
will under-report cold-call cost by 100% at the 1-hour TTL
and 25% at the 5-minute TTL; the invoice will not reconcile.

Restore `write_mult=2.00` before continuing.

### 7. Break it — drop the read discount

In `POLICIES`, change the two Anthropic rows' `read_mult` from
`0.10` to `1.00` (i.e. pretend cache reads are billed at full
input). Re-run step 5.

The Anthropic per-call averages at every `N > 0` now equal
`(stable * w + stable * N) / (N + 1)`; for `w = 1.25` they
stay strictly above `3000`, and for `w = 2.0` they approach
`3000` from above as `N → ∞` without ever beating it. Neither
TTL ever crosses the baseline. The read discount is what makes
the cache worth having at all — the write premium exists only
to make this discount possible on subsequent hits. This is the
chapter-01 point: "Cache reads are cheaper than fresh input.
The entire point. The read-vs-write ratio is where the
economics live."

Restore `read_mult=0.10` before continuing.

### 8. Prepare the exercise-03 fixture

Copy the `CachePolicy` dataclass and the `amortise()` /
`break_even_N()` helpers into a fresh file
`labs/mod-106/amortise.py`. When you start exercise 03, import
these helpers in `budget/render_sheet.py` to compute the
"First call" and "Cache hit" columns of the per-call sheet off
a pinned `prices.yaml`. Also commit a tiny
`tests/test_amortise.py` that asserts:

- `abs(break_even_N(CachePolicy("5m", 1.25, 0.10)) - 0.2778) < 1e-3`;
- `abs(break_even_N(CachePolicy("1h", 2.00, 0.10)) - 1.1111) < 1e-3`;
- `break_even_N(CachePolicy("OpenAI", 1.00, 0.50)) == 0.0`;
- for any `w >= 1.0` and `0 <= r < 1`, `break_even_N >= 0`
  (the formula does not accidentally return a negative
  number).

You now have a deterministic, API-free regression test that
protects the chapter-01 arithmetic from silent drift.

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate proposes defaulting *every* workload to the
   Anthropic 1-hour TTL "because longer is always better."
   Using your break-even row for 1h, name the specific
   workload shape (hit-arrival cadence × session lifetime)
   where this is strictly a loss versus the 5-minute TTL — and
   name the chapter-02 anti-pattern this teammate is about to
   ship.
2. Your exercise-03 budget sheet lists a stable component at
   `cache_write` on the first call and `cache_read` on a hit
   (per chapter 03's example rows). Walk through which two
   multipliers from `prices.yaml` are applied to produce those
   two cells — and what would happen to each if your capture-
   date `prices.yaml` silently dropped the 5-minute-TTL
   `write_mult` row and the sheet fell back to the 1-hour
   multiplier.
3. Your platform peer argues "OpenAI's no-write-premium means
   we don't need a cache-write row on the budget sheet at
   all." Answer them in one sentence citing chapter 03's
   "four line items" discipline and why the row is still
   worth zero dollars *explicitly*, not silently omitted.

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-106/lab-01-amortise.py` exists, runs, and prints
  the break-even table and the amortisation curve. Step-6 and
  step-7 breakages were tried, observed, and reverted.
- `labs/mod-106/amortise.py` exists (the helper lifted out)
  and is ready to be imported by exercise 03's
  `budget/render_sheet.py`.
- Your scratch doc has your step-2 prediction table, your
  actual run observations, and the three-answer checkpoint
  from step 9.
