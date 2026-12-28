# lab-02: Cache-Boundary Leak Audit by Diffing Two Renders

**Estimated effort:** 40 minutes

## Objective

Internalise the chapter-02 rule-4 leak audit by taking one
hand-authored envelope renderer with three deliberately seeded
leaks — a timestamp in the system preamble, a trace-id baked
into the persona line, and an unstable tool-list sort — and
proving each one shows up as a byte-level delta above the
cache boundary when you render the same turn twice and `diff`
the results. Then fix the three leaks one at a time and watch
the diff shrink to zero. No API keys, no live model, no
provider SDK.

By the end of the lab you will be able to point at a specific
line of a rendered envelope and say "this changes between
consecutive calls — the cache boundary is at byte N, this
mutation is above the boundary, therefore the Nth-and-later
bytes will be re-written, not read." You will have a reusable
`leak_audit.py` helper you can lift into exercise 02 to
produce the rule-4 audit pasted into
`notes/mod-106/ordering-delta.md`.

This lab is deliberately narrower than exercise 02. Exercise
02 picks the real workload, applies all four chapter-02
ordering rules, instruments `cache_hit_tokens` /
`cache_write_tokens` / `input_tokens` on live calls, and
produces the before-vs-after delta table. This lab skips the
real workload and the live calls and drills only the
mechanical byte-level audit — the single piece of exercise 02
most likely to get subtly wrong (confirming hit-rate from
`usage.cache_read_input_tokens` without first proving the
prefix is stable, which produces false-negative leaks on
workloads with naturally coincidental warm prefixes).

## Prerequisites

- `02-envelope-ordering-for-cache-hits.md` read end-to-end, in
  particular the "Rule 4 — Do not leak volatile bytes above the
  cache boundary" section and the leak-table listing
  "timestamps, user id / session id / trace id, random
  tie-breaker in tool order, retrieved chunks sorted by rank
  changing per call, 'fresh' memory excerpt in preamble,
  Jinja whitespace drift, model-id baked into prompt."
- `01-provider-cache-semantics.md` read — you can name the
  "one governing principle" ("the first token that differs
  ends the cacheable span").
- Python 3.11+ in your sandbox virtualenv. Standard library
  only.
- A scratch directory `labs/mod-106/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the chapter-02 rule-4 audit from memory ("render two
  consecutive envelopes, truncate both at the intended cache
  boundary, `diff` the bytes; any delta above the boundary is
  a leak");
- point at a specific line in a rendered envelope and classify
  it as "above the boundary (must be stable)" vs. "below the
  boundary (volatile, no stability needed)";
- name three canonical leaks (timestamp / trace-id / unstable
  tool sort) and the chapter-02 fix for each; and
- lift the `render_envelope(...)` + `audit_cache_boundary(...)`
  helpers into exercise 02 as the audit artefact pasted into
  `notes/mod-106/ordering-delta.md`.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-106
touch labs/mod-106/lab-02-leak-audit.py
```

### 2. Author the leaky renderer

Type (do not paste) the renderer below into
`labs/mod-106/lab-02-leak-audit.py`. The envelope is a stripped-
down tool-calling conversational agent: a short persona + policy
preamble, a tool catalogue, and then a per-turn tail (the
current user turn). Three deliberate leaks are seeded above the
cache boundary.

```python
"""Lab 02 — cache-boundary leak audit by diffing renders.

Author a toy envelope renderer with three deliberately seeded
leaks. Render the same turn twice, back to back. Truncate both
renders at the declared cache boundary. Diff. Watch the three
leaks surface as byte deltas. Fix them one at a time; watch the
diff shrink to zero.

No API keys. No live model. No provider SDK.
"""

from __future__ import annotations
from dataclasses import dataclass
from datetime import datetime, timezone
import difflib
import random
import uuid


@dataclass(frozen=True)
class Tool:
    name: str
    description: str


# A tiny, stable catalogue — the content of each tool does not change.
CATALOG: list[Tool] = [
    Tool("search_support_tickets",
         "Search the customer-support ticket DB by natural-language query."),
    Tool("get_ticket",
         "Retrieve the full body of a support ticket by id."),
    Tool("send_followup_email",
         "Send a follow-up email to a customer about a ticket."),
    Tool("ask_user",
         "Ask the user a clarifying question when ambiguous."),
]


# -- The LEAKY renderer -------------------------------------------------

def render_envelope_leaky(user_turn: str) -> str:
    """Three deliberate leaks above the cache boundary:

      Leak 1: a wall-clock timestamp is inlined into the system
              preamble. Chapter 02's canonical anti-pattern.
      Leak 2: a per-call trace-id is baked into the persona line
              "for debugging." Chapter 02 names this as hiding
              in "logging-oriented template variables."
      Leak 3: the tool catalogue is sorted by a random hash on
              every render. Chapter 02 names this as "Random
              tie-breaker in tool order."
    """
    now_iso  = datetime.now(timezone.utc).isoformat(timespec="seconds")   # leak 1
    trace_id = uuid.uuid4().hex                                           # leak 2

    lines: list[str] = []
    lines.append("# system")
    lines.append(f"You are a customer-support assistant. The current time is {now_iso}.")
    lines.append(f"[debug] trace_id={trace_id}")
    lines.append("Policies: never promise a refund without approval.")
    lines.append("")
    lines.append("# tools")
    tools_ordered = sorted(CATALOG, key=lambda t: random.random())       # leak 3
    for t in tools_ordered:
        lines.append(f"- {t.name}: {t.description}")
    lines.append("")
    lines.append("## CACHE BOUNDARY — everything above is intended to be cached")
    lines.append("")
    lines.append("# user")
    lines.append(user_turn)
    return "\n".join(lines) + "\n"


# -- The audit ---------------------------------------------------------

BOUNDARY_MARKER = "## CACHE BOUNDARY"


def split_at_boundary(rendered: str) -> tuple[str, str]:
    """Return (above_boundary, below_boundary). If the marker is
    missing, treat the whole render as above the boundary — a
    failed audit."""
    idx = rendered.find(BOUNDARY_MARKER)
    if idx < 0:
        return rendered, ""
    return rendered[:idx], rendered[idx:]


def audit_cache_boundary(
    render_fn, user_turn: str, label: str
) -> int:
    """Render twice; diff the bytes above the cache boundary;
    print any deltas; return the number of changed lines above
    the boundary (0 == no leaks)."""
    a = render_fn(user_turn)
    b = render_fn(user_turn)
    a_top, _ = split_at_boundary(a)
    b_top, _ = split_at_boundary(b)
    diff = list(difflib.unified_diff(
        a_top.splitlines(keepends=True),
        b_top.splitlines(keepends=True),
        fromfile=f"{label}.render.1", tofile=f"{label}.render.2", n=1,
    ))
    changed = sum(1 for line in diff
                  if line.startswith(("+", "-")) and not line.startswith(("+++", "---")))
    print(f"\n--- {label}: {changed} changed lines above the cache boundary ---")
    if diff:
        for line in diff:
            print(line, end="")
    else:
        print("(clean — the boundary is stable; cache-eligible prefix is intact)")
    return changed
```

Three invariants worth saying out loud as you type:

- The `BOUNDARY_MARKER` string is the *intended* cache
  boundary — the position where, on Anthropic, a
  `cache_control` block would sit; on OpenAI, where the
  longest stable prefix is expected to end; on Gemini, the end
  of `cachedContents`. The audit is independent of provider:
  it is a byte-equality check on the prefix.
- The audit **renders the same `user_turn` twice**. If the
  prefix leaks, the two prefixes will differ. If the prefix
  is stable, the two prefixes will be byte-identical and the
  diff will be empty.
- `difflib.unified_diff` is sufficient for a lab-sized
  envelope. For production envelopes exercise 02 can use
  `diff -u` on two rendered files, or a content-addressed hash
  per cacheable span; the point is the equality check, not the
  library.

### 3. Run the audit on the leaky renderer

Add a `__main__` block at the bottom of the file:

```python
if __name__ == "__main__":
    random.seed()        # intentionally non-deterministic for leak 3
    user_turn = "find ticket CS-4812"
    audit_cache_boundary(render_envelope_leaky, user_turn, "leaky")
```

Run it:

```bash
python labs/mod-106/lab-02-leak-audit.py
```

Expected output (exact timestamps, uuids, and tool ordering
will vary between your two runs; the *shape* and the number of
changed lines are the point):

```
--- leaky: 7 changed lines above the cache boundary ---
--- leaky.render.1
+++ leaky.render.2
@@ -2,3 +2,3 @@
-You are a customer-support assistant. The current time is 2026-12-28T14:03:11+00:00.
-[debug] trace_id=9b4f2a1cc1ab4e8db37a0d9d0c1a7e21
+You are a customer-support assistant. The current time is 2026-12-28T14:03:11+00:00.
+[debug] trace_id=7f58a09e3fd04f4e94a81f2d5b9e1acb
 Policies: never promise a refund without approval.
@@ -6,4 +6,4 @@
-- send_followup_email: Send a follow-up email to a customer about a ticket.
-- ask_user: Ask the user a clarifying question when ambiguous.
-- search_support_tickets: Search the customer-support ticket DB by natural-language query.
-- get_ticket: Retrieve the full body of a support ticket by id.
+- search_support_tickets: Search the customer-support ticket DB by natural-language query.
+- ask_user: Ask the user a clarifying question when ambiguous.
+- send_followup_email: Send a follow-up email to a customer about a ticket.
+- get_ticket: Retrieve the full body of a support ticket by id.
```

Three observations the output makes concrete (match each line
in the diff to its chapter-02 anti-pattern name):

- The `trace_id` line changes because `uuid.uuid4()` produces a
  fresh id every render — chapter 02's "User id / session id
  / trace id" row of the rule-4 leak table.
- The tool-list lines flip order because
  `sorted(..., key=lambda t: random.random())` picks a fresh
  permutation every render — chapter 02's "Random tie-breaker
  in tool order" row.
- You may or may not see the timestamp line move on a fast
  machine (the two renders happen inside one second of
  wall-clock); if your two timestamps happen to match, run the
  script a second time and the timestamp will move. The
  timestamp is the chapter-02 "Timestamps / dates in system or
  persona" row and is visible as a leak either way — on a
  slower render cadence it would fire every call; on a faster
  one it fires every second.

If your diff shows *fewer* than three sources of movement,
your Python's `random.seed(None)` is deterministic across a
single process start on your platform; add `random.seed(uuid.uuid4().int)`
to the top of `render_envelope_leaky` and re-run so leak 3
fires reliably.

### 4. Fix leak 3 — stable tool sort

Chapter 02's rule-4 leak table says the fix for "Random
tie-breaker in tool order" is **"Sort by stable key (e.g.,
`(category, name)`)"**. Append a second renderer to the file
with leak 3 fixed:

```python
def render_envelope_fix3(user_turn: str) -> str:
    """Leak 3 fixed: tools sorted by stable key (name)."""
    now_iso  = datetime.now(timezone.utc).isoformat(timespec="seconds")   # leak 1
    trace_id = uuid.uuid4().hex                                           # leak 2
    lines: list[str] = []
    lines.append("# system")
    lines.append(f"You are a customer-support assistant. The current time is {now_iso}.")
    lines.append(f"[debug] trace_id={trace_id}")
    lines.append("Policies: never promise a refund without approval.")
    lines.append("")
    lines.append("# tools")
    tools_ordered = sorted(CATALOG, key=lambda t: t.name)                # stable key
    for t in tools_ordered:
        lines.append(f"- {t.name}: {t.description}")
    lines.append("")
    lines.append("## CACHE BOUNDARY — everything above is intended to be cached")
    lines.append("")
    lines.append("# user")
    lines.append(user_turn)
    return "\n".join(lines) + "\n"
```

Call the audit again:

```python
    audit_cache_boundary(render_envelope_fix3, user_turn, "fix3")
```

Re-run. The tool-list block is now identical between renders;
only the two logging-shaped leaks (timestamp, trace-id) remain
in the diff. The changed-line count typically drops from ~7 to
~2.

### 5. Fix leak 2 — remove trace-id from the prompt

Chapter 02 names the fix for trace-id leaks as **"Remove from
prompt; carry on request metadata."** The `trace_id` is useful
for mod-111's observability stack, but it does not belong *in
the bytes the model reads*. Append a third renderer:

```python
def render_envelope_fix23(user_turn: str) -> str:
    """Leaks 2 and 3 fixed: trace_id dropped from prompt; stable sort."""
    now_iso  = datetime.now(timezone.utc).isoformat(timespec="seconds")   # leak 1 still present
    lines: list[str] = []
    lines.append("# system")
    lines.append(f"You are a customer-support assistant. The current time is {now_iso}.")
    lines.append("Policies: never promise a refund without approval.")
    lines.append("")
    lines.append("# tools")
    for t in sorted(CATALOG, key=lambda t: t.name):
        lines.append(f"- {t.name}: {t.description}")
    lines.append("")
    lines.append("## CACHE BOUNDARY — everything above is intended to be cached")
    lines.append("")
    lines.append("# user")
    lines.append(user_turn)
    return "\n".join(lines) + "\n"
```

Call the audit:

```python
    audit_cache_boundary(render_envelope_fix23, user_turn, "fix23")
```

Re-run. The `[debug] trace_id=...` line is gone from both
renders — nothing to diff. The only remaining leak above the
boundary is the timestamp, which fires on any render where
the wall-clock moves by one second or more.

### 6. Fix leak 1 — push the timestamp below the cache boundary

Chapter 02's rule-1 fix for "Timestamp in the system preamble"
is **"Push the timestamp into a per-turn slot at the bottom."**
A timestamp is still useful to the model (for answering "what
day is it?" without hallucinating); it just does not belong
above the cache boundary. Append the final renderer:

```python
def render_envelope_fix123(user_turn: str) -> str:
    """All three leaks fixed:
      - no timestamp above the boundary
      - no trace_id above the boundary
      - stable tool sort
    The timestamp moves below the boundary, where it is allowed
    to change per call without invalidating the cache.
    """
    lines: list[str] = []
    lines.append("# system")
    lines.append("You are a customer-support assistant.")
    lines.append("Policies: never promise a refund without approval.")
    lines.append("")
    lines.append("# tools")
    for t in sorted(CATALOG, key=lambda t: t.name):
        lines.append(f"- {t.name}: {t.description}")
    lines.append("")
    lines.append("## CACHE BOUNDARY — everything above is intended to be cached")
    lines.append("")
    # Below the boundary — allowed to vary per call.
    now_iso = datetime.now(timezone.utc).isoformat(timespec="seconds")
    lines.append(f"# context (volatile)")
    lines.append(f"current_time: {now_iso}")
    lines.append("")
    lines.append("# user")
    lines.append(user_turn)
    return "\n".join(lines) + "\n"
```

Call the audit one more time:

```python
    audit_cache_boundary(render_envelope_fix123, user_turn, "fix123")
```

Expected output:

```
--- fix123: 0 changed lines above the cache boundary ---
(clean — the boundary is stable; cache-eligible prefix is intact)
```

The diff is empty. The prefix is now stable render-to-render,
and the chapter-01 "one governing principle" ("the first token
that differs ends the cacheable span") says the entire
pre-boundary region is cache-eligible. Note that the timestamp
is still in the envelope — it just lives below the boundary,
where it is *allowed* to vary. Chapter 02's rule-1 fix is
explicitly "push the timestamp into a per-turn slot at the
bottom," not "remove the timestamp."

### 7. Break it — move the boundary marker above a known-stable section

Edit `render_envelope_fix123` so that `## CACHE BOUNDARY`
appears *before* the `# tools` section instead of after. Re-run
the audit on this variant.

The diff stays empty (the tool block is stable and now lives
below the boundary), but you have given up free hit-rate on
the tool block. The chapter-02 "Rule 2 — Tool definitions
before dynamic retrieval" is explicit: on all three providers
the tool definitions are stable across calls and belong
*above* the boundary ("the API already serialises those blocks
in that order" — on Anthropic — and "the automatic cache will
find the tool block as part of the longest common prefix" — on
OpenAI). Dropping stable bytes below the boundary is not a
leak; it is leaving money on the table. The chapter-02 rule-4
audit catches *leaks*; the chapter-06 quality bar "Four-rule-
compliant" catches *under-caching*. Both are required.

Restore the marker position before continuing.

### 8. Break it — audit against the wrong boundary

Edit `BOUNDARY_MARKER` to point at a string that does not
appear in the rendered envelope (e.g., `"## NONEXISTENT"`).
Re-run the audit on `render_envelope_fix123`.

`split_at_boundary(...)` returns the whole render as
`above_boundary` (the fallback — "treat the whole render as
above the boundary — a failed audit"). The diff now includes
the volatile tail that *should* be allowed to vary. Any
real-world render that includes the current user turn will
show deltas in that tail, and you will misdiagnose a clean
envelope as leaky.

This is the operational pitfall: the rule-4 audit depends on
the boundary being correctly declared. In exercise 02, the
boundary corresponds to the last `cache_control` marker on
Anthropic, or the end of `cachedContents` on Gemini, or the
end of the stable common-prefix window on OpenAI; the audit
must declare the *same* boundary the provider is going to use.

Restore `BOUNDARY_MARKER = "## CACHE BOUNDARY"` before
continuing.

### 9. Prepare the exercise-02 fixture

Copy `CATALOG`, `render_envelope_fix123`, `split_at_boundary`,
and `audit_cache_boundary` into a fresh file
`labs/mod-106/leak_audit.py`. When you start exercise 02,
import the audit in `scripts/run_ordering_delta.py` and
include its stdout in `notes/mod-106/ordering-delta.md` under
the chapter-02 rule-4 "Leak audit" section — the exercise's
acceptance criterion says "The leak-audit diff shows zero
delta above the cache boundary on consecutive reordered calls.
Paste the diff command in the note for reproducibility," and
this helper is that command.

Also commit a tiny `tests/test_leak_audit.py` that asserts:

- `audit_cache_boundary(render_envelope_fix123, "hello", "t")`
  returns `0` (clean prefix);
- `audit_cache_boundary(render_envelope_leaky, "hello", "t")`
  returns `>= 2` (at least two leaks fire reliably on any
  render cadence; the timestamp line is the only one that can
  occasionally match by luck).

You now have an API-free regression test that protects the
chapter-02 rule-4 discipline across future refactors.

### 10. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate adds `f"You are using model {model_id} at
   temperature {temperature}."` to the top of the system
   preamble "for reproducibility." Your audit shows a leak
   above the boundary whenever the team runs an A/B that
   varies either knob. Point at the chapter-02 rule-4 row this
   falls under, and name the fix.
2. The exercise-02 acceptance criterion requires that
   "`envelope/cache_instr.py` returns a non-zero
   `cache_read_tokens` on at least one call in the reordered
   run." Explain in one sentence why the chapter-02 rule-4
   audit is a *precondition* for trusting that number — in
   particular, what a non-zero `cache_read_tokens` would mean
   in a workload whose prefix leaks but whose traffic shape
   coincidentally produces a warm prefix some of the time.
3. Your `rag-engineer` peer ships retrieval that returns the
   same chunks in a *different order* on every call (rank by
   relevance, ties broken by document id). Where in the
   envelope does this block belong, and if you want to keep it
   above the boundary, what does rule 4 require?

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-106/lab-02-leak-audit.py` exists, runs, and prints
  four audit reports (leaky, fix3, fix23, fix123) with the
  changed-line count dropping from ~7 to 0 as each leak is
  fixed. Step-7 and step-8 breakages were tried, observed,
  and reverted.
- `labs/mod-106/leak_audit.py` exists (the helper lifted out)
  and is ready to be imported by exercise 02's
  `scripts/run_ordering_delta.py`.
- Your scratch doc has your step-3 observation of the three
  leak sources in the initial diff, the shrinking changed-
  line count across step 4 / 5 / 6, and the three-answer
  checkpoint from step 10.
