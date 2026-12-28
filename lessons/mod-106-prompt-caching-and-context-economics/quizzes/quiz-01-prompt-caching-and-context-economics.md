# quiz-01: Prompt Caching and Context Economics

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-106. The questions test whether you can *use* the three-
provider cache semantics, the four envelope-ordering rules, the
per-call budget-sheet layout, the chapter-04 decision-memo
routing, and the chapter-05 cooperation contract — not whether
you can recall exact wording.

## Prerequisites

- All six chapters read at least once:
  - `01-provider-cache-semantics.md`
  - `02-envelope-ordering-for-cache-hits.md`
  - `03-token-budget-sheet.md`
  - `04-cost-latency-quality-tradeoff.md`
  - `05-cooperation-with-inference-engineer.md`
  - `06-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 10 / 12; if
you miss a question, re-read the chapter named in the
explanation before moving on. The answer key at the bottom cites
the chapter each answer comes from.

## Questions

### 1. Your `ai-infra-inference-engineer` peer proposes two changes in the same review: (a) switching the paged-attention block size in the serving engine from 16 to 32 tokens, and (b) adding a 2,400-token tool-definition preamble to every request against a workload that currently serves ~300 concurrent sessions. Under the chapter-01 three-ownership-questions template, how do these route?

- A. Both are context-engineer work — any change that affects cache behaviour is yours.
- B. Both are inference-engineer work — they both touch the serving stack.
- C. (a) is inference-engineer work alone (it changes serving-side KV-cache geometry without changing the bytes the model reads). (b) is **jointly owned** per chapter 05: it changes the bytes the model reads (context side) *and* materially changes the warm-prefix working set on their servers (inference side). (b) forces a joint sign-off; (a) does not.
- D. Both require joint sign-off because they both affect latency.

### 2. You are evaluating whether to add a 3,000-token `cache_control` breakpoint on Anthropic's 1-hour TTL for a batch workload where the same prefix is re-read a few times per hour. The pricing page you captured in exercise 01 shows write multiplier `w = 2.0` (1-hour TTL) and read multiplier `r = 0.10`. Using the chapter-01 rule-of-thumb `break_even_N = (w - 1) / (1 - r)`, how many cache hits inside the TTL window are needed before the 1-hour TTL pays back versus the no-cache baseline?

- A. About 0.28 hits — it pays back from the first hit.
- B. About 1.1 hits — you need at least roughly two hits inside the TTL window for the 1-hour write premium to be worth it; a workload that reads the prefix only once per hour loses.
- C. Exactly 10 hits — the read multiplier `0.10` dictates it.
- D. The 1-hour TTL never pays back because write is always more expensive than read.

### 3. A teammate claims "Gemini `cachedContents` has the same two-number cost model as Anthropic — write premium up front, read discount after." Chapter 01 explicitly rejects this framing. What is the actual Gemini cost structure the chapter names, and why does it matter for the budget sheet?

- A. Gemini has only a read discount and no write cost, so the sheet needs fewer rows than Anthropic's.
- B. Gemini charges in three parts — a one-shot **create** cost proportional to cached content size, a **per-token-per-hour storage** accrual while the cache object is alive, and a **read discount** on hit. Chapter 03's sheet must break Gemini out into those three lines explicitly; a two-line (write + read) shape underestimates cost for envelopes that sit idle through most of the TTL.
- C. Gemini has a write premium identical to Anthropic's 1-hour TTL, so the sheets are interchangeable.
- D. Gemini's cost is fixed per request regardless of cache size, so no per-component breakdown is needed.

### 4. A reviewer looks at your Anthropic system preamble and finds this as the first line: `"You are a helpful assistant. The current time is 2026-12-28T14:03:11Z."` They argue "it's only 30 extra tokens — the discount on 3,000 cached tokens still wins by a wide margin." Chapter 02 names a specific reason this is wrong. What is it?

- A. The timestamp contains a colon, which breaks Anthropic's JSON serialiser.
- B. 30 extra tokens pushes the preamble below the minimum cacheable prefix, so the whole span is uncached.
- C. The timestamp changes on every call. The first differing token ends the cacheable span, so **the entire prefix after byte offset ~60 is invalidated on every call** — you do not get a 2,970-token hit and a 30-token miss; you get a zero-token hit. The fix (chapter 02, rule 4) is to push the timestamp into a per-turn slot below the cache boundary, or round it to a day-granularity constant.
- D. Anthropic's tokenizer rejects ISO-8601 timestamps.

### 5. You just rewrote the envelope per the chapter-02 four ordering rules and want to confirm no volatile bytes leaked above the cache boundary before measuring hit-rate. Chapter 02 names a cheap, mechanical audit. Which of the following *is* the audit it describes?

- A. Run the reordered envelope on 100 live calls and inspect the `usage.cache_read_input_tokens` field for a non-zero value.
- B. Render two consecutive envelopes for the same workload turn, **truncate both at the intended cache boundary, and `diff` the bytes**. Any delta above the boundary is a leak — timestamp, trace-id, unstable sort, or a rolling-summary-moving-too-often all show up as byte deltas in that diff.
- C. Set `cache_control` on every message in the request and let the SDK pick the right boundary.
- D. Run the Anthropic `messages.count_tokens` endpoint twice and check the counts match.

### 6. Your mod-105 selection policy prunes different tools on different turns — a semantic retriever picks the top-3 tools by relevance, so the exact tool block in the envelope varies per call. Hit-rate on the reordered envelope is well below what the chapter-02 cost model projected. Chapter 02 has a name for this failure mode and a specific fix. What is the right diagnosis?

- A. "Rolling summary every turn." Fix: roll the summary less often.
- B. "Retrieval-sorted-by-score above the boundary." Fix: move the retrieval block below the boundary.
- C. **"Tool catalogue churn."** The serialised tool block differs per call, so it ends the cacheable prefix every time. Fix per chapter 02 (building on mod-105 chapter 03): stabilise the shape by presenting the same tool catalogue for a session (or a well-defined phase of it) and only prune at designated boundaries — not per turn.
- D. "TTL too short." Fix: upgrade to the 1-hour TTL.

### 7. You are authoring the chapter-03 budget sheet for a Python application that ships against Anthropic. For your pre-call token estimate, which of the following is the authoritative measurement path at the time the chapter was written?

- A. Install the local Anthropic tokenizer package from PyPI and tokenize the serialised request offline.
- B. Use `tiktoken` with a `claude-sonnet-4-5` encoding and treat the result as exact.
- C. Call the server-side `messages.count_tokens` endpoint with the same `system`, `tools`, `messages`, and `cache_control` shape; its return value is Anthropic's own tokenizer number and the right pre-call measurement. The chapter notes the Python SDK dropped its bundled offline tokenizer at version 0.39.0, and no local equivalent to `tiktoken` currently ships for Python — the counting endpoint is the authoritative path.
- D. Multiply the character count by 0.25; tokenizer precision does not matter for budget-sheet purposes.

### 8. Chapter 03 says every modern provider invoice separates four line items that the sheet must mirror "line for line, or the numbers will not reconcile against the bill." Which of the following is **NOT** one of the four?

- A. Prompt (uncached input) — tokens in the per-call prompt not served from cache, charged at base input price.
- B. Completion (output) — tokens generated by the model, charged at output price.
- C. Cache write — tokens freshly written to cache on this call (Anthropic: write premium; OpenAI: no explicit premium; Gemini: create + per-hour storage).
- D. **Embedding (retrieval)** — tokens embedded by the retriever for the retrieval step. The retrieval-embedding line is a `rag-engineer` concern (mod-103), not a line on the chapter-03 per-call sheet, and conflating them with cache tokens makes the sheet un-reconcilable against the provider's `usage` object.

### 9. You wrote a cost / latency / quality decision memo scoring all four candidate moves (more context, smarter retrieval, fine-tune, different model) with real numbers from your workload. Your product lead reads it and says "I can't approve this — I don't know what I'm signing off on." Chapter 04 names one specific thing a memo needs that this one is missing. Which is it?

- A. A section quoting the Anthropic pricing page directly.
- B. The memo must **explicitly name which of the three dimensions (cost, latency, quality) dominates for this workload this quarter**, so product knows which trade-off they are approving. Each move scored on all three dimensions is necessary but not sufficient — without naming the dominant dimension, product cannot approve.
- C. A row for every retired model the provider ever shipped.
- D. A signed co-signature from `ai-infra-inference-engineer`.

### 10. Your decision memo's recommendation is move 3 — fine-tune the model against the workload's stable preamble. Chapter 04 is explicit about where this move routes. Which pair correctly names the approver(s) and the peer whose capacity the memo must account for?

- A. Approver: context engineer alone (you own slot 5 bytes). Peer capacity: none.
- B. Approver: `rag-engineer`. Peer capacity: `rag-engineer`'s backlog for a reranker.
- C. Approver: **product + `fine-tuning-engineer`**. Peer capacity: `fine-tuning-engineer` for scoping / training, plus data labelling. Chapter 04 says the fine-tune move is one you **defer sideways** — you route the question with the signals (stable-preamble size, specialised behaviour, prompt-bound quality ceiling, volume to amortise capex); you do not run it yourself.
- D. Approver: `ai-infra-inference-engineer` alone, since fine-tuning serves on the model server.

### 11. Two weeks after shipping the reordered envelope you see a divergence: your context-side telemetry reports billable hit-rate at 78% (healthy), but the inference-engineer peer reports GPU KV-cache occupancy for this workload as flat near zero — the serving stack is re-running prefill on most of those "cached" requests. Chapter 05 catalogues exactly this pattern. What is the diagnosis the chapter gives, and which side owns the follow-up?

- A. A byte-level leak above the cache boundary. Context side owns the fix via a chapter-02 rule-4 re-audit.
- B. **Billable hit-rate high, serving occupancy low.** The provider is counting the prefix as served from cache (billable side) even when the GPU-resident KV state has been evicted. On managed providers this can happen with multi-tier cache storage; on self-host it usually means eviction runs faster than TTL and the serving layer is re-prefilling to honour the API's advertised hit. Chapter 05 routes the follow-up to the **inference side**, discussed via the contract's escalation path.
- C. A workload-shape change. Both sides own the fix equally with no escalation.
- D. A bug in the `usage.cache_read_input_tokens` field; file a provider ticket.

### 12. Chapter 06 lists the five concrete deliverables mod-106 ships and the quality bar each must clear. A peer gives your deliverable 3 (the per-call budget sheet) a thumbs-down with the comment "the numbers may be right but there's no way to tell — you cite no sources and nothing in CI protects them." Which two chapter-06 bar items is the peer invoking?

- A. "Readable by a peer" and "Routed, not centralised."
- B. "Four-rule-compliant" and "Co-signed."
- C. **"Audit-dated" and "CI-wired."** Every artefact that cites provider pricing or model ids carries a capture date and the URL it was pulled from — prices and model ids drift, so an undated number is misinformation. And deliverable 3's price file must be pinned and under CI with a drift check against the sheet's estimate. Both bars are explicit in chapter 06 and together close the "numbers you can trust next quarter" loop.
- D. "Measured, not asserted" and "Readable by a peer."

## Answer key

1. **C.** Ch. 01's three ownership questions name exactly this split. Question 3 ("Does it change the serving-side behaviour of the model?") routes the paged-attention block size change to the inference engineer alone — it does not change the bytes the model reads and the context side "should not even have opinions on" KV-cache geometry per ch. 05. Question 1 ("Does it change the bytes the model reads before the cache boundary?") routes the tool-preamble change to the context side, but because the proposal would double the warm-prefix working set against a high concurrent-session count, ch. 05's "jointly" bucket applies and co-sign is required.

2. **B.** Ch. 01's break-even formula `break_even_N = (w - 1) / (1 - r)` with `w = 2.0` and `r = 0.10` gives `(2.0 - 1) / (1 - 0.10) = 1 / 0.9 ≈ 1.11`. The chapter states this result verbatim: "With `w = 2.0` (1-hour TTL) and `r = 0.10`, break-even sits near `1.1` — you need at least roughly two hits for the 1-hour TTL to be worth the write premium over base." Answer A (`0.28`) is the 5-minute TTL result (`w = 1.25`), which the chapter contrasts with this case.

3. **B.** Ch. 01's "Writes vs. reads — the Gemini math" section names "three moving parts, not two": create cost, per-hour storage, read on hit. The chapter then says: "Chapter 03's budget sheet must break Gemini out into those three lines explicitly; the Anthropic / OpenAI shape (write + read) is not sufficient to model Gemini cost." Idle envelopes accrue storage during the TTL regardless of whether anything reads them — the shape the sheet must mirror.

4. **C.** Ch. 02's "Rule 1 — Long-lived preamble before short-lived content" uses this exact example: `"You are a helpful assistant. The current time is 2026-12-01T18:04:13Z."` "invalidates every cache by moving the clock at byte offset ~60. Push the timestamp into a per-turn slot at the bottom." The underlying mechanism is the chapter's "one governing principle": "The first token that differs ends the cacheable span." Rule 4 ("Audit for leaks above the cache boundary") lists timestamp-in-system as the canonical first-row leak.

5. **B.** Ch. 02's rule 4 states the audit verbatim: "The audit is cheap: render two consecutive envelopes, truncate both at the intended cache boundary, `diff` the bytes. If there is any delta, you have a leak above the boundary." Answer A is a *measurement* of outcomes (useful, but downstream of the audit); the audit itself is byte-level, catches leaks before you even run a live call, and is the same audit the chapter-06 quality bar names as "Four-rule-compliant."

6. **C.** Ch. 02's "Rule 2 — Tool definitions before dynamic retrieval" names this directly: "`ToolSlot.pruned` is a cache risk, not just a quality knob. If your selection policy (mod-105 chapter 03) prunes different tools on each turn, the serialised tool block differs per call and the cache never hits. Stabilise the shape: present the same tool catalogue for a session (or a well-defined phase of it) and only prune at designated boundaries." The chapter's anti-pattern list names the failure mode "Tool catalogue churn."

7. **C.** Ch. 03's "Anthropic token counting endpoint" section states this verbatim: "The Anthropic Python SDK dropped its bundled offline tokenizer at version 0.39.0, and there is no currently shipped local tokenizer equivalent to tiktoken for Python — the server-side `messages.count_tokens` endpoint is the authoritative pre-call measurement." The endpoint accepts the same `system` / `tools` / `messages` / `cache_control` shape, and the chapter's caveats add: call it at envelope level (not in a hot inner loop), and reconcile against the post-call `usage` object.

8. **D.** Ch. 03's "The four line items" table names exactly four: prompt (uncached input), completion (output), cache write, cache read. The chapter says: "If you sum 'prompt + cache read + cache write + output' you should get back to the total billed input + output tokens for the call. Spot-check this on the first real call against the returned `usage` object." Retrieval-embedding tokens live inside the `rag-engineer`-owned retrieval pipeline (mod-103); they do not appear as a line on the provider's generation invoice and conflating them with the four line items breaks reconciliation against `usage`.

9. **B.** Ch. 04's "The decision memo — a template" section lists "Three things the memo must have," and the third is explicit: "**The recommendation names *which dimension dominates*.** If it does not, product cannot approve it: they do not know what trade-off they are signing off on." The chapter restates this in its summary: "The memo must name *which* of the three dimensions dominates. Without that, product cannot approve." The scored table and per-move deltas are necessary but not sufficient without the dominant-dimension sentence.

10. **C.** Ch. 04's "Move 3 — Fine-tune" says "Fine-tuning is the move your track **defers sideways** to `fine-tuning-engineer`. Your job is to decide whether to route the question there, not to answer it." The "Routing rules" table confirms: fine-tune requires approval from product + `fine-tuning-engineer`, with peer capacity for `fine-tuning-engineer` plus data labelling. The context-engineer side ships the chapter's signals (stable-preamble size, specialised behaviour, prompt-bound quality ceiling, volume) — not the fine-tune itself.

11. **B.** Ch. 05's "When the two numbers disagree — a short field guide" names this pattern first: "**Billable hit-rate high, serving occupancy low.** The provider is counting a prefix as served from cache (on the API billing side) even when the GPU-resident KV state had been evicted. … On managed providers this can happen with multi-tier storage behind it; on self-host, it is typically a sign that eviction runs faster than TTL and the serving layer is re-prefilling to honour the API's advertised hit. Discuss with the inference side." Chapter 05's "Escalation paths" section routes it to the inference-engineer peer via the contract.

12. **C.** Ch. 06's "Quality bar" lists seven items, two of which this peer is invoking: "**Audit-dated.** Every deliverable that cites provider pricing or model ids carries a capture date and the URL it was pulled from. Prices and model ids drift; an undated number is misinformation." And: "**CI-wired.** Deliverable 3's price file is pinned and under CI with a drift check. Deliverable 2's hit-rate instrumentation is wired to telemetry (mod-111 will consume it)." Together they protect the sheet's numbers from silent drift between the day it was authored and the next time someone reads it.
