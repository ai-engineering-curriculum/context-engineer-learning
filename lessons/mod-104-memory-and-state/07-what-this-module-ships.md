# What This Module Ships

## Motivation

Mod-101 produced a slot inventory. Mod-102 shipped a typed assembler.
Mod-103 plugged retrieval behind slot 6. Mod-104 does the same thing for
slot 7: a typed memory contract, a working MemGPT-shaped loop against it,
a defended tier taxonomy with a promotion policy, a short-term layer on
LangChain / LangGraph, a long-term layer on Letta or Mem0, and a
retention / forget policy over the whole thing.

This chapter names the five artefacts your peer can inspect to tell
whether the module is done.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **MemGPT paper reading note + minimal loop.** A short written reading note that extracts four specific claims from Packer et al. 2023, plus a runnable minimal reproduction of the virtual-context-management loop (two tiers, the four memory tools, the eviction-with-summary discipline) against the chapter-01 interface. | Exercise 01 | Reference for every later chapter that invokes the OS metaphor; input to mod-110 on agent runs. |
| 2 | **Memory tier policy worksheet for one feature.** A one-page filled-in policy worksheet from chapter 03: the five-tier table with per-tier content, write-gate ordering, promotion / demotion / eviction triggers, and preview-of-retention for the feature. | Exercise 02 | Spec every subsequent exercise reads from; referenced by mod-108 (eval posture), mod-109 (threat model), mod-111 (replay surface). |
| 3 | **Short-term + summarisation buffer, in code.** A runnable LangGraph (or equivalent) implementation of the pattern-1 and pattern-2 shapes from chapter 04 — `MessagesState` + `trim_messages` + incremental summariser + persistent checkpointer — against the feature. | Exercise 03 | Baseline main-context loop for project-102 and project-103. |
| 4 | **Long-term store adapter(s) behind the chapter-01 protocol.** A runnable `MemoryStore` adapter for Letta *and/or* Mem0 (pick one for the smoke; both for a stretch), with the semantic-write pipeline from chapter 05 — PII gate → confidence gate → decision-over-related → supersede-by-demotion. | Exercise 04 | Input to project-102; baseline semantic tier for project-103. |
| 5 | **Retention and forget policy.** A policy document (chapter 06 shape) with scope definition, PII-gate table, per-tier retention windows, forget-path fan-out, audit-event schema, and open seams to legal / privacy / `ai-risk-engineer`. Includes a working `forget_subject(subject_id)` implementation that spans all stores in the feature. | Exercise 05 | Input to mod-109 (governance), mod-111 (audit surface), project-103 (production governance). |

Each deliverable is scoped so a peer who has read mod-101, mod-102, mod-103,
and mod-104 can clone the repo, swap in a new subject / feature, and have
the pipeline run end-to-end without asking questions.

## Quality bar

The bar for each artefact is:

- **Readable by a peer.** A reviewer who did not sit next to you can read the
  policy worksheet (deliverable 2) and the retention policy (deliverable 5)
  and name the ownership of every decision in the memory layer.
- **Runnable.** Deliverables 1, 3, and 4 run end-to-end on a fresh clone with
  the documented setup: a conversation produces non-empty write events,
  recall returns non-empty results for the right subject, and the eviction
  loop fires at the configured thresholds.
- **Typed.** Every memory write goes through `MemoryRecord` with a populated
  `Provenance`. `subject_id` is a required argument everywhere. A linter or
  test fails when any of these are missing.
- **Scope-safe.** Deliverable 4 includes at least one test that *fails*
  when a recall for subject A includes a record written for subject B.
  This is the single most common memory-incident failure mode; verify it.
- **Forget-complete.** Deliverable 5's `forget_subject(...)` fan-out hits
  every store that touches a subject — short-term checkpointer, summary,
  episodic, semantic, procedural records keyed to the subject. A test
  verifies all five are empty after a forget.
- **Audit-logged.** Every write and every forget emits an audit event.
  Deliverables 4 and 5 include a smoke test that reads back the audit log
  and reconstructs the memory state changes.

A good self-check: give deliverables 3 + 4 + 5 to a peer. Have them (a)
run a conversation, (b) observe that the summariser fired, (c) observe that
one semantic fact was written, (d) run `forget_subject(...)`, (e) verify
that no trace of that subject survives in any store except the audit log.
If that round-trip works in 30 minutes on a fresh clone, the module is
shippable.

## Not shipped by this module (and why)

- **A production vector database.** Deliverable 4 uses whichever store Letta
  or Mem0 wires up (pgvector, Qdrant, Chroma). Index tuning, embedding
  selection, retrieval MLOps for the memory vector store live with
  `rag-engineer` at the same depth they do for slot 6.
- **A complete DPIA / risk-register entry.** Deliverable 5 is the policy
  input; the full Data Protection Impact Assessment is a privacy / legal
  artefact, and the risk-register entry is `ai-risk-engineer`'s craft.
  Mod-109 picks up the governance-side depth.
- **A prompt-injection threat model against memory.** Injection attempts
  that try to persuade the agent to read / write across subjects are a
  real risk. Mod-109 covers the defences; the memory policy is what mod-109
  implements its controls against.
- **A context observability / replay system.** Mod-111 picks up tracing,
  replay, and per-event observability over the audit log this module
  produces. The audit event schema in deliverable 5 is mod-111's input.
- **A procedural-memory versioning system at scale.** Deliverable 4
  demonstrates procedural blocks (via Letta or a plain table). A full
  versioned / reviewable procedural-memory governance workflow — "promote
  this learned procedure from staging to production, review it, approve
  it" — is a mod-112 (program-scope) decision.
- **Multi-model-provider cache alignment of the recalled slot.** Mod-106
  picks up how slot 7 sits relative to the cache boundary. Deliverable 3
  names the token cost of the rendered memory slot so mod-106 has what it
  needs.
- **Context evaluation for memory writes.** Deliverable 4 includes a
  smoke test. Proper write-precision / recall-of-recent-facts /
  promotion-correctness evals live in mod-108.
- **Long-context compression ladders.** When the recalled slot still blows
  the budget, mod-107 covers summarisation ladders and LLMLingua-shaped
  compression. This module stops at the chapter-04 summarisation buffer.

The point of the "not shipped" list: mod-104 is deliberately narrow. Resist
the urge to build the complete memory platform here.

## How to pace the fourteen hours

A workable split:

- **Hours 1–3.** Read chapter 01 and chapter 02. Do exercise 01 (read the
  MemGPT paper, extract four claims, reproduce the minimal loop). Keep the
  loop under 300 lines — the point is the control flow, not completeness.
- **Hours 4–5.** Read chapter 03. Do exercise 02 (the memory tier policy
  worksheet) against the feature you chose in mod-103 exercise 01. Keep the
  feature stable across modules.
- **Hours 6–8.** Read chapter 04. Do exercise 03 — the LangGraph short-term
  layer with incremental summarisation and a persistent checkpointer. Run
  a smoke conversation; confirm the summariser fires at the configured
  threshold.
- **Hours 9–12.** Read chapter 05. Do exercise 04 — the long-term adapter.
  Pick Letta or Mem0; stretch for both. Run the semantic-write pipeline
  against your feature's conversation turns. Confirm a scope-leak test
  fails as expected.
- **Hours 13–14.** Read chapter 06. Do exercise 05 — the retention and
  forget policy writeup plus the `forget_subject(...)` fan-out
  implementation. Run the end-to-end forget test from the quality-bar
  self-check above.

## Reading forward

By the end of mod-104 you have:

- a MemGPT-shaped minimal loop and reading note,
- a one-page tier taxonomy + promotion policy for your feature,
- a runnable short-term + summarisation buffer on LangGraph (or equivalent),
- a Letta and/or Mem0 adapter behind the chapter-01 protocol with a
  typed semantic-write pipeline,
- and a retention / forget policy writeup with a working forget fan-out.

The next module (`mod-105-tool-definitions-and-mcp-context`) picks up slot 5
(tool definitions) — including the memory tools this module introduced. The
memory contract you ship here is referenced by every subsequent module that
touches slot 7: mod-106 (cache layout around recalled memory), mod-108
(context evaluation for memory writes), mod-109 (injection surface,
governance-side controls), mod-110 (memory across multi-step agent runs),
mod-111 (replay over the audit log), mod-112 (procedural-memory governance
at program scope), and all three projects.

The quality bar you hold the memory contract to decides how smoothly those
modules build on top of it.

## Summary

- Mod-104 ships five concrete artefacts: a MemGPT reading note + minimal
  loop, a memory tier policy worksheet, a runnable short-term +
  summarisation buffer, a long-term store adapter against the chapter-01
  protocol, and a retention / forget policy with a working forget
  fan-out.
- The quality bar is "a peer can clone the repo, run a conversation,
  observe writes, run a forget, and verify no trace of the subject
  survives — inside 30 minutes."
- The module is deliberately scoped: vector-DB internals, the full DPIA,
  prompt-injection defence, observability at depth, long-context
  compression, and proper memory-side evaluation are downstream.
- The contract shipped here — the chapter-01 interface, the chapter-03
  taxonomy, the chapter-06 retention policy — is the baseline every
  subsequent module that touches slot 7 reads against.
