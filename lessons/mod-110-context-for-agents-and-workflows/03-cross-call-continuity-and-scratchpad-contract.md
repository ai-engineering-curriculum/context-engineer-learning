# Cross-Call Continuity: The Scratchpad Contract

## Motivation

Chapter 02 said the actor envelope's slot 3 is the "full
Thought/Action/Observation scratchpad from prior steps." That one
sentence hides the entire cross-call continuity problem: *who writes
it, what shape is it in, how does it get persisted between calls,
and what happens when a step fails?*

This chapter walks the three surfaces the context-engineer owns on
that question:

1. **Scratchpad persistence** — the structured record of prior
   Thought / Action / Observation turns that flows into the next
   actor envelope.
2. **Tool-result memory** — the outputs tool calls returned on
   prior steps, made referenceable on later steps *without*
   re-including the raw byte blob.
3. **Failed-step annotation** — the record of what the agent
   tried, what went wrong, and what the model should take away so
   it does not repeat the failure.

All three are "cross-call" because they are produced on one call
and read on another. Their contracts are the surface mod-110 owns.

## The scratchpad as a persisted datum

In mod-105 ch. 06 the scratchpad was a Python list of message
dicts, held in a dataclass, mutated by the loop. That is fine for
a single-process agent that runs in one request. The moment the
agent runs across process boundaries — because it is paused and
resumed, because a user comes back the next day, because an
orchestrator hands the state to a worker — the scratchpad becomes
a *datum*, not a variable.

A persisted scratchpad has three parts:

```
Scratchpad
├── turns:     ordered list of (role, content, trust_tag, timestamp)
├── metadata:  trajectory_id, created_at, model_version, phase_history
└── indexes:   derived structures (see "indexes" below) that make
               specific lookups cheap
```

Turn records are the primary data; metadata lets you reconstruct
*which trajectory this was* when replaying (mod-111); indexes let
step K reference a specific prior observation without re-including
the entire scratchpad.

### A concrete schema

```python
# agents/scratchpad.py — the persisted record.
from dataclasses import dataclass, field
from typing import Literal, Optional
from datetime import datetime

Role = Literal["user", "assistant", "tool", "system"]
TrustTag = Literal["system", "user", "retrieved",
                   "tool_result", "memory_short", "memory_long",
                   "plan_from_planner", "reflector_output"]

@dataclass
class ScratchpadTurn:
    turn_id: str                     # stable id for later references
    role: Role
    content: dict                    # provider-shaped content blocks
    trust_tag: TrustTag
    timestamp: str                   # ISO 8601, assigned at write time
    phase: str                       # which phase produced this turn
    step_idx: int                    # which step of the plan
    tool_name: Optional[str] = None  # if role == tool
    tool_call_id: Optional[str] = None
    outcome: Optional[Literal["success", "failed", "partial"]] = None

@dataclass
class Scratchpad:
    trajectory_id: str
    turns: list[ScratchpadTurn] = field(default_factory=list)
    model_version: str = ""
    created_at: str = ""
    # Indexes — derived; see below.
    _by_turn_id: dict[str, int] = field(default_factory=dict)
    _by_step: dict[int, list[int]] = field(default_factory=dict)
    _tool_results: dict[str, ScratchpadTurn] = field(default_factory=dict)

    def append(self, turn: ScratchpadTurn) -> None:
        idx = len(self.turns)
        self.turns.append(turn)
        self._by_turn_id[turn.turn_id] = idx
        self._by_step.setdefault(turn.step_idx, []).append(idx)
        if turn.role == "tool" and turn.tool_call_id:
            self._tool_results[turn.tool_call_id] = turn
```

Four properties worth naming:

- **Every turn has a `turn_id`.** This is how later code
  references a specific prior turn — the summariser (chapter 04)
  uses it; the reflector (chapter 02) uses it when writing "step
  3 failed because …"; the replay tooling (mod-111) uses it to
  render a specific turn's bytes on demand.
- **Every turn has a `trust_tag`.** Mod-109 ch. 04's single-call
  trust tag becomes a cross-call tag here. The tag flows forward
  across compaction (chapter 04) and across phase boundaries
  (chapter 02).
- **Every turn has a `phase` and `step_idx`.** This is what lets
  chapter 04 do phase-aware compaction ("drop the raw turns from
  phase E₂ steps 1–5 and keep their summary") without heuristics.
- **Every turn has an `outcome` when applicable.** Failed-step
  annotation (section 4 below) writes to this field; the next
  actor envelope's rendering logic reads it.

### What the scratchpad is *not*

It is not a transcript. A transcript is a record of what was said;
a scratchpad is a *typed* record of what was said and *why it was
there*. A transcript suffices for a logged chat; a scratchpad is
what a multi-step agent reads back on its next call.

It is not the only cross-call state. Chapter 04's compacted summary,
section 3's tool-result memory, section 4's failed-step annotation,
and mod-104's long-term memory are all adjacent cross-call surfaces.
The scratchpad is the ordered trajectory record; the others are
indexed overlays on top of it.

## Rendering the scratchpad into an envelope

Different phases need different renderings of the same scratchpad.
The rule from chapter 02:

- **Actor (E₂).** Renders the full prior Thought/Action/Observation
  history for *this phase* — compacted turns included, failed-step
  annotations included.
- **Reflector (E₃).** Renders the trajectory as artefact —
  structured bullets per step (what was tried, what happened, what
  the outcome was), not raw turns.
- **Replanner (E₄).** Renders *outcomes only* — the per-step
  outcome rollups, not the per-step raw turns.

A clean implementation keeps the scratchpad canonical and each
phase gets its own *renderer*:

```python
# agents/renderers.py
def render_for_actor(sp: Scratchpad, *, up_to_step: int) -> list[dict]:
    """Full Thought/Action/Observation history up to the current step."""
    return [turn_to_message(t) for t in sp.turns if t.step_idx < up_to_step]

def render_as_artefact(sp: Scratchpad) -> str:
    """Structured bullets per step — reflector input."""
    lines = []
    for step_idx, turn_idxs in sorted(sp._by_step.items()):
        step_turns = [sp.turns[i] for i in turn_idxs]
        lines.append(_summarise_step(step_idx, step_turns))
    return "\n".join(lines)

def render_outcomes(sp: Scratchpad) -> list[dict]:
    """Per-step outcome rollups — replanner input. Dropping raw turns."""
    return [
        {"step": step_idx,
         "intent": _intent_of_step(step_turns),
         "outcome": _outcome_of_step(step_turns),
         "key_facts": _key_facts_of_step(step_turns)}
        for step_idx, step_turns in _group_by_step(sp)
    ]
```

One scratchpad, three renderings. Mod-110 ex. 02 asks you to
implement these three for your workload.

## Tool-result memory

Tool results are a special case of scratchpad content. They have a
property that pure assistant / user turns do not: they can be
*large*, they can be *referenced later*, and they can be *re-fetched*
rather than re-included.

Three persistence tiers for tool results:

### Tier 1 — inline, in the scratchpad

Default. Small structured results (< ~500 tokens) go straight into
slot 3 of the next envelope. The ReAct/CodeAct baseline. No
indirection.

### Tier 2 — by reference, with a handle

Large results (file contents, API responses with hundreds of items,
log tails) go into an external store keyed by the `tool_call_id`.
The scratchpad holds a *reference stub*: "Tool `read_file` returned
2,384 lines of Python; see `tool_result:a7d3f9` (first 50 lines
inline below)."

The next actor envelope sees the reference stub and the preview.
If the model needs the full content, it calls a `read_tool_result`
tool with the handle — pushing the decision about whether to spend
window tokens onto the model.

This is the same pattern Manus names as "treat the file system as
context" — the context window holds pointers, the file system holds
the bytes.

### Tier 3 — summarised, with the raw stored cold

The raw tool result is run through a summariser immediately after
it arrives. The scratchpad holds the summary and the handle. On
most later steps, the summary is enough. If a step needs the raw
bytes, the handle fetches them. Mod-107's long-context editing
primitives are the summariser's toolkit.

### Choosing a tier

A sketched decision rule the context engineer owns:

```python
def persistence_tier(result: ToolResult) -> Literal["inline", "reference", "cold"]:
    if token_count(result) < 500:
        return "inline"
    if token_count(result) < 5_000 and result.likely_referenced_soon():
        return "reference"
    return "cold"
```

The thresholds are workload-specific. The *structure* is not.
Exercise 02 asks you to land one per your workload.

### Why this is cross-call craft, not single-call craft

A one-shot RAG call does not need tiering; it uses the result
once and discards. A multi-step agent references the same result
across multiple later steps *or* references many results from
different steps, and the cumulative token load becomes the
bottleneck. The tiering is specifically a trajectory-shaped
problem.

## Failed-step annotation

The hardest cross-call surface. The failure modes:

1. The agent tried action A on step 3 and it returned an error.
2. The agent tried action B on step 4 and it returned a result
   that looked successful but was wrong.
3. The agent entered a repeating loop: steps 5 and 6 are the
   same call with the same arguments.
4. The agent hit a budget / retry limit on a sub-operation and
   the sub-operation's partial result is in the scratchpad but
   not clearly marked as "this did not complete."

Each needs a specific record on the scratchpad turn so the next
actor envelope can render it in a way that *teaches* the model
without being punitive or verbose.

### The annotation shape

```python
@dataclass
class FailedStepAnnotation:
    turn_id: str                     # the turn that failed
    failure_kind: Literal["tool_error", "wrong_result", "repeat_loop",
                          "partial", "timeout", "cancelled"]
    short_reason: str                # <200 chars; what the model should take away
    detector: Literal["tool_runtime", "schema_validator", "reflector",
                      "deterministic_check", "user_correction"]
    detected_at_step: int            # the step that noticed the failure
    recommendation: str              # <200 chars; what to try differently
```

Two important properties:

- **The annotation is a *first-class turn*, not a comment on an
  existing turn.** This is what lets it render into later
  envelopes cleanly.
- **The `detector` field is required.** A failure the reflector
  flagged is different from one the tool runtime threw, and the
  next actor envelope renders them differently. A reflector flag
  comes with a hedge ("the reflector thinks step 3's output is
  wrong, but not certain"); a tool runtime error is definitive.

### Rendering annotations into the next actor envelope

The canonical shape:

```
<observation step="3" status="failed">
Tool `search_docs` was called with `query="refund policy"` and
returned HTTP 500. Short reason: upstream timeout. Recommendation:
if retrying, wait at least 30s and consider narrowing the query.
</observation>
```

Three craft notes:

- **Short reason, not full stack trace.** The model does not need
  the stack trace to adapt; it needs the one-line explanation. The
  stack trace lives in Phoenix (mod-108) / replay (mod-111) for
  on-call humans.
- **Recommendation goes in the scratchpad, not the system
  preamble.** If you put it in the preamble, it breaks cache
  coherence (the preamble is supposed to be stable across the
  trajectory).
- **Repeat-loop detection is deterministic code, not an LLM.**
  "Same tool, same arguments, twice in two consecutive steps" is
  a `==` check in the agent loop. Annotate the second-attempt
  turn with `failure_kind="repeat_loop"` and inject a "you just
  called X with Y, consider a different action" turn.

### Why annotate failures instead of dropping them

A common instinct: "the tool failed; let's just erase the failed
call from the scratchpad and let the model try again." This is
exactly backwards. The scratchpad is the record of *what has been
tried*; erasing a failure lets the model re-try the same thing,
burning budget. Manus names this explicitly ("err forward", "do
not sanitise the trajectory"); Cognition names this implicitly
(context continuity > re-plan). Chapters 06 and 07 walk the
industry argument; the mechanical takeaway at this altitude is:
**the trajectory keeps its failures. Compaction (chapter 04)
reduces them; it does not erase them.**

## Phase transitions as continuity events

When the agent moves from one phase to another — e.g., from E₂
(actor, multiple steps) to E₃ (reflector) — the continuity state
has to be stable enough that the next phase can read it. This is
*not* just "write to disk"; it is "write in a shape the next
phase's assembler can consume."

Three concrete transitions and what the context-engineer owns on
each:

### E₁ → E₂ (planner to first actor)

The planner's output is the *plan*. The plan becomes slot 2 of
the first actor envelope (the task is "step 1 of the plan") and
is *also* retained in state so the actor envelope can render it
as reference material.

What the planner's internal reasoning does *not* do: flow into the
actor's scratchpad. The actor's scratchpad starts empty. The
planner's Thought text stays with the planner's turn record; it
does not become the actor's prior Thought.

### E₂ → E₂ (actor step to next actor step)

The scratchpad grows by one Thought/Action/Observation triple (or
the CodeAct equivalent). Nothing phase-transition-specific happens;
the actor's `assemble` reads the same state object with
`current_step_idx` incremented.

### E₂ → E₃ (actor trajectory to reflector)

The reflector reads `render_as_artefact(sp)` — the trajectory as
bullets. The context engineer owns the reduction from raw turns
to bullets. Chapter 04 gives it its full compaction spec; the
baseline:

```
Step 1: Looked up ZIP for San Francisco via lookup_zip. Got 94103.
  Outcome: success.
Step 2: Called get_weather(zip_code=94103, units=imperial).
  Got {temperature_f: 72, conditions: sunny}. Outcome: success.
```

One bullet per step; fields preserved: intent, action, result, outcome.

### E₃ → E₄ (reflector diagnosis to replanner)

The reflector's output is a structured diagnosis — see chapter 02's
E₃ envelope spec. The replanner's state object reads the diagnosis
*and* the outcome rollups (not the raw turns). This is the E₄
envelope.

### E₃ → E₂ (reflector says "continue")

If the reflector's recommendation is "continue", the loop goes back
to E₂ with the same scratchpad, possibly with the reflector's
recommendation injected as a system-like turn in the scratchpad
(trust-tagged `reflector_output`, rendered at the top of the next
actor envelope's slot 3).

## A state-shape worked example

To make this concrete, a minimal end-to-end state for a 5-step
trajectory with one failed step and one reflector pass:

```python
# After the full trajectory completes:
state = TrajectoryState(
    user_goal="What's the weather in San Francisco and should I bring a jacket?",
    plan=[
        {"step": 1, "intent": "look up SF ZIP"},
        {"step": 2, "intent": "fetch current weather"},
        {"step": 3, "intent": "answer the user"},
    ],
    scratchpad=Scratchpad(
        trajectory_id="traj-9f1",
        turns=[
            # Step 1
            ScratchpadTurn(turn_id="t1", role="assistant", phase="actor",
                            step_idx=1, outcome="success",
                            content={...thought and lookup_zip call...},
                            trust_tag="plan_from_planner"),
            ScratchpadTurn(turn_id="t2", role="tool", phase="actor",
                            step_idx=1, tool_name="lookup_zip",
                            tool_call_id="c1", outcome="success",
                            content={...result...},
                            trust_tag="tool_result"),
            # Step 2 — failed
            ScratchpadTurn(turn_id="t3", role="assistant", phase="actor",
                            step_idx=2, outcome="failed",
                            content={...get_weather call...},
                            trust_tag="plan_from_planner"),
            ScratchpadTurn(turn_id="t4", role="tool", phase="actor",
                            step_idx=2, tool_name="get_weather",
                            tool_call_id="c2", outcome="failed",
                            content={"error": "HTTP 500 upstream timeout"},
                            trust_tag="tool_result"),
            # Failed-step annotation injected
            ScratchpadTurn(turn_id="t5", role="system", phase="actor",
                            step_idx=2, outcome=None,
                            content=FailedStepAnnotation(
                                turn_id="t4",
                                failure_kind="tool_error",
                                short_reason="upstream timeout on get_weather",
                                detector="tool_runtime",
                                detected_at_step=2,
                                recommendation="retry after 30s or try get_forecast",
                            ),
                            trust_tag="system"),
            # Step 2 retry — success
            ScratchpadTurn(turn_id="t6", role="assistant", phase="actor",
                            step_idx=2, outcome="success",
                            content={...retry call...},
                            trust_tag="plan_from_planner"),
            ScratchpadTurn(turn_id="t7", role="tool", phase="actor",
                            step_idx=2, tool_name="get_weather",
                            tool_call_id="c3", outcome="success",
                            content={"temperature_f": 72, "conditions": "sunny"},
                            trust_tag="tool_result"),
            # Step 3 — final answer
            ScratchpadTurn(turn_id="t8", role="assistant", phase="actor",
                            step_idx=3, outcome="success",
                            content="It's 72°F and sunny in SF; no jacket needed.",
                            trust_tag="plan_from_planner"),
        ],
    ),
    current_step_idx=3,
)
```

Read this against chapter 02's `assemble("actor", state, …)`: the
step-3 actor envelope's slot 3 contains t1–t7, with t4 marked
failed and t5 the annotation that explains why. Step 3's actor does
not need to know t4 happened *mechanically* — it just reads the
scratchpad and sees the context — but the annotation is what makes
"does the agent take away the right lesson" measurable in
mod-108's attribution plumbing.

## Pitfalls specific to cross-call continuity

- **Erasing failed turns.** The most common anti-pattern. Preserve
  them; annotate them; let the model see the lesson.

- **Storing raw tool results inline when they are large.** The
  scratchpad bloats, the window fills, and later steps spend
  attention budget on bytes the model does not need in full.
  Tier the storage.

- **Writing to scratchpad without a trust tag.** Breaks mod-109's
  indirect-injection defence at the trajectory level. If you
  can't decide the tag, pick the most restrictive and move on.

- **Writing to the scratchpad without a `turn_id`.** The chapter
  04 compaction and the mod-111 replay both need stable ids.
  Generate one on every write.

- **Letting turn ordering drift.** Inserting an annotation
  turn "after the fact" (e.g., the reflector annotates step 3
  retroactively) must be done either by (a) appending the
  annotation as its own turn with the step_idx of the step it
  annotates, or (b) by modifying the annotated turn's `outcome`
  field and nothing else. Reordering turns breaks the mod-111
  linear replay.

- **Persisting scratchpad without `trajectory_id`.** Resumed
  sessions become un-identifiable; mod-108 attribution breaks;
  mod-111 replay cannot reconstruct. Always set `trajectory_id`
  at creation.

- **Different phases writing to the scratchpad differently.**
  One canonical writer (the agent loop); readers are per-phase
  renderers. If you let phases write their own turn shapes, the
  schema drifts.

## Where this hands off

- **Chapter 04** picks up compaction: given this scratchpad
  shape, how do you reduce it between phases without losing the
  continuity this chapter installed?
- **Chapter 05** picks up subagent handoff: when a parent spawns
  a child, how much of the parent's scratchpad does the child
  see, and how does the child's scratchpad merge back?
- **Mod-104** owns the long-term memory tier the scratchpad
  eventually promotes into on session end.
- **Mod-106** owns the cache-coherent layout of the rendered
  scratchpad — turn ordering and `turn_id` stability both affect
  prefix cache hit rate.
- **Mod-108** owns per-turn attribution — which turns were in
  the envelope when the final answer was produced and which
  mattered.
- **Mod-111** is the replay surface this chapter's data model is
  shaped for.

## Summary

- The scratchpad becomes a persisted datum with typed turns,
  trust tags, `turn_id`s, and outcome fields the moment the agent
  runs across process boundaries.
- Per-phase renderers (actor, reflector, replanner) read one
  canonical scratchpad and produce different projections: full
  history, trajectory-as-artefact bullets, outcome rollups.
- Tool results persist in three tiers — inline (small), reference
  (medium), summarised-and-cold (large) — and the tiering is
  workload-tunable but the structure is invariant.
- Failed steps are *annotated, not erased*. The annotation is a
  first-class turn with `failure_kind`, `short_reason`,
  `detector`, and `recommendation`; the next actor envelope
  renders it so the model sees the lesson.
- Phase transitions (E₁→E₂, E₂→E₂, E₂→E₃, E₃→E₄, E₃→E₂) are
  continuity events; the context engineer owns the write-side
  and read-side shape at each one.
- Pitfalls: erasing failures, storing raw large results inline,
  untagged turns, missing `turn_id`s, out-of-order inserts.

Chapter 04 picks up compaction — how to keep the scratchpad
bounded as the trajectory grows without losing the continuity
this chapter installed.
