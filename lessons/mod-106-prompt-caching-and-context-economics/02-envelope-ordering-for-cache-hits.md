# Envelope Ordering So Caches Actually Hit

## Motivation

Chapter 01 read the three provider cache surfaces and named the
write-cost / read-savings math on each. That math only pays back if
the second call *actually hits* the cache written by the first.
Placing a `cache_control` block in the right position, calling
`cachedContents.create` with the right content, or letting OpenAI's
automatic caching find a long stable prefix — all of it depends on
the envelope being ordered so that the stable bytes come first and
the volatile bytes come last.

This chapter is the ordering rulebook. Three rules carry most of the
hit-rate. A fourth rule stops the common anti-patterns. And then a
measurement protocol: baseline vs. reordered envelope, same
workload, honest delta on hit-rate / cost / latency.

If chapter 01 was "what does each provider count as a cache hit,"
chapter 02 is "what sequence of bytes do I feed them so the hit
happens."

## The one governing principle

Every provider caches a *prefix*. The prefix is defined by equality
of serialised tokens starting at position 0. The first token that
differs ends the cacheable span. That is the whole mechanism.

Therefore:

> **Order the envelope by expected rate-of-change, ascending.**

What changes least often — the identity of the application, the
policies, the tool catalogue, the long-lived retrieved corpus —
goes at the top. What changes most often — the current user turn,
the most recent tool result, the ephemeral scratchpad — goes at the
bottom. Every item whose position violates that gradient is a
future cache invalidation.

The three sub-rules below are the operational consequences of this
one principle.

## Rule 1 — Long-lived preamble before short-lived content

The topmost bytes of the envelope should be the ones that will not
change at all for the duration you expect to amortise the cache
write over.

In mod-102 terms, slots 1 (system prompt), 2 (persona / role scaffold),
and the parts of slot 7 (memory) that are *global* to the subject
(e.g., the subject's long-term profile summary) belong at the top.
Slot 3 (the current user turn) and slot 4 (the most recent tool
result) belong at the bottom.

"Long-lived" is relative to the TTL you chose:

- A **5-minute Anthropic ephemeral cache** can amortise content
  that is stable for the lifetime of an interactive conversation:
  policies, persona, tool definitions, a corpus retrieved at the
  start of the session.
- A **1-hour Anthropic cache** amortises content that is stable
  across many conversations: platform-wide tool catalogues, a
  long-lived corpus for a batch workflow.
- A **Gemini `cachedContents` with explicit TTL** amortises content
  that is stable across tenants and sessions for a set time window,
  with storage cost (chapter 01) as the trade-off.
- **OpenAI's automatic cache** rewards the same ordering even
  without an explicit TTL: the backend will find the longest common
  prefix across your recent traffic and discount it.

Concretely, this rules out a few common shapes:

- **Timestamp in the system preamble.** `"You are a helpful
  assistant. The current time is 2026-12-01T18:04:13Z."` invalidates
  every cache by moving the clock at byte offset ~60. Push the
  timestamp into a per-turn slot at the bottom.
- **Request-id or trace-id in the system preamble.** Same
  anti-pattern, usually added "for debugging." Put it in metadata
  the provider does not include in the prompt (mod-111 covers the
  proper observability surface).
- **"Hello $name" in the first system line.** User-scoped data in
  the preamble is fine *if* you have a separate cache per user and
  that cache has enough traffic per user to amortise. For a
  tenant-wide cache, push the name below the breakpoint.

## Rule 2 — Tool definitions before dynamic retrieval

Tool definitions (slot 5, from mod-105) change much less often than
the chunks retrieved on this turn (slot 6, from mod-103) or the
memory promoted on this turn (slot 7, from mod-104). The order
should reflect that.

In the Anthropic Messages API the serialised order is already
`system` → `tools` → `messages`; putting the breakpoint after `tools`
(or inside `messages` on the stable prior-turn summary) caches the
tool block automatically. On Gemini, place `tools` into
`cachedContents.create` alongside `system_instruction` so the whole
stable spine is one cache object. On OpenAI, the automatic cache
will find the tool block as part of the longest common prefix as
long as you do not thread volatile content above it.

Two consequences from mod-105:

- **The `ToolDefinition.version` field on the chapter-01 contract is
  the cache invalidation key.** Any change to `name`,
  `description`, argument schema, or argument description bumps the
  version and invalidates the cache the next time the tool block
  renders. If you change descriptions mid-conversation (A/B tests,
  rollouts), you are paying the write premium every time; stage
  them to a bulk-rollover window.
- **`ToolSlot.pruned` is a cache risk, not just a quality knob.**
  If your selection policy (mod-105 chapter 03) prunes different
  tools on each turn, the serialised tool block differs per call
  and the cache never hits. Stabilise the shape: present the same
  tool catalogue for a session (or a well-defined phase of it) and
  only prune at designated boundaries.

If you are running the mod-105 behavioural-delta harness, the
tool-block token count on every `ToolDefinition` (and the resulting
`ToolSlot.tokens_used`) is *also* the chapter-01 "break-even N"
input for the tool block.

## Rule 3 — Stable system before volatile user

Inside slot 3 (the message history), the same ordering rule applies
one level down. Everything from the start of the conversation up
to the most recent *stable* summary goes before the volatile most
recent turns.

A workable shape:

```
[cached prefix]
  system preamble      ← rule 1
  tool definitions     ← rule 2
  retrieved-corpus block for this session   ← stable for the session
  prior-turn summary at the last breakpoint ← rolled periodically
[cache boundary — Anthropic: fourth cache_control marker]
[volatile tail]
  recent 2–4 turns verbatim
  current user turn
```

Operational notes:

- **"Summary + verbatim tail" beats "verbatim everything."** Mod-107
  will teach the summarisation ladder at depth. For caching, what
  matters is that the summary is *stable* between the rollovers
  (which only move the breakpoint forward, not backward) and the
  verbatim tail is small enough that the write premium on each
  turn is tolerable.
- **Roll the summary at coarse boundaries.** If you re-summarise
  every turn, the "summary" bytes shift every turn and the cache
  invalidates every turn. Roll every K turns, or every T tokens, or
  at explicit checkpoint events. The roll itself is a one-call
  write; the next K-1 calls hit the new prefix.
- **Scratchpads (ReAct, CodeAct, Reflexion) are volatile by
  design.** They belong in the volatile tail. If a scratchpad
  grows enough to be worth caching itself, consider summarising it
  into the stable prior-turn summary at a checkpoint (mod-107).

## Rule 4 — Do not leak volatile bytes above the cache boundary

The three rules above are stated positively ("put X before Y"). The
fourth is the negative version:

> **Audit every byte above your chosen cache boundary. If any of
> them can change between calls that are supposed to share the
> prefix, you have a cache leak.**

The common leaks, and where to look for them:

| Leak | Where it hides | Fix |
|---|---|---|
| Timestamps / dates in system or persona | `"You are a helpful assistant as of {today_iso}"` | Push below boundary, or use a rolled day-granularity constant |
| User id / session id / trace id | Logging-oriented template variables | Remove from prompt; carry on request metadata |
| Random tie-breaker in tool order | `tools.sort(key=hash)` or set iteration | Sort by stable key (e.g., `(category, name)`) |
| Retrieved chunks sorted by rank changing per call | Rank-ordered retrieval output above boundary | Move retrieved block below boundary, or stabilise by retrieval-cache |
| "Fresh" memory excerpt merged into preamble | A memory tool inserting into system each turn | Write into volatile tail, not above the breakpoint |
| Jinja whitespace drift | Template filters that strip whitespace inconsistently | Snapshot the rendered preamble and diff bytes between calls |
| Model-id or temperature baked into a prompt | "You are a gpt-5 model running at temperature 0.7" | Do not do this; the model does not need to know |

The audit is cheap: render two consecutive envelopes, truncate both
at the intended cache boundary, `diff` the bytes. If there is any
delta, you have a leak above the boundary.

## The four rules, operationalised

One envelope, with the rules applied:

```python
# Envelope shape for a tool-calling conversational agent, Anthropic.

system = [
    # Rule 1 + Rule 4: stable persona, policies, output-format rules
    # — no clocks, no ids, no random bits.
    {"type": "text", "text": STABLE_PREAMBLE,
     "cache_control": {"type": "ephemeral"}},
]

tools = TOOL_REGISTRY.render(
    provider="anthropic",
    slot=TOOL_REGISTRY.select(STABLE_STEP_CONTEXT),   # stable catalogue
)
# Rule 2: tool definitions sit between system and messages
# in the Anthropic serialisation; breakpoint above or on tools.

messages = []
# Rule 3: long-session, stable retrieval + prior-turn summary first
if SESSION_RETRIEVED_CORPUS:
    messages.append({"role": "user", "content": [
        {"type": "text", "text": SESSION_RETRIEVED_CORPUS,
         "cache_control": {"type": "ephemeral"}},   # breakpoint after corpus
    ]})
if PRIOR_TURN_SUMMARY:
    messages.append({"role": "assistant", "content": [
        {"type": "text", "text": PRIOR_TURN_SUMMARY,
         "cache_control": {"type": "ephemeral"}},   # breakpoint after summary
    ]})

# Verbatim recent turns + current user turn — NOT cached.
messages.extend(VERBATIM_RECENT_TURNS)
messages.append({"role": "user", "content": CURRENT_USER_TURN})
```

Four cache breakpoints, four stable layers, each one checked for
leaks. The verbatim-recent-turns tail pays input price on every
call, which is the correct trade-off: those bytes change too fast
to amortise.

For OpenAI the same envelope, serialised in the same order, will be
picked up by automatic caching — no explicit markers. For Gemini,
`STABLE_PREAMBLE`, the tools, and `SESSION_RETRIEVED_CORPUS` +
`PRIOR_TURN_SUMMARY` go into `cachedContents.create`; only
`VERBATIM_RECENT_TURNS` and `CURRENT_USER_TURN` go into the per-call
`contents`.

## Measuring the delta — a protocol

An ordering change without a measurement is a hunch. The protocol:

**Freeze the workload.** Pick a representative set of conversations
or sessions (≥ 30 traces; chapter 03 of your eval posture in
mod-108 will reuse these). Each trace is an ordered list of turns.

**Instrument the three numbers.**

- `cache_hit_tokens` — tokens served from cache on this call.
- `cache_write_tokens` — tokens newly written to cache on this
  call (Anthropic: `cache_creation_input_tokens`).
- `input_tokens` — the remaining (uncached) input tokens.

On Anthropic these come from the `usage` object on the response.
On OpenAI, `usage.prompt_tokens_details.cached_tokens` plus the
usual `prompt_tokens`. On Gemini,
`usage_metadata.cached_content_token_count` plus the per-call input
count. Normalise the three into one shape per call.

**Run baseline.** The envelope as-shipped — whatever current
ordering you have, probably with some leaks.

**Run the reordered variant.** Apply the four rules. Do not touch
anything else — same model, same temperature, same workload, same
retrieval results. (If the retrieval changes, you are measuring two
things at once.)

**Produce a table.**

| Metric | Baseline | Reordered | Δ |
|---|---|---|---|
| Hit rate (cache_hit_tokens / input_tokens, per call, mean) | | | |
| Mean input $ per call | | | |
| Mean total $ per call (incl. cache write + output) | | | |
| p50 time-to-first-token (ms) | | | |
| p95 time-to-first-token (ms) | | | |
| Quality (eval metric from mod-108 if available) | | | |

**Read the table.** The usual pattern:

- Hit rate climbs from "token-sized or zero" to "most of the
  prefix." That is the entire point.
- Mean input $ per call falls accordingly. Mean total $ falls by
  less (output tokens and cache-write tokens do not get the
  discount).
- p50 and p95 time-to-first-token (TTFT) drop noticeably on cache
  hits. The reduction is mostly on the prefill side; it is why
  product cares about this chapter.
- Quality should be unchanged. If it moved, something leaked (a
  reorder subtly changed the semantics) or the cache perturbed
  tool-use behaviour. Regress-test before shipping.

## A cost model in ten lines

For planning before the measurement, a minimal model per call:

```python
def per_call_cost(
    stable_tokens: int,       # bytes above the cache boundary
    volatile_tokens: int,     # bytes below (user turn, recent tail)
    output_tokens: int,
    input_price: float,       # $/token, base input
    write_mult: float,        # e.g., 1.25 for Anthropic 5m, 2.0 for 1h
    read_mult: float,         # e.g., 0.10 for Anthropic
    output_price: float,
    hit: bool,                # True on second+ call within TTL
) -> float:
    cached_part = stable_tokens * (read_mult if hit else write_mult)
    tail_part   = volatile_tokens * 1.0
    out_part    = output_tokens * (output_price / input_price)
    return input_price * (cached_part + tail_part + out_part)
```

And the across-session view, with `N` cache hits amortising one
write:

```python
def session_cost(stable_tokens, volatile_tokens, output_tokens,
                 input_price, write_mult, read_mult, output_price, N):
    first  = per_call_cost(stable_tokens, volatile_tokens, output_tokens,
                           input_price, write_mult, read_mult, output_price,
                           hit=False)
    hits   = sum(per_call_cost(stable_tokens, volatile_tokens, output_tokens,
                               input_price, write_mult, read_mult, output_price,
                               hit=True) for _ in range(N))
    return first + hits
```

Chapter 03 turns these into an actual product-readable budget sheet
for your workload. The point here is that the ordering rules
*cause* the `hit=True` branch to apply on calls 2..N+1 instead of
the `hit=False` branch applying every call.

## The common anti-patterns, by name

So you can call them out by name in a design review:

- **"Every call is a fresh prefix."** Timestamps, request-ids, or
  unstable ordering above the boundary. Fix with rule 4.
- **"Tool catalogue churn."** Pruning policy presents different
  tools on different turns. Fix with a stable-for-the-session
  policy per mod-105 chapter 03.
- **"Rolling summary every turn."** Summary bytes shift every
  turn; cache never hits. Fix with a coarser rollover cadence.
- **"Retrieval-sorted-by-score above the boundary."** The retrieval
  pipeline returns different ordering per call; move the retrieval
  block below the boundary, or stabilise rank.
- **"TTL too short."** 5-minute ephemeral on an agent workflow
  where turns arrive every 15 minutes. Upgrade to 1-hour (Anthropic)
  or `cachedContents` (Gemini).
- **"TTL too long."** 1-hour cache on an interactive feature where
  the preamble rotates every 10 minutes. Downgrade; the write
  premium does not pay back.
- **"Cache warm-up never happens."** A tool is meant to be cached,
  but the realistic first-user flow does not hit it. Add an
  explicit warm-up call at session start if the TTL justifies it.

## What this chapter is *not* teaching

- **Not the retrieval pipeline.** If reordering exposes that your
  retrieval output is unstable turn-to-turn, mod-103 covers the
  retrieval contract; this chapter just moves the retrieved bytes
  into a position where instability is survivable.
- **Not window / compression strategy.** If reordering reveals that
  the volatile tail is pushing the request over the window, mod-107
  picks up compression.
- **Not full cost modelling.** Chapter 03 is the proper budget
  sheet, with real provider numbers filled in. The model in this
  chapter is for sanity-check only.
- **Not quality evaluation.** Any reorder could, in principle, move
  behaviour. Mod-108 covers the eval harness. For this module,
  running a smoke against the mod-105 workload is the minimum
  check.

## Summary

- Prompt caches key on a prefix. The one governing principle is to
  order the envelope by rate-of-change, ascending — most-stable at
  the top, most-volatile at the bottom.
- Rule 1: long-lived preamble before short-lived content. Rule 2:
  tool definitions before dynamic retrieval. Rule 3: stable system
  before volatile user. Rule 4: audit for leaks above the cache
  boundary — timestamps, ids, unstable sort, rolling summaries.
- Measure the delta: freeze the workload, instrument
  cache-hit / write / input tokens per call, run baseline vs.
  reordered, read the table. Hit-rate, $/call, and p50/p95
  time-to-first-token should move; quality should not.
- A ten-line cost model is enough for planning; chapter 03 turns it
  into the real budget sheet product signs off.
- The anti-patterns — fresh-prefix-every-call, tool-catalogue
  churn, every-turn resummary, retrieval-sorted-above-boundary,
  wrong TTL — are nameable. Design reviews should surface them.

Chapter 03 picks up the per-call token-budget sheet — tiktoken, the
Anthropic counting endpoint, and a layout product can read.
