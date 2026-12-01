# Why Trajectory Context Is a Different Problem

## Motivation

Mod-101 through mod-109 have treated the envelope as a thing you
build *once per call*. The slot inventory (mod-101), the typed
assembler (mod-102), the retrieval last mile (mod-103), the memory
tiers (mod-104), the tool-definition slot (mod-105), the cache-aware
layout (mod-106), the long-context editing primitives (mod-107), the
attribution plumbing (mod-108), and the trust-tag / guardrail stack
(mod-109) are all *per-call* craft: given a user turn and a backing
state, produce the exact bytes the model reads on this one request.

Mod-105 ch. 06 broke that frame once — the ReAct scratchpad is the
first time the bytes on turn N+1 depend on what the model and tools
emitted on turn N. The scratchpad made the envelope a *growing* thing
rather than a *static* thing, and the chapter closed with a promise:
mod-110 picks up the multi-step case.

This is that pickup. Mod-110's thesis in one line: **once an agent
runs for more than one LLM call, the context-engineer's unit of work
stops being "this envelope" and becomes "this trajectory's envelope
contract."**

A trajectory is the ordered sequence of LLM calls, tool calls, and
observations that make up one logical run of an agent. Every call in
the trajectory gets its own envelope assembled from its own slot
content — but the slot content on call N is a *function* of what
happened on calls 1 … N-1. The function is the contract this module
teaches.

## What changes when you go from one call to N calls

Four properties flip. Mod-110 is in large part a tour of these four
flips.

### 1. The envelope is no longer static — it is phase-shaped

A one-shot RAG call has one envelope: system preamble + retrieved
chunks + user turn + tools. That is a shape.

A multi-step agent run has *several* envelope shapes stitched
together. ReAct is the baseline — on every step, the shape is "prior
Thought/Action/Observation history + new user turn (or tool result)
+ instruction to continue" — but modern agents add explicit phases.
Plan-and-execute separates planning (big-picture envelope, planner
prompt) from acting (per-step envelope, actor prompt). Reflexion /
self-reflect add a reflection phase (envelope reads the trajectory
as *data* and judges it). Replanning throws out the plan and
reconstitutes a new one from the state.

Chapter 02 names these four canonical phases — planner, actor,
reflector, replanner — and gives each one its envelope shape. The
context-engineer's deliverable here is **per-phase envelope
templates**, not a single template.

### 2. Continuity, not reassembly, is the primary craft

A one-shot envelope is assembled from scratch on each request. A
multi-step envelope *inherits* most of its bytes from the prior step,
and only changes a sliver (the new observation, the new user turn,
the compacted-summary delta). This inheritance has two consequences:

- **The cache-friendly layout (mod-106) matters more.** Prefix
  stability across trajectory steps is how you keep token cost
  bounded. A change to the system preamble between step 3 and step 4
  invalidates the cache the agent would otherwise have reused.
- **Scratchpad persistence is a contract, not a side effect.**
  Chapter 03 walks the three continuity surfaces the context
  engineer owns: scratchpad persistence (prior Thought/Action
  history), tool-result memory (prior observations referenceable
  later), and failed-step annotation (prior errors visible to the
  model on the next attempt).

### 3. Window pressure is cumulative, so compaction becomes continuous

Mod-107 taught compression as a *crisis response*: when the window
is full, summarise or evict. In a long-horizon agent run, the window
fills gradually, and crisis-mode eviction produces jagged attention
patterns — the model loses the thread.

The multi-step fix is **continuous compaction between phases**: after
a block of actor steps, a short summariser pass writes a
"step-N-through-M summary" into the envelope and the raw turns are
dropped (or moved to a cold store that only the summariser sees).
Chapter 04 details the policy — what to preserve, what to drop, how
trust tags inherit across the summary boundary, how to make the
compaction cheap enough to run continuously.

### 4. The envelope is now plural — subagents get their own

Up through mod-109, one call = one envelope = one model. When an
agent fans out to subagents (a planner spawning actors, an orchestrator
delegating a task to a specialist, a tool call whose implementation is
*itself* an LLM call), each subagent gets its own envelope. The
context-engineer now owns a *contract* between parent and child:

- What slice of state does the parent hand to the child?
- What does the child return?
- How does the parent absorb the return into its own state?

Chapter 05 details this contract and reads it against three concrete
primitives: LangGraph (state-machine-shaped multi-agent orchestration),
Letta (formerly MemGPT; a memory-tier agent framework), and MCP
(Model Context Protocol; a server / client protocol for standardising
the context an external process hands to an agent).

## The altitude diagram, trajectory edition

Mod-108 ch. 01 and mod-109 ch. 01 both drew altitude diagrams. The
trajectory version:

```
                 ┌──────────────────────────────┐
                 │  agent-level outcome metric   │  ← ai-engineer / PM
                 │  (task success, user          │     (what the product cares about)
                 │   satisfaction, cost, latency)│
                 └──────────────▲───────────────┘
                                │  attributed back via…
                                │
      ┌─────────────────────────┼─────────────────────────┐
      │                         │                         │
      ▼                         ▼                         ▼
 trajectory-level            per-step              subagent-boundary
 quality                     correctness           quality
 (did the run finish?)       (did the step do      (did the handoff
                              what it should?)      preserve meaning?)
      ▲                         ▲                         ▲
      │                         │                         │
      │   ┌─────────────────────┼─────────────────────┐   │
      │   │   per-step envelope contents (ch. 02)     │   │
      │   │   cross-call continuity state  (ch. 03)   │   │
      │   │   step-summary compaction      (ch. 04)   │   │  ← context engineer
      │   │   subagent handoff contract    (ch. 05)   │   │     (the surfaces mod-110 owns)
      │   └───────────────────────────────────────────┘   │
      └────────────────────────────────────────────────────┘
```

Three readings, mirroring mod-108 / mod-109:

1. **Agent-level outcome is what the product debates; trajectory-shaped
   observability is what the on-call reads.** A product manager
   asking "why did the agent fail?" wants a single diagnosis; the
   on-call engineer answers that by walking the trajectory step by
   step: which envelope did step 4 see, what did the planner hand
   the actor, what was in the reflector's view of the trajectory.
   Mod-111 will formalise the replay surface; mod-110 ships the
   envelope shapes that replay has to be able to reconstruct.

2. **Context-engineer surfaces are *between* the steps, not *inside*
   them.** The actor's single-turn prompt still looks like a mod-102
   envelope — the new work is the *continuity* between turns, the
   *compaction* between phases, the *handoff* between agents. "What
   bytes connected step N to step N+1" is the mod-110 question.

3. **Trajectory-level failures do not decompose to single-step
   failures.** An agent that hallucinated a fact on step 2 and then
   built a correct-looking plan on top of it on step 5 has no
   single "bad step" to point at — every step looked locally
   plausible. The trajectory-shaped view is the only view that
   catches this class. Chapter 03's failed-step annotation and
   chapter 04's summary-inheritance pattern are what close the gap.

## The three ownership questions, trajectory edition

Mod-108 / 109 formalised an ownership check that this module
inherits. For every question a stakeholder raises about an
agent run, decide which role owns the answer:

1. **Is it a question about the per-step envelope, the cross-step
   contract, the compaction policy, or the subagent handoff
   contract?** **Context engineer (this role) owns it.** Chapters
   02–05, 07.

2. **Is it a question about the planner's shape, the step policy,
   the loop-termination rule, the overall orchestration
   architecture, or the agent's success rate on a benchmark?**
   **`agentic-ai-engineer` (peer, level 30) owns it.** Chapter 08.
   They design the agent; this role designs the envelope the agent
   runs in.

3. **Is it a question about frontier-agent safety, long-horizon
   corrigibility, dangerous-capability evaluations, autonomy risk,
   or safety cases for high-stakes autonomous systems?**
   **`agentic-safety-engineer` (downstream, level 40) owns it.**
   Chapter 08.

If the answer to question 1 is yes, the context engineer writes the
spec. If the answer to question 2 is yes, the context engineer may
be *consulted* on the envelope implications but does not design the
agent's control flow. If the answer to question 3 is yes, the
context engineer surfaces the risk and routes upward; they do not
produce safety cases.

## Why "multi-agent architectures" is a trap, previewed

Two industry essays are mandatory reading for anyone practicing this
module:

- **Cognition — *Don't Build Multi-Agents* (Walden Yan, 2025).**
  The thesis: before you reach for a multi-agent architecture,
  check whether a *single* agent with a well-engineered context
  can do the work. Multi-agent systems introduce coordination
  problems — context handoff loss, divergent beliefs between
  agents, orchestration brittleness — that are hard to ship past.
  The recommendation is to prefer *context continuity* (one agent,
  one evolving context) over *architectural multiplicity* (many
  agents, coordinated by orchestration).

- **Manus — *Context Engineering for AI Agents: Lessons from
  Building Manus* (Yichao "Peak" Ji, 2025).** The thesis: the
  concrete craft that makes a long-horizon agent work is almost
  entirely context-engineering craft — KV-cache stability under
  multi-step, treating the file system as context, preserving
  failed attempts rather than erasing them, carrying forward
  intent across turns. Multi-agent architectures do not substitute
  for this craft; they amplify both the wins and the losses.

Chapters 06 and 07 walk each essay in depth. The point to flag now:
**when you reach for a second agent, you are usually solving a
context problem with an architecture; the fix is almost always to
solve the context problem.** That claim is contentious at the agent
level (where orchestration *is* sometimes the right answer); it is
not contentious at the envelope altitude mod-110 operates at. This
module's craft is the alternative the essays argue for.

## What this chapter is *not* teaching

- **Not agent-framework selection.** LangGraph, Letta, CrewAI,
  AutoGen, Langroid, Claude Agent SDK, OpenAI Agents SDK, and the
  rest are compared and critiqued by `agentic-ai-engineer`. This
  module treats a chosen framework as given and teaches the
  envelope / continuity / handoff contract *within* it.

- **Not planner design.** Tree-of-thoughts, Plan-and-Solve,
  reflexion depth, best-of-N, voting — the control structures a
  planner uses are `agentic-ai-engineer`'s surface. Mod-110
  teaches the envelope each planner phase needs.

- **Not loop-termination policy.** When to stop, when to escalate,
  when to retry — the agent-level stop rule lives with the agent
  design. Mod-110 teaches how to *record* termination in the
  envelope (so later replay can see it) and how the final-answer
  envelope absorbs the full trajectory.

- **Not benchmark tuning.** AgentBench, GAIA, SWE-bench, τ-bench
  — the eval regime for whole-agent success is ai-eval-engineer's
  / agentic-ai-engineer's surface. Mod-108 already named the
  context-engineer's own eval posture (slot-tag attribution,
  per-envelope quality), and mod-110 extends it to trajectories;
  it does not re-own the whole-agent benchmark.

- **Not frontier-autonomy safety.** Deceptive alignment,
  long-horizon safety cases, catastrophic-risk evaluations.
  `agentic-safety-engineer` (level 40).

## What chapters 02–09 cover, previewed

- **Ch. 02 — Per-step envelopes.** The four canonical phases
  (planner, actor, reflector, replanner), each with the envelope
  shape it needs, anchored in ReAct and CodeAct. What goes in each
  phase's envelope; what is deliberately *not* in each phase's
  envelope.

- **Ch. 03 — Cross-call continuity.** Scratchpad persistence,
  tool-result memory, failed-step annotation. The three surfaces
  that make step N+1 inherit from step N meaningfully, rather than
  starting fresh.

- **Ch. 04 — Step-summary compaction between phases.** When to
  summarise; what fields to preserve; how trust tags (mod-109)
  inherit across the summary boundary; the continuous-compaction
  policy vs. mod-107's crisis-mode compression.

- **Ch. 05 — Subagent context handoff.** Parent-to-child envelope
  spec, child return shape, parent absorption. Walked against
  LangGraph (state-machine primitives), Letta (memory-tier
  primitives), and MCP (external-process context primitives).

- **Ch. 06 — Cognition: *Don't Build Multi-Agents*.** The essay
  walked as a context engineer; which claims are true at the
  envelope altitude; the design decisions it argues against and
  what it argues *for*.

- **Ch. 07 — Manus: *Context Engineering Lessons*.** The essay
  walked; which lessons translate directly into mod-110
  deliverables; where to hold the pattern loosely because
  model-generation effects or framework specifics matter.

- **Ch. 08 — Handoffs and deferrals.** The ownership lines vs.
  `agentic-ai-engineer` (peer, level 30) and
  `agentic-safety-engineer` (downstream, level 40). What you
  keep, what you route, and the artefact each handoff requires.

- **Ch. 09 — What this module ships.** The five concrete
  deliverables, the fourteen-hour pacing split, the quality bar on
  each, and what is routed outward.

## Summary

- A one-call envelope is a static artefact; a multi-call trajectory
  turns the envelope into a *contract* that spans calls, phases,
  and subagent boundaries.
- Four properties flip at this altitude: envelope becomes
  phase-shaped, continuity becomes the primary craft, compaction
  becomes continuous, and the envelope becomes plural at subagent
  handoffs.
- The context engineer owns the per-step envelope contents, the
  cross-step continuity state, the compaction policy, and the
  subagent handoff contract. `agentic-ai-engineer` owns the
  planner / step / loop-termination / orchestration design around
  them; `agentic-safety-engineer` owns frontier-agent safety.
- Two industry essays frame the module: Cognition's "don't build
  multi-agents" argues for context continuity over architectural
  multiplicity; Manus's "context engineering lessons" names the
  concrete practices that make continuity work. Chapters 06 and
  07 walk each.
- Chapters 02–05 ship the craft. Chapters 06–07 ground it in
  industry argument. Chapter 08 draws the ownership lines.
  Chapter 09 lists the deliverables.

Chapter 02 picks up the per-step envelope shapes.
