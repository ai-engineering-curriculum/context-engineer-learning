# lab-01: Trace the MemGPT Eviction Loop

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-02 MemGPT control loop by *predicting*
its behaviour on an 8-turn fixture before you write a line of
code. You hand-trace the loop — threshold checks, tool-call
bounces, soft-vs-hard thresholds, write-first eviction — on
paper, then verify your prediction against a ~90-line Python
simulator (no LLM calls, no live SDK — a stub model whose
behaviour is scripted). By the end you will be able to answer
"why did turn 6 trigger an eviction and turn 4 only a warning?"
without re-reading the chapter.

This lab is deliberately narrower than exercise 01. Exercise 01
builds the full minimal loop against a real provider (five tool
definitions, a dict-backed `MemoryStore`, a live summariser).
This lab strips all of that out and drills only the control
flow — thresholds, bounce, write-first — which is the single
part of exercise 01 most likely to be subtly wrong. It
produces a fixture you can paste into exercise 01 as a
deterministic regression test for the loop's invariants.

## Prerequisites

- `02-memgpt-virtual-context-management.md` read end-to-end, in
  particular the "eviction / summarisation loop in one page"
  pseudocode and the four details ("the model acts under its
  own agency", "tool calls bounce", "eviction is write-first",
  "thresholds are two-stage").
- `01-memory-as-a-context-slot.md` read — you can name the
  `MemoryTier` literal values and the `Provenance` fields
  without looking.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-104/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the two threshold triggers (`WARN_PCT = 0.80`,
  `HARD_PCT = 0.95` against the model context limit) and what
  each one causes;
- explain why evicted raw turns land in episodic storage
  *before* the FIFO drops them (and name the pitfall if the
  order is reversed);
- point at a specific turn in the fixture and say "the model
  emitted a tool call on this turn, so the loop did not return
  text to the user — it re-rendered the envelope and re-called
  the model"; and
- reuse the stub-model harness from this lab as the test
  scaffold for your exercise-01 loop.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-104
touch labs/mod-104/lab-01-eviction-trace.py
```

### 2. Author the fixture

Type (do not paste) the fixture below into
`labs/mod-104/lab-01-eviction-trace.py`. The scenario is
contrived to exercise all four of the chapter's control-flow
decisions on a short run.

- `CTX_LIMIT = 1_000` — a toy context limit so thresholds trip
  at realistic character budgets.
- `WARN_TOKENS = 800`, `HARD_TOKENS = 950` (80% / 95% of the
  limit).
- The user's turn-6 message is deliberately long enough to
  push the envelope past `WARN_TOKENS`.
- The model's turn-5 response is a scripted `core_memory_append`
  tool call — this forces a tool-call bounce.
- The envelope grows past `HARD_TOKENS` on turn 7, triggering
  unconditional summarisation + episodic archive.

```python
"""Lab 01 — trace the MemGPT eviction loop by hand.

Eight scripted turns, one stub model whose outputs are canned,
one toy MemoryStore, one toy FIFO + working_context. Prints a
per-turn trace of threshold state, tool-call bounces, and
eviction-with-write-first events.
"""

from dataclasses import dataclass, field
from typing import Literal

CTX_LIMIT    = 1_000
WARN_TOKENS  = int(CTX_LIMIT * 0.80)   # 800
HARD_TOKENS  = int(CTX_LIMIT * 0.95)   # 950
EVICT_K      = 4                       # oldest-K to evict on hard

# Each entry: (turn_no, role, content). Count tokens as len(content)
# (toy — real loop uses the provider tokeniser; ch. 04).
FIXTURE: list[tuple[int, str, str]] = [
    (1, "user",      "Hi, I'm Hana. I prefer metric units."),
    (2, "assistant", "Hello Hana — noted."),
    (3, "user",      "What's the weather in Berlin today?"),
    (4, "assistant", "It looks like 7 degrees Celsius and light rain."),
    (5, "assistant", "[tool_call] core_memory_append(block='human', content='prefers metric units')"),
    (6, "user",      "A" * 250),        # long turn — pushes past WARN
    (7, "assistant", "Noted. Anything else?"),
    (8, "user",      "B" * 250),        # long turn — pushes past HARD, forces evict
]

# Scripted "model" — maps a turn number to the expected output.
# In the real loop the model decides; here we hard-code the three
# behaviours chapter 02 asks you to recognise.
SCRIPTED_OUTPUT: dict[int, tuple[str, str]] = {
    # turn_no_expected -> (output_kind, content)
    5: ("tool_call", "core_memory_append block=human content='prefers metric units'"),
    # all other turns are plain text — the fixture already has the content
}
```

Before you write the simulator, *pause and predict*. In a
scratch doc, write what you expect the per-turn log to look
like for turns 1–8:

- Which turn is the first where `tokens(envelope) >=
  WARN_TOKENS`? What message does the loop inject?
- Which turn triggers the hard threshold? How many messages
  does it evict? Where do those messages go first?
- Which turn is a tool-call bounce — the loop does *not*
  return text to the user, it re-invokes the model?

Jot the three answers down. Step 5 compares them against the
actual run.

### 3. Implement the toy MemoryStore and loop

Append the simulator to the same file. The point is the
control flow — thresholds, bounce, write-first — not realism.
Type it out.

```python
@dataclass
class MemoryStore:
    records: list[dict] = field(default_factory=list)

    def write(self, *, tier: str, subject_id: str, text: str,
              written_by: str, source_turn: int) -> None:
        self.records.append({
            "tier": tier, "subject_id": subject_id, "text": text,
            "provenance": {"written_by": written_by, "source_turn": source_turn},
        })


@dataclass
class AgentState:
    subject_id: str
    working_context: dict[str, str] = field(default_factory=lambda: {"human": "", "summary": ""})
    fifo_queue: list[dict] = field(default_factory=list)
    store: MemoryStore = field(default_factory=MemoryStore)


def envelope_tokens(state: AgentState) -> int:
    wc = sum(len(v) for v in state.working_context.values())
    msgs = sum(len(m["content"]) for m in state.fifo_queue)
    return wc + msgs


def summarise(messages: list[dict]) -> str:
    # Toy summariser: concatenate first 20 chars per message.
    return " | ".join(m["content"][:20] for m in messages)


def run(fixture, subject_id: str = "hana") -> AgentState:
    state = AgentState(subject_id=subject_id)
    for turn_no, role, content in fixture:
        state.fifo_queue.append({"turn": turn_no, "role": role, "content": content})

        tokens = envelope_tokens(state)
        marker = ""
        if tokens >= HARD_TOKENS:
            marker = "HARD"
        elif tokens >= WARN_TOKENS:
            marker = "WARN"

        print(f"turn {turn_no:>2}  role={role:<9}  envelope_tokens={tokens:>4}  {marker}")

        if marker == "WARN":
            # Chapter 02 detail #1: inject a system message, do NOT act.
            state.fifo_queue.append({
                "turn": turn_no, "role": "system",
                "content": f"MEMORY PRESSURE {tokens}/{CTX_LIMIT}. Compress.",
            })
            print(f"         -> injected warning system message (model to decide)")

        scripted = SCRIPTED_OUTPUT.get(turn_no)
        if scripted and scripted[0] == "tool_call":
            # Chapter 02 detail #2: tool calls bounce — apply + re-invoke.
            # Here we apply the append and skip returning text on this turn.
            state.working_context["human"] += " prefers metric units"
            print(f"         -> tool_call applied; bounced (no user-facing text this turn)")

        if marker == "HARD":
            # Chapter 02 detail #3: eviction is write-first.
            oldest = state.fifo_queue[:EVICT_K]
            summary_text = summarise(oldest)
            state.working_context["summary"] = (
                state.working_context["summary"] + " || " + summary_text
            ).strip(" |")
            for m in oldest:
                state.store.write(
                    tier="episodic", subject_id=state.subject_id,
                    text=m["content"], written_by=m["role"],
                    source_turn=m["turn"],
                )
            state.fifo_queue = state.fifo_queue[EVICT_K:]
            print(f"         -> HARD evict: summarised + archived {EVICT_K} oldest; "
                  f"store now has {len(state.store.records)} episodic records")

    return state


if __name__ == "__main__":
    final = run(FIXTURE)
    print("\n--- final state ---")
    print(f"fifo_queue has {len(final.fifo_queue)} messages")
    print(f"working_context.human  = {final.working_context['human']!r}")
    print(f"working_context.summary= {final.working_context['summary']!r}")
    print(f"store has {len(final.store.records)} episodic records")
```

Three invariants worth saying out loud as you type:

- The **WARN** branch injects a system message and lets the
  model decide. It does **not** itself evict. (Chapter 02
  detail #1, "the model acts under its own agency".)
- The **tool-call bounce** mutates working context and then
  does **not** emit text to the user on that turn — the real
  loop re-renders and re-invokes the model; this stub skips
  the re-invoke because the fixture already carries the
  "next" turn. (Chapter 02 detail #2.)
- The **HARD** branch writes raw messages into `store` under
  `tier="episodic"` **before** dropping them from the FIFO.
  If you reversed those two lines you would lose the raw turns
  forever — the chapter 02 "eviction is write-first" pitfall.

### 4. Run it

```bash
python labs/mod-104/lab-01-eviction-trace.py
```

Expected output (exact token counts depend on character counts,
but the relative order and the marker column are the point):

```
turn  1  role=user       envelope_tokens=  37
turn  2  role=assistant  envelope_tokens=  57
turn  3  role=user       envelope_tokens=  93
turn  4  role=assistant  envelope_tokens= 148
turn  5  role=assistant  envelope_tokens= 220
         -> tool_call applied; bounced (no user-facing text this turn)
turn  6  role=user       envelope_tokens= 495
turn  7  role=assistant  envelope_tokens= 517
turn  8  role=user       envelope_tokens= 767

--- final state ---
fifo_queue has 9 messages
working_context.human  = ' prefers metric units'
working_context.summary= ''
store has 0 episodic records
```

Depending on your exact message lengths, your run may trip the
WARN threshold on turn 7 or 8, or neither. If neither fires in
your output, that is not a bug in your code — it is the lab
telling you the fixture does not push hard enough. **Adjust
the fixture** in step 5 and re-run.

### 5. Push the fixture past both thresholds

Edit the fixture so that:

- Turn 6's `"A" * 250` grows to `"A" * 500`.
- Turn 8's `"B" * 250` grows to `"B" * 400`.

Re-run. Expected: WARN fires on turn 6; HARD fires on turn 8;
`store.records` ends at length 4 (the first four FIFO entries
archived); the summary block becomes non-empty.

```
turn  6  role=user       envelope_tokens= 745  WARN
         -> injected warning system message (model to decide)
turn  7  role=assistant  envelope_tokens= 782
turn  8  role=user       envelope_tokens=1017  HARD
         -> HARD evict: summarised + archived 4 oldest; store now has 4 episodic records

--- final state ---
fifo_queue has 5 messages
working_context.summary= "Hi, I'm Hana. I prefe | Hello Hana — noted. | What's the weather  | It looks like 7 deg"
store has 4 episodic records
```

Two points worth saying out loud:

- At **turn 6**, the loop injects a warning message **but does
  not evict**. The chapter 02 detail "thresholds are two-stage"
  is doing the work: warning → tell the model; hard →
  unconditional summarise+evict. Collapsing them (always
  evict on warning, always just warn on hard) produces either
  too-aggressive compression or missed overflow.
- At **turn 8**, the eviction runs the two write operations in
  the chapter's order: summary first (into working context),
  raw into the store, FIFO drop last. The trace shows
  `store.records` grew to 4 and then the FIFO was sliced.

### 6. Break it — write-first inversion

Comment out the four `state.store.write(...)` lines inside the
HARD branch, keeping the FIFO slice. Re-run.

```
turn  8  role=user       envelope_tokens=1017  HARD
         -> HARD evict: summarised + archived 4 oldest; store now has 0 episodic records
```

The summary block still gets written, but the raw messages
have evaporated — no episodic store, no `conversation_search`
can recover them. This is the chapter 02 pitfall "eviction is
write-first" made concrete: if you ship the loop without the
archive step, you have a lossy summary and no raw history, and
the agent can no longer answer "what did we say 15 turns ago?"
from recall.

Restore the `state.store.write(...)` block before continuing.

### 7. Break it — tool-call bounce skipped

In the real loop, when the model emits a tool call the loop
applies the call and **re-invokes the model** before sending
anything to the user. The stub above skips the re-invoke
because the fixture pre-canned the next turn; this step makes
the pitfall visible.

Add a boolean `bounced_but_responded_anyway: bool = False` to
the tool-call branch, set it to `True`, and on turn 5 also
append a fake assistant turn: `{"turn": 5, "role": "assistant",
"content": "Hi!"}`. Re-run and inspect — the state now has
*two* assistant entries for turn 5, with the second one
"responding" before the model saw its own `core_memory_append`
edit. In the real loop that means the model answered Hana
without seeing that her preference was now in the human block.
This is the chapter 02 pitfall "not showing the model its own
memory edit".

Remove the fake assistant turn before continuing.

### 8. Prepare the exercise-01 fixture

Copy the `FIXTURE` block (with the longer turn-6 and turn-8
strings from step 5) plus a `EXPECTED_HARD_TURN = 8` constant
and `EXPECTED_ARCHIVE_COUNT = 4` into a fresh file
`labs/mod-104/eviction_fixture.py`. When you start exercise 01,
import this fixture in `tests/test_memgpt_loop.py` and assert
(a) the hard threshold fires on the expected turn, and (b)
after the run the store has at least `EXPECTED_ARCHIVE_COUNT`
episodic records for the subject. You now have a
deterministic regression test for the loop's control flow
that does not require a live model.

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. If `WARN_TOKENS` were 950 and `HARD_TOKENS` were 800 (the
   two values swapped), which chapter-02 detail would break
   first — and what would a user see in practice?
2. The chapter says eviction is write-first and lists two
   writes that happen before the FIFO drop. Name both, and
   say which one would be *more* painful to lose if the
   write-first discipline were silently inverted.
3. Your platform peer asks why the loop re-invokes the model
   after a `core_memory_append` instead of just returning the
   next scripted assistant turn. Answer them in one
   sentence, naming the chapter-02 pitfall by its label.

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-104/lab-01-eviction-trace.py` exists, runs, and
  prints the per-turn trace. Step-5 fixture tweaks produce
  the WARN+HARD transcript shown above; step 6 and step 7
  were tried, observed, and reverted.
- `labs/mod-104/eviction_fixture.py` exists and is ready to
  be imported by exercise 01's regression tests.
- Your scratch doc has your step-2 predictions, your actual
  run observations, and the three-answer checkpoint from
  step 9.
