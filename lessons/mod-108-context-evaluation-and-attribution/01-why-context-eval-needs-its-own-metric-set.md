# Why Context Evaluation Needs Its Own Metric Set

## Motivation

Mod-101 through mod-107 shipped the envelope — the twelve slots
(mod-101), the typed assembler (mod-102), the retrieval last mile
(mod-103), the memory tiers (mod-104), the tool-definition and
MCP slice (mod-105), the cache-aware layout (mod-106), and the
long-context editing primitives (mod-107). Every one of those
modules changes the bytes the model reads. Every one of those
changes can move quality in either direction.

Mod-108 is the module that measures them.

The question this chapter answers is narrower than it sounds:
*why do we need a context-shaped metric set at all, instead of
reusing the end-task metric (answer accuracy, hallucination rate,
human rating) the rest of the stack already has?* The short
answer: end-task metrics tell you **that** quality moved, not
**where in the envelope** the move came from. A regression that
arrives as "answer accuracy dropped 3 points" could be a
retrieval change, a chunk-format tweak, a tool-description
shortening, a memory-eviction policy, a cache-boundary move, or a
compression step — any of the surfaces the prior seven modules
own. Without a metric set shaped around the envelope itself, you
end up with a correlation ("the ladder change shipped last week")
instead of a measurement ("the top-3 retrieved chunks lost
precision on 42 % of sessions"). The former is a guess; the
latter is a fix.

Chapter 02 picks up Ragas as the metric harness; chapter 03 picks
up Promptfoo as the variant-sweep harness; chapter 04 picks up
long-context pressure tests; chapter 05 picks up per-item
attribution; chapter 06 wires it all into a CI gate. This
chapter is the one that names *what we are measuring* and why
the usual answer-accuracy number is the wrong altitude for this
role.

## The altitude mismatch

A context engineer touches the slots; a product metric touches
the outcome. The distance between them is where context
regressions hide:

```
                      ┌────────────────────────┐
                      │   end-task quality     │  ← PM / product metric
                      │   (answer-accuracy,    │     (what the business cares about)
                      │    hallucination rate, │
                      │    human rating)       │
                      └───────────▲────────────┘
                                  │  attributed back via…
                                  │
     ┌────────────────────────────┼────────────────────────────┐
     │                            │                            │
     ▼                            ▼                            ▼
  faithfulness                context                      context
  (did output stick            precision                   recall
  to what was given)        (how much of the           (did the needed
                            retrieved slice is         facts make it
                            actually relevant)         into the slice at all)
     ▲                            ▲                            ▲
     │                            │                            │
     └────────────────┬───────────┴───────────┬────────────────┘
                      │                       │
          ┌───────────▼───────────┐ ┌─────────▼──────────┐
          │ retrieved chunks      │ │ memory entries     │  ← context-engineer surface
          │ tool definitions      │ │ few-shot examples  │     (the slots mod-101–107 own)
          │ system preamble       │ │ compression step   │
          └───────────────────────┘ └────────────────────┘
```

Three readings of this picture:

1. **End-task metrics are the thing to defend, not the thing to
   debug with.** A PM-facing dashboard should carry the end-task
   number. An on-call context engineer debugging a regression
   should carry the context-shaped numbers. They look at the
   same incident from opposite ends.
2. **Context-shaped metrics are *per-call*, not per-user.** A
   session-level answer-accuracy score tells you nothing about
   which of the forty LLM calls in that session had a weak
   context; a context-precision score at every retrieval span
   does.
3. **Each metric has a surface it points at.** Low context
   recall points at retrieval or at the mod-107 prune (the
   chunk never made it in). Low context precision points at
   retrieval or at a chunk-format change (irrelevant chunks were
   in, crowding the real one). Low faithfulness points at the
   model or at ordering (the right chunk was in, but it was in
   the dead zone, or the instructions did not tell the model to
   ground). Low sufficiency points at the corpus itself (the
   answer was not there to begin with).

Chapters 02–05 give each of those surfaces its measurement.

## The four context-shaped questions

The metric set this module teaches is built around four
questions, each pointing at a different envelope-side failure
mode. Chapter 02 names each one against the Ragas
implementation; this chapter names them in the abstract so the
chapter-02 names feel earned.

| Question | Metric name (Ragas) | What a bad score means | Surface owning the fix |
|---|---|---|---|
| **Is the slice mostly signal?** | **Context Precision** | Too many irrelevant chunks are in the window. | Retrieval top-k + re-rank (mod-103), ladder prune (mod-107). |
| **Did the needed facts make it in?** | **Context Recall** | The gold fact is in the corpus but did not survive retrieval + prune. | Retrieval candidate pool + top-k (mod-103), chunker (mod-103). |
| **Did the model stick to what it was given?** | **Faithfulness** | The output contains claims the context does not support. | System preamble / grounding instructions (mod-102), ordering vs. the dead zone (mod-107). |
| **Was the context *enough*?** | **Context Sufficiency** (aka answer / response relevancy variants) | Even a perfect model could not have answered from this context. | Corpus itself / retrieval recall / memory recall (mod-103 / mod-104). |

Keep two things straight:

- **Faithfulness is about the model; the other three are about
  the envelope.** A context engineer with a clean context
  precision + recall + sufficiency reading and a bad
  faithfulness score has a prompt-instruction or ordering
  problem, not a retrieval problem. A context engineer with
  clean faithfulness but bad context recall has a retrieval
  problem, not a model problem.
- **Precision + recall are *defined relative to a ground truth
  context*.** They need a labelled "which chunks are relevant
  to this question" set, or an LLM-judge that can label it (the
  Ragas default). This labelling choice is itself an eval-
  engineering decision — see chapter 07's handoff to
  `ai-eval-engineer` for the judge-vs-human-calibration seam.

## Three failure stories, mapped

Three regressions that look identical at the product dashboard
but map to different envelope surfaces. Each one is a worked
example of "which metric would have caught this, and where would
you look next":

### Story A — the chunk-format change

A team changes retrieved chunks from `## Title\n\nbody` to a
JSON `{"title": ..., "body": ...}` format, hoping it would help
the model cite more cleanly. Answer accuracy on the end-task
eval drops by 2 points. What happened?

- **Context precision** unchanged — the same chunks were
  retrieved.
- **Context recall** unchanged — the gold chunk is still in.
- **Faithfulness** drops — the model started paraphrasing the
  JSON `body` field instead of quoting from it, producing
  hallucination-shaped errors.

Reading: the regression is in the model's response to the
*format* change, not in retrieval. Fix is at the chunk-format
boundary (mod-103) or in the preamble instructions (mod-102),
not in the retriever.

### Story B — the ladder prune

A team installs the mod-107 ladder; cold-tier turns are rewritten
into a shorter summary. Answer accuracy drops by 3 points on
"what was the user's original constraint" style questions.

- **Context precision** improved (the slice is smaller and more
  focused).
- **Context recall** on the "original constraint" subset *drops*
  — the constraint got compressed out.
- **Faithfulness** unchanged.

Reading: the regression is in what the ladder *dropped*. Fix is
in the ladder's keep/drop policy (mod-107 chapter 02), not in
retrieval or in the model prompt.

### Story C — the tool-definition shortening

A team shortens a tool's description field from three paragraphs
to one, for cache / cost reasons (mod-106). A subset of agent
runs start calling the wrong tool. Answer accuracy drops by a
small amount in aggregate but by a lot in the subset where the
subtle tool was required.

- **Context precision / recall** are retrieval-shaped and do not
  cleanly cover the tool slot. (This is where the chapter-02
  metric set alone starts to show its edges — see the "metric
  set has gaps" subsection below.)
- **Faithfulness** unchanged.
- **Attribution by trace tag** (chapter 05) is what catches it:
  the tool-call accuracy conditioned on tool-definition version
  moves.

Reading: no Ragas number pointed at this; the attribution step
did. Chapter 05 is why "metric set" alone is not enough.

## The metric set has gaps — attribution is the bridge

Ragas's context-shaped metrics were designed around the RAG
shape: retrieval-augmented question answering. They cover the
retrieved-chunks slot well and the citation shape adequately.
They do not cover, by themselves, these other mod-101–107
slots:

- **Tool definitions (mod-105).** No native precision/recall on
  tool slot — you measure it as tool-choice accuracy at the
  trace level.
- **Memory (mod-104).** You can model memory items as retrieved
  chunks, but the ladder / tier structure is lost in the metric.
- **Few-shot examples (mod-107 ch. 06).** Like memory, you can
  flatten them into the "retrieved context" but lose the "which
  shot moved the behaviour" question.
- **Cache / ordering (mod-106 / mod-107).** The metric set is
  order-invariant at the chunk list; positional effects don't
  show.

Chapter 05's attribution layer is designed around this gap.
Phoenix structured-trace tags mark each context item with the
mod-slot it belongs to (retrieval, memory, tool-def, shot,
system, cache-boundary, compression-ratio) and let you condition
end-task quality on *which item was present / in which order /
at which version*. The combination — Ragas's context-shaped
numbers for the retrieval slot, Promptfoo's variant sweep for
the preamble / instruction slot, and Phoenix attribution tags
for all slots — is what the module calls the "context eval
posture".

## What counts as "an eval" at this altitude

Three concrete artefacts, three altitudes:

1. **A smoke / sanity check.** One call, one expected shape, no
   quality number. Lives in unit tests next to the assembler
   (mod-102). Does not belong in this module.
2. **A context-shaped metric run.** N calls (typically 25–200)
   over a labelled dataset, producing a scalar for each of
   {context precision, context recall, faithfulness, sufficiency}
   plus the end-task score. Lives in Ragas + Promptfoo. This is
   the altitude of exercises 01, 02, 03. Chapter 06 is the CI
   wiring.
3. **A long-context pressure test.** A synthetic probe at the
   model's effective-length frontier — NIAH, RULER, LongBench
   subset — that measures *whether the model can still read* at
   your workload's length. Chapter 04. This is a different
   altitude: it answers "does the context get read at all" where
   the metric set answers "is the context any good."

A mature context evaluation posture runs all three on every
non-trivial envelope change. The CI job in chapter 06 gates on
the second; the regression investigation in chapter 05 reads
the first and the third; the design review in mod-101 ch. 07
cites all three.

## What this chapter is *not* teaching

Spelled out so later chapters, and the peer tracks they route to,
sit at the right altitude:

- **Not eval-engineering depth.** Judge-vs-human calibration,
  online eval, eval drift detection, eval-dataset lifecycle
  management, and the human-rating program belong to
  `ai-eval-engineer` (peer, level 30). Chapter 07 documents the
  seam.
- **Not statistical methodology depth.** Cohen's kappa for
  judge agreement, bootstrap confidence intervals for metric
  deltas, power analysis for sample size, and the statistics of
  benchmark comparison belong to `model-evaluation-engineer`
  (peer, level 30, ML Engineering family). Chapter 07 documents
  that seam too.
- **Not model benchmarking.** HELM, MMLU, MT-Bench, Arena — the
  pre-training / post-training evaluation benchmarks — are the
  `model-evaluation-engineer` peer's territory, not this
  module's. We will cite them as background in resources, not
  as deliverables.
- **Not product-outcome instrumentation.** "Did the user accept
  the suggestion" / NPS / retention is the product-team's
  altitude, consumed by `applied-ai-engineer` and `prompt-
  engineer`. Mod-108's job is the envelope-shaped slice feeding
  those outcomes.

## The three ownership questions, for evaluation

Same template as prior modules:

1. **Does it measure the bytes the model reads?** Context
   precision, context recall, context sufficiency, faithfulness,
   long-context pressure tests, per-item attribution. **Context
   engineer owns it.** Chapters 02–05.
2. **Does it change the eval methodology itself?** Judge
   calibration, dataset refresh cadence, online vs. offline eval,
   drift detection, human-rating program. **`ai-eval-engineer`
   (peer, level 30) owns it.** Chapter 07.
3. **Does it make a statistical claim about model / benchmark
   comparison?** Significance of a delta, confidence intervals
   on a win rate, power to detect an effect size.
   **`model-evaluation-engineer` (peer, level 30) owns it.**
   Chapter 07.

The context engineer runs the chapter-02–06 posture; routes the
chapter-07 seams; does not centralise either.

## Summary

- End-task metrics tell you *that* quality moved, not *where in
  the envelope* the move came from. A context engineer needs a
  metric set that resolves per-slot.
- The four context-shaped questions — precision, recall,
  faithfulness, sufficiency — map one-to-one to envelope
  surfaces. Three of them point at the envelope; faithfulness
  points at the model given the envelope.
- The Ragas metric set covers the retrieved-chunks slot well
  and leaves gaps on tool definitions, memory tiers, few-shot
  examples, and ordering. Chapter 05's attribution layer closes
  the gap with structured-trace tags.
- Three altitudes of eval — smoke test, context-shaped metric
  run, long-context pressure test — coexist. Chapters 02 / 03 /
  04 cover the second two; chapter 06 wires them into CI.
- Deep eval engineering (`ai-eval-engineer`) and statistical
  methodology (`model-evaluation-engineer`) are peer handoffs,
  not centralised ownership. Chapter 07 documents both seams.

Chapter 02 picks up the Ragas metric set — the four questions
above in concrete code against a RAG pipeline — and is the first
chapter that produces a number a design review can cite.
