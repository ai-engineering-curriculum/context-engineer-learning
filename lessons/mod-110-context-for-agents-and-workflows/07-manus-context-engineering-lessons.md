# Manus — *Context Engineering for AI Agents: Lessons from Building Manus*

## Motivation

Chapter 06 walked Cognition's argument: *prefer context continuity
over multi-agent architectures.* That argument is a claim about
what *not* to do. This chapter walks Manus's complementary essay —
**"Context Engineering for AI Agents: Lessons from Building
Manus"** by Yichao "Peak" Ji (2025) — which is a claim about
*what to do* to make continuity actually work.

Manus is a general-purpose AI agent platform; the essay collects
the concrete, hard-won lessons the team picked up building it.
The lessons are explicitly *context-engineering* lessons rather
than model-selection or agent-architecture lessons, and they
form the empirical companion to the theoretical chapters 02–05
of this module.

Primary source:

- Manus — *Context Engineering for AI Agents: Lessons from
  Building Manus.* Yichao "Peak" Ji, 2025. Manus engineering
  blog.
  <https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus>

Read the essay before working through this chapter. It is
written as a numbered list of lessons, and the chapter below
walks them in order.

## The lessons, mapped to mod-110 chapters

The essay presents several independent lessons; the mapping
below shows which mod-110 chapter each lesson deepens or
constrains. The lesson *names* below are the concepts the essay
introduces; if the essay's phrasing differs in a specific edition,
treat the names below as the module's canonical labels.

<!-- needs-research: confirm the exact section titles and
ordering of the essay at capture date — the essay is a blog post
and may have been revised since first publication. The lessons
below reflect the version captured in 2025; a reader should spot
check against the live essay. -->

| Lesson | Mod-110 chapter it deepens |
|---|---|
| Design around the KV-cache | Ch. 04 compaction, mod-106 cache layout |
| Mask, don't remove | Ch. 02 tool-slot pruning, mod-105 ch. 03 |
| Use the file system as context | Ch. 03 tool-result memory tiers |
| Manipulate attention through recitation | Ch. 03 scratchpad, ch. 04 compaction |
| Keep the wrong stuff in | Ch. 03 failed-step annotation |
| Don't get few-shotted | Ch. 02 planner envelope; mod-102 ch. 05 |

Each lesson is walked below with: the claim, the envelope-altitude
reading, the mod-110 deliverable it informs, and the pitfall it
names.

## Lesson 1 — Design around the KV-cache

### The claim

The KV-cache is the mechanism that makes long-context model calls
affordable: cached activations for the stable prefix of the
context window can be reused across calls instead of recomputed.
Prefix *cache hit rate* is the primary determinant of agent cost
and latency, and it is highly sensitive to context shape.
*Everything* the context engineer does is read against this
cache-shape consequence.

### Envelope-altitude reading

Three design rules the essay draws out, all of which land in
mod-110 craft:

1. **Keep the prompt prefix stable.** The system preamble, the
   tool schema list, and the early user turns should not change
   across calls within a trajectory. Any change invalidates the
   prefix from the point of change forward.

2. **Append, don't edit.** New scratchpad turns are *appended*
   to the end of the context, never inserted in the middle or
   used to rewrite earlier turns. Appending preserves the
   prefix; rewriting invalidates it.

3. **Treat the cache boundary as a first-class design surface.**
   When you *must* break the cache (e.g., chapter-04 compaction
   writes a summary turn and drops raw turns), do it at a
   well-chosen point and know what you are paying. Compaction
   is a cache break; it is also what prevents an unbounded
   cache miss at step 50.

### Mod-110 deliverable it informs

- **Chapter 04's compaction policy.** The post-compaction
  prefix stability is explicitly a cache-coherence property.
  Chapter 04 already names this; the Manus lesson is the
  industry grounding for *why* the policy is shaped that way.
- **Chapter 02's phase-aware preambles.** The actor preamble
  should be stable within a phase; the planner preamble should
  be stable across the whole trajectory. The chapter-02
  pitfall "changing the system preamble between consecutive
  actor steps" is the Manus lesson at the chapter-02 altitude.
- **Mod-106 ch. 4's cache layout.** Mod-106 covers the
  cache-aware envelope shape in detail; this lesson is the
  "why it matters for agents specifically" reading.

### Pitfall it names

- **Using `now()` or random session IDs in the preamble.** A
  timestamp in slot 1 makes the preamble bytes change every
  call; the cache never hits. The essay specifically calls this
  out. Mod-110 adopts it: do not put volatile values in a slot
  the trajectory needs to be stable across.

- **Reordering tool definitions between calls.** If the tool
  registry sorts its tools differently on two consecutive calls
  (e.g., by recency of use), slot 5 bytes shift and the prefix
  cache invalidates. Mod-110's chapter 02 actor envelope says
  "full tool schemas, pruned per step" — the pruning must be
  stable across the steps where it applies.

## Lesson 2 — Mask, don't remove

### The claim

When you want the model to *not* consider a tool on this turn,
the temptation is to *remove* the tool from the tool list for
this call. The essay says: don't — mask it instead.

Removing a tool changes the tool-definition slot bytes, which
breaks the cache (lesson 1). Masking — leaving the tool present
in the schema list but signalling at the API or preamble level
that it is not currently selectable — preserves the cache and
achieves the same outcome.

The specific mechanism varies by provider: some providers accept
a `tool_choice` parameter that restricts the model's selection;
some accept a tool-call pre-fill that constrains the first token.
The essay's recommendation is to use whichever mechanism masks
without rewriting the schema list.

### Envelope-altitude reading

- The chapter-02 "actor envelope — slot 5 — full tool schemas,
  pruned per step" needs qualification: the *pruning* that
  changes which tool is *selectable* should happen via masking
  at the API level, not by rewriting the schema list.
- The chapter-03 trust-tag–gated tool policy — "refuse actions
  steered by `retrieved` content without user confirmation" —
  is also better implemented as masking than as schema editing.
- The tool allowlist across subagent handoffs (chapter 05) is a
  *delivery-time* constraint; the parent writes the allowlist
  into the child's envelope once at handoff, so that list is
  stable across the child's own trajectory. This is the
  cross-session version of the masking rule.

### Mod-110 deliverable it informs

- **Chapter 02's slot 5 rendering.** The canonical actor
  envelope keeps the full tool schema list stable; dynamic
  selection happens at call time, not by schema rewrite.
- **Mod-105 ch. 03's tool selection.** The mod-105 chapter
  already distinguishes "catalogue stable, selection dynamic";
  Manus is the running agent case that makes this concrete.

### Pitfall it names

- **Rewriting the schema list to hide tools.** Breaks the cache.
  Use masking.
- **Masking by removing the tool's *description*.** Also
  schema-rewriting; the model may still pick the tool by name
  and get confused. Mask at the selection layer, not by
  mutilating the schema.

## Lesson 3 — Use the file system as context

### The claim

Agents accumulate large artefacts over their runs — generated
code, fetched web pages, intermediate documents, logs. Pushing
all of it through the context window is unaffordable and
unnecessary. The file system (or any external store the agent
has read/write tools for) is *itself a slot* — the agent writes
artefacts to files, the context window holds references, and
the agent reads a specific file when it needs the content.

### Envelope-altitude reading

This is the Manus-essay version of chapter 03's **tool-result
memory tiering**. The three tiers chapter 03 named (inline,
by reference, cold) map onto this lesson's "use the file system":

- Inline content stays in the scratchpad.
- Reference-tier content lives in files; the scratchpad holds
  pointers and previews.
- Cold-tier content lives in files that are not even previewed;
  the agent fetches by path on demand.

The essay's additional contribution is the design rule that
*the agent should treat file paths as first-class objects* —
the model should prefer emitting file paths (which are tiny)
over quoting file contents (which are large) in its reasoning.

### Mod-110 deliverable it informs

- **Chapter 03's `persistence_tier` function.** The tier
  thresholds are workload-specific; the practice of *having
  tiers* is the Manus lesson at the chapter-03 altitude.
- **Chapter 02's actor envelope slot 3.** The scratchpad
  entries for file-backed tool results are reference stubs by
  default.
- **Mod-105's tool-definition craft.** Tools like `read_file`,
  `write_file`, `glob_paths` are the primary interface to the
  file-system-as-context slot; their definitions are the
  tool-definition slice.

### Pitfall it names

- **Quoting full file contents inline when a path would do.**
  The agent's Thought says "the file contains `<five thousand
  tokens of code>`" when it could say "the file at
  `/tmp/work/out.py`". Burns the window.

- **File paths that are not stable across the trajectory.**
  If the agent writes to `/tmp/work/out-<uuid>.py` and the
  previous step's turn references `out-<old-uuid>.py`, the
  scratchpad has dead references. Use stable paths
  (e.g., content-addressed, or indexed by turn_id).

- **Storing trust-sensitive content in the file system without
  trust tags.** A retrieved document written to a file loses
  its `trust=retrieved` tag at the file-system boundary unless
  the file metadata or path convention encodes the tag. Mod-109
  ch. 04's defence degrades.

## Lesson 4 — Manipulate attention through recitation

### The claim

Attention over long contexts is uneven — early content is
sometimes forgotten, mid-context content is often attended less
("lost in the middle"), and the model reasons best about content
that is *recent in the context*. A robust practice is for the
agent to *recite* key facts — the goal, the current sub-task, the
key constraints — at the point in the context where it needs to
reason about them.

In Manus's implementation (as the essay reports), this often
takes the form of a running "todo.md" file that the agent updates
and quotes back into the scratchpad as recent content. The
*recitation* is both a reminder for the model and a side-effect
log for humans.

### Envelope-altitude reading

The chapter-04 compaction summary is a *coarse-grained*
recitation — it re-states what has happened in a compressed
form, placed at a stable point in the context. Manus's
recitation is a *fine-grained* complement: a short re-statement
of the *goal and immediate next step* at the tail of the
scratchpad, refreshed each step.

Mechanically, recitation is a scratchpad entry (chapter 03)
with trust tag `trust=recited_goal` or similar, written at the
start of each actor step. It is cheap (a few hundred tokens),
it is cache-stable *across the step at which it is written*
(it changes between steps but the preamble prefix does not
change), and it addresses the "lost in the middle" problem for
long trajectories.

### Mod-110 deliverable it informs

- **Chapter 03's scratchpad schema.** A `recited_goal` trust
  tag is a first-class value.
- **Chapter 04's compaction policy.** The compacted summary is
  re-recited at the start of each new phase block.
- **Mod-107's long-context editing.** The recitation pattern is
  one of mod-107's canonical primitives.

### Pitfall it names

- **Recitation drift.** The recited content diverges from the
  authoritative state. Mitigation: the recitation is generated
  from a canonical source (the plan, the user's goal) on each
  write, not transcribed by the model from the previous
  recitation.

- **Over-recitation.** Reciting the whole plan at every step
  bloats the scratchpad. Keep the recitation short and
  focused; mod-107 is the budget framework.

- **Treating the recitation as authoritative.** If the model
  re-reads a drifted recitation and reasons from it, the error
  compounds. The *canonical* state is still the plan +
  compacted summary; the recitation is a *pointer* back to it.

## Lesson 5 — Keep the wrong stuff in

### The claim

Failed attempts, error responses, and dead-end reasoning are
*useful*. The temptation is to clean the scratchpad — erase
failed tool calls, drop error responses, scrub Thought text
where the model reconsidered. The essay says: don't. Those
traces are the *source of the model's next-step adaptation*;
erasing them removes the lesson.

### Envelope-altitude reading

This is chapter 03's **failed-step annotation** at full
strength. The chapter-03 rule — "annotate failures, don't erase
them" — is directly the Manus lesson. The chapter-04 compaction
policy — "preserve `failed_attempts` even after summarisation" —
is the lesson's extension into the compaction regime.

The essay's additional contribution is the empirical
observation: agents that are allowed to see their own failures
in the context behave better on subsequent steps than agents
whose scratchpads are sanitised. The intuitive explanation —
the model's in-context learning picks up the lesson — is now a
production practice.

### Mod-110 deliverable it informs

- **Chapter 03's failed-step annotation schema.** The
  `FailedStepAnnotation` dataclass is the Manus lesson's
  implementation shape at the chapter-03 altitude.
- **Chapter 04's `failed_attempts` preservation rule.** The
  validator that rejects compacted summaries missing a
  `failed_attempts` entry is enforcing the Manus lesson
  mechanically.
- **Chapter 03's rendering of annotations into the next actor
  envelope.** The specific format — short reason,
  recommendation, detector field — is the chapter's
  prescriptive version of what Manus names as "keep the wrong
  stuff in."

### Pitfall it names

- **Sanitising failures to reduce noise.** The wrong fix for a
  wrong-signal problem. The *signal* is the failure; what you
  want to compact is the *verbose* parts around it (chapter 04
  does this).

- **Punishing failures in the preamble.** "You previously
  failed; do better this time" is a noisy preamble instruction
  that does not improve behaviour and does break cache
  coherence. Preserve the failure *data*, not a punitive
  framing.

- **Erasing a failure that changed the trajectory shape.**
  E.g., a failed tool call that caused the agent to switch
  tools — if you erase the failure, later replay / debugging
  cannot see why the switch happened.

## Lesson 6 — Don't get few-shotted

### The claim

Few-shot examples in the system preamble are a mod-102 staple —
"here is one or two example completions, follow the pattern."
In a long-horizon agent, few-shot examples can become
*anti-patterns*: the model generalises the pattern beyond its
intent, applying it to situations where the pattern doesn't
fit, and the examples become a bias rather than a guide.

The essay's recommendation: be *very* sparing with few-shot
examples in the planner / actor preambles, and prefer *schema
constraints* (structured output, JSON schema, tool-call formats)
over *behavioural examples*. If you must few-shot, keep the
examples *diverse* rather than *representative*, so the model
learns the *shape* rather than a specific *style*.

### Envelope-altitude reading

Chapter 02's planner / actor preambles should carry
*constraints* (plan schema, tool-call format, output structure)
more than *examples*. The tension: mod-102 ch. 05's few-shot
slot is a legitimate slot; Manus's lesson narrows the range in
which it is helpful.

The reading: **few-shot in slot 7 is a last resort within an
agent trajectory**. Reach for structured output first; reach
for explicit constraint language second; reach for one or two
*deliberately diverse* examples only when the first two have
not clarified the task shape.

### Mod-110 deliverable it informs

- **Chapter 02's actor preamble.** Structured output /
  tool-call schemas, not behavioural examples.
- **Chapter 05's `return_schema` in the handoff contract.** The
  child agent is constrained by schema, not by example.
- **Mod-102 ch. 05 (few-shot).** Mod-102 teaches few-shot as a
  standalone slot; the Manus reading at the agent altitude is
  "use sparingly."

### Pitfall it names

- **Example-shaped overfitting.** The model applies the
  example's surface form to inputs that don't need it, or
  worse, where the surface form is misleading.
- **Representative-example trap.** One "typical" example
  narrows the model's output space. Diverse examples (each
  showing a different legitimate shape) widen it.
- **Preamble bloat from examples.** Each example costs tokens;
  three mediocre examples cost more than one good constraint
  spec and often help less.

## The lessons as an integrated policy

Reading the six lessons together, Manus's implicit design
philosophy for an agent's context:

1. **Prefix stability** is the primary cache-cost lever
   (lesson 1).
2. **Pruning without rewriting** keeps the prefix stable while
   still adapting per-step behaviour (lesson 2).
3. **External storage** keeps the window bounded while
   preserving reference-ability (lesson 3).
4. **Recitation** compensates for attention weakness in the
   middle of long contexts (lesson 4).
5. **Preservation of failure** is the agent's learning surface
   (lesson 5).
6. **Schema over example** keeps the preamble lean and the
   model's generalisation accurate (lesson 6).

All six are context-engineering levers; none are about picking a
better model or a better agent framework. This is the empirical
basis for the mod-110 thesis: *continuity is the craft,
engineered well*.

## Where the essay interacts with Cognition's

Cognition (chapter 06) said *prefer continuity*. Manus (this
chapter) said *here is how to make continuity work*. Reading
them together:

- Cognition's claim 1 ("share the full agent trace") maps onto
  Manus lessons 3 (file system), 4 (recitation), 5 (keep the
  wrong stuff in) — the trace is bounded (lesson 3), reminded
  (lesson 4), and preserved (lesson 5).
- Cognition's claim 2 ("parallel actions diverge") maps onto
  Manus lesson 1 (KV cache) — the cache-friendly shape is
  inherently serial, which aligns the economic incentive with
  the correctness incentive.
- Cognition's "edit-apply" case study maps onto Manus lesson 5
  (keep the wrong stuff in) — the serial agent's advantage is
  that it sees its own prior edits in context, including the
  ones it reconsidered.

The two essays are designed to be read together. Mod-110
treats them as a single, dual-authored statement of the
module's thesis.

## Pitfalls specific to reading this essay

- **Reading the lessons as isolated tips.** They are a
  coherent policy; each lesson reinforces the others.
  Compaction (lesson 4 / ch. 04) breaks the cache (lesson 1) at
  a controlled point in order to enable prefix stability
  afterward.

- **Applying lesson 1 (cache stability) rigidly.** Breaking the
  cache is *fine* when the break is at a controlled compaction
  point. Cache stability is a cost-shape goal; it is not an
  absolute prohibition on change.

- **Reading lesson 6 ("don't get few-shotted") as "never
  few-shot."** Few-shot is still a slot. The lesson is about
  *when* and *how*, not about a ban.

- **Treating the lessons as Anthropic / Claude-specific.**
  They are provider-agnostic. All six lessons apply to any
  modern long-context agent regardless of which model backs it.

- **Treating lesson 5 (keep the wrong stuff in) as "preserve
  everything."** The chapter-04 compaction policy still runs.
  The *lesson* is: do not erase the *signal* in failure.
  Compaction reduces the *noise* around it.

## Where this hands off

- **Chapter 08** draws the ownership line — the Manus lessons
  are context-engineer craft; agentic-ai-engineer decisions
  (framework choice, agent architecture) read against them but
  do not fully own them.
- **Chapter 09** names the five concrete deliverables mod-110
  ships; many are direct applications of Manus's lessons.
- **Mod-106** owns the cache-economics math behind lesson 1.
- **Mod-107** owns the long-context primitives (summarisation,
  external store, recitation) that lessons 3 and 4 use.
- **Mod-111** owns the replay surface across all six lessons;
  a trajectory that violates lesson 5 is detectable in replay.

## Summary

- Manus's *Context Engineering for AI Agents* presents six
  lessons; each deepens or constrains a specific mod-110
  chapter.
- Lesson 1 (KV cache) grounds chapter 04's compaction policy
  and mod-106's cache layout. Prefix stability is the primary
  cost lever; break it only at controlled compaction points.
- Lesson 2 (mask, don't remove) refines chapter 02's slot 5 and
  mod-105's tool selection — prune at the selection layer, not
  by schema rewrite.
- Lesson 3 (file system as context) is chapter 03's tool-result
  memory tiering at the industry altitude.
- Lesson 4 (recitation) adds a short, scratchpad-level
  re-statement of goal and next step at each actor step,
  compensating for attention weakness in the middle of long
  contexts.
- Lesson 5 (keep the wrong stuff in) is chapter 03's
  failed-step annotation and chapter 04's `failed_attempts`
  preservation rule — the agent's own failures are its
  learning signal.
- Lesson 6 (don't get few-shotted) refines mod-102 ch. 05 for
  the agent case — prefer schema constraints over behavioural
  examples; if few-shotting, keep examples diverse.
- The six lessons compose into a single policy: prefix-stable,
  prune-not-rewrite, externalise-and-reference, recite-to-
  refocus, preserve-failures, schema-over-example.
- Read with Cognition's essay (chapter 06): Cognition says
  "prefer continuity"; Manus says "here is how."

Chapter 08 picks up the ownership line — which claims in this
chapter are the context engineer's to ship, which belong to
`agentic-ai-engineer`, and which defer up to
`agentic-safety-engineer`.
