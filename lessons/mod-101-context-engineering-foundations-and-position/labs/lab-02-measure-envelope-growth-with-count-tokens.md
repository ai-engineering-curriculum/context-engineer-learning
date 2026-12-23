# lab-02: Measure Envelope Growth With Anthropic count_tokens

**Estimated effort:** 45 minutes

## Objective

See first-hand how each envelope slot contributes to the token
budget of a Claude call. You will use Anthropic's
`messages.count_tokens` endpoint (ch. 05) to measure four envelope
variants that grow slot by slot, then read off which slot caused the
biggest jump. The number you walk away with is a crude per-slot
budget sheet — the same artefact mod-106 and mod-107 turn into
engineering.

This lab builds on exercise 04's smoke-test suite but does not
duplicate it. Exercise 04's `04_token_count_cross_check.py` compares
one short string across two tokenisers. This lab holds the tokeniser
fixed (Claude's authoritative count) and varies the *envelope* — the
opposite axis.

## Prerequisites

- `01-what-is-context-engineering.md` read (the twelve slots).
- `05-cross-provider-toolchain-bootstrap.md` read (the `count_tokens`
  endpoint).
- `exercise-04` complete and the sandbox env available:
  `python -c "import anthropic"` succeeds and
  `ANTHROPIC_API_KEY` is exported.

## Checkpoint at the end

You should be able to point at the printed table and name which slot
caused the biggest single jump in `input_tokens`, and give a
one-sentence reason (in your own words) grounded in what that slot
contains.

## Steps

### 1. Create the lab file

From your `context-engineer-sandbox` root:

```bash
mkdir -p labs/mod-101
touch labs/mod-101/lab-02-envelope-growth.py
```

### 2. Author the script

Type the script below into `labs/mod-101/lab-02-envelope-growth.py`.
It defines four envelopes — **A** (user only), **B** (user + system),
**C** (B + tools), **D** (C + a retrieved-document block in the user
content) — and asks Anthropic for the authoritative input-token count
of each.

```python
"""Lab 02 — measure envelope growth with Anthropic count_tokens.

Compute input_tokens for four envelopes that add one slot at a time.
Print a table showing each variant's size and the delta over the
previous one.
"""

import anthropic

client = anthropic.Anthropic()
MODEL = "claude-sonnet-4-5"  # swap to a model id your account has

USER = "Can we meet next Tuesday to review the Q4 budget?"

SYSTEM_BLOCKS = [
    {
        "type": "text",
        "text": (
            "You are the scheduling assistant for Acme Corp. "
            "Always confirm the requested day before proposing a slot. "
            "Decline politely if the policy forbids a request."
        ),
    },
    {
        "type": "text",
        "text": (
            "<policy>\n"
            "- Meetings last 30 minutes unless the user asks for 60.\n"
            "- No meetings before 09:00 or after 17:00 local time.\n"
            "- Fridays after 15:00 are reserved for internal focus time.\n"
            "- Confirm the requested day before proposing a slot.\n"
            "- When the user names a topic, surface relevant past meetings.\n"
            "</policy>"
        ),
    },
]

TOOLS = [
    {
        "name": "find_slots",
        "description": "Return open calendar slots for an ISO date.",
        "input_schema": {
            "type": "object",
            "properties": {
                "date": {"type": "string"},
                "duration_minutes": {"type": "integer", "enum": [30, 60]},
            },
            "required": ["date"],
        },
    },
    {
        "name": "book_slot",
        "description": "Book a specific slot. Only call after user confirms.",
        "input_schema": {
            "type": "object",
            "properties": {
                "date": {"type": "string"},
                "start_time": {"type": "string"},
                "duration_minutes": {"type": "integer", "enum": [30, 60]},
            },
            "required": ["date", "start_time", "duration_minutes"],
        },
    },
    {
        "name": "search_past_meetings",
        "description": "Find past meetings mentioning a topic.",
        "input_schema": {
            "type": "object",
            "properties": {"query": {"type": "string"}, "limit": {"type": "integer"}},
            "required": ["query"],
        },
    },
]

# A synthetic "retrieved document" block. Make it long enough to dominate.
RETRIEVED = (
    "<retrieved source='past-meetings'>\n"
    + "\n".join(
        f"- 2026-{m:02d}-14 Q{(m - 1) // 3 + 1} budget sync with Finance; attendees: "
        f"J. Lee, M. Park, R. Singh. Notes: approved {m * 3}% headcount uplift, "
        f"deferred infrastructure spend to Q{((m - 1) // 3 + 2) % 4 + 1}, agreed to revisit tooling budget "
        f"next sync, action item to circulate forecast by EOW, risk flagged on "
        f"vendor renewal timeline, follow-up with procurement scheduled."
        for m in range(1, 13)
    )
    + "\n</retrieved>"
)


def count(system=None, tools=None, user=USER):
    kwargs = {"model": MODEL, "messages": [{"role": "user", "content": user}]}
    if system is not None:
        kwargs["system"] = system
    if tools is not None:
        kwargs["tools"] = tools
    return client.messages.count_tokens(**kwargs).input_tokens


variants = [
    ("A: user only                     ", lambda: count()),
    ("B: + system (persona + policy)   ", lambda: count(system=SYSTEM_BLOCKS)),
    ("C: + 3 tool definitions          ", lambda: count(system=SYSTEM_BLOCKS, tools=TOOLS)),
    ("D: + retrieved-document block    ", lambda: count(system=SYSTEM_BLOCKS, tools=TOOLS, user=USER + "\n\n" + RETRIEVED)),
]

prev = 0
print(f"{'variant':<34} {'input_tokens':>13} {'delta':>8}")
print("-" * 58)
for label, fn in variants:
    n = fn()
    delta = n - prev if prev else n
    print(f"{label} {n:>13} {delta:>8}")
    prev = n
```

### 3. Run it

```bash
python labs/mod-101/lab-02-envelope-growth.py
```

### 4. Expected shape of the output

You will see four rows with monotonically increasing `input_tokens`
and a `delta` column. The exact numbers depend on the tokeniser
version, but the *shape* is stable:

```
variant                            input_tokens    delta
----------------------------------------------------------
A: user only                                ~15       ~15
B: + system (persona + policy)             ~1XX      ~1XX
C: + 3 tool definitions                    ~3XX      ~2XX
D: + retrieved-document block              ~7XX      ~4XX
```

The exact magnitudes will differ; what matters is that (a) every
variant is strictly larger than the previous one, and (b) the
retrieved-document block is the single biggest jump in this script.
Tool definitions are usually the second-biggest, and often larger
than most learners expect — their JSON Schema is not free.

If a variant *shrinks* or does not change, your `count_tokens` call
is wrong — re-check that you passed `system=` and `tools=` through
the client call, not just defined them.

### 5. Read the deltas

In a scratch doc (or a trailing comment block in the script), write a
five-line reflection:

1. Which slot caused the biggest delta? Name it by slot number
   (1–12).
2. Which slot was *more expensive than you expected*? Why, in one
   sentence?
3. Which variant could you cache (ch. 05 / mod-106 preview)? Which
   variant could you not?
4. If this envelope lived inside a long conversation, which slot
   would grow uncontrolled across turns without a compression step
   (slot 12) somewhere?
5. Which variant would you trim first if you had to drop 30% of the
   tokens *without* changing behaviour? What would you measure to
   know you had not changed behaviour?

The reflection is not graded; it is the mental model you carry into
mod-106 and mod-107.

### 6. Stretch (optional, 20 min)

Add a fifth variant **E** that keeps everything in **D** but adds a
`cache_control: {"type": "ephemeral"}` marker on each of the two
system blocks. Call the Messages API (not `count_tokens`) twice for
**E** — the first call writes the cache, the second reads it — and
inspect `response.usage` on both calls for `cache_creation_input_tokens`
and `cache_read_input_tokens`. You now have the "token cost" side of
cache behaviour mod-106 teaches in depth.

Keep the stretch script in `labs/mod-101/lab-02-envelope-growth-cache.py`
if you do it.

## Expected final state

- `labs/mod-101/lab-02-envelope-growth.py` runs without errors.
- The printed table has four rows, strictly increasing `input_tokens`,
  with the biggest delta on variant D.
- Your scratch doc has the five-line reflection from step 5.
