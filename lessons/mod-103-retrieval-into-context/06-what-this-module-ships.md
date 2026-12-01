# What This Module Ships

## Motivation

Mod-101 produced a slot inventory and mod-102 shipped a typed assembler. Mod-103
takes the typed `RetrievedSlot` field that assembler exposed and makes it a
real, end-to-end last mile: a working hybrid retriever, a defended selection
policy, a measured chunk format, and a parsable citation scaffold. This
chapter names the five artefacts your peer can inspect to tell whether the
module is done.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Retrieval-into-context contract note.** A short written contract — in prose and in code — that names, for one real feature, every cell in the chapter 01 ownership table: what you own, what `rag-engineer` owns, and the exact `RetrievedChunk → RetrievedSlot` interface between the two. | Exercise 01 | Reference in every design review involving retrieval for this feature; referenced by mod-108 (eval ownership) and mod-111 (replay surface). |
| 2 | **Hybrid retrieval minimal stack.** A runnable Python project with pgvector + BM25 + optional Cohere Rerank, driven from a CLI or notebook against a committed small corpus. Returns ranked `RetrievedChunk` lists. | Exercise 02 | Baseline retriever for exercises 03–05 and for project-102. |
| 3 | **Selection-policy ablation study.** A one-page comparison of top-k, token-budget-greedy, and MMR on your corpus against context-shaped metrics, with a named verdict and the policy you ship. | Exercise 03 | Reference during mod-108 (eval posture) and project-102. Sets the selection baseline for all later modules that touch slot 6. |
| 4 | **Chunk-formatting behavioural delta report.** A frozen-everything-but-wrapper comparison across plain/numbered/titled/XML/JSON formats, measured on faithfulness, citation quality, and token overhead, with the chosen format and system-slot wording. | Exercise 04 | Reference during mod-106 (cache layout) and mod-109 (injection surface). |
| 5 | **Citation scaffold + parser.** A working scaffold (inline, footnote, or after-answer block) with a Python parser that round-trips the model's output back to chunk ids, tested on at least one valid case and at least one failure case (unknown index raises). | Exercise 05 | Input to mod-108 (citation-precision eval), mod-111 (observable claim→source spans), project-103 (production citation UI). |

Each deliverable is scoped so that a peer who has read mod-101, mod-102, and
mod-103 can read the artefact, run it in a sandbox, and extend it to a new
feature without asking you questions.

## Quality bar

The bar for each artefact is:

- **Readable by a peer.** A reviewer who did not sit next to you can read the
  contract note (deliverable 1) and name the ownership of every decision in
  the pipeline.
- **Runnable.** The hybrid stack (2) returns a non-empty ranked list against
  the committed corpus on a fresh clone with the documented setup.
- **Measured, not asserted.** Deliverables 3 and 4 include numbers from a
  frozen eval run and a verdict paragraph; "I think this is better" is not
  an acceptable defence.
- **Parseable.** Deliverable 5's parser raises on invalid citation indexes
  rather than silently dropping them; the invariant is tested.
- **Versioned together.** Selection policy, chunk format, system
  instruction, and citation scaffold all appear in one place with one
  version label (`retrieval_v3`). A change to any one forces a bump; the
  eval suite references the version.

A good self-check: hand deliverables 2–5 to someone who has read the module
and have them replace your corpus with a new one of similar shape. If they
can run the end-to-end pipeline and reproduce a plausible answer with
citations inside 30 minutes, the module is shippable.

## Not shipped by this module (and why)

- **A production retrieval pipeline.** The stack in deliverable 2 is a
  minimal stack sufficient to drive mod-103 exercises. Index tuning,
  embedding selection methodology, retrieval drift monitoring, and real
  retrieval MLOps live with `rag-engineer`.
- **A caching layout.** Mod-106 picks up how the retrieved slot sits
  relative to the cache boundary. This module leaves cache markers out of
  the chapter 04 wrapper; deliverable 4 names the token cost per format so
  mod-106 has what it needs.
- **A security hardening of the retrieved slot.** Mod-109 picks up the
  prompt-injection surface on retrieved content. Deliverable 4 HTML-escapes
  chunk text inside XML wrappers; that is defence in depth, not a complete
  threat model.
- **A production eval harness.** Mod-108 picks up context precision / recall
  / faithfulness at the full-system level. Deliverables 3 and 4 run
  minimal eval sets inline; the proper harness is mod-108's work.
- **A long-context compression layer.** When the retrieved slot blows the
  budget, mod-107 covers summarisation ladders, LLMLingua compression, and
  map-reduce composition. This module stops at the greedy-budget policy.
- **A multi-source retriever.** This module assumes one corpus. Features
  with multiple retrieval sources (product docs + tickets + code) use the
  same contract, but the merge policy across sources is a project-103
  topic.

The point of the "not shipped" list: mod-103 is deliberately narrow. Resist
the urge to build a full retrieval platform.

## How to pace the fourteen hours

A workable split:

- **Hours 1–2.** Read chapters 01 and 02. Do exercise 01 (the contract note)
  while the ownership split is fresh; sketch the `RetrievedChunk →
  RetrievedSlot` interface in code before you leave the chair.
- **Hours 3–6.** Read chapter 02 again against the pgvector docs. Build
  exercise 02 (the hybrid stack) end-to-end against a small committed
  corpus. Confirm you can call the retriever from a REPL and get a ranked
  list.
- **Hours 7–9.** Read chapter 03. Build exercise 03 (the selection-policy
  ablation). Run a frozen-retriever comparison of top-k, token-budget-greedy,
  and MMR. Write the verdict paragraph.
- **Hours 10–11.** Read chapter 04. Build exercise 04 (the chunk-format
  behavioural delta). Freeze retrieval and selection; vary only the wrapper;
  measure.
- **Hours 12–13.** Read chapter 05. Build exercise 05 (scaffold + parser).
  Pick one scaffold; write the system-slot instruction; write the parser;
  test it on at least one valid and one invalid output.
- **Hour 14.** Self-review the five deliverables against the quality bar;
  file one gap as a mod-108 follow-up if any.

## Reading forward

By the end of mod-103 you have:

- a written ownership contract for the retrieval-into-context slice,
- a runnable hybrid retriever you drive from a REPL,
- a measured, defended selection policy,
- a measured chunk-formatting choice with companion system-slot wording,
- and a working citation scaffold with a tested parser.

The next module (`mod-104-memory-and-state`) picks up slot 7 (memory) using
the same contract pattern this module just established for slot 6. Mod-106
picks up the caching layout around slot 6. Mod-108 picks up context precision
/ recall / faithfulness as proper evals. Mod-109 picks up the injection
surface. Mod-111 picks up replayable observability over the retrieved slot.

The retrieval-into-context contract you ship here is referenced by every one
of those modules; the quality bar you hold it to decides how smoothly those
modules build on top of it.

## Summary

- Mod-103 ships five concrete artefacts: a contract note, a hybrid retrieval
  stack, a selection-policy ablation, a chunk-format behavioural delta, and
  a citation scaffold + parser.
- The quality bar is "a peer can clone the repo, replace the corpus, and
  reproduce an end-to-end cited answer inside 30 minutes."
- The module is deliberately scoped; caching, security, long-context
  compression, deep eval, and multi-source retrieval are downstream.
- The contract shipped here is the baseline every subsequent module that
  touches the retrieved slot reads against.
