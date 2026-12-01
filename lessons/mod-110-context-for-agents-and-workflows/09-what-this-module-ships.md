# What This Module Ships

## Motivation

Mod-110 is a fourteen-hour module. By the end, a learner should
have produced five concrete, reviewable artefacts and internalised
two industry essays. This chapter names each artefact, the
quality bar on it, and the pacing split that makes the fourteen
hours work.

The five deliverables mirror the five exercises. Each exercise is
calibrated so a learner who ships the acceptance criteria has
produced the artefact at a quality a peer reviewer will accept.

## The five deliverables

### Deliverable 1 — Per-step envelope design for one workflow

**Shipped by:** [`exercise-01`](exercises/exercise-01-per-step-envelope-design-for-one-workflow.md).

**The artefact.** A per-phase envelope specification for *one*
multi-step workflow in your product — one phase per section
(planner, actor, reflector, replanner; some may be absent for
your workload), each section listing required slots, forbidden
slots, trust tags, the compaction interaction, and the specific
cross-references to mod-101 / mod-102 / mod-105 that install the
slots.

**Quality bar.**

- Each phase that your workflow uses has its envelope template
  as code *and* as a human-readable table.
- At least one phase has the "forbidden slots" list filled in
  with reasoning (not just "N/A").
- Trust tags across phases are specified; no phase silently
  drops a tag.
- A peer reviewer can read the spec and reproduce the envelope
  bytes for a given state, without further conversation.

**Why it comes first.** The per-phase envelope is the foundation
every subsequent deliverable reads against. Shipping it in
exercise 01 means exercises 02–05 have a specific envelope to
act on.

### Deliverable 2 — Cross-call continuity and compaction policy

**Shipped by:** [`exercise-02`](exercises/exercise-02-cross-call-continuity-and-compaction-policy.md).

**The artefact.** A continuity + compaction spec for the
workflow from deliverable 1, consisting of:

- Scratchpad schema (chapter 03's `ScratchpadTurn` adapted to
  your workload).
- Tool-result memory tiering table (which tool results go
  inline, which by reference, which cold).
- Failed-step annotation schema and rendering shape.
- Compaction triggers (phase boundary, step threshold, budget
  pressure) with thresholds set for your workload.
- Compaction output schema, including the `tag_inheritance`
  and `failed_attempts` preservation validators.
- A sample trajectory walked end-to-end showing a compaction
  firing and the resulting envelope deltas.

**Quality bar.**

- The scratchpad schema compiles and the sample trajectory
  round-trips through it (write, read, render).
- The compaction output passes its own validators on at least
  one real (or realistic) trajectory.
- Trust tags are preserved across compaction; the
  `tag_inheritance` list is non-empty on any summary derived
  from retrieval or tool-result turns.
- Failed-step annotation entries survive compaction; a dropped
  failure is caught by the validator.

### Deliverable 3 — Subagent handoff contract via LangGraph

**Shipped by:** [`exercise-03`](exercises/exercise-03-subagent-handoff-contract-via-langgraph.md).

**The artefact.** A concrete LangGraph implementation of the
chapter-05 handoff contract for one subagent boundary in your
workflow, consisting of:

- `ParentToChild` and `ChildToParent` Pydantic / dataclass
  schemas.
- LangGraph state object including the handoff fields and the
  trust-tag inheritance rule.
- Sub-graph (or `Send` / `Command` call) that implements the
  child's envelope and runs the child.
- Validation of the child's `ChildToParent` against the
  delivery's `return_schema`.
- Parent's absorb step writing the return into its state,
  including a failed-step annotation when the child reports
  `partial` or `failed`.
- A worked example running at least one successful handoff and
  one explicitly failed handoff, with replay data captured.

**Quality bar.**

- The code runs; both the happy path and the failed-child
  path produce the expected state deltas.
- The `tool_allowlist` is enforced — the child cannot invoke a
  tool outside the allowlist.
- Trust tags from `required_context` arrive in the child's
  envelope with their tags intact; the child's `facts_added`
  carries tags to the parent on return.
- The `handoff_id` chain in the resulting trace is traversable
  (chapter-05 / mod-111 replay requirement).

### Deliverable 4 — Cognition and Manus essay annotation

**Shipped by:** [`exercise-04`](exercises/exercise-04-read-cognition-and-manus-essays-and-annotate.md).

**The artefact.** Two annotated essay walks:

- Cognition's *Don't Build Multi-Agents* read with inline
  annotations mapping each claim to the mod-110 chapter it
  touches.
- Manus's *Context Engineering for AI Agents* read with
  inline annotations mapping each lesson to the mod-110
  deliverable (above) it informs.
- A short synthesis — three to five bullet points — describing
  the design posture your workflow adopts, naming which
  Cognition claim or Manus lesson it is honouring or
  explicitly departing from and why.

**Quality bar.**

- Every claim in Cognition is annotated with a reading, not
  skipped.
- Every lesson in Manus is annotated with the deliverable
  (1–3) it affects.
- The synthesis has at least one *explicit departure* — a
  place where your workflow does not follow the essay, with a
  defensible reason. ("We do fan out in parallel because our
  sub-tasks are provably independent per section 06.2".) If
  the synthesis has no departures, the essay was read as
  dogma, not as an argument.

### Deliverable 5 — Ownership line with `agentic-ai-engineer`

**Shipped by:** [`exercise-05`](exercises/exercise-05-ownership-line-with-agentic-ai-engineer.md).

**The artefact.** A written ownership table for the workflow from
deliverables 1–3, dividing every artefact / decision into one of
four columns: context-engineer-owned,
agentic-ai-engineer-owned, co-owned (with naming of the
collaboration shape), or routed to `agentic-safety-engineer`.
Plus, a one-page "handoff artefact" document that could be sent
to a specific agentic-ai-engineer counterpart for a review.

**Quality bar.**

- Every artefact mod-110 produces (per-phase envelopes,
  scratchpad schema, compaction policy, handoff contract,
  attribution plumbing) is placed in one column.
- Every decision point in the chapter-08 seam (phase sequence,
  loop budgets, framework choice, subagent decomposition)
  is placed in one column.
- The handoff artefact is concrete enough that the
  agentic-ai-engineer peer can read it, in under 15 minutes,
  and identify the two most important envelope-shape
  consequences of a proposed agent change.
- At least one item is routed to `agentic-safety-engineer`
  with the specific signal and the handoff shape named.
  (If nothing routes up, the workflow probably has an
  autonomy posture that still needs to be audited.)

## Pacing split

The fourteen hours split like this. Treat it as a budget to
defend, not an hourly contract — if ex. 01 takes six hours
because the workflow is unusual, exercises 02–05 compress
accordingly.

```
Chapters (reading + notes)                     ~3 hours
  ch. 01–02 (framing + per-step envelopes)       ~45 min
  ch. 03–04 (continuity + compaction)            ~45 min
  ch. 05 (handoff contract)                      ~30 min
  ch. 06–07 (Cognition + Manus essays)           ~45 min  (essay reading + ch. 06/07 walks)
  ch. 08–09 (ownership, this chapter)            ~15 min

Exercises                                     ~11 hours
  ex. 01 per-step envelope design                ~2 h
  ex. 02 continuity + compaction policy          ~2 h
  ex. 03 LangGraph handoff contract              ~3 h
  ex. 04 Cognition + Manus annotation            ~2 h
  ex. 05 ownership line                          ~2 h
```

The chapters alone do not make the role; the exercises do. If the
budget is tight, compress the chapters (skim the single-essay
walks in chapters 06 and 07; re-read the essays themselves) in
favour of the exercises.

## What is deliberately *not* in the pacing

- **A full agent implementation.** Mod-110 does not require you
  to build a complete new agent. If your workload already has
  one, you are refining its envelope and continuity contract.
  If not, you are building the *context specification* that an
  agent implementation would read against, not the agent
  implementation itself.
- **A benchmark run.** Whole-agent benchmarks are
  `agentic-ai-engineer` / `ai-eval-engineer`'s surface. Mod-108
  teaches the attribution plumbing a context engineer brings to
  a benchmark post-mortem; running the benchmark is not
  mod-110's work.
- **A safety-case document.** `agentic-safety-engineer`'s
  surface. Mod-110 produces the audit-trail shape a safety case
  reads against; writing the case is not this module's output.
- **An MCP server.** Mod-105's chapter-05 surface, and a
  mod-110 chapter-05 reading. If your subagent handoff uses
  MCP, the exercise-03 extension cases (optional) include
  wiring an MCP server; it is not required for the core
  deliverable.

## Quality bar across the five deliverables

A single reviewer could read all five artefacts in sequence and
answer:

1. What envelope does each phase of the workflow produce? (From
   deliverable 1.)
2. How does the scratchpad persist and compact across steps?
   (From deliverable 2.)
3. What does the handoff from parent to child look like, and
   what does the child return? (From deliverable 3.)
4. Which Cognition claim and which Manus lesson is this
   workflow explicitly following, and which is it departing
   from? (From deliverable 4.)
5. Who owns each decision in this workflow, and what is routed
   where? (From deliverable 5.)

If a reviewer can answer all five without a conversation, the
module is complete. If the reviewer needs an explanation to
understand the artefact, the artefact needs more work.

## What ships outward

Beyond the five deliverables for this learner, the artefacts also
feed downstream modules in the track:

- **Mod-111 (context observability and replay)** consumes the
  scratchpad schema (deliv. 2), the handoff contract
  (deliv. 3), and the ownership table (deliv. 5) to design the
  replay surface that spans trajectories.
- **Mod-112 (context program and cross-functional
  collaboration)** consumes the ownership line (deliv. 5) as a
  template for the role's cross-functional artefact library.
- **`agentic-ai-engineer-learning`** (peer track) can read
  mod-110 learners' handoff artefacts (deliv. 5) as the
  context-engineer counterpart of their own agent-design
  artefact.

## Summary

- Mod-110 ships five concrete deliverables, each tied to an
  exercise: per-step envelope design, continuity + compaction
  policy, subagent handoff contract via LangGraph, Cognition +
  Manus essay annotation, and the ownership line with
  `agentic-ai-engineer`.
- Fourteen-hour pacing: ~5 hours chapters, ~8 hours exercises,
  ~1 hour review.
- Quality bar: a peer reviewer can read the five artefacts in
  sequence and answer the five canonical questions without
  further conversation.
- What mod-110 does not ship: a full agent implementation, a
  benchmark run, a safety-case document, an MCP server.
- Downstream, mod-111 and mod-112 consume mod-110's artefacts;
  the `agentic-ai-engineer` peer track reads mod-110's
  handoff artefacts as the complementary half of their own.

With chapter 09 shipped, the context-engineer's trajectory-
level craft is complete. Mod-111 extends it with the full
observability + replay surface; mod-112 extends it into the
cross-functional artefact library.
