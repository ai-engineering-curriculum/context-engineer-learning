# lab-02: Classify a Session Into Ladder Tiers By Hand

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-02 three-primitive ladder by taking a
20-turn canned session transcript, classifying each turn into
tier 1 (cold summary) / tier 2 (warm summary) / tier 3 (hot
sliding window) per the per-tier keep/drop policy — then
rendering the resulting envelope twice (turn 20 and turn 21)
and running the mod-106 chapter-02 rule-4 audit by diffing the
bytes above the cache boundary. No API keys, no live model. By
the end of the lab you will be able to point at a session state
item and say "cold / warm / hot, because rule X" without
re-reading the chapter, and you will have a reusable
`tier_policy.py` + `boundary_diff.py` pair you can lift into
exercise 02's `src/mod107/ladder/`.

This lab is deliberately narrower than exercise 02. Exercise
02 ships the chapter-02 primitives over the carried workload
end-to-end, with real before/after measurement. This lab skips
the live workload and the model entirely and drills only the
two steps exercise 02 is most likely to get subtly wrong:
mis-classifying session state into the wrong tier (e.g.,
dropping the user's original ask on eviction instead of
promoting it to cold) and leaving a ladder rewrite inside the
cacheable prefix (chapter 02's "ladder leak into the stable
prefix" failure mode).

## Prerequisites

- `02-sliding-windows-and-summarisation-ladders.md` read
  end-to-end, especially the per-tier keep/drop policy table
  and the four common failure modes.
- The mod-106 chapter-02 four envelope-ordering rules — in
  particular rule 4 ("audit for leaks above the cache
  boundary") — internalised. This lab reuses the mod-106 rule-4
  byte-diff audit against a ladder-rendered envelope.
- `03-map-reduce-over-long-documents.md` not required.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-107/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the per-tier keep-policy for tier 1 (user's original
  ask, agreed constraints, named entities, decisions,
  deadlines), tier 2 (last-N-turn specific commands and tool
  outputs still being referenced; partial decisions), and
  tier 3 (verbatim, nothing dropped inside a turn);
- point at a session state item and say which tier it belongs
  in, citing the specific rule that places it there;
- state why the ladder's hot and warm tiers *must* sit below
  the mod-106 cache boundary and why the cold tier sits
  inside only a shorter-TTL breakpoint, not the longest-TTL
  one;
- render two consecutive envelopes, truncate at the declared
  cache boundary, `diff` the bytes, and see "ladder leak into
  the stable prefix" surface as a non-zero diff — and fix it
  by moving the leaked block below the boundary; and
- lift the `tier_policy.py` and `boundary_diff.py` helpers
  into exercise 02's `src/mod107/ladder/`.

## Steps

### 1. Create the lab files

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-107
touch labs/mod-107/lab-02-ladder-tiers.py
touch labs/mod-107/lab-02-transcript.md
```

### 2. Read the canned 20-turn transcript

Write the following transcript into
`labs/mod-107/lab-02-transcript.md`. It is a Kafka-consumer
debugging session — the same shape chapter 02's primitive-2
ladder illustration uses, so the tier placement should mirror
the chapter.

```
Turn 01 [user]      "I need to debug a stale-cache bug in my Kafka
                    consumer. Target is Python 3.12 with aiokafka
                    2.0. Constraint: I cannot restart production.
                    Please help me isolate root cause."
Turn 02 [assistant] "Understood. Could you share the consumer
                    config and a recent stacktrace?"
Turn 03 [user]      "Config attached. Here's a recent stacktrace
                    [stack omitted for brevity]."
Turn 04 [assistant] "Looks like it's reading from an older offset.
                    Run `kafka-consumer-groups.sh --describe
                    --group payment-consumer` and share the lag."
Turn 05 [tool]      kafka-consumer-groups.sh output: consumer_lag
                    on partition 7 is 48,112; all others under 50.
Turn 06 [assistant] "Partition 7 is lagging badly. Let's trace the
                    consumer process. Please run `strace -p <pid>`."
Turn 07 [tool]      strace -p 1842 output: tight EAGAIN loop on fd 7.
Turn 08 [user]      "Yeah I see the EAGAIN loop. What now?"
Turn 09 [assistant] "Suspect a stuck socket. Try bumping
                    `heartbeat_interval_ms` to 5000."
Turn 10 [user]      "Done. No change."
Turn 11 [assistant] "OK, let's check whether commit is actually
                    firing. Can you share the consumer's commit
                    callback code?"
Turn 12 [user]      "Here's the callback [code omitted]."
Turn 13 [assistant] "I see — you're not calling `commit()` after
                    processing. Offsets are advancing in-memory
                    but never persisted; on redelivery you re-read
                    the same window."
Turn 14 [user]      "That sounds right. Should I call `commit()`
                    sync or async?"
Turn 15 [assistant] "async: it won't block the consumer loop.
                    Call `commit_async()` after every N successful
                    batches; N=10 is a reasonable starting point."
Turn 16 [user]      "Deadline: need this fixed by end-of-day
                    today (my on-call window ends then)."
Turn 17 [assistant] "Understood. Let's confirm the fix locally
                    first. Can you reproduce in a staging consumer?"
Turn 18 [tool]      staging consumer run: commit_async fixes the
                    lag; lag drops from 48k to 0 in 12 seconds.
Turn 19 [user]      "Great, confirmed in staging."
Turn 20 [user]      "What should I watch for when I roll this
                    out to production?"
```

Now, *on paper*, assign each turn to a tier for the ladder
state at the moment of turn 21 (hot window of 6 turns). Write
your classification table in the transcript file *before*
touching code:

| Turn | Tier (1 cold / 2 warm / 3 hot) | Rule that places it |
|---|---|---|
| 01 |   |   |
| 02 |   |   |
| … |   |   |
| 20 |   |   |

Chapter 02's per-tier keep-policy is the grader. Three
patterns to look for:

- **Turn 01** is the user's original ask with the three agreed
  constraints (Python 3.12, aiokafka 2.0, no production
  restarts). Chapter 02's tier-1 keep-policy: "User's original
  ask. Agreed constraints." → **tier 1 (cold).**
- **Turn 16** adds a new load-bearing constraint (deadline) 14
  turns into the session. By turn 21 it is old enough to have
  rotated out of the hot window, but it is a *decision /
  deadline*, which the tier-1 keep-policy preserves. → **tier 1.**
- **Turns 15–20** are within the hot window (6 turns before
  the current turn 21). → **tier 3 (hot, verbatim).**
- **Turns 04–14** are "last-N-turn specific commands and tool
  outputs that may still be referenced" (the strace output,
  the specific `heartbeat_interval_ms` trial, the
  `commit_async` recommendation). → **tier 2 (warm).**

Do not read the grader table below the lab until you have
written your own classification.

### 3. Implement `classify_turn()` and `render_envelope()`

Type (do not paste) the following into
`labs/mod-107/lab-02-ladder-tiers.py`. The first function is a
mechanical policy; the second is the chapter-02 envelope
layout.

```python
"""Lab 02 — classify a session into ladder tiers; audit cache boundary.

Pure code from chapter 02's per-tier policy and the envelope
layout. No API keys, no live model. Classifies a fixed 20-turn
transcript, renders the envelope at turn 21, then re-renders at
turn 22 and diffs the bytes above the declared cache boundary
to catch 'ladder leak into the stable prefix' (chapter 02
failure mode 3).
"""

from dataclasses import dataclass, replace
from enum import Enum


class Tier(Enum):
    COLD = 1        # tier 1 — rare rewrite, load-bearing session memory
    WARM = 2        # tier 2 — recent commands / tool outputs still referenced
    HOT = 3         # tier 3 — verbatim, last N turns


@dataclass(frozen=True)
class SessionItem:
    turn: int
    role: str        # "user" | "assistant" | "tool"
    content: str


# Chapter-02 keep-policy, encoded as a classifier.
# "Keep in tier 1" matches: original ask, agreed constraint, named
# entity + context, decision made, deadline.
TIER_1_KEYWORDS = (
    "original ask", "constraint", "deadline", "decision", "agreed",
)


def classify_turn(item: SessionItem, current_turn: int,
                  hot_window_size: int) -> Tier:
    """Place one session item into cold / warm / hot by chapter-02 policy.

    This is a toy classifier matched to the lab fixture; a real
    ladder uses a summariser (chapter 02 primitive 2) with the
    keep/drop policy as a system instruction, not keywords. The
    rule the classifier encodes is: hot = last N turns; cold =
    load-bearing session memory (original ask, constraints,
    deadlines, decisions); warm = everything else that has fallen
    out of the hot window.
    """
    if item.turn > current_turn - hot_window_size:
        return Tier.HOT
    lowered = item.content.lower()
    if any(k in lowered for k in TIER_1_KEYWORDS):
        return Tier.COLD
    if item.turn == 1:
        # Chapter 02: "User's original ask" lives in tier 1
        # regardless of whether the user said the word
        # 'constraint' out loud.
        return Tier.COLD
    return Tier.WARM


@dataclass(frozen=True)
class RenderedEnvelope:
    """The chapter-02 layout, rendered as explicit named blocks.

    Order is top-to-bottom, matching the chapter diagram:
        tier 0 (system preamble)
        tier 1 (cold summary)
        tier 2 (warm summary)
        tool definitions
        retrieval (if any)
        tier 3 (hot window, verbatim)
        tier 4 (current user turn)
    """
    system_preamble: str
    cold_summary: str
    warm_summary: str
    tool_definitions: str
    retrieval: str
    hot_window: str
    current_user_turn: str

    def render_above_cache_boundary(self, boundary: str) -> str:
        """Return everything above the declared cache boundary.

        `boundary` is one of 'system', 'cold', 'warm', 'tools',
        'retrieval' — the block the design has declared as the
        last stable block. The rule-4 audit diffs everything
        strictly above it between two consecutive renders.
        """
        order = [
            ("system", self.system_preamble),
            ("cold",   self.cold_summary),
            ("warm",   self.warm_summary),
            ("tools",  self.tool_definitions),
            ("retrieval", self.retrieval),
        ]
        out: list[str] = []
        for name, block in order:
            out.append(block)
            if name == boundary:
                return "\n\n".join(out)
        raise ValueError(f"unknown boundary {boundary!r}")
```

### 4. Render the envelope at turn 21 and turn 22

Append the driver below to the same file and run it.

```python
def summarise(items: list[SessionItem], tier: Tier) -> str:
    """Toy summariser: just concatenates the content.

    Real ladders use chapter-02 primitive 2 — a model call with
    the per-tier keep/drop policy as a system instruction. For
    this lab we only need byte-stable output across identical
    inputs, which concatenation gives us.
    """
    tag = "COLD" if tier is Tier.COLD else "WARM"
    return f"[{tag} SUMMARY]\n" + "\n".join(
        f"turn {i.turn} ({i.role}): {i.content}" for i in items
    )


TRANSCRIPT: list[SessionItem] = [
    SessionItem(1,  "user",      "I need to debug a stale-cache bug in my Kafka consumer. Target is Python 3.12 with aiokafka 2.0. Constraint: I cannot restart production."),
    SessionItem(2,  "assistant", "Could you share the consumer config and a recent stacktrace?"),
    SessionItem(3,  "user",      "Config attached. Here's a recent stacktrace."),
    SessionItem(4,  "assistant", "Looks like it's reading from an older offset. Run kafka-consumer-groups.sh --describe."),
    SessionItem(5,  "tool",      "consumer_lag on partition 7 is 48,112; all others under 50."),
    SessionItem(6,  "assistant", "Partition 7 is lagging. Run strace -p <pid>."),
    SessionItem(7,  "tool",      "strace output: tight EAGAIN loop on fd 7."),
    SessionItem(8,  "user",      "I see the EAGAIN loop. What now?"),
    SessionItem(9,  "assistant", "Suspect a stuck socket. Bump heartbeat_interval_ms to 5000."),
    SessionItem(10, "user",      "Done. No change."),
    SessionItem(11, "assistant", "Share the consumer's commit callback code."),
    SessionItem(12, "user",      "Here's the callback."),
    SessionItem(13, "assistant", "You're not calling commit() after processing. Offsets advance in-memory but never persist; on redelivery you re-read the same window."),
    SessionItem(14, "user",      "Should I call commit() sync or async?"),
    SessionItem(15, "assistant", "async. Call commit_async() after every N successful batches; N=10."),
    SessionItem(16, "user",      "Deadline: need this fixed by end-of-day (on-call window ends then)."),
    SessionItem(17, "assistant", "Confirm the fix locally first. Can you reproduce in staging?"),
    SessionItem(18, "tool",      "staging run: commit_async fixes lag; drops from 48k to 0 in 12 seconds."),
    SessionItem(19, "user",      "Great, confirmed in staging."),
    SessionItem(20, "user",      "What should I watch for when I roll this out to production?"),
]

HOT_WINDOW = 6
SYSTEM_PREAMBLE = "You are a senior infra engineer. Help the user debug their Kafka consumer. Cite specific commands."
TOOLS = "[TOOLS]\n- run_shell(command)\n- read_file(path)\n"
RETRIEVAL = ""   # none in this session


def build_envelope(current_turn: int, hot_window: int) -> RenderedEnvelope:
    cold: list[SessionItem] = []
    warm: list[SessionItem] = []
    hot:  list[SessionItem] = []
    for it in TRANSCRIPT:
        tier = classify_turn(it, current_turn, hot_window)
        if tier is Tier.COLD: cold.append(it)
        elif tier is Tier.WARM: warm.append(it)
        else: hot.append(it)
    return RenderedEnvelope(
        system_preamble=SYSTEM_PREAMBLE,
        cold_summary=summarise(cold, Tier.COLD) if cold else "",
        warm_summary=summarise(warm, Tier.WARM) if warm else "",
        tool_definitions=TOOLS,
        retrieval=RETRIEVAL,
        hot_window="\n".join(f"turn {i.turn} ({i.role}): {i.content}" for i in hot),
        current_user_turn=f"turn {current_turn} (user): [pending]",
    )


if __name__ == "__main__":
    env_21 = build_envelope(current_turn=21, hot_window=HOT_WINDOW)
    env_22 = build_envelope(current_turn=22, hot_window=HOT_WINDOW)

    print("=== Envelope at turn 21 — above the cache boundary ('tools') ===\n")
    print(env_21.render_above_cache_boundary("tools"))
    print("\n=== Envelope at turn 22 — above the cache boundary ('tools') ===\n")
    print(env_22.render_above_cache_boundary("tools"))
```

Expected output: two envelope blocks with system preamble,
cold summary (turn 1 + turn 16, since both match the tier-1
keep-policy), warm summary (turns 2–15 excluding 1 and the hot
window), and tool definitions. At turns 21 and 22, the
*hot-window* shifts by one, but the *cold* tier does not change
and the *warm* tier shifts by one item.

### 5. Run the chapter-02 rule-4 audit

Append the audit below to the same file:

```python
def boundary_diff(a: RenderedEnvelope, b: RenderedEnvelope,
                  boundary: str) -> list[str]:
    """Mod-106 chapter-02 rule-4 audit lifted into mod-107 chapter-02.

    Render two envelopes for consecutive turns, truncate both at
    the declared cache boundary, and return the line-level diff.
    Any output here is a leak above the boundary (chapter 02
    failure mode 3: 'ladder leak into the stable prefix').
    """
    import difflib
    left  = a.render_above_cache_boundary(boundary).splitlines()
    right = b.render_above_cache_boundary(boundary).splitlines()
    return list(difflib.unified_diff(left, right, lineterm=""))


    diff = boundary_diff(env_21, env_22, "tools")
    print("\n=== Rule-4 audit: bytes above 'tools' boundary, turn 21 vs 22 ===\n")
    if diff:
        for line in diff:
            print(line)
    else:
        print("(no delta — cache boundary clean)")
```

Expected: a non-empty diff because the **warm summary rotates
between turn 21 and turn 22** (turn 15's content falls out of
the hot window and into the warm tier). Chapter 02 names this
pattern — the warm summary rewrites every ~5–10 turns, and it
sits inside the cacheable prefix if you declared the boundary
at `tools`. The fix is to move the cache boundary: the warm
summary should be **below** the boundary, not above.

### 6. Fix the boundary and re-run the audit

Change the `boundary_diff(...)` call to use `"cold"` instead of
`"tools"`:

```python
    diff = boundary_diff(env_21, env_22, "cold")
```

Re-run. Expected:

```
=== Rule-4 audit: bytes above 'cold' boundary, turn 21 vs 22 ===

(no delta — cache boundary clean)
```

The diff is empty: the system preamble and the cold summary
(turn 1 + turn 16) are byte-identical between turns 21 and 22.
This is the chapter-02 placement rule: "Tier 0 goes inside the
longest-TTL cache; tier 1 goes inside a shorter TTL; tier 2 is
uncached." A boundary at `"tools"` includes the warm tier,
which rewrites every few turns, and burns the cache on every
rotation. A boundary at `"cold"` is stable for ~50 ticks (the
recursive-rewrite cadence), which is what makes it the correct
breakpoint position for a shorter-TTL cache.

### 7. Break it — move a tier-1 item into the warm summary

In `classify_turn(...)`, remove `"original ask"` and `"deadline"`
from `TIER_1_KEYWORDS` and remove the `item.turn == 1` branch.
Re-run the audit with the `"cold"` boundary:

```
(no delta — cache boundary clean)
```

The audit still passes — the cold tier is now empty, the warm
tier absorbs turn 1 and turn 16, but the cache boundary is
still above everything that rotates. **The audit does not
catch this failure.** The failure is a different chapter-02
failure mode — "over-summarising load-bearing early turns" —
which costs *quality*, not cache. Specifically: the user's
original constraints (Python 3.12, no production restarts) and
the deadline now sit in the warm tier, which may be dropped on
the next rewrite into cold with the full warm keep-policy
applied (which drops "redundant restatements of tier-1
constraints" — but tier 1 is empty, so the constraint has
nothing to anchor against and may be dropped entirely).

This is why chapter 02 says the per-tier keep-policy is
written down as a system instruction, not left to drift. The
audit in step 5 catches *cache* leaks, not *content* leaks.
Restore the tier-1 keywords and the turn-1 branch before
continuing.

### 8. Prepare the exercise-02 fixture

Copy `Tier`, `SessionItem`, `classify_turn(...)`, and
`RenderedEnvelope` into a fresh file
`labs/mod-107/tier_policy.py`. Copy `boundary_diff(...)` into a
fresh file `labs/mod-107/boundary_diff.py`. When you start
exercise 02, import these helpers in
`src/mod107/ladder/policy.yaml` (for the keep-policy encoding)
and `scripts/run_boundary_audit.py` (for the rule-4 audit on
the carried workload). Also commit a tiny
`tests/test_tier_policy.py` that asserts:

- turn 1 is classified `Tier.COLD` by the explicit
  "original ask" rule;
- turn 16 is classified `Tier.COLD` because `"deadline"` is in
  the content;
- a turn whose `turn > current_turn - hot_window` is always
  `Tier.HOT`;
- `boundary_diff(env, env, "cold")` is empty (identity);
- `boundary_diff(env_21, env_22, "cold")` is empty on the
  fixture transcript (cache boundary clean);
- `boundary_diff(env_21, env_22, "tools")` is non-empty on the
  fixture transcript (warm rotates above a `tools` boundary).

You now have deterministic, API-free regression tests that
protect both the chapter-02 tier placement and the mod-106
rule-4 audit from silent drift.

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate proposes declaring the cache breakpoint after the
   warm summary "because the warm tier rotates only every 5–10
   turns and we get more cached tokens that way." Using your
   step-5 vs. step-6 observation, name the specific arithmetic
   where this is a loss — and name the chapter-02 anti-pattern
   this teammate is about to ship.
2. Your exercise-02 ladder uses a 6-turn hot window on a
   workload whose per-turn p95 token size is 600 tokens.
   Turn 7's `strace` output is 2,800 tokens. Walk through what
   `SlidingWindow` does on append (bounded by both turn count
   *and* token count), which turn falls out, and whether that
   eviction loses anything the chapter-02 keep-policy would
   have preferred to keep in a summary.
3. Your platform peer argues "the rule-4 audit is overkill —
   we check `usage.cache_read_input_tokens` on live calls and
   that tells us the hit-rate." Answer them in one sentence
   citing chapter 02's recommended audit (rendered by this
   lab's step 5) and why a byte-level diff *catches leaks
   before you spend money on a live call*, whereas a
   hit-rate measurement only tells you after.

Commit the script, the transcript, and the scratch doc.

## Expected final state

- `labs/mod-107/lab-02-ladder-tiers.py` exists, runs, and
  prints two consecutive envelope renders plus the rule-4
  audit at the `cold` boundary (clean) and demonstrates the
  `tools` boundary failure in step 5. Step-7 breakage was
  tried, observed, and reverted.
- `labs/mod-107/lab-02-transcript.md` exists with your tier
  classification table filled in.
- `labs/mod-107/tier_policy.py` and `labs/mod-107/boundary_diff.py`
  exist (the helpers lifted out) and are ready to be imported
  by exercise 02.
- Your scratch doc has your step-2 classification, your actual
  run observations (step 5 vs. step 6), and the three-answer
  checkpoint from step 9.
