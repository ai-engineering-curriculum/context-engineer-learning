# Sliding Windows and Summarisation Ladders

## Motivation

Chapter 01 established the empirical floor: effective length is
usually shorter than advertised length, the middle of the window is
a dead zone, and task shape dominates length alone. The next three
chapters are the three families of surgical cuts that keep the
envelope inside its *effective* length.

This chapter covers the conversation-shaped case. The input is a
sequence of turns that grows monotonically — a chat history, an
agent trajectory, a long customer-support thread. The three
primitives you will install here:

- **Sliding-window buffer.** Keep the last N turns verbatim; drop
  the rest.
- **Summarisation ladder.** Keep a tiered set of summaries at
  decreasing fidelity, older turns compressed harder than newer
  ones.
- **Recursive summarisation.** Periodically rewrite "older-than-K"
  summaries into a shorter, colder meta-summary.

The three compose. A production assistant typically runs all
three at once. Chapter 03 picks up the document-shaped
counterpart (map-reduce); chapter 04 compresses what the ladder
has already pruned.

## The problem shape

```
turn 1   turn 2   turn 3   …   turn N-2   turn N-1   turn N   [current]
  ▲                                           ▲          ▲
  │                                           │          │
  ├── oldest; rarely referenced               │          └── latest; always load-bearing
  │                                           └── recent; often load-bearing
  │
  └── still occasionally load-bearing (user's original ask, agreed
      constraints, on-call details) — do NOT drop blindly
```

Two tensions drive the chapter:

- **Freshness vs. provenance.** The recent turns carry the state
  the model is reasoning over right now. The *oldest* turns often
  carry the premises the user set at the top of the session —
  requirements, constraints, agreed scope. A naive FIFO drop loses
  provenance; a naive "keep everything" overflows.
- **Resolution vs. density.** The more the ladder compresses, the
  more information fits — at the cost of resolution. Compression
  that collapses two specific names into "they" is cheap tokens
  but may be the delta that makes the model wrong on turn N.

Chapter 01's lost-in-the-middle result constrains the layout: the
summary blocks should not sit in the dead middle. The sliding
window at the *bottom* (next to the user turn) is the primary
read; the summary blocks either sit at the *top* (preamble-like)
or are placed before the sliding window such that the model sees
them as anchor context, not as the answer source.

## Primitive 1 — sliding-window buffer

The simplest useful primitive: keep the last *N* turns verbatim.
Drop anything older. Tunable by turn count, by token budget, or by
both.

```python
from dataclasses import dataclass
from collections import deque
from typing import Iterable

@dataclass(frozen=True)
class Turn:
    role: str          # "user" | "assistant" | "tool"
    content: str
    tokens: int        # counted via the provider's tokenizer, not estimated

class SlidingWindow:
    """FIFO buffer bounded by max_turns AND max_tokens, whichever bites first."""

    def __init__(self, max_turns: int, max_tokens: int):
        self.max_turns = max_turns
        self.max_tokens = max_tokens
        self._turns: deque[Turn] = deque()
        self._total_tokens = 0

    def append(self, turn: Turn) -> list[Turn]:
        """Append the turn, evicting oldest turns until under both limits.

        Returns the list of turns evicted on this append (callers typically
        hand these to the summariser in primitive 2).
        """
        evicted: list[Turn] = []
        self._turns.append(turn)
        self._total_tokens += turn.tokens
        while len(self._turns) > self.max_turns or self._total_tokens > self.max_tokens:
            old = self._turns.popleft()
            self._total_tokens -= old.tokens
            evicted.append(old)
        return evicted

    def render(self) -> list[Turn]:
        return list(self._turns)
```

The design choices hidden in those twenty lines:

- **Bound by both turn count and token count.** Turn count stops
  a session with ten screens of pasted logs from blowing the
  window on one turn; token count stops a session with a hundred
  short turns from blowing it on turn N. Either alone is wrong.
- **FIFO eviction returns the evicted turns.** The caller is
  expected to feed them to the summariser. If the sliding window
  silently drops turns and no summariser consumes them,
  provenance is lost. Chapter 01's "the user's original ask
  often matters at turn N" is specifically about this failure
  mode.
- **Token counts are measured, not estimated.** Use the provider's
  counting endpoint (mod-106 chapter 03) or the provider's
  tokenizer. "About 4 chars per token" drift will push the
  window over the effective-length cliff from chapter 01
  unpredictably.
- **No in-place mutation of past turns.** The buffer is append-only
  until eviction. Mutating a past turn invalidates any cached
  prefix that includes it; mod-106 chapter 02 explains why that
  destroys cache economics.

What a sliding window alone does **not** do:

- It drops without replacing. The system's memory of turn 3 is
  gone the moment it is evicted.
- It cannot represent "this early turn said something load-bearing
  for the entire session." The ladder primitive below is how you
  keep that signal.

For many applications — a short interactive chat, a code-review
bot — sliding window alone is enough. The ladder and recursive
summariser are what you add when sessions extend past the point
where the first turn still matters.

## Primitive 2 — summarisation ladder

A ladder is a tiered set of summaries at *decreasing fidelity*
over time:

```
┌──────────────────────────────────────────────────────────────┐
│  Tier 0 — SYSTEM / PREAMBLE (stable, cacheable, never summarised) │
├──────────────────────────────────────────────────────────────┤
│  Tier 1 — COLD SUMMARY (turns 1..k-m, compressed hard)             │
│          "User is debugging a stale-cache bug in their Kafka       │
│           consumer. Agreed to assume Python 3.12 and aiokafka     │
│           2.0. Constraints: no restarts of production."            │
├──────────────────────────────────────────────────────────────┤
│  Tier 2 — WARM SUMMARY (turns k-m..k-n, compressed lightly)        │
│          "Last ran `strace -p <pid>`, saw EAGAIN loop on fd 7.    │
│           Suspected consumer_lag metric. Tried bumping heartbeat   │
│           interval; no change."                                    │
├──────────────────────────────────────────────────────────────┤
│  Tier 3 — HOT TURNS (last N turns, verbatim — the sliding window) │
│          [user]    "Here is the current stacktrace..."             │
│          [tool]    read_file(...)                                  │
│          [assist]  "Looks like you are not calling commit()..."    │
│          [user]    "Right, let me check that."                     │
├──────────────────────────────────────────────────────────────┤
│  Tier 4 — CURRENT TURN (verbatim, the only turn the user typed    │
│           just now)                                                │
└──────────────────────────────────────────────────────────────┘
```

Shape to internalise:

- **Oldest = coldest = most compressed.** Fidelity decreases as
  you walk up the stack of past turns. The oldest turns are a
  one- or two-sentence summary; the newest are verbatim.
- **The sliding window sits at the bottom of the past.** Tier 3
  is primitive 1 above. Primitive 2's job is tiers 1 and 2.
- **Provenance anchors live in tier 1.** Original ask, agreed
  constraints, user identity details, decisions already made.
  These are the facts that break the session if lost.
- **Tier 0 is the stable preamble.** From mod-106 chapter 02:
  this is the cacheable prefix. The ladder is deliberately placed
  *below* tier 0 so tier 0 does not rotate with every tier
  rewrite.

### A rolling-ladder implementation sketch

```python
@dataclass
class LadderState:
    cold_summary: str        # tier 1
    warm_summary: str        # tier 2
    hot_window: SlidingWindow  # tier 3 (primitive 1)

    cold_tokens: int
    warm_tokens: int

def tick_ladder(state: LadderState, new_turn: Turn, summariser) -> LadderState:
    evicted = state.hot_window.append(new_turn)
    if not evicted:
        return state

    # Everything evicted from the hot window becomes warm.
    warm_additions = summariser.summarise(
        evicted,
        target_tokens=per_turn_warm_budget(evicted),
        keep="specific commands, constraints, decisions; drop filler"
    )
    new_warm = merge(state.warm_summary, warm_additions)

    # If warm is now over budget, demote its oldest tail into cold.
    if new_warm.tokens > state.warm_budget:
        to_cold, keep_warm = split_warm(new_warm, keep_tokens=state.warm_budget)
        new_cold_addition = summariser.summarise(
            to_cold,
            target_tokens=per_turn_cold_budget(to_cold),
            keep="user's original ask, named entities, constraints, final decisions"
        )
        new_cold = merge(state.cold_summary, new_cold_addition)
        return state.replace(warm_summary=keep_warm, cold_summary=new_cold)

    return state.replace(warm_summary=new_warm)
```

The design choices worth naming:

- **Summarisers run with explicit keep/drop instructions.** "Keep
  specific commands, constraints, decisions; drop filler" is the
  same instruction every time for a given tier. Drift in that
  instruction causes drift in what survives — the cardinal rule
  is: the ladder's content policy is written down.
- **Demotion is many-to-one.** Several warm sentences collapse
  into one cold sentence. The ratios (tokens per turn at each
  tier) are workload constants you measure; they are not
  heuristics you pick once and forget.
- **Warm → cold rewrite is idempotent-ish.** Running the cold
  summariser over `cold_summary + more_warm` should converge
  rather than drift. Primitive 3 below is the check that enforces
  this — recursive rewrite periodically.

### What to keep, per tier — the policy

A short checklist you install once per workload:

| Tier | Keep | Drop |
|---|---|---|
| **Tier 1 (cold)** | User's original ask. Agreed constraints. Named entities (names, IDs, paths, model ids). Decisions made. Deadlines. | Chit-chat. Intermediate tool-call outputs already acted on. Repeated clarifications. |
| **Tier 2 (warm)** | Last-N-turn specific commands and tool outputs that may still be referenced. Partial decisions in flight. | Phrases ("let's see", "ok, so"). Redundant restatements of tier-1 constraints. |
| **Tier 3 (hot window)** | Verbatim — nothing dropped inside a turn. | — |

Two anti-patterns from the field:

- **Summarising with "write a one-paragraph summary".** This
  overfits to whatever the model thinks "summary" means today.
  Write the keep/drop policy and pass it as a system instruction
  on every summarisation call.
- **Running the summariser with the sampling defaults.** The
  summariser call should be low-temperature, bounded
  `max_tokens`, and deterministic enough that running the ladder
  tick twice with the same input produces nearly the same
  output. Drift in summaries drifts cached prefixes.

## Primitive 3 — recursive summarisation

A ladder as described rewrites the cold tier *incrementally* — add
a new sentence whenever warm overflows. Two things go wrong over
time:

1. **Compounding noise.** Each incremental rewrite is an
   approximation of an approximation. Information that mattered
   two rewrites ago may have been silently dropped.
2. **Dangling references.** The cold summary names entities ("the
   payment service") that were only disambiguated in tiers that
   no longer exist.

Recursive summarisation is the periodic *full rewrite* of the cold
tier against a wider context than any single tick saw:

```python
def recursively_resummarise(state: LadderState, summariser) -> LadderState:
    """Periodic full rewrite of tier 1 from a richer input.

    Trigger conditions in production:
      - every K ladder ticks, or
      - when cold_tokens > ceiling * 0.9, or
      - when a quality signal (mod-108) regresses on a known probe
    """
    # Richer input: current cold summary + current warm summary + the
    # first few hot turns (which usually have user's original ask).
    source = (
        state.cold_summary
        + "\n\n"
        + state.warm_summary
        + "\n\n"
        + render_first_k(state.hot_window, k=2)
    )
    rewritten = summariser.summarise(
        source,
        target_tokens=state.cold_budget,
        keep="user's original ask, named entities, constraints, final decisions",
        instructions="Resolve pronouns to named entities. Flag any unresolved reference."
    )
    return state.replace(cold_summary=rewritten)
```

What this primitive earns:

- **Pronoun resolution.** The rewrite is explicitly instructed to
  replace "it" / "they" with the named entity. A cold summary
  that has been incrementally rewritten eight times drifts into
  pronoun soup; the rewrite forces that to collapse back.
- **Noise reset.** Compounding approximation stops compounding
  at the rewrite cadence.
- **Unresolved-reference flagging.** If the rewrite names an
  entity it cannot find definition for, surface the flag to the
  operator. This is often the signal that a load-bearing turn was
  evicted prematurely.

A sensible cadence in production: run the recursive rewrite every
~50 ladder ticks, or whenever a tier-1 budget threshold is
crossed. Running it on *every* turn is wasteful and destabilises
the cached prefix (mod-106 chapter 02 rule 1).

## Layout — where the ladder sits in the envelope

Chapter 01 constrains the layout. The U-shape says: do not put
the load-bearing content in the middle. The cache rules from
mod-106 chapter 02 say: stable goes above volatile.

A concrete envelope layout, top-to-bottom:

```
[tier 0]  SYSTEM PREAMBLE                           <- stable, cacheable, never touched
[tier 1]  COLD SUMMARY                              <- rewritten rarely; cacheable with care
[tier 2]  WARM SUMMARY                              <- rewritten every ~5–10 turns
[  ---  ]  TOOL DEFINITIONS (mod-105)               <- stable, cacheable
[  ---  ]  RETRIEVED CORPUS (mod-103, if any)       <- per-turn
[tier 3]  HOT TURNS (sliding window, verbatim)      <- per-turn
[tier 4]  CURRENT USER TURN                         <- per-turn, bottom of envelope
```

Two concrete rules that fall out of this layout:

- **Tier 1 / tier 2 sit above tool definitions and retrieval.**
  Load-bearing session memory goes above, not below, the
  retrieval block. This keeps the model from treating
  freshly-retrieved documents as authoritative over
  user-established constraints.
- **The sliding window sits immediately above the current user
  turn.** From chapter 01: the *end* of the context is a
  high-attention zone. Verbatim recent turns benefit from being
  there.

### Cache-economics interaction (reading back to mod-106)

Each ladder tier has a different cache profile:

- **Tier 0.** Immutable on the hour / day timescale. Prime
  `cache_control` breakpoint target (Anthropic), prime
  `cachedContents` body (Gemini), part of the long stable
  prefix (OpenAI).
- **Tier 1.** Rewritten rarely. A `cache_control` breakpoint
  after tier 1 is defensible when the recursive-rewrite cadence
  is slow relative to session traffic. Otherwise, the breakpoint
  burns on every rewrite.
- **Tier 2.** Rewritten every few turns. Below the typical cache
  boundary.
- **Tier 3 and 4.** Per-turn. Always below the cache boundary.

The practical ordering rule: **place cache breakpoints at the
boundary where the rewrite cadence crosses the TTL.** Tier 0 goes
inside the longest-TTL cache; tier 1 goes inside a shorter TTL;
tier 2 is uncached.

## Common failure modes

Four patterns you will see in review of a ladder in the wild:

1. **The cold summary grows.** Every incremental rewrite adds
   tokens; the summariser is too conservative in what it drops.
   **Signal:** `cold_tokens` curve bends up over a session.
   **Fix:** tighten the keep-policy, or add a cold-budget-hit
   trigger for recursive rewrite.
2. **Drift in named entities.** The cold summary refers to "the
   service", the hot window refers to the explicit name. The
   model is forced to reconcile the two. **Signal:** the model
   hedges or asks for clarification on something that was clear
   several turns ago. **Fix:** recursive rewrite with
   "resolve pronouns" instruction.
3. **Ladder leak into the stable prefix.** A dynamic tier
   accidentally sits inside the cacheable prefix (mod-106
   chapter 02 rule 4). Cache hit-rate collapses. **Signal:**
   `cache_read_tokens` dropping without a workload change.
   **Fix:** render two consecutive envelopes, truncate at the
   cache boundary, `diff` — the bytes above the boundary should
   be identical.
4. **Over-summarising recent turns.** The hot window is too small;
   the warm summary carries what the model needs *right now*; the
   model responds based on a paraphrase. **Signal:** the model
   gets specific commands or paths wrong that it used
   correctly two turns ago. **Fix:** enlarge the hot window
   first; compressing recent turns is the most expensive quality
   hit per saved token.

## Cost / quality — what to measure

When this chapter's output lands in a design review, four numbers
want to be on the table. Mod-108 picks the quality-signal
methodology up at depth; mod-111 picks the observability wiring
up.

- **Session p95 input tokens** — how big the envelope actually
  gets at the long tail. Guards against the "average looks fine,
  tail blows the window" case.
- **Ladder-tier token budgets** — tier 0 / tier 1 / tier 2 / tier
  3 — pinned, with alarms on drift.
- **Quality signal on a task-shape probe** — RULER multi-hop or
  LongBench multi-doc QA at the session-p95 length. Running the
  ladder *should not* cost quality against the no-ladder
  baseline when the baseline still fits the window; running the
  ladder *must* beat raw truncation when the baseline does not
  fit.
- **Cache hit-rate on tier 0 and tier 1.** From mod-106; this
  chapter's layout is designed to preserve both.

## What this chapter is *not* teaching

- **Not long-document reorganisation.** The ladder is for
  *conversational* histories, where the input has a time axis.
  For a single long document with no time axis, chapter 03's
  map-reduce is the right primitive.
- **Not token compression.** The ladder compresses by *rewriting*
  with a model; LLMLingua compresses by scoring and pruning
  tokens. Chapter 04 is that primitive.
- **Not external memory.** Mod-104 ships the memory-service
  surface. The ladder is in-context state, not persistent memory.
  A ladder entry that survives *across sessions* belongs in
  mod-104's memory store, not here.

## Summary

- Sliding window: keep the last N turns verbatim, drop the rest,
  bound by both turn count *and* token count, measured with the
  provider's tokenizer.
- Summarisation ladder: tiered compression over time; oldest is
  coldest; load-bearing constraints live in the cold tier; hot
  turns sit at the bottom of the envelope.
- Recursive summarisation: periodic full rewrite of the cold tier
  that resolves pronouns, resets compounding approximation, and
  flags unresolved references.
- Envelope layout: tier 0 on top, cold / warm below, hot window
  immediately above the current user turn — respecting both the
  lost-in-the-middle U-shape and mod-106's cache ordering.
- Cost / quality instrumentation lives on four numbers: session
  p95 tokens, per-tier budgets, task-matched quality probe, and
  cache hit-rate on the stable tiers.

Chapter 03 picks up the document-shaped counterpart: when the
input is a single long document (or a corpus of them) with no
natural conversation axis, map-reduce composition is the primitive
that fits.
