# mod-106-prompt-caching-and-context-economics: Prompt Caching and Context Economics

**Estimated effort:** 12 hours

The sixth module of the Context Engineer track. Picks up slot 12
(the cache / economics layer across the envelope) of the mod-101
twelve-slot inventory and plugs cache-aware layout plus a
per-call token-budget sheet behind the assembler from mod-102.
Reads the three provider cache surfaces at specification depth —
Anthropic `cache_control` with 5-minute / 1-hour TTLs, OpenAI
automatic prompt caching, Google Gemini `cachedContents` — and
defends an envelope layout against the write-cost / read-savings
math on each. Reorders the envelope so provider caches actually
hit — long-lived preamble before short-lived content, tool
definitions before dynamic retrieval, stable system before
volatile user — and measures the hit-rate / cost / latency delta.
Authors a per-call token-budget sheet (prompt / completion /
cache-write / cache-read) that product can read, using
`tiktoken` for OpenAI and the Anthropic / Gemini counting
endpoints. Routes the cost / latency / quality trade-off —
more context vs. smarter retrieval vs. fine-tune vs. a different
model — with the data product needs to sign off. Defers depth
on KV cache / batching / speculative decoding to
`ai-infra-inference-engineer` (peer, level 30, Infra family) and
ships a co-signed cooperation contract with that peer.

## Learning objectives

- Read the provider prompt-cache semantics — Anthropic
  `cache_control` breakpoints + 5-minute / 1-hour TTL, OpenAI
  automatic prompt caching, Google Gemini context caching — and
  defend the layout of a real envelope against the write-cost /
  read-savings math.
- Order the envelope so provider caches actually hit — long-lived
  preamble before short-lived content, tool definitions before
  dynamic retrieval, stable system before volatile user — and
  measure the hit-rate / cost / latency delta.
- Account for token budget with `tiktoken` (OpenAI) and the
  Anthropic counting endpoint; author a per-call budget sheet
  (prompt / completion / cache-write / cache-read) that product
  can read.
- Decide the cost / latency / quality trade-off — more context
  vs. smarter retrieval vs. fine-tune vs. a different model —
  and route the decision with the data product needs to sign off.
- Defer deep KV-cache / batching / speculative-decoding depth to
  `ai-infra-inference-engineer` (peer, level 30, Infra family) and
  document the cooperation contract with that peer.

## Chapters

- [`01-provider-cache-semantics.md`](01-provider-cache-semantics.md)
  — the slot-12 surface: the two engineering surfaces (billable
  prefix vs. physical KV cache); the common denominator across
  providers; Anthropic `cache_control` with 5-minute and 1-hour
  TTLs; OpenAI automatic prompt caching with `prompt_cache_key`;
  Google Gemini `cachedContents` with explicit TTL; the
  comparison table; the break-even-N rule-of-thumb.
- [`02-envelope-ordering-for-cache-hits.md`](02-envelope-ordering-for-cache-hits.md)
  — the one governing principle (order by rate-of-change,
  ascending); the four rules (long-lived before short-lived; tool
  definitions before dynamic retrieval; stable system before
  volatile user; audit for leaks above the boundary); the
  before/after measurement protocol; a ten-line cost model; the
  named anti-patterns.
- [`03-token-budget-sheet.md`](03-token-budget-sheet.md)
  — the four line items on every invoice; counting tokens with
  `tiktoken`, the Anthropic `messages.count_tokens` endpoint, and
  the Gemini `countTokens` method; budgeting the output side with
  p95 completion and `max_tokens` ceiling; the sheet layout one
  row per component with cold-call and cache-hit columns; CI
  drift-check; three sheet variants — per-call, per-session,
  per-feature monthly.
- [`04-cost-latency-quality-tradeoff.md`](04-cost-latency-quality-tradeoff.md)
  — the decision belongs to product; the four moves (more
  context, smarter retrieval, fine-tune, different model) scored
  on cost / TTFT / E2E / quality / coupling cost; the decision
  memo template; the routing table naming which peer each move
  needs; three worked examples by dominant pressure (cost,
  latency, quality).
- [`05-cooperation-with-inference-engineer.md`](05-cooperation-with-inference-engineer.md)
  — why the seam is at the KV cache; the two sides named; the
  one-page cooperation contract template; the three canonical
  divergence cases (billable hit-rate vs. serving occupancy, and
  the "both good, latency bad" case); the deliverable.
- [`06-what-this-module-ships.md`](06-what-this-module-ships.md)
  — the five concrete deliverables and the quality bar they must
  clear.

## Exercises

- [`exercise-01`](exercises/exercise-01-read-three-provider-caching-docs-and-compare.md)
  — read the current Anthropic, OpenAI, and Google Gemini prompt-
  cache documentation; produce a side-by-side comparison note
  with captured write / read multipliers and minimum cacheable
  prefixes from each provider's live pricing / API pages.
- [`exercise-02`](exercises/exercise-02-cache-aware-envelope-ordering-rewrite.md)
  — take the workload you carried from mod-103 / mod-104 /
  mod-105; apply the chapter-02 four ordering rules; instrument
  `cache_hit_tokens`, `cache_write_tokens`, `input_tokens` on
  every call; run baseline vs. reordered; commit the delta
  table.
- [`exercise-03`](exercises/exercise-03-token-budget-sheet-authoring.md)
  — author the chapter-03 budget sheet for the same workload
  using the provider's tokenizer or counting endpoint; pin the
  price file; add the CI drift-check; reconcile against a recent
  real `usage` object.
- [`exercise-04`](exercises/exercise-04-cost-latency-quality-trade-off-decision-memo.md)
  — write the chapter-04 decision memo covering all four
  candidate moves against the workload; route to the right
  approvers (product, `rag-engineer`, `fine-tuning-engineer`,
  `ai-infra-inference-engineer` where applicable).
- [`exercise-05`](exercises/exercise-05-cooperation-contract-with-inference-engineer.md)
  — fill in the chapter-05 cooperation-contract template with the
  inference-engineer peer (or peer-equivalent in your
  deployment); co-sign; wire the reconciliation surface.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent content
  cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — Anthropic
prompt-caching docs and pricing, OpenAI prompt-caching docs and
pricing, Google Gemini context-caching docs and pricing,
`tiktoken`, the Anthropic / Gemini counting endpoints, the
`ai-infra-inference-engineer` peer track, vLLM / SGLang / TGI /
TRT-LLM serving-engine documentation for background on the KV
cache this module defers to.

## Next

Mod-107
([`../mod-107-window-management-and-compression`](../mod-107-window-management-and-compression))
picks up long-context layout, sliding windows, summarisation
ladders, LLMLingua / LongLLMLingua compression, and the long-
context benchmarks (RULER, LongBench) — the shape of the
envelope when the chapter-02 reorder still does not fit the
window. The cache-economics shipped here is a precondition for
mod-107's decisions: compression shrinks the stable-prefix pool
and shifts the budget sheet.

Mod-108 picks up quality evaluation when the reorder, TTL
choice, or compression ladder perturbs the envelope. Mod-109
picks up the injection surface over cached prefixes. Mod-110
picks up agent-loop cache behaviour — scratchpads are volatile;
which parts amortise. Mod-111 consumes the three billable
numbers from deliverable 2 (hit / write / read tokens) as
context-trace spans. Mod-112 picks up FinOps at program scope,
reading from the budget sheet delivered here.

The discipline shipped here — reorder, measure, budget, memo,
co-sign — is the baseline every subsequent module that touches
cost or latency reads against.
