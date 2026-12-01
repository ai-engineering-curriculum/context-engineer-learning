# Handoffs and Deferrals

## Motivation

Chapters 02–07 built the context-engineer's slice of a multi-step
agent run: per-step envelopes, cross-call continuity, compaction,
subagent handoff contracts, and the Cognition + Manus industry
arguments. The slice is bounded. Two peer roles own the parts
that sit outside it, and getting the ownership line right is the
difference between "the context engineer is a useful partner" and
"the context engineer is trying to own the agent."

This chapter draws the two lines:

- **`agentic-ai-engineer` (peer, level 30).** Owns the agent's
  *design* — planner shape, step policy, loop-termination, the
  decision to adopt a multi-agent architecture, the framework
  selection, the whole-agent evaluation. The chapter 05 handoff
  contract assumes an agentic-ai-engineer has already decided
  that a handoff is the right shape; this chapter names what
  the context engineer owes them and what they owe back.
- **`agentic-safety-engineer` (downstream, level 40).** Owns
  *frontier-agent safety* — corrigibility analysis,
  deceptive-alignment research, catastrophic-risk and
  dangerous-capability evaluations, safety cases for high-
  stakes autonomous systems. Mod-110's craft can introduce
  trajectory-level risk surfaces that the context engineer
  surfaces and routes upward; this chapter names which risks
  cross the line.

Both roles work *with* the context engineer. The line here is
not "who the smartest person is"; it is "whose deliverable owns
the artefact."

## The seam vs. `agentic-ai-engineer`

### What `agentic-ai-engineer` owns

The agent itself. In concrete terms:

1. **Planner shape.** Whether the agent plans explicitly or not;
   whether planning is tree-of-thoughts, Plan-and-Solve,
   Reflexion, best-of-N, voting, or something custom. The
   control structure of planning is theirs.
2. **Step policy.** On a given turn, what the model is *asked
   to do* — "act", "plan", "reflect", "decide to stop" — and
   the branching logic that routes the result. The *per-step
   envelope* shape (mod-110 ch. 02) is a context-engineer
   deliverable; the *per-step policy* that decides which phase
   runs next is `agentic-ai-engineer`'s.
3. **Loop termination.** When the agent stops — success, max
   steps, budget cap, user interrupt, escalation to human.
   Which signals end the loop and what the loop does on each.
4. **Multi-agent orchestration decision.** Whether the agent is
   one agent or many; whether workers fan out in parallel; the
   topology of the orchestration. (Chapter 06 argues
   *continuity* is usually the right call, but the decision
   itself is agentic-ai-engineer's.)
5. **Agent-framework selection.** LangGraph vs. Letta vs.
   Agent SDK vs. Semantic Kernel vs. a custom runner — the
   framework is theirs. The context engineer *consults* on
   envelope-shape consequences but does not own the framework
   choice.
6. **Whole-agent evaluation.** AgentBench, GAIA, SWE-bench,
   τ-bench, HumanEval, custom production A/B tests. The "did
   the agent succeed" metric and its eval regime.

### What the context engineer owns

The envelope the agent runs in, at every altitude the agent has
one. In concrete terms:

1. **Per-phase envelope templates (ch. 02).** E₁ planner, E₂
   actor, E₃ reflector, E₄ replanner. Which slots each phase
   requires, which it forbids, and the trust-tag inheritance
   rule.
2. **Cross-call continuity state (ch. 03).** Scratchpad schema,
   tool-result memory tiering, failed-step annotation shape,
   phase-transition write/read contracts.
3. **Compaction policy (ch. 04).** Triggers, inputs, outputs,
   validation, trust-tag preservation.
4. **Subagent handoff contract (ch. 05).** `ParentToChild`,
   `ChildToParent`, absorb — the shape at every subagent
   boundary the agentic-ai-engineer has designed.
5. **Context attribution plumbing (mod-108, extended for
   trajectories).** Which slot's content contributed to which
   output at which step; per-phase tag; cross-step
   attribution.
6. **Envelope-side security posture (mod-109, extended for
   trajectories).** Trust tags across phases, indirect-
   injection resistance in long-horizon runs, audit trail of
   envelope contents per step.

### Where the two meet: the per-step policy / per-step
envelope seam

The clearest example of the seam:

- **`agentic-ai-engineer`** decides "the planner runs at step 1,
  then an actor loop runs until the reflector says stop or 15
  steps elapse, then a reflector runs, then if the reflector
  says 'replan' a replanner runs and the actor loop re-starts".
- **Context engineer** decides "the planner's envelope contains
  the user goal and the tool catalogue summary, not the full
  tool schemas; the actor's envelope contains the current
  step and the compacted scratchpad; the reflector's envelope
  contains the trajectory-as-artefact and no tools; the
  replanner's envelope contains the outcome ledger and the
  diagnosis."

Both role's artefacts combine to produce a running agent. The
agentic-ai-engineer writes the *control flow* (which phase, when,
with what branching condition); the context engineer writes the
*envelope template* (what bytes the model reads in each phase).

### Handoff artefacts

What the context engineer hands to agentic-ai-engineer for
review:

- **Per-phase envelope templates**, one per phase the agent
  uses, as code (the `assemble(phase, state, ...)` function from
  ch. 02) and as a human-readable table of "required /
  forbidden / shape signature" per slot per phase.
- **Scratchpad schema** and the three renderers (actor,
  reflector, replanner) from ch. 03.
- **Compaction policy** including triggers, schema, and
  validators from ch. 04.
- **Subagent handoff contract** including `ParentToChild` and
  `ChildToParent` schemas from ch. 05.
- **Trust-tag inheritance table** across phases and compaction
  (from ch. 02 / 04).
- **Context attribution hooks** that plug into the agent
  framework's replay surface (mod-108 / mod-111).

What the agentic-ai-engineer hands to the context engineer for
review:

- **Phase sequence and transition conditions.** The state
  machine or flowchart of the agent's control flow.
- **Tool inventory.** The full catalogue of tools the agent may
  call, with their mod-105 definitions.
- **Loop budgets.** Max steps per phase, max total steps,
  wall-clock bounds.
- **Subagent decomposition.** Which phases are handed off to
  subagents, which are inline.
- **Evaluation plan.** Which metrics the agent-level eval
  tracks and how envelope-side regressions will show up in
  them.

Exercise 05 of this module produces a worked version of these
handoff artefacts for a specific agent.

### Common friction points on this seam

Four failures to flag, so you can recognise them when they
happen:

1. **Context engineer ships envelope templates that assume a
   phase sequence the agentic-ai-engineer did not commit to.**
   E.g., the context engineer writes an E₃ reflector envelope
   for an agent that is ReAct-only (no explicit reflector).
   The template is unused. Fix: align on which phases exist
   before designing their envelopes.

2. **Agentic-ai-engineer ships a loop that mutates the
   context schema at run time.** E.g., adds a new field to the
   scratchpad turns on a condition, without updating the
   schema. The context engineer's compaction validator breaks.
   Fix: schema changes go through the context engineer.

3. **Subagent handoff spawned without a context contract.** The
   agentic-ai-engineer added a sub-graph node; the delivery
   has no `required_context`, no `return_schema`. The context
   engineer sees a trajectory where facts are mysteriously
   missing from a child's outputs. Fix: the chapter-05
   contract is a gate — no new handoff without it.

4. **Agent-level benchmark regresses, both roles claim it is
   the other's problem.** The agentic-ai-engineer says the
   envelope changed; the context engineer says the step
   policy changed. Mitigation: mod-108's attribution plumbing
   tells you which it is per-trajectory, and that evidence is
   the arbiter.

## The seam vs. `agentic-safety-engineer`

### What `agentic-safety-engineer` owns

Frontier-agent safety. Specifically:

1. **Corrigibility.** Whether the agent will accept correction,
   shutdown, or scope reduction from its operator; whether
   trajectories preserve the operator's ability to intervene.
2. **Long-horizon safety cases.** Formal arguments that an
   autonomous agent, given its capabilities, will not cause
   specific categories of harm. Deployed at the model-level
   capability tier `agentic-safety-engineer` operates at.
3. **Dangerous-capability evaluations.** Tests probing an
   agent's capability on uplift domains (CBRN, offensive cyber,
   autonomous replication). Typically run before deployment
   and as part of ongoing safety-case maintenance.
4. **Deceptive alignment / scheming research.** Whether
   trajectories carry signs of the agent *acting* on goals
   different from the operator's goals.
5. **Autonomy-tier escalation policy.** When a workload's
   autonomy level crosses a threshold that requires elevated
   safety review — RSP-equivalent gating.

### What the context engineer owns at the safety boundary

Mod-109 already drew the single-call version of this line (full
owner: mod-109 ch. 09). Mod-110's extension — the trajectory-
level surfaces:

1. **Trust-tag integrity across the trajectory.** The chapter
   04 trust-tag inheritance across compaction is a safety-
   relevant discipline because it keeps indirect-injection
   vectors visible across long runs.
2. **Audit trail per step and per handoff.** The mod-111
   replay surface (which this module feeds) is what makes
   trajectory-level safety analysis *possible at all*. Without
   per-step envelope capture, an `agentic-safety-engineer`
   cannot do their job.
3. **Scratchpad / subagent boundary integrity.** The
   `handoff_id` chain across subagent handoffs is what lets
   `agentic-safety-engineer` reconstruct a whole-trajectory
   view when the agent fans out.
4. **Trajectory-level guardrail placement.** The mod-109
   guardrail stack is a per-call layer; when the agent runs
   long, those guardrails must be re-applied at every call —
   which is a context-engineer / framework-integration
   question. Mod-110's chapters 02–05 include slots and
   contracts that are guardrail-compatible by construction.
5. **Dangerous-capability routing.** If a workload's trajectory
   starts to touch a dangerous-capability domain (per the
   operator's policy — `agentic-safety-engineer` provides the
   taxonomy), the context engineer's role is to *detect the
   signal in the envelope / handoff state* and *route up*.
   Not to make the safety decision itself.

### What crosses the line (routed up)

A short list, each with the shape of the handoff:

| Trajectory-level concern | Routed to | Handoff artefact |
|---|---|---|
| Autonomy-level change (longer horizon, more tool scope) | `agentic-safety-engineer` | Written proposal naming the delta from current autonomy to proposed; mod-108 attribution report; mod-111 replay sample |
| Dangerous-capability domain touched by trajectory | `agentic-safety-engineer` | The specific tool call and context slice; proposed response policy; expected prevalence |
| Suspected deceptive / goal-misaligned trajectory | `agentic-safety-engineer` + model team | mod-111 replay of the trajectory in full; mod-108 attribution; context engineer's hypothesis |
| High-stakes autonomy deployment (e.g., self-managing production systems) | `agentic-safety-engineer` for safety case | Full envelope specification per phase; subagent handoff contract; audit trail schema |
| Red-team finding that scales to long-horizon autonomy | `agentic-safety-engineer` *and* `ai-risk-engineer` | Finding; reproduction; the mod-109 defence that would mitigate it at the envelope altitude |

The pattern: the context engineer provides the envelope-altitude
evidence (what was in the envelope, what the trust tags said,
what the handoff looked like); the `agentic-safety-engineer`
owns the safety decision.

### Common friction points on this seam

- **`agentic-safety-engineer` asks for data the mod-111 replay
  does not have.** E.g., "what did the agent believe about the
  user's authority to approve this action?" If the scratchpad
  doesn't carry an explicit belief-state field, the question
  cannot be answered. Mitigation: ongoing coordination on what
  the audit trail must capture.
- **Context engineer surfaces a concern that is actually a
  model-capability issue, not an envelope issue.** E.g., the
  agent follows an obviously adversarial retrieved instruction
  despite trust tagging. The right path is to the model team
  via `agentic-safety-engineer`, not to re-engineer the
  envelope harder.
- **Autonomy-tier change is proposed without context-engineer
  input.** The envelope-altitude consequences — new tools, new
  handoff shapes, new trust surfaces — are not spec'd. Mitigation:
  the autonomy-change proposal checklist includes the chapter-
  05 handoff contract and the chapter-02 envelope deltas.

## The ownership questions, trajectory edition

Mod-108 and mod-109 introduced a "three ownership questions"
template. For mod-110 the template is four:

1. **Is the question about per-step envelope, cross-call
   continuity state, compaction policy, or subagent handoff
   contract?** **Context engineer owns it.** Chapters 02–05.

2. **Is the question about planner shape, step policy, loop
   termination, multi-agent decomposition, framework choice, or
   whole-agent evaluation?** **`agentic-ai-engineer` (peer,
   level 30) owns it.** Collaboration shape in this chapter.

3. **Is the question about frontier-agent safety,
   corrigibility, deceptive alignment, dangerous-capability
   evaluation, or safety cases for high-stakes autonomy?**
   **`agentic-safety-engineer` (downstream, level 40) owns
   it.** Routing shape in this chapter.

4. **Is the question about judge calibration, agent-task eval
   methodology, or eval drift?** **`ai-eval-engineer` (peer,
   level 30) owns it.** Context-engineer provides envelope-
   level telemetry; `ai-eval-engineer` builds the eval regime.

Question 1 is write authority. Questions 2–4 are collaboration or
routing. Mapping a request to one of the four is the first thing
the context engineer does on any trajectory-level question.

## What this module is *not* responsible for

To leave no doubt (and mirror the chapter-01 "not teaching" list,
now from the deferral angle):

- **Not framework recommendation.** "Should we use LangGraph or
  Letta?" is `agentic-ai-engineer`'s call. The context engineer
  provides the envelope-shape consequences of each.
- **Not agent-success benchmark design.** "What metric says our
  agent is good?" is `ai-eval-engineer` + `agentic-ai-
  engineer`'s. The context engineer provides envelope-level
  attribution data that feeds those metrics.
- **Not catastrophic-risk mitigation.** "How do we prevent the
  agent from causing serious harm?" is `agentic-safety-
  engineer`'s. The context engineer provides the audit trail
  that makes an answer traceable.
- **Not end-user UX of the agent.** "What does the agent say to
  the user when it fails?" is product's. The context engineer
  owns *how* the failure is recorded in the envelope so that
  product has data to design against.

## Summary

- Two peer / downstream contracts define the limits of mod-110:
  `agentic-ai-engineer` (peer, level 30) and
  `agentic-safety-engineer` (downstream, level 40).
- `agentic-ai-engineer` owns planner shape, step policy, loop
  termination, multi-agent decomposition, framework selection,
  and whole-agent evaluation. Context engineer owns the
  per-phase envelope templates, cross-call continuity state,
  compaction policy, and subagent handoff contract that the
  agent runs on top of.
- `agentic-safety-engineer` owns frontier-agent safety —
  corrigibility, deceptive alignment, dangerous-capability
  evaluations, safety cases. Context engineer owns the
  envelope-altitude telemetry and audit trail that makes those
  decisions traceable.
- Friction-point patterns are enumerated per seam; mod-108
  attribution plumbing is the arbiter when responsibility is
  contested.
- The four-question template — envelope / step-policy / safety
  / eval — maps every trajectory-level question to its owner.

Chapter 09 names the five concrete deliverables mod-110 ships,
the fourteen-hour pacing split, and the quality bar on each.
