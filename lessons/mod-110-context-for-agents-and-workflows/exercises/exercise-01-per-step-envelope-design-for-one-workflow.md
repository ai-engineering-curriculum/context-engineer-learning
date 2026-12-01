# exercise-01: Per-Step Envelope Design for One Workflow

**Estimated effort:** 2 hours

## Objective

Produce the **per-phase envelope specification** for *one*
multi-step workflow in your product — the chapter-02 artefact
that every subsequent exercise in this module reads against.

For each phase your workflow actually uses (planner, actor,
reflector, replanner — some may be absent), specify:

1. The envelope template, as code *and* as a table (required
   slots, forbidden slots, shape signature).
2. The trust-tag inheritance from phase to phase.
3. The cross-references to mod-101 / mod-102 / mod-105
   deliverables that supply each slot.
4. The specific pitfalls from chapter 02 you are explicitly
   guarding against for this workflow.

This is not a generic template. It is the *workflow-specific*
spec a reviewer can read and use to reproduce the envelope bytes
for any given trajectory state.

## Prerequisites

- Chapters `01-why-trajectory-context-is-different.md` and
  `02-per-step-envelopes-planner-actor-reflector-replanner.md`
  read.
- A specific multi-step workflow in your product — ideally one
  that already runs in production or is being designed for one.
  If multiple candidates, pick:
  - The one going to review next, OR
  - The one whose next change touches an agent boundary, OR
  - The highest-traffic or highest-stakes multi-step workflow
    in your system.
- Access to the current system preamble, tool list, retrieval
  configuration, and any existing agent-loop code for the
  workflow.
- The mod-101 twelve-slot inventory for the workflow if you
  have it. If not, you build a lightweight one as step 1 (same
  as the mod-109 ex. 01 pattern).

## What to produce

```
notes/mod-110/
  envelopes/
    workload.md                  # one-page workload inventory + context
    phase-map.md                 # which phases exist, in what sequence
    envelope-E1-planner.md       # (only if your workflow has E₁)
    envelope-E2-actor.md         # (should be present for any multi-step agent)
    envelope-E3-reflector.md     # (only if your workflow has E₃)
    envelope-E4-replanner.md     # (only if your workflow has E₄)
    assembler.py                 # the `assemble(phase, state, ...)` function
    trust-tag-flow.md            # tag inheritance across phases
    pins.yaml                    # workload id + capture date + reviewers
```

## Section shape — per-phase envelope file

Each `envelope-E<N>-<phase>.md` has the following shape:

```markdown
# Envelope Eⁿ — <phase name> for <workflow name>

## Purpose
<one-paragraph description of what this phase does in this workflow>

## Required slots
| Slot | Content | Source (mod-xxx ch. yy) | Trust tag |
|---|---|---|---|
| 1 — system preamble | ... | mod-102 ch. 03 | system |
| 2 — task | ... | ... | ... |
| ... | ... | ... | ... |

## Forbidden slots
- Slot X: <reason> — including "why for this workflow" and the
  specific damage if the slot were included.

## Shape signature
- Approximate token count: <lo>–<hi>
- Growth model: <constant | linear in step count | linear in plan size | ...>
- Cache stability: <stable across phase / changes per step / ...>

## Trust-tag inheritance
- From E<N-1>: <which tags flow in, under which policy>
- To E<N+1>: <which tags flow out, under which policy>

## Pitfalls guarded against (from ch. 02)
- <pitfall name>: <how this spec avoids it>
```

## Steps

1. **Pick the workflow.** Name it, describe it in one paragraph
   in `workload.md` — including who the user is, what the goal
   is, and how many LLM calls a typical trajectory makes.

2. **Build the one-page slot inventory.** For the workflow,
   list what is in each of the twelve mod-101 slots *today*:
   system preamble (one bullet per policy), tool definitions
   (names + one-line purpose), retrieval sources, memory tiers,
   few-shot examples, user-turn handling, tool-result handling.
   Keep it one page. (This is identical to the mod-109 ex. 01
   inventory step — reuse if already done.)

3. **Author `phase-map.md`.** Which phases does the workflow
   actually use, and in what sequence? Draw the state machine
   as a simple diagram or list:
   - Does the workflow explicitly plan? (E₁ present or not.)
   - Does it reflect / self-review? (E₃ present or not.)
   - Does it replan on failure? (E₄ present or not.)
   - Is it pure ReAct / CodeAct (E₂ only)?

   For each phase present, name the transition conditions
   (what makes the workflow move from one phase to the next).

4. **Author the per-phase envelope specs.** One file per phase
   the workflow uses. Follow the "Section shape" template
   above for each.

5. **Author `assembler.py`.** Implement `assemble(phase, state,
   *, tool_registry, retriever)` for your workflow's phases.
   The function should return the dict representing each
   phase's envelope. Even if your production code assembles
   envelopes differently, the goal here is to make the
   *spec* executable so a reviewer can verify it.

6. **Author `trust-tag-flow.md`.** A single table that shows,
   for each slot in each phase, what trust tags that slot can
   carry, and what the inheritance rule is when the phase
   transitions. This is the chapter-02 trust-tag spec at
   workflow altitude.

7. **Author `pins.yaml`.** Capture date, workload identifier,
   reviewer handles, the specific mod-101 / 102 / 105
   deliverable versions this spec reads against (if you
   version those), and the git SHA the inventory was taken at.

## A reference shape — `pins.yaml`

```yaml
workload:
  name: "customer-support-agent"
  description: "Multi-step support agent: triage, lookup, respond, escalate."
  repo_sha: "<git sha at inventory time>"
  typical_trajectory_length: "8–15 LLM calls"

phases_used:
  - E2_actor        # always present
  - E3_reflector    # runs after every 5 actor steps
  # E1_planner and E4_replanner not used in this workflow

reviewers:
  - role: "agentic-ai-engineer"
    identifier: "<handle>"

capture:
  date: "<ISO date>"
  method: "code-read + preamble-read + run-trace-sample"
```

## Acceptance criteria

- `workload.md` fits on one page and includes the typical
  trajectory length.
- `phase-map.md` names every phase the workflow uses, in the
  order they transition, with explicit transition conditions.
  "Phase is absent in this workflow" is a valid entry; it must
  be stated so the reviewer knows the omission is intentional.
- One `envelope-E<N>-<phase>.md` file per phase the workflow
  uses. Each file has the five sections from the template
  above, including:
  - Required slot table citing at least one mod-101/102/105
    chapter per row.
  - Forbidden slot list with at least one entry and workflow-
    specific reasoning (not "N/A").
  - Trust-tag inheritance row for every transition the phase
    is part of.
  - At least one pitfall from chapter 02 listed as "guarded
    against" with the specific mitigation.
- `assembler.py` runs and returns a dict for each phase present
  given a plausible `TrajectoryState`. If it does not run, the
  spec is not executable and is incomplete.
- `trust-tag-flow.md` names every tag that can appear in any
  phase of this workflow and specifies inheritance across every
  transition (including the compaction boundary from ex. 02,
  marked as "pending ex. 02" if not yet designed).
- `pins.yaml` captures workload id, phases used, reviewer, and
  capture metadata.
- At least one *forbidden slot* decision is specific enough
  that a reviewer can argue with it. "Reflector has no tools —
  else the reflector would start acting and produce a double
  actor on steps 5 and 6" is a specific, arguable claim;
  "Reflector has no tools" is not.

## Stretch goals

- **Walk the spec to a peer in 15 minutes.** Have an
  agentic-ai-engineer or another context engineer who has not
  seen your workflow read the spec cold and state the envelope
  for a given trajectory state. If they can, the spec is
  working.
- **Cross-reference the mod-106 cache layout.** For each
  phase's shape signature, name whether it benefits from
  prefix-cache stability and over which steps. This is the
  Manus lesson 1 (chapter 07) at exercise altitude.
- **Add a "pitfall counterexample" column.** For each phase,
  name one concrete production incident shape that this
  envelope spec would prevent or detect. If nothing comes to
  mind, you may not have specified the slots tightly enough.
- **Generate the slot bytes for one sample trajectory.** Run
  `assembler.py` over a stored trajectory state for each phase
  it passes through and print / diff the resulting envelopes.
  This is the dry run the exercise-02 compaction policy will
  operate on.
- **Author a version-2 spec for a phase you don't have today.**
  Sketch what the envelope would look like if you added a
  reflector, or an explicit planner. A written sketch in
  `envelope-E<N>-pending.md` is enough.
