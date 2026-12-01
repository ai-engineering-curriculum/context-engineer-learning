# Industry Signal: Cognition And Manus On Context

## Motivation

Academic papers give you the vocabulary. The two industry write-ups below give
you the lived evidence that *context, not model choice, is the dominant
variable in agent reliability at the frontier.*

Both are first-person engineering essays from teams shipping agentic products:

- **Cognition (2025)** — *Don't build multi-agents* — the team behind Devin
  argues that most "multi-agent" architectures are a context-engineering
  failure in disguise; shared context and principled handoffs outperform clever
  orchestration.
- **Manus (2025)** — *Context engineering lessons from building Manus* — the
  team behind the Manus agent lays out a set of pragmatic context-engineering
  rules learned from shipping a long-horizon general-purpose agent.

Read together, they make the central industry claim of this track:

> At the frontier, swapping Claude for GPT for Gemini moves the needle less
> than fixing your context. The context is the product surface you can
> actually control.

This chapter summarises *the shape of the claim* and the engineering moves
that fall out of it. Read the originals — see `resources.md` — for the full
argument.

## The Cognition claim in one page

Cognition's argument is uncomfortable to hear if you are shipping a
multi-agent framework and comfortable if you have been fighting one. Its
backbone:

1. **Agents are driven by their context.** The same model with different
   context behaves like different systems. Therefore the engineering surface
   is the context, not the agent graph.
2. **Multi-agent systems fragment context.** When agent A calls agent B, B
   does not see the thread of reasoning A was in; it sees whatever brief A
   handed it. Information decays across every hop.
3. **Decisions in subagents diverge.** With fragmented context, two agents can
   make locally plausible decisions that are globally incompatible.
4. **Handoffs are the failure surface.** The clever part of most multi-agent
   frameworks is the orchestration; the risky part is the handoff, and the
   handoff is where context is dropped.
5. **Principle: share context, and share full traces — not just messages.**
   If a step must run in isolation, give it everything the main agent knew.
   If that is too expensive, question whether the split is worth it.
6. **Principle: actions carry implicit decisions, and conflicting decisions
   carry bad results.** This is why a single long context, with occasional
   compaction, often outperforms a tree of subagents.

The engineering consequence for this track: a "multi-agent" system is often a
context-engineering problem wearing an architecture costume. Before adopting
a multi-agent framework, you should be able to say, *per hop,* which slots of
the envelope cross the hop, which do not, and what the cost of that loss is.
Mod-110 makes this explicit.

## The Manus claim in one page

Manus's essay is a rules-of-the-game for a long-horizon general-purpose agent.
The headline moves, in paraphrase (read the original for the exact wording):

- **Design around the KV / prompt cache.** The order and mutability of
  envelope slots has a direct cost impact. Stable content before volatile
  content. Do not mutate the system prompt per turn.
- **Mask tools, do not pop them.** Changing the list of available tools across
  turns breaks caches and confuses the model. Hide tools via system guidance
  or a tool-policy field, not by rebuilding the `tools` array.
- **Use the file system as external memory.** The model's window is a working
  set, not a database. Keep long state on disk; let the model read and write
  files; treat the file system as a context extension.
- **Keep failed steps in context.** Hiding errors makes the agent repeat them.
  Showing failed tool calls (with their error) lets the agent correct.
- **Take breadth over depth where possible.** When a task can be parallelised
  into many short, independent calls, the per-call context stays small and
  cacheable; one long chained call with growing scratchpad is expensive and
  attention-fragmented.
- **Compress on a schedule, not on a budget cliff.** Plan where in the run the
  summarisation step happens; do not wait until you are pushing the window
  ceiling.

Mod-104 (memory), mod-106 (caching economics), mod-107 (window management),
and mod-110 (agents and workflows) each pick up one of these threads.

## How to internalise this

Reading the essays once is not the point. The move is to translate the claim
into a reflex you apply in design review. For every proposed system, ask the
Cognition and Manus questions:

- **Cognition questions.** Which slots in the envelope cross this hop? Which
  are dropped? What is the cost of the drop? Could we achieve the same result
  with one longer, coherent thread?
- **Manus questions.** Where is the cache boundary? Which slots are stable
  across turns, and which mutate? Where do failures land in the context? What
  external memory do we rely on? Where does the summariser run?

Exercise 05 (context slot inventory) and project-101 both require you to answer
these questions for a real application. The reading is preparation for that
work, not an end in itself.

## A note on recency and generalisation

These essays are 2025-era engineering notes. Treat them like senior
engineers' production reports: high-signal, specific to the frontier
conditions of the moment, and biased toward the systems their authors ship.
They are not papers and should not be cited as one. The *shape* of the claim —
that context continuity dominates model choice — holds across the industry
posts of this period (Anthropic's own context-engineering essay reaches a
compatible conclusion from the model-vendor side). The *specific rules* (how
long to keep failed tool calls, how aggressively to compress, which slots to
cache) are engineering choices the authors defend for their product; they are
hypotheses in yours. Evaluate them against your own system.

## Summary

- Two industry essays — Cognition's *Don't build multi-agents* and Manus's
  *Context engineering lessons* — anchor this track's central claim: at the
  frontier, context continuity and curation drive agent reliability more than
  model choice.
- Both are first-person engineering reports, not papers; cite them as such.
- Translate them into a reflex: a short list of questions you ask during
  design review, not a set of rules you blindly follow.
- Mod-104, mod-106, mod-107, and mod-110 implement the ideas directly. Keep
  the essays open while you work through those modules.
