# mod-110-context-for-agents-and-workflows: Context for Agents and Multi-Step Workflows

**Estimated effort:** 14 hours

The tenth module of the Context Engineer track. Picks up where
mod-101 through mod-109 left off — a single-call envelope — and
extends it across a *trajectory*: the ordered sequence of LLM
calls, tool calls, and observations that make up one logical run
of an agent. The craft stops being "assemble this envelope once"
and becomes "ship a contract that spans calls, phases, and
subagent boundaries without losing continuity."

Engineers the **per-step envelope** across the four canonical
phases of a multi-step run — **planner, actor, reflector,
replanner** — anchored in **ReAct** (Yao et al., 2022/2023) and
**CodeAct** (Wang et al., 2024). Designs the **cross-call
continuity** surface — scratchpad persistence with typed turns,
tool-result memory tiering, failed-step annotation, step-summary
compaction between phases — so the agent's context does not
degrade across a long horizon. Engineers the **subagent handoff
contract** — what the parent hands to the child, what the child
returns, how the parent absorbs the return — read against three
concrete primitives: **LangGraph** (state-machine orchestration),
**Letta** (memory-tier agent framework; formerly MemGPT), and
**Model Context Protocol (MCP)** (external-process context
standard). Internalises the **Cognition "Don't Build
Multi-Agents"** (Walden Yan, 2025) and **Manus "Context
Engineering for AI Agents"** (Yichao Ji, 2025) industry
arguments, reading each as a context-engineering thesis rather
than an agent-architecture one. Draws the ownership line to
`agentic-ai-engineer` (peer, level 30) — who owns planner shape,
step policy, loop-termination, and multi-agent orchestration —
and the deferral to `agentic-safety-engineer` (level 40) —
frontier-agent safety.

## Learning objectives

- Engineer per-step context envelopes across a multi-step agent
  run — **planner context, actor context, reflection context,
  replanning context** — anchored in **ReAct + CodeAct** patterns.
- Design cross-call context continuity — **scratchpad
  persistence, tool-result memory, failed-step annotation,
  step-summary compaction between phases** — so the agent's
  context does not degrade across a long horizon.
- Engineer subagent context handoff — how a parent agent hands a
  bounded context to a child agent, what the child returns, how
  the parent absorbs it — through **LangGraph / Letta / MCP**
  primitives.
- Internalise the **Cognition "Don't Build Multi-Agents"** and
  **Manus "Context Engineering lessons"** industry arguments on
  why context continuity beats architectural multiplicity.
- Draw the ownership line vs. `agentic-ai-engineer` (peer, level
  30) — that peer owns planner shape, step policy, loop-
  termination, multi-agent orchestration; this role owns the
  per-step envelope and cross-step context contract.
- Draw the ownership line vs. `agentic-safety-engineer` (level
  40) — frontier-agent context-safety and dangerous-capability
  depth defers up.

## Chapters

- [`01-why-trajectory-context-is-different.md`](01-why-trajectory-context-is-different.md)
  — why a multi-step agent run is a different problem than a
  single-call envelope; the four properties that flip at this
  altitude (phase-shaped envelope, continuity-as-primary-craft,
  continuous compaction, plural envelope at subagent
  boundaries); the three ownership questions trajectory-edition;
  previews of chapters 02–09.
- [`02-per-step-envelopes-planner-actor-reflector-replanner.md`](02-per-step-envelopes-planner-actor-reflector-replanner.md)
  — the four canonical phases (E₁ planner, E₂ actor, E₃
  reflector, E₄ replanner) and the envelope shape each requires;
  required slots, forbidden slots, shape signatures; ReAct as
  E₂-only, CodeAct as E₂ with an executable-code action space,
  Plan-and-Solve as E₁ + N E₂s, Reflexion as explicit E₃; a
  minimal four-envelope assembler; trust-tag inheritance across
  phases.
- [`03-cross-call-continuity-and-scratchpad-contract.md`](03-cross-call-continuity-and-scratchpad-contract.md)
  — the scratchpad as a persisted datum with typed turns, trust
  tags, `turn_id`s, and outcome fields; three tool-result
  persistence tiers (inline, by reference, cold); failed-step
  annotation as first-class turn; phase transitions as
  continuity events; a state-shape worked example.
- [`04-step-summary-compaction-between-phases.md`](04-step-summary-compaction-between-phases.md)
  — continuous compaction as the multi-step complement to
  mod-107's crisis-mode compression; the compaction contract
  (boundedness, continuity preservation, trust-tag integrity,
  reversibility by lookup); three triggers (phase boundary,
  step threshold, token-budget pressure); what to preserve, what
  to drop; a minimal compaction implementation with explicit
  tag-inheritance and failed-step validators.
- [`05-subagent-handoff-via-langgraph-letta-mcp.md`](05-subagent-handoff-via-langgraph-letta-mcp.md)
  — the handoff contract as a four-tuple (delivery, worker,
  return, absorb); a minimal implementation; LangGraph (state-
  machine sub-graphs, Send, Command), Letta (shared memory
  blocks, agent-as-tool, archival memory), MCP (server tools,
  resources, prompts) each read against the abstract contract.
- [`06-cognition-dont-build-multi-agents.md`](06-cognition-dont-build-multi-agents.md)
  — Cognition's two claims (share the full agent trace;
  parallel actions carry conflicting decisions) read at the
  envelope altitude; the "edit-apply" case study walked; four
  narrow workloads where multi-agent handoff is the right
  call; a six-question "would continuity do?" design-review
  template.
- [`07-manus-context-engineering-lessons.md`](07-manus-context-engineering-lessons.md)
  — Manus's six lessons (design around the KV-cache; mask don't
  remove; use the file system as context; manipulate attention
  through recitation; keep the wrong stuff in; don't get
  few-shotted) each mapped to the mod-110 chapter they deepen
  or constrain; how they compose into an integrated policy; how
  they interact with Cognition's argument.
- [`08-handoffs-and-deferrals.md`](08-handoffs-and-deferrals.md)
  — the two peer / downstream seams: `agentic-ai-engineer`
  (peer, level 30) owns planner shape, step policy, loop
  termination, multi-agent decomposition, framework selection,
  whole-agent evaluation; `agentic-safety-engineer` (downstream,
  level 40) owns frontier-agent safety, corrigibility,
  dangerous-capability evaluations, safety cases. The
  four-question ownership template.
- [`09-what-this-module-ships.md`](09-what-this-module-ships.md)
  — the five concrete deliverables (per-step envelope design,
  continuity + compaction policy, LangGraph handoff contract,
  Cognition + Manus annotation, ownership line), the
  fourteen-hour pacing split, the quality bar on each, and
  what is routed outward to mod-111 / mod-112 and the peer
  tracks.

## Exercises

- [`exercise-01`](exercises/exercise-01-per-step-envelope-design-for-one-workflow.md)
  — per-step envelope design for one workflow in your product:
  the per-phase template (E₁ / E₂ / E₃ / E₄ as applicable),
  required / forbidden slot table, trust-tag inheritance,
  cross-references to mod-101 / 102 / 105 deliverables.
- [`exercise-02`](exercises/exercise-02-cross-call-continuity-and-compaction-policy.md)
  — continuity + compaction policy for the workflow from
  exercise 01: scratchpad schema, tool-result tiering,
  failed-step annotation, compaction triggers and output
  schema, a sample trajectory walked end-to-end with validation.
- [`exercise-03`](exercises/exercise-03-subagent-handoff-contract-via-langgraph.md)
  — subagent handoff contract via LangGraph for one boundary
  in the workflow: `ParentToChild` / `ChildToParent` schemas,
  sub-graph implementation, tool-allowlist enforcement, trust-
  tag propagation, a worked success-path and failure-path.
- [`exercise-04`](exercises/exercise-04-read-cognition-and-manus-essays-and-annotate.md)
  — read the Cognition and Manus essays and produce annotated
  walks that map each claim / lesson to the mod-110 chapter and
  deliverable it informs; synthesise the design posture your
  workflow adopts, naming at least one explicit departure.
- [`exercise-05`](exercises/exercise-05-ownership-line-with-agentic-ai-engineer.md)
  — write the ownership table for the workflow: each artefact
  and decision placed in context-engineer-owned, agentic-ai-
  engineer-owned, co-owned, or routed-upward; produce the
  one-page handoff artefact for an agentic-ai-engineer
  counterpart.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent content
  cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — ReAct,
CodeAct, Reflexion, Plan-and-Solve, MemGPT / Letta, LangGraph
documentation and the Pregel paper it reads against, Model
Context Protocol, Cognition's *Don't Build Multi-Agents*, Manus's
*Context Engineering for AI Agents*, Anthropic's agent-building
essays, and the peer-track links to
`agentic-ai-engineer-learning` and
`agentic-safety-engineer-learning`.

## Next

Mod-111
([`../mod-111-context-observability-and-replay`](../mod-111-context-observability-and-replay))
picks up the full observability + replay posture that consumes
mod-110's scratchpad schema, handoff contract, and audit-trail
shape. Mod-112
([`../mod-112-context-program-and-cross-functional-collaboration`](../mod-112-context-program-and-cross-functional-collaboration))
picks up the ownership table as a template for the role's
cross-functional artefact library.

The discipline shipped here — treat the trajectory as the
contract; make per-phase envelopes explicit; keep the scratchpad
typed and persisted; preserve failed steps and inherit trust tags
across compaction; reserve the subagent handoff contract for the
narrow cases where it buys something; route planner / loop /
orchestration questions to `agentic-ai-engineer` and frontier-
agent safety to `agentic-safety-engineer` — is the multi-step
posture mod-111 and mod-112 both read against.
