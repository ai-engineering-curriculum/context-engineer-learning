# exercise-01: Read Three Provider Caching Docs And Compare

**Estimated effort:** 2 hours

## Objective

Read the current Anthropic, OpenAI, and Google Gemini prompt-cache
documentation at specification depth. Produce a side-by-side
comparison note with the exact write-cost / read-savings
multipliers, minimum cacheable prefix sizes, TTL controls, and
observability surfaces captured from each provider's own live
pricing / API documentation, with capture date.

The deliverable is not "a blog post about caching." It is a
reference artefact you will cite from exercises 02, 03, and 04 —
numbers you measured against the live docs, not numbers you
remembered from a lecture.

## Prerequisites

- Chapter `01-provider-cache-semantics.md` read.
- Access to each provider's docs (links in `../resources.md`).
- Access to each provider's live pricing page.

## What to produce

```
notes/mod-106/
  provider-cache-comparison.md
  prices.yaml                   # pinned unit prices used by exercise 03
```

### `notes/mod-106/provider-cache-comparison.md` — the comparison note

Required sections:

1. **Capture date and sources.** The ISO date you read the docs,
   plus the URL you pulled each number from. Every row in the
   comparison table below has to trace to one of these URLs.

2. **The comparison table.** Reproduce and fill in the chapter-01
   semantics table with your captured numbers:

   | Axis | Anthropic | OpenAI | Google Gemini |
   |---|---|---|---|
   | Opt-in model (explicit / automatic / resource) | | | |
   | Max breakpoints / cache objects per call | | | |
   | Available TTLs (and defaults) | | | |
   | Write multiplier vs. base input (per TTL) | | | |
   | Read multiplier vs. base input | | | |
   | Minimum cacheable prefix (tokens, per model) | | | |
   | Where in envelope the cache applies | | | |
   | Observability field on `usage` | | | |

   For each cell: fill in the current best number from the live
   docs. For any cell whose answer varies by model or model
   family, break it out per model family rather than collapsing
   to a single number.

3. **The break-even arithmetic.** For your target provider, compute
   `break_even_N = (w - 1) / (1 - r)` using the captured multipliers.
   State the result in a sentence: "with write multiplier `w = X.YZ`
   and read multiplier `r = 0.AB`, the cache pays back from the
   Nth hit onwards." Do this for each TTL tier the provider offers.

4. **Observability in one paragraph.** For each provider, write
   one sentence naming the response-side field that lets you
   confirm a cache hit (e.g., `usage.cache_read_input_tokens` on
   Anthropic). This is the number you will instrument in
   exercise 02.

5. **Pick-one-provider decision, ≤ 150 words.** Which provider will
   you ship against in exercises 02-05, and why. Acceptable
   reasons: existing stack, workload fit (interactive vs. batch),
   observability needs. "It is what we use already" is a valid
   answer if you name it as such.

### `notes/mod-106/prices.yaml` — pinned unit prices

A checked-in file capturing the unit prices and cache multipliers
for the provider you will ship against. Shape:

```yaml
# captured 2026-12-01 from <URL>
provider: anthropic
model: claude-sonnet-4-5
input_per_million_tokens:   3.00     # verify
output_per_million_tokens: 15.00     # verify
cache_write_5m_multiplier:  1.25     # verify
cache_write_1h_multiplier:  2.00     # verify
cache_read_multiplier:      0.10     # verify
min_cacheable_tokens:       1024     # verify per model
notes: >
  Multipliers are per the Anthropic pricing page as of the capture
  date. The 1-hour TTL is in beta at capture time — confirm status
  before shipping.
```

Exercise 03's budget sheet reads from this file. Exercise 03's CI
drift-check guards it.

## What to read before touching the editor

- The chapter-01 "Anthropic — `cache_control` with 5-minute and
  1-hour TTLs" section.
- The current Anthropic prompt-caching documentation and pricing
  page (see `../resources.md`). Follow the live links; do not
  trust captured excerpts.
- The current OpenAI prompt-caching documentation and pricing
  page.
- The current Google Gemini context-caching documentation and
  pricing page.

## Steps

1. Open each of the three provider docs in parallel. Make sure you
   are on the *current* version of each — model ids and pricing
   move; a doc that's six months old may be wrong.
2. For each cell of the comparison table, read the source paragraph
   that answers it. Link the URL inline.
3. Fill in `prices.yaml` for the provider you will ship against.
4. Compute the break-even-N number by hand for your provider; put
   it in the note.
5. Spot-check: pick one provider you are *not* shipping against and
   explain in one sentence why your workload would be worse-fit
   there (e.g., "Gemini's per-hour storage cost does not fit this
   workload's bursty traffic shape"). This surfaces whether you
   actually read the three docs or only one.
6. Capture the date on the note and the price file.

## Acceptance criteria

- `notes/mod-106/provider-cache-comparison.md` contains all five
  required sections. Every row of the table traces to a cited URL.
- Capture date is present and in ISO format.
- Numbers in the table are current per the live docs on the capture
  date. (Spot-check: each number appears on the linked page.)
- `notes/mod-106/prices.yaml` is committed and parses as valid
  YAML. It names the provider, model id, input / output prices,
  cache multipliers, and minimum cacheable prefix.
- The break-even-N computation is shown with the actual
  multipliers filled in, not symbolic.
- The pick-one-provider paragraph names a concrete reason (not
  just "we use it").

## Stretch goals

- **All three providers wired for tokenization.** Install
  `tiktoken`, and set up throwaway client objects that can call
  `messages.count_tokens` and `countTokens`. You will use these
  in exercise 03; starting now surfaces any auth / SDK issues
  early.
- **Add a second model from your target provider.** Many providers
  have a cheap and a premium tier with different cache
  multipliers or minimum prefix sizes. Fill in a second
  `prices.yaml` for the alternative model you might consider in
  exercise 04.
- **Historical note.** If the provider has recently changed cache
  pricing (within the last 12 months), add a one-sentence
  changelog note. Prices-at-point-in-time is the kind of context
  future-you will thank you for.
- **A small drift scraper.** Write a 30-line script that reads
  `prices.yaml` and checks a few URLs on the pricing page for the
  same multipliers. CI in exercise 03 will reuse this.
