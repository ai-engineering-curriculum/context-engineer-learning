# Labs for mod-107-window-management-and-compression (Window Management, Long Context, and Compression)

Guided, hands-on practice. Labs are shorter than exercises and
do not deliver module artefacts; they are drills that burn one
specific invariant from the chapters into muscle memory before
you tackle the longer exercises. Each lab produces a small
fixture or helper you can import into the matching exercise's
test suite, or (for lab 03) into the chapter-05 reconciliation
review step at hours 10–11 of the module's pacing.

- [`lab-01-effective-length-budget-by-hand.md`](lab-01-effective-length-budget-by-hand.md)
  — 40 minutes. Take a pre-canned RULER-style results table
  across three task shapes (single-NIAH, multi-value NIAH,
  variable tracking) and compute the per-task-shape effective
  length against the chapter-01 pass threshold on paper, then
  verify against a ~50-line Python calculator that also
  subtracts per-step overhead (instructions, examples,
  completion reservation, safety margin) to produce a
  `target_tokens` for `ChunkerConfig`. Deliberately substitute
  the advertised length for the effective length on a VT task
  to see the 26× over-shoot surface; deliberately drop the
  overhead subtraction to see the "chunk at 95% of effective
  length leaves no room" failure surface. Drills the two
  arithmetic steps exercise 03 is most likely to get subtly
  wrong (picking the effective length for the *map* task
  shape, not single-NIAH; subtracting overhead before
  deciding chunker target size). Produces an
  `effective_length.py` helper for exercise 03's `chunker.py`.
- [`lab-02-classify-session-into-ladder-tiers.md`](lab-02-classify-session-into-ladder-tiers.md)
  — 45 minutes. Take a canned 20-turn Kafka-consumer
  debugging transcript and classify each turn into tier 1
  (cold) / tier 2 (warm) / tier 3 (hot sliding window) per
  chapter 02's per-tier keep/drop policy, then render two
  consecutive envelopes (turn 21 and turn 22) and run the
  mod-106 chapter-02 rule-4 audit by diffing the bytes above
  the declared cache boundary. Deliberately declare the
  boundary at `"tools"` (above the rotating warm summary) to
  see "ladder leak into the stable prefix" surface as a
  non-empty byte diff; move the boundary to `"cold"` to see
  the diff clear. Deliberately move a tier-1 constraint into
  tier 2 to see the chapter-02 content-leak failure mode (one
  the cache audit does not catch) surface. Drills the two
  steps exercise 02 is most likely to get subtly wrong
  (mis-classifying session state into the wrong tier and
  leaving a ladder rewrite inside the cacheable prefix).
  Produces a `tier_policy.py` + `boundary_diff.py` pair for
  exercise 02's `src/mod107/ladder/`.
- [`lab-03-render-one-envelope-across-three-providers.md`](lab-03-render-one-envelope-across-three-providers.md)
  — 45 minutes. Take one hand-authored envelope (system
  preamble + three retrieved contracts + user question) and
  render it to Anthropic Claude's `<documents>`/`<question>`
  layout with `cache_control`, OpenAI's stable-prefix-first
  layout with `prompt_cache_key`, and Gemini's
  `cachedContents`-plus-per-call-`contents` layout — by hand,
  no SDK calls. Validate each render against chapter 05's
  three cross-provider rules (question at the end; stable
  above volatile; structure the long content). Deliberately
  put the question first on Claude, paste documents inside
  `system` on OpenAI, and recreate `cachedContents` per call
  on Gemini to see each provider's named chapter-05
  anti-pattern surface. Fills a deliberate gap: chapter 05
  is a review step at hours 10–11 of the module's pacing
  with no exercise, and this lab is the reconciliation
  harness that review step uses against exercise 02 / 03
  deliverables. Produces a `layout.py` helper
  (`render_claude`, `render_openai`, `render_gemini`)
  reusable at the chapter-05 reconciliation step.
