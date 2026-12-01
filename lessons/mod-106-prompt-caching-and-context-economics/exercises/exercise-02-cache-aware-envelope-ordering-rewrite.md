# exercise-02: Cache-Aware Envelope Ordering Rewrite

**Estimated effort:** 3 hours

## Objective

Take the workload you have been carrying from mod-103 / mod-104 /
mod-105 (or an equivalent envelope in your sandbox repo). Apply the
chapter-02 four ordering rules. Instrument the three billable
numbers — `cache_hit_tokens`, `cache_write_tokens`, `input_tokens` —
on every call. Run the baseline (as-shipped) and the reordered
variant against the same frozen workload. Commit the
before-vs-after delta table and a short decision note.

The deliverable is not "a faster envelope." It is "I measured a
concrete reorder on real traces, saw the hit-rate move, and can
point at the numbers."

## Prerequisites

- Chapter `01-provider-cache-semantics.md` and chapter
  `02-envelope-ordering-for-cache-hits.md` read.
- Exercise 01 complete; `notes/mod-106/prices.yaml` committed.
- The provider SDK from exercise 01 wired and callable.
- A workload: at least 10 traced sessions (sequences of turns)
  against the mod-105 feature. Each session should be at least
  3 turns.

## What to produce

```
notes/mod-106/
  ordering-delta.md
envelope/
  layout_v1_baseline.py       # as-shipped layout
  layout_v2_reordered.py      # layout after the four rules
  cache_instr.py              # instrumentation adapter per provider
scripts/
  run_ordering_delta.py       # end-to-end runner
fixtures/
  <feature>_sessions.jsonl    # the frozen workload (≥ 10 sessions)
```

### `notes/mod-106/ordering-delta.md` — the decision note

Required sections:

1. **Scope and workload.** One paragraph: feature name, provider /
   model, number of traced sessions, mean turns per session.
   ≤ 100 words.
2. **The delta table.** Reproduce and fill in:

   | Metric | Baseline | Reordered | Δ |
   |---|---|---|---|
   | Hit rate (cache_hit_tokens / input_tokens, per call, mean) | | | |
   | Hit rate (per call, p50 / p95 over the workload) | | | |
   | Mean input $ per call | | | |
   | Mean total $ per call (incl. cache write + output) | | | |
   | p50 time-to-first-token (ms) | | | |
   | p95 time-to-first-token (ms) | | | |
   | Quality signal (smoke pass/fail or eval metric) | | | |

3. **Leak audit.** The chapter-02 rule-4 `diff` output for two
   consecutive baseline envelopes, and again for the reordered
   envelope. Paste the diff ranges or confirm "no delta above the
   cache boundary."
4. **Rule-by-rule rationale.** For each of the four rules, one
   sentence naming what you changed. If a rule required no change,
   say so and why.
5. **Decision.** One paragraph: did reordering ship? Any caveats?
   Was there a quality regression that requires a mod-108 follow-
   up? ≤ 150 words.

### `envelope/layout_v1_baseline.py` and `envelope/layout_v2_reordered.py`

Two renderers that produce the provider-ready request payload for
the same workload turn. Both share a function signature:

```python
def render(session_state: dict, current_turn: dict) -> dict: ...
```

Baseline is "whatever your current code does" — do not improve it
silently. Reordered applies the four chapter-02 rules.

### `envelope/cache_instr.py` — instrumentation adapter

Normalises the response-side cache numbers across providers into
one shape:

```python
@dataclass(frozen=True)
class CacheUsage:
    provider: str
    model: str
    input_tokens: int            # uncached input
    cache_read_tokens: int       # tokens served from cache
    cache_write_tokens: int      # tokens freshly written to cache
    output_tokens: int
    ttft_ms: float | None        # None if your SDK doesn't surface it

def record(resp, t0_ms: float) -> CacheUsage: ...
```

For Anthropic, read from
`resp.usage.cache_read_input_tokens` and
`resp.usage.cache_creation_input_tokens`. For OpenAI, from
`resp.usage.prompt_tokens_details.cached_tokens`. For Gemini, from
`resp.usage_metadata.cached_content_token_count`. Verify current
field names against the live docs as you wire them.

### `fixtures/<feature>_sessions.jsonl` — the frozen workload

At least 10 sessions, each at least 3 turns. One session per line
(JSON). Shape:

```json
{
  "session_id": "s-001",
  "turns": [
    {"role": "user", "content": "..."},
    {"role": "assistant_expected": "tool_call | final_answer"},
    {"role": "user", "content": "..."}
  ]
}
```

The turns do *not* have to be perfectly realistic. They have to
exercise a representative mix of tool-call turns and final-answer
turns, and their byte content has to be stable across runs
(determinism).

### `scripts/run_ordering_delta.py` — end-to-end runner

One script that:

1. Loads `fixtures/<feature>_sessions.jsonl`.
2. For each session, runs the baseline renderer against all turns
   in order, calling the provider and capturing a `CacheUsage`
   per call. Session isolation matters — do not let one session's
   warm cache help the next (sleep past the TTL, or use a fresh
   cache key where supported).
3. Repeats the same loop with the reordered renderer.
4. Computes the delta-table metrics and emits the table to
   `notes/mod-106/ordering-delta.md` (or stdout for you to paste).
5. Emits a JSONL log of all calls to `logs/ordering-delta/` for
   later replay (mod-111 will care).

Determinism: `temperature=0`, same seed if the provider accepts
one, `max_tokens` fixed per turn shape.

## Steps

1. Read chapter 02. Pick the workload. Commit `fixtures/*.jsonl`
   before making any changes to the renderers.
2. Instrument first. If you cannot read cache tokens off the
   response yet, you cannot measure anything. Wire
   `cache_instr.py` and smoke-test it on one call.
3. Run the baseline against the frozen workload. Commit the raw
   numbers.
4. Apply the four ordering rules to produce
   `layout_v2_reordered.py`. Do the chapter-02 rule-4 leak audit
   (render two consecutive envelopes, diff above the boundary).
5. Run the reordered variant.
6. Fill in the delta table. Write the decision note.
7. If the quality signal is "smoke pass/fail," define what the
   smoke is and show it passed both times. If you have a real
   eval metric (mod-108 posture started), cite it.

## Acceptance criteria

- `notes/mod-106/ordering-delta.md` contains all five required
  sections.
- The delta table has real numbers (not placeholders) from your
  workload.
- Hit rate on the reordered variant is strictly higher than the
  baseline. (If it is not, something is wrong — either the leak
  audit missed a drift, or the workload has no amortisation
  potential at this TTL. Diagnose; do not ship a non-result.)
- `envelope/cache_instr.py` returns a non-zero `cache_read_tokens`
  on at least one call in the reordered run.
- The leak-audit diff shows zero delta above the cache boundary
  on consecutive reordered calls. Paste the diff command in the
  note for reproducibility.
- `scripts/run_ordering_delta.py` is deterministic: two
  consecutive runs on the same fixture produce the same cache
  tokens (modulo any provider-side eviction between runs — note
  the caveat if applicable).

## Stretch goals

- **Run against a second TTL.** On Anthropic, run the reordered
  layout with 5-minute and 1-hour TTLs; compare per-session
  amortised cost. Which TTL wins depends on how fast turns
  arrive in your workload.
- **Instrument tool-block churn separately.** Count the
  `ToolDefinition.version` fingerprint on every call and break
  `cache_write_tokens` into "tool-block write" vs. "other
  write." A session that re-writes the tool block every call is
  a bug in your mod-105 selection policy.
- **Measure the three canonical anti-patterns.** Run three
  additional variants: one with a timestamp injected into the
  system preamble, one with a per-turn resummary, one with
  retrieval sorted by changing score above the boundary.
  Confirm each kills the hit-rate the way chapter 02 says it
  will. These negative results are worth committing.
- **Visualise hit-rate over session depth.** A chart of hit-rate
  per turn position shows where the cache warms up and where
  (if ever) it falls off. Useful for the exercise 03 budget
  sheet.
