# Cognition — *Don't Build Multi-Agents*

## Motivation

Chapter 05 taught the subagent handoff contract — the shape you
ship *when* a subagent is the right call. This chapter walks the
industry argument that says *that call is usually wrong*.

The essay is Cognition's **"Don't Build Multi-Agents"** by
Walden Yan (2025), published on the Cognition blog. The thesis:
most teams reach for a multi-agent architecture to solve what is,
at root, a *context problem*; the architecture rarely fixes the
underlying issue and usually introduces new, harder-to-debug
failure modes.

Cognition is the team behind Devin, an autonomous software
engineer; their argument comes from attempting the multi-agent
shape in production and backing away from it. Reading the essay
as a context engineer rather than as an agent architect is the
point of this chapter: *which claims are true at the envelope
altitude, and what do they mean for the contract you ship?*

Primary source:

- Cognition — *Don't Build Multi-Agents.* Walden Yan, 2025.
  Cognition engineering blog.
  <https://cognition.ai/blog/dont-build-multi-agents>

Read the essay before working through this chapter. It is short
and the argument structure matters.

## The two principles the essay distils

Cognition's argument condenses to two claims, worth stating
exactly before any gloss:

1. **Share context — share the full agent trace, not just
   messages.** When one agent needs to pick up work from another,
   handing over a chat-style message is insufficient; the full
   trajectory (what was tried, what was learned, what was
   rejected) has to flow for the receiver to behave correctly.
2. **Actions carry implicit decisions, and conflicting decisions
   carry bad results.** When multiple agents act in parallel on
   the same problem, each is implicitly making decisions the
   others cannot see; the decisions diverge; the end result is
   the sum of mutually inconsistent choices.

Both claims are, at their core, *claims about context*. The first
says that bounded message-passing is not enough — the thing being
passed has to be the trajectory. The second says that parallelism
across agents creates belief divergence that cannot be reconciled
after the fact because the branches have no shared observation
history.

A context engineer reads both as **the handoff contract (chapter
05) is more expensive than it looks, and the cost shows up in
places that are hard to measure.**

## Reading claim 1: "share the full agent trace"

The essay's version, paraphrased: a sub-task worker that only
sees the user's original message and its sub-task cannot do its
job correctly, because the lead agent has already made implicit
choices (which tools to prefer, which interpretation of the goal
is live, what has already been rejected) that the worker does not
see. Passing only the task is passing a *decontextualised*
problem.

Reading this against chapter 05's contract:

- Chapter 05's `ParentToChild.required_context` is the essay's
  "full agent trace" obligation at the envelope altitude. If the
  parent hands the child a `task` and nothing else, the child is
  in Cognition's failure mode.
- But: chapter 05 *also* says "do not teleport the raw
  scratchpad." There is a tension — the essay says send more
  context; chapter 05 says send less raw context.

The resolution: **both are right; what matters is what you
curate.**

A good `required_context` is a *trajectory projection* — the
chapter-04 compaction outputs (plan_steps_executed,
key_facts_learned, failed_attempts) handed to the child as an
"here is what the parent has done and learned so far" preamble.
That is the shape that is *both* bounded (not a raw scratchpad
dump) *and* trace-complete (the child sees what has been
tried, what has been learned, and what has been rejected).

A bad `required_context` is a single-sentence task description
plus "good luck." Chapter 05's contract does not *require* that
failure mode, but a lazy implementation lands there.

The essay's practical implication at the envelope altitude:

> Any handoff whose `required_context` does not include the
> parent's outcome ledger and failed-attempts ledger is
> structurally incapable of behaving well.

This is a reading mod-110 adopts verbatim. Exercise 03's
LangGraph handoff contract must include both ledgers in every
child's envelope, and exercise 05 (ownership) specifically lists
"did the context engineer supply the full trace projection, not
just the task?" as a context-engineer-owned surface.

## Reading claim 2: "parallel actions carry conflicting
decisions"

The essay's version: when the lead agent spawns parallel workers,
each worker makes locally-reasonable choices that are globally
inconsistent, because each worker has a different *belief state*
derived from their respective envelopes and no mechanism to
reconcile beliefs across branches.

Example scenarios the essay sketches (and that recur in production):

- Two parallel workers each refactor the same function in
  different styles; the merged result compiles but is
  stylistically incoherent.
- A planner spawns a "writer" and a "reviewer" in parallel; the
  reviewer judges a draft the writer has since revised.
- A fan-out over "subproblems" has each worker assume a different
  schema for the combined result.

Reading this against chapter 05's contract:

- The `tool_allowlist` and `return_schema` in the contract are
  *mechanical* constraints; they do not address *belief
  divergence* among workers.
- Belief divergence is a context problem: each worker's envelope
  encodes a different set of facts and assumptions, and there is
  no cross-worker shared surface.
- The only fixes are either (a) serialise — each worker runs
  after the previous worker's return is absorbed, so each
  envelope reflects the latest belief state (the opposite of
  parallelism); or (b) a very narrow workload shape where the
  sub-tasks are *provably independent* (independent search
  branches with no shared state, pure data transformations where
  the output composes trivially).

The essay's conclusion: for most workloads, (b) is rarer than
teams assume. Parallel subagents *look* like a pattern that
scales; they are usually a pattern that introduces quiet bugs.

The practical implication at the envelope altitude:

> Any handoff pattern that fans out to parallel workers whose
> work will later be merged must come with an explicit shared-
> state surface and a merge step that reconciles belief
> divergence — or the fan-out is ill-posed and should be
> serialised.

Cognition's own practice (as the essay reports it) is to
default to single-thread, linear agent trajectories with
compacted context — the shape mod-110 teaches as the baseline.

## The "edit-apply" case study

The essay works through one concrete example at length, worth
walking carefully: **edit-apply agents**.

An edit-apply agent needs to apply a set of edits to a file. A
naive multi-agent pattern spawns one worker per edit. Each worker
sees the file, is given its edit, and is told to produce the
updated file.

The problem: if two workers edit the same region, their outputs
conflict; if one worker introduces a side effect (a new import,
a refactor) the other worker doesn't see it; the merge step has
no good way to reconcile.

The envelope-altitude reading:

- Each worker's envelope contains the file as it was *before any
  parallel edits*; no worker's envelope reflects any other
  worker's write.
- The belief states diverge: worker A believes "function foo
  takes 2 args", worker B believes "function foo takes 3 args
  (because worker B's edit changed the signature)." Neither
  belief is reconciled in the merge.
- A single serial agent would see the file state at each step
  with the previous edit applied; its envelope would reflect
  the running state.

Cognition's remedy for edit-apply (as reported): a single
long-horizon agent with careful compaction of what's been done.
The multi-agent shape is abandoned.

The envelope-altitude generalisation: **any workload where the
intermediate state of the shared subject matters cannot be safely
parallelised at the agent altitude; it must either run serial
or push the parallelism down to deterministic infrastructure
(e.g., a database that handles concurrent writes, a VCS that
handles merges).**

## Where the essay's argument has limits

A careful reader does not stop at "no multi-agents ever." The
essay itself allows for narrow cases; chapter 05 of this module
documents three primitives that exist precisely to support those
cases. Four workload shapes where multi-agent handoff is the
right call:

1. **Provably independent parallelism.** N pure search branches
   over disjoint search spaces, results composed by a top-N
   aggregator. No shared state; no belief reconciliation needed.
   Example: searching five document indices and ranking
   results.

2. **Strong tool-space specialisation.** The specialist has
   access to a tool-space the parent does not — a different API,
   a different security scope, a different runtime. The handoff
   is specifically the "privilege transfer" shape. Example: a
   production agent handing off a database read-write operation
   to a specialist with the write scope.

3. **Long-horizon cross-session work.** The parent's session is
   ending; the work continues tomorrow. Letta's "agent-as-
   persistent-entity" pattern (chapter 05) is this shape.
   Example: a research assistant that continues an investigation
   across days.

4. **External-process integration via MCP.** The specialist is
   literally a different process (possibly run by a different
   vendor). The MCP protocol boundary gives the integration
   structure. Example: calling a specialised search service
   that itself runs an agent.

In each of these, the handoff contract (chapter 05) is where
the engineering lives; Cognition's thesis would still say
"within each worker's internal operation, use context
continuity, not further multi-agent decomposition."

## Context continuity as the alternative

The essay's constructive side: if not multi-agent, then what?
The answer is **context continuity** — a single agent whose
context is actively engineered to preserve trajectory state,
compact it, retrieve into it, and never fragment it.

Reading this as a mod-110 directive, chapter by chapter:

- **Chapter 02 (per-step envelopes).** The planner / actor /
  reflector / replanner phases are a *single agent* doing
  different things on different turns, not four agents. One
  scratchpad threads through all four.
- **Chapter 03 (cross-call continuity).** The scratchpad is the
  continuity surface. Failed steps are preserved, not erased.
- **Chapter 04 (compaction).** Continuous compaction keeps the
  continuity bounded. It does *not* erase trajectory lessons;
  it summarises them.
- **Chapter 05 (handoff contract).** When a handoff *is*
  needed, the contract is heavy enough that the engineer thinks
  twice.
- **Chapter 07 (Manus).** The concrete craft that makes
  continuity *actually* work — KV-cache stability, treating the
  file system as context, erring forward, etc.

The claim is not that the handoff contract is bad; it is that
*reaching for it is often a design signal to look at continuity
first*. Chapter 05's pitfalls list applies; this chapter adds
one more pitfall at the design-decision altitude: **reaching for
a subagent before examining whether continuity would do.**

## Design-review template — "would continuity do?"

A short decision template a context engineer can run on any
design that proposes a multi-agent shape:

```
[1] What is the trajectory state that the parent agent has?
    - Working memory / scratchpad
    - Outcome ledger (plan_steps_executed)
    - Key facts learned
    - Failed attempts
    - Open questions

[2] What subset of [1] does the child agent need?
    - If the answer is "all of it," the child is actually a
      continuation of the parent — use continuity, not a child.
    - If the answer is "a bounded slice," confirm the slice can
      be curated as required_context without needing the raw
      scratchpad.
    - If the answer is "an opaque task + nothing else," the
      child is structurally under-contexted (Cognition claim 1)
      and will likely fail.

[3] Does the child need to make decisions the parent has not
    made yet?
    - If yes, confirm the decisions are independent of the
      parent's future decisions.
    - If no, the child is making decisions on stale belief; the
      parent should make them.

[4] Does the child's output need to merge with other children's
    output?
    - If yes, verify the merge is well-posed (independent
      branches) or that a reconciliation step exists.
    - If no, the handoff is serial — continuation might do.

[5] Does the child need tools the parent cannot have?
    - If yes, the handoff is a privilege transfer — use the
      contract.
    - If no, the child is a scoped slice of the parent — use
      continuity with a scoped-tool policy inside one agent.

[6] Does the work span sessions / processes?
    - If yes, handoff is the right shape (Letta, MCP).
    - If no, continuity.
```

If a design proposes multi-agent and the template returns "no" on
questions 3, 4, 5, *and* 6, the design is almost certainly
solving a context problem with architecture. The mod-110
recommendation is to redesign with continuity first and reserve
the chapter-05 contract for the narrow cases where it buys
something.

## What the essay does *not* argue

To avoid overreading:

- **Not "never use subagents."** The essay (and this chapter)
  both describe legitimate uses; the argument is about
  *default* and about *reflex*.
- **Not "LangGraph / Letta / MCP are bad."** All three
  primitives are useful; the essay's argument is about *when*
  you reach for them.
- **Not "small models can't do multi-step."** The essay is
  model-agnostic; the argument is about architecture, not
  model capability.
- **Not a model-safety argument.** Cognition's essay is about
  engineering correctness and debuggability, not about safety
  risk. Frontier-agent safety (`agentic-safety-engineer`,
  chapter 08) has its own arguments and defers to its own
  level.

## Pitfalls specific to reading this essay

- **Reading it as "no orchestration."** The essay is about
  *multi-agent* orchestration, not about state machines,
  LangGraph graphs, or structured control flow within one
  agent. A single-agent LangGraph graph is *not* multi-agent in
  Cognition's sense.

- **Reading it as a moratorium.** The essay is a strong
  preference, not a ban. If your design is in one of the four
  narrow cases above, the contract applies and the essay
  endorses the handoff.

- **Reading it as context-engineer-irrelevant.** The essay is
  often cited as an agentic-ai-engineer concern. The
  envelope-altitude argument (required_context must be the
  trajectory projection, not just the task; parallel branches
  share no belief state) is a direct context-engineer concern.

- **Treating "shared context" as "shared raw scratchpad".** The
  essay's "share the full agent trace" is best read against
  chapter 04's compaction output. Share the *compacted trace*;
  do not teleport raw turns.

## Where this hands off

- **Chapter 07** picks up the Manus complement: *how* to build
  the continuity that Cognition argues *for*. Cognition says
  "prefer continuity"; Manus says "here are the concrete
  practices that make continuity actually work."
- **Chapter 08** draws the ownership line — the Cognition
  argument informs both roles' decisions, but the *decision* to
  use subagents sits with `agentic-ai-engineer`; this role
  owns the *envelope consequences* of either choice.
- **Mod-111** owns the replay surface that would catch a
  failed handoff (missing required_context, divergent belief
  states, merge errors) in post hoc analysis.

## Summary

- Cognition's *Don't Build Multi-Agents* condenses to two
  claims: share the full agent trace (claim 1) and parallel
  actions carry conflicting decisions (claim 2).
- At the envelope altitude, claim 1 maps to chapter 05's
  `required_context` being a *trajectory projection* (outcome
  ledger + failed attempts + key facts), not just the task.
- Claim 2 maps to "parallel subagents introduce belief
  divergence; most fan-out patterns are ill-posed at the agent
  altitude." The exceptions are narrow and specific.
- The constructive side of the argument is **context
  continuity**: single-agent trajectories with per-step
  envelopes, persisted scratchpads, continuous compaction, and
  a handoff contract reserved for the narrow legitimate cases.
- A six-question design-review template asks "would continuity
  do?" before endorsing a multi-agent shape. It is the
  question a context engineer asks of every agent design that
  reaches for the chapter-05 contract.
- Pitfalls: reading the essay as a moratorium; treating "shared
  context" as "shared raw scratchpad"; dismissing the argument
  as orthogonal to the context-engineer's role.

Chapter 07 picks up Manus's complementary thesis: the concrete
practices — KV-cache stability, treating files as context,
preserving failures — that make the continuity Cognition argues
for actually work in production.
