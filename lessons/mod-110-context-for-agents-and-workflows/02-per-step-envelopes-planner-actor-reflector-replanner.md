# Per-Step Envelopes: Planner, Actor, Reflector, Replanner

## Motivation

Chapter 01 named the first flip: a multi-step agent run has several
envelope shapes stitched together, not one. This chapter gives each
canonical phase its envelope.

The four phases are not an invention; they are the dominant patterns
across the agent-architectures literature:

- **Planner.** The call where the model decomposes the user's goal
  into steps. Appears in Plan-and-Solve (Wang et al., 2023), tree-
  of-thoughts (Yao et al., 2023), and most explicit "planner
  node" agent frameworks.
- **Actor.** The call where the model executes one step — picks a
  tool, emits a tool call, reads the observation. This is the
  ReAct loop body (Yao et al., 2022/2023).
- **Reflector.** The call that reads the trajectory as *data* and
  judges it. Introduced explicitly in Reflexion (Shinn et al.,
  2023); present implicitly in any self-consistency / self-review
  pattern.
- **Replanner.** The call that, given a trajectory that has stalled
  or diverged, writes a new plan. Appears whenever a plan-execute
  loop has a "revise" edge.

A given agent framework may fuse two of these into one call
(ReAct's "Thought" step blurs planner and actor; a "self-reflect
then continue" pattern blurs reflector and replanner). What is
invariant is that *the envelope shape differs between phases*, and
the context engineer owns giving each shape its template.

## The four envelopes, named

For the rest of the module, the four shapes are referred to as
E₁ (planner), E₂ (actor), E₃ (reflector), E₄ (replanner). Each has
required slots, forbidden slots, and a characteristic size /
cache-stability signature.

### E₁ — Planner envelope

**Purpose.** Produce an ordered plan: a list of steps, optionally
with per-step preconditions, expected outputs, and tool hints.

**Required slots** (mod-101 numbering kept for continuity):

| Slot | Content for planner |
|---|---|
| 1 — system preamble | Role ("you are a planner for X"), plan-shape constraint ("return steps in JSON schema Y"), stop criteria ("plan stops when goal is proven complete"). |
| 2 — user context / task | The user's original request, *verbatim*. Not summarised. |
| 3 — conversation / history | Normally empty on step 1. On a replan (phase E₄), see below. |
| 4 — retrieved knowledge | Only *goal-level* retrieval: "the top five related past plans", "the policy document that constrains what tools exist for this domain". Not per-step retrieval — that is E₂'s job. |
| 5 — tool definitions | **The planner usually does *not* see tool definitions with full argument schemas.** It sees a *tool catalogue summary* — the list of tool names, one-line purposes, and any policy constraints. Chapter 05 of mod-105 is the "tool catalogue" surface; chapter 02 of mod-105 is the "full tool schema" surface. The planner reads the former, not the latter. |
| 6 — constraints | Plan-level: max steps, budget, forbidden actions. |

**Forbidden slots.** Prior Thought/Action/Observation history (that
goes to E₂). Per-step retrieved chunks (E₂'s problem). Full tool
argument schemas (bloats the planner envelope without helping; the
planner picks tools by *name*, not by argument shape).

**Shape signature.** Short, cache-stable. The planner envelope
changes only when the *goal* changes. Across replan calls in the
same run, it changes in slot 3 (prior plan becomes history) and
possibly slot 2 (clarified user turn).

### E₂ — Actor envelope

**Purpose.** Execute one step. Pick a tool (or none, for a final-
answer step), emit the tool call, read the observation.

**Required slots:**

| Slot | Content for actor |
|---|---|
| 1 — system preamble | Role ("you are the actor; you execute one step of the plan"), scratchpad shape, loop-termination signal. |
| 2 — task | The *current step*, not the full plan. One step's description. (The full plan may be in slot 3 as reference, but the *task* is the current step.) |
| 3 — history | Full Thought/Action/Observation scratchpad from prior steps in this trajectory. The scratchpad is the mod-105 ch. 06 shape. |
| 4 — retrieved knowledge | *Per-step* retrieval: the chunks relevant to this step's task. The mod-103 ch. 05 last-mile. |
| 5 — tool definitions | **Full tool schemas**, pruned per mod-105 ch. 03. On step K, the tools exposed are those plausibly useful for step K. |
| 6 — constraints | Step-level: max tool calls for this step, cost cap, trust tags on observations from the prior step (mod-109 ch. 04). |

**Forbidden slots.** The planner's draft reasoning if a planner call
preceded this actor call (the *plan* flows forward, the planner's
scratchpad does not — chapter 05 revisits this at the handoff
boundary).

**Shape signature.** Long and growing. The scratchpad is the
dominant slot; it grows linearly in step count. Chapter 04's
compaction policy is what keeps it bounded.

### E₃ — Reflector envelope

**Purpose.** Read the trajectory *as data* and judge whether it
succeeded, failed, needs more steps, or needs a replan.

**Required slots:**

| Slot | Content for reflector |
|---|---|
| 1 — system preamble | Role ("you are the critic; evaluate the trajectory against the plan and goal"), judgement schema ("return `{succeeded: bool, reason: str, recommendation: "continue"\|"replan"\|"stop"}`"). |
| 2 — task | The original user goal *and* the plan the actor was executing. |
| 3 — history | The actor trajectory presented as *reviewable artefact*: Step 1 did X, got Y; Step 2 did Z, got W. Typically formatted as a bullet list rather than the raw scratchpad — the reflector is looking *at* the trajectory, not continuing it. |
| 4 — retrieved knowledge | Normally none. If the reflector needs to check facts, that is a separate verifier call, not a reflector envelope. |
| 5 — tool definitions | None. The reflector does not act; it judges. |
| 6 — constraints | Judgement criteria specific to this domain. |

**Forbidden slots.** Any slot that would let the reflector *continue
the agent* (tool definitions, scratchpad presented as if the
reflector is the next actor). Mixing those into the reflector
envelope is the single most common mistake in self-reflection
implementations — the "reflector" turns into a second actor and
either duplicates work or drifts.

**Shape signature.** Short to medium. The trajectory-as-artefact
summary is the dominant slot.

### E₄ — Replanner envelope

**Purpose.** Given a reflection that said "replan", produce a new
plan that accounts for the state reached so far.

**Required slots:**

| Slot | Content for replanner |
|---|---|
| 1 — system preamble | Role ("you are replanning; write a new plan starting from the state reached, not from scratch"). |
| 2 — task | Original user goal + reflector's diagnosis. |
| 3 — history | The *outcomes* of the prior plan's steps — what succeeded, what failed, what was learned. Compact form; not the raw scratchpad. |
| 4 — retrieved knowledge | Same as planner's; goal-level. |
| 5 — tool definitions | Tool catalogue summary (same as planner). |
| 6 — constraints | Original plan-level constraints *plus* "do not repeat the failed attempt in the same way." |

**Forbidden slots.** The full prior scratchpad (bloats without
helping — the *lessons* belong in slot 3, not the raw turns). Full
tool schemas (same as planner).

**Shape signature.** Short, cache-unfriendly across replans (slot 3
changes each replan). This is why replans are expensive and chapter
08's note about "avoid replans when continuity would do" applies.

## The four envelopes, as a table

```
Phase       Slot 2 (task)          Slot 3 (history)             Slot 5 (tools)
──────────  ─────────────────────  ───────────────────────────  ──────────────────────
Planner     Original user goal     Empty (or prior plans on     Catalogue summary
E₁                                 replan)                      (names + purposes)

Actor       Current step from      Full scratchpad from         Full schemas, pruned
E₂          the plan                prior steps                 (mod-105 ch. 03)

Reflector   Goal + plan being      Trajectory-as-artefact       None
E₃          evaluated               (reviewable bullets, not
                                    raw scratchpad)

Replanner   Goal + reflector's     Prior-plan outcomes          Catalogue summary
E₄          diagnosis               (compact, not raw)
```

## ReAct as E₂-only; CodeAct as E₂ with an action-space twist

The two baseline patterns from mod-105 ch. 06 sit in this frame
cleanly:

- **ReAct** is an agent that uses *only* E₂, repeatedly. There is
  no distinct planner phase; the model's Thought before each Action
  is the inline plan for that one step. There is no distinct
  reflector phase; if the model decides the answer is wrong, it
  loops with a new Thought. Simplicity is the virtue; the price is
  that every step pays the full E₂ cost, and the scratchpad can
  grow until the compaction policy (chapter 04) kicks in.

- **CodeAct** is also E₂-only, but the action space is executable
  code rather than one tool call per step. The envelope shape is
  unchanged; what changes is slot 3's shape (observations include
  `stdout`/`stderr`, and multiple logical "tool calls" may fit in
  a single Thought → Action → Observation triple because the code
  composes them). The *actor* envelope is the same; the step
  boundary is coarser.

Plan-and-Execute (Wang et al., 2023 — "Plan-and-Solve") is the
prototype for a planner-plus-actor split: one E₁ call produces a
plan, then N E₂ calls execute it, then possibly one E₃ reflector
call and a loop back. Reflexion (Shinn et al., 2023) adds an
explicit E₃ step after each failure, where the reflector's output
is written into the next trajectory's E₂ envelope as a
"lessons-from-previous-attempt" preamble entry.

## A minimal four-envelope assembler, in code

The pattern each framework implements is some variant of this. The
context-engineer's deliverable is the per-phase assembler — the
counterpart to mod-102's typed assembler, but phase-aware.

```python
# agents/envelopes.py — per-phase envelope templates.
from dataclasses import dataclass
from typing import Literal, Optional

Phase = Literal["planner", "actor", "reflector", "replanner"]

@dataclass
class TrajectoryState:
    """The cross-step state the assembler reads from. Chapter 03
    specifies the fields in detail."""
    user_goal: str
    plan: Optional[list[dict]] = None            # None until E₁ runs
    scratchpad: list[dict] = None                # growing on each E₂
    prior_plan_outcomes: list[dict] = None       # for E₄ history
    reflector_diagnosis: Optional[dict] = None   # most recent E₃ output
    current_step_idx: int = 0

def assemble(phase: Phase, state: TrajectoryState, *,
             tool_registry, retriever) -> dict:
    """Return the envelope — slot dict — for the requested phase.

    Each phase has a *different* shape. The function is the
    contract between the agent framework and the envelope.
    """
    if phase == "planner":
        return {
            "system": PLANNER_PREAMBLE,
            "task": state.user_goal,
            "history": None,
            "retrieved": retriever.goal_level(state.user_goal),
            "tools": tool_registry.catalogue_summary(),
            "constraints": PLAN_CONSTRAINTS,
        }

    if phase == "actor":
        step = state.plan[state.current_step_idx]
        return {
            "system": ACTOR_PREAMBLE,
            "task": step,                        # just the current step
            "history": state.scratchpad,
            "retrieved": retriever.step_level(step),
            "tools": tool_registry.render_full(
                tool_registry.select_for_step(step)
            ),
            "constraints": step_constraints(step),
        }

    if phase == "reflector":
        return {
            "system": REFLECTOR_PREAMBLE,
            "task": {"goal": state.user_goal, "plan": state.plan},
            "history": trajectory_as_artefact(state.scratchpad),
            "retrieved": None,
            "tools": None,
            "constraints": REFLECTION_CRITERIA,
        }

    if phase == "replanner":
        return {
            "system": REPLANNER_PREAMBLE,
            "task": {
                "goal": state.user_goal,
                "diagnosis": state.reflector_diagnosis,
            },
            "history": state.prior_plan_outcomes,   # compact form
            "retrieved": retriever.goal_level(state.user_goal),
            "tools": tool_registry.catalogue_summary(),
            "constraints": REPLAN_CONSTRAINTS,
        }

    raise ValueError(f"unknown phase: {phase}")
```

The shape is the contract. The agent framework calls `assemble`
with the phase it is about to execute, and the assembler returns
the envelope. Four phases, four templates.

## Trust-tag inheritance across phases

Mod-109 ch. 04's trust-tagged context extends into mod-110 at the
phase boundaries. The rule:

- A tag set in one phase's slot stays with the content when it
  flows into a later phase's slot.
- The actor's slot 4 chunk that carries `trust=retrieved` keeps
  that tag if it is quoted into the reflector's slot 3 trajectory
  summary.
- A failed tool result (slot 3 observation) that carries
  `trust=tool_result` keeps that tag when carried forward as a
  "prior failure" in E₄'s slot 3.
- The planner's own output (the plan itself) carries
  `trust=plan_from_planner` when it flows into the actor's slot 2.

This rule prevents a specific attack class — indirect injection
via a tool result that looks like trusted plan text by the time it
reaches the next actor envelope. Chapter 04 of mod-109 taught the
single-call version; chapter 04 of *this* module ties the trust-tag
inheritance to the compaction policy so that summaries do not
strip tags.

## Pitfalls specific to per-phase envelopes

- **Fusing E₂ and E₃ into one call.** "Let the actor also judge
  itself at the end." This costs attention budget on an orthogonal
  task; the actor does worse on execution *and* worse on
  self-judgement than two separate calls with the right envelope
  each. If budget pressure makes this tempting, measure first.

- **Sending the full tool schema catalogue to the planner.** This
  is what happens when a framework has one `tools` parameter and
  passes it to every LLM call regardless of phase. The planner
  only needs names + purposes; full schemas bloat its envelope
  without helping and hurt cache coherence (the planner envelope
  is supposed to be cache-stable; sticking the full schema list in
  it makes it change every time the schema list changes).

- **Letting the reflector continue the trajectory.** The reflector
  was given tool definitions "just in case." Now the reflector
  starts calling tools. Now you have two actors; one is
  mis-prompted. The remedy is structural: the reflector envelope
  *does not include slot 5*. The agent framework either refuses
  to execute tool calls from a reflector response or routes them
  to a fresh actor call — but the envelope should make the
  reflector unable to call tools at all.

- **Carrying the full scratchpad into E₁ or E₄.** The planner /
  replanner reads *outcomes*, not raw turns. Carrying raw turns
  forward bloats the envelope and surfaces attention-weight waste
  on text the model does not need to re-read in order to plan.
  Chapter 04 details the summarisation that produces the
  "outcomes" shape.

- **Changing the system preamble between consecutive actor steps.**
  Breaks the mod-106 cache prefix. If you need per-step
  instruction tuning, put it in slot 6 (constraints) or
  explicitly in slot 2 (the step's task description); keep slot
  1 stable across the whole trajectory within a phase.

- **Confusing phase with "LLM call."** A single model call can be
  the actor for step K *and* implicitly plan step K+1 inside the
  same Thought. That is still one E₂; the plan-inside-Thought is
  a locally-scoped plan, not a global one. A *new* E₁ call is a
  new phase; a Thought-inside-E₂ that happens to mention next
  steps is not.

## Where this hands off

- **Chapter 03** picks up the slot 3 continuity question — how the
  scratchpad persists, how tool results are stored, how failed
  steps are annotated so the next actor envelope reads them
  correctly.
- **Chapter 04** picks up the slot 3 compaction question — how
  the scratchpad is summarised between phases so the envelope
  stays within budget.
- **Chapter 05** picks up the cross-envelope question — how a
  parent agent hands an envelope to a child agent and how the
  child's return flows back into the parent's state.
- **Mod-106 ch. 4** is the cache-coherence surface that reads
  against this chapter's phase stability.
- **Mod-108** is where phase-boundary attribution is measured —
  which E₁ was responsible for the final outcome, which E₂ was
  the attention-weight hotspot, which E₃ correctly diagnosed a
  failure.
- **Mod-111** is where the four-phase envelope sequence is
  reconstructed from the replay log.

## Summary

- Multi-step agents run through four canonical phases — planner
  (E₁), actor (E₂), reflector (E₃), replanner (E₄) — each with its
  own envelope shape.
- The four shapes differ in which slots they require and which
  they forbid: the planner reads a tool *catalogue summary*; the
  actor reads *full schemas, pruned per step*; the reflector
  reads the trajectory *as artefact* and has no tools; the
  replanner reads *outcomes*, not raw turns.
- ReAct is E₂-only; CodeAct is E₂-only with an executable-code
  action space; Plan-and-Execute is E₁ + many E₂s; Reflexion adds
  an explicit E₃ step.
- A phase-aware assembler is the context-engineer's deliverable —
  mod-102's typed assembler, split by phase.
- Trust tags inherit across phases; summaries must not strip
  tags.
- Common pitfalls: fusing phases, over-sized tool slots in
  non-actor phases, giving the reflector tool access, carrying
  raw scratchpad into planner / replanner envelopes, breaking
  cache prefix with per-step preamble changes.

Chapter 03 picks up the scratchpad / tool-result / failed-step
continuity surface — the three cross-call state surfaces that make
the actor envelope's slot 3 meaningful.
