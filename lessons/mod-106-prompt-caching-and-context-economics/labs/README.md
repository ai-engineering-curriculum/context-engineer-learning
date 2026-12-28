# Labs for mod-106-prompt-caching-and-context-economics (Prompt Caching and Context Economics)

Guided, hands-on practice. Labs are shorter than exercises and
do not deliver module artefacts; they are drills that burn one
specific invariant from the chapters into muscle memory before
you tackle the longer exercises. Each lab produces a small
fixture or helper you can import into the matching exercise's
test suite.

- [`lab-01-break-even-n-by-hand.md`](lab-01-break-even-n-by-hand.md)
  — 40 minutes. Compute break-even N on paper for Anthropic's
  5-minute (`w = 1.25`) and 1-hour (`w = 2.0`) TTLs and for
  OpenAI's no-write-premium case, then verify against a
  ~40-line Python calculator that prints the amortisation curve
  over 1 cold call + N hits for a 3,000-token stable prefix.
  Deliberately flip the write multiplier to `1.0` (OpenAI-
  shape) on an Anthropic row and drop the read discount to see
  each break-even arithmetic failure surface. Drills the
  single piece exercise 03 is most likely to get subtly
  wrong (confusing the write-premium multiplier with the
  first-call input multiplier, forgetting that reads are a
  *fraction* of base input, and claiming savings for a workload
  that only hits once at `w = 2.0`). Produces an `amortise.py`
  helper for exercise 03's `budget/render_sheet.py`.
- [`lab-02-leak-audit-by-diff.md`](lab-02-leak-audit-by-diff.md)
  — 40 minutes. Author a toy envelope renderer with three
  deliberately seeded leaks — a wall-clock timestamp in the
  system preamble, a per-call trace-id in the persona line,
  and a random-sort tool list — then run the chapter-02 rule-4
  audit by rendering the same turn twice and diffing the bytes
  above the declared cache boundary. Fix each leak one at a
  time; watch the diff shrink from ~7 changed lines to zero.
  Drills the single piece exercise 02 is most likely to get
  subtly wrong (confirming hit-rate from
  `usage.cache_read_input_tokens` without first proving the
  prefix is byte-stable). Produces a `leak_audit.py` helper
  for exercise 02's `scripts/run_ordering_delta.py` and the
  chapter-02 rule-4 audit pasted into
  `notes/mod-106/ordering-delta.md`.
- [`lab-03-fill-the-budget-sheet-by-hand.md`](lab-03-fill-the-budget-sheet-by-hand.md)
  — 45 minutes. Take a pre-canned set of per-component token
  counts (as if returned by `messages.count_tokens`) against a
  pinned mock `prices.yaml` and fill in every cell of the
  chapter-03 per-call sheet by hand — write / read cells,
  input subtotal, completion rows at p95, call totals, and
  the per-session integration (`1 × cold + (N-1) × hit`) with
  a no-cache baseline. Deliberately drop the output row, flip
  the cold column to the read multiplier, and swap the
  integration to `N × mean` to see each chapter-03 "common
  sheet mistake" surface as a concrete misreporting of per-
  session cost. Drills the chapter-03 arithmetic exercise 03
  is most likely to get subtly wrong (confusing cold with hit,
  omitting output, under-integrating across the session).
  Produces a `budget_fixture.py` + `render_sheet(...)` pair
  importable by exercise 03's `budget/render_sheet.py`.
