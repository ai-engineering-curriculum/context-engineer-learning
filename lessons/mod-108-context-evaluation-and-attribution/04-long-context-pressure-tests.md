# Long-Context Pressure Tests — NIAH, RULER, LongBench

## Motivation

Chapters 02 and 03 measured *whether the context is any good*.
This chapter measures *whether the context gets read at all* at
your workload's length. The two questions are not the same.
A system can have perfect retrieval, perfect faithfulness
instructions, and a Ragas sheet that looks clean, and still
degrade catastrophically when the envelope grows past the
model's effective-length frontier — because somewhere between
retrieval success and response the model stopped reading the
middle of the window.

Mod-107 named the empirical floor (Lost-in-the-Middle, RULER's
effective-length probe, LongBench's naturalistic long-context
tasks). Mod-108 is where those benchmarks become **pressure
tests** a context engineer runs on their own stack, not
headline numbers quoted from the papers. The chapter is
organised around *which test answers which failure mode*, so a
regression investigation can pick the right probe the first
time.

Three tests this chapter installs:

- **Kamradt's Needle-In-A-Haystack (NIAH).** Vanilla
  position-swept single-needle retrieval across a filler of
  controlled length. The simplest probe; a prerequisite to
  trust the richer two.
- **Hsieh et al.'s RULER.** The thirteen synthetic tasks
  (needle variants + multi-hop + aggregation) that measure
  *effective context length* as a function of task shape, not
  length alone.
- **Bai et al.'s LongBench.** A naturalistic long-context
  benchmark across QA / summarisation / few-shot / retrieval /
  code at 6–20 k tokens — the altitude most production
  workloads actually operate at.

Chapter 05 then takes the pressure-test findings and attributes
specific failures to specific envelope items — "which chunk at
which position caused the NIAH fail at 64 k."

## The three tests, mapped to failure modes

Before the mechanics, the decision table. When a context
regression is suspected to be *length*-related, this is the
table a context engineer scans first:

| Suspected failure mode | Pressure test to run | Why this test, not the others |
|---|---|---|
| "Retrieval returns the right chunk but the model does not cite it at long context." | **NIAH** at the workload's p95 length, swept over positions. | Isolates position × length from retrieval + reasoning. If NIAH holds, the regression is not raw read-at-position. |
| "Multi-hop answers degrade when the context grows, even though single-hop is fine." | **RULER — variable tracking (VT), multi-key, multi-value.** | Multi-hop needs the model to combine two or more facts across the window. VT and multi-key are the shape. |
| "The model answers but with a worse summary / worse synthesis at long context." | **RULER — common / frequent-word extraction, aggregation**, plus **LongBench summarisation** subset. | Aggregation and summarisation are different tasks from retrieval; they fail at different lengths. |
| "Retrieval + ladder shipped a 40-document window; accuracy on realistic multi-doc QA tanks." | **LongBench multi-doc QA** (HotpotQA, 2WikiMultihopQA, MuSiQue). | Naturalistic multi-doc; closest to production RAG shape. |
| "Tool-choice accuracy drops as tool-definition block grows." | **Custom NIAH-shaped tool-choice probe** (chapter concept, see Pattern 3). | Standard NIAH doesn't cover tools; you build a probe shaped like the tool-choice question. |
| "Few-shot ICL curve asymptotes at a modest `K`, then regresses." | **LongBench few-shot** (TREC / TriviaQA / SAMSum) at increasing `K`. | The naturalistic few-shot subset is the right altitude for the many-shot ICL discussion from mod-107 ch. 06. |

Three readings of the table:

1. **No single probe covers every failure mode.** A NIAH-passing
   model can still fail RULER VT. A RULER-passing model can
   still fail LongBench QA because LongBench's inputs are
   naturalistic, not synthetic.
2. **Task shape dominates length alone.** The same model that
   aces single-NIAH at 128 k can collapse on multi-key at 32 k.
   The chapter-01 empirical frame is: pick the probe whose
   task shape matches the workload, not the probe that gets
   the longest.
3. **"Length" means your workload's p95, not the advertised
   max.** The probe you run at 200 k when your workload is
   actually 16 k teaches you very little.

## Kamradt's Needle-In-A-Haystack — the baseline probe

Greg Kamradt's NIAH protocol, shipped as a reproducible GitHub
project, is the first probe a context engineer installs on their
stack. The protocol is intentionally simple so the signal is
clean:

1. Pick a **context length `L`** (your workload's p95, or a sweep
   waypoint: 4 k / 16 k / 64 k / 128 k / ...).
2. Pick a **filler text** long enough to fill `L` minus the
   needle + question overhead. Public-domain prose works.
3. Insert a **needle** — a single fixed-format fact the model
   could not know from pre-training — at position `p` within
   the filler.
4. Ask a **direct retrieval question** whose only answer is the
   needle.
5. Score **exact-span match** on the response — deterministic,
   no LLM-as-judge for this probe.
6. Vary **`p` across positions (0 %, 10 %, …, 100 %) and `L`
   across lengths**; repeat `N` trials per cell with rotated
   filler to control for memorisation of the passage.

The output is the two-dimensional heatmap:

```
   length ▲
    192k │  ███░░░░░░░░███
    128k │  ████████░░░███
     64k │  ████████████░░
     32k │  ███████████████
      8k │  ███████████████
          └────────────────────▶ needle position (0% → 100%)
            top                                  bottom
```

█ = passed, ░ = failed. Two features of this heatmap matter:

- **The "sag" in the middle rows is the chapter-01 dead zone.**
  At longer lengths, the middle positions start failing. The
  shape of the sag tells you whether the dead zone is a cliff
  or a slope.
- **The shortest length at which the sag appears is your
  design-pressure number.** Above that length, mod-107 ch. 02
  ladder shape and mod-107 ch. 05 provider-layout rules are
  not optional.

**Pass criterion:** the NIAH heatmap on your target model at
your workload's p95 length should be solid green at that length
for *all positions* you can place content at. The first cell
that turns red is a design-review red flag.

**Limits of NIAH:** it only probes single-needle retrieval. A
NIAH-passing model is *not* guaranteed to multi-hop at the same
length. This is why NIAH is a baseline, not a verdict. The
RULER section below is where "the model can multi-hop too"
gets measured.

A short worked reading. A team ships a 32k-context ladder. NIAH
on their chosen model passes solidly at 32k across all
positions — ladder is a safe length choice *for single-fact
retrieval*. The same team is building a multi-doc QA feature;
the NIAH result does not entitle them to assume multi-doc QA
works at 32k. They still need the RULER multi-key and VT probes.

## Hsieh et al.'s RULER — effective context length by task shape

RULER's framing from mod-107 ch. 01: *fix the context length,
vary the task shape across thirteen synthetic probes, measure
the length at which the model still passes*. The output is
**effective context length per task family**:

| RULER task family | What it probes | What a context engineer reads it for |
|---|---|---|
| Single-NIAH | Vanilla needle-in-haystack. | Baseline against your local NIAH. |
| Multi-key NIAH | Several unrelated needles, retrieve one. | Can the model ignore distractors at length? |
| Multi-value NIAH | One key, multiple values, retrieve all. | Can the model enumerate at length? |
| Multi-query NIAH | Multiple queries against the same document. | Can the model track question state over multiple asks? |
| Variable tracking (VT) | Chain of variable assignments. | Can the model multi-hop at length? |
| Common / frequent-word extraction (CWE / FWE) | Count or rank word frequencies. | Can the model aggregate over the full context? |
| Aggregation | Sum / count over distributed values. | Can the model aggregate numerically? |
| Question answering (QA) | Natural QA over a long document. | Reading-comprehension floor. |

Install sequence for a context engineer:

1. **Clone the NVIDIA RULER repo** and pin the commit SHA.
2. **Pick three tasks whose shape matches your workload.** For a
   RAG multi-doc QA system: single-NIAH, multi-key, multi-value.
   For an agent system that chains tool calls over long state:
   VT and multi-query. For a data-aggregation summariser:
   CWE / aggregation.
3. **Run at your workload's p95 length, at 2× that length, and
   at 0.5× that length.** The three-length sweep tells you
   whether the model is on a cliff or a slope at your operating
   point.
4. **Score with the repo's scripts.** RULER ships its own
   scorers (exact-match where applicable, structured scoring
   elsewhere); do not re-invent them.
5. **Record effective length *per task*.** Effective length is
   the longest length the model still passes threshold at.
   Report it per task, not as a single number.

The deliverable from this step is an **effective-length table**
alongside your NIAH heatmap:

```
RULER task          target length   pass?   effective length (measured)
-----------------------------------------------------------------
single-NIAH         64k             ✓       ≥ 128k
multi-key           64k             ✓       ≥ 64k, fails at 128k
multi-value         64k             ✗       32k (last passing)
variable tracking   64k             ✗       16k (last passing)
```

Three readings of the table:

1. **The effective length is the minimum across the tasks that
   match your workload.** If your workload needs both
   multi-value and VT, your effective length is 16 k, not 32 k.
2. **The gap between advertised and effective is your mod-107
   ladder's job.** Every token past effective length is a token
   the ladder should prune, compress, or move out of the dead
   zone.
3. **The numbers drift with every model release.** Capture
   date, model id, RULER repo SHA, judge (if any), decoding
   params — all in the result metadata.

**Limits of RULER:** synthetic probes. A model that passes
RULER VT at 64 k may still fail on naturalistic multi-hop QA at
the same length because natural text is noisier than RULER's
controlled filler. LongBench, next, closes that gap.

## Bai et al.'s LongBench — the naturalistic probe

LongBench's framing: evaluate long-context on *naturalistic*
tasks drawn from real corpora, at lengths (6–20 k average)
representative of production workloads rather than the 128 k–1 M
RULER frontier. The task families mod-108 actually uses:

| LongBench task | Shape | When to run |
|---|---|---|
| Single-doc QA (NarrativeQA, Qasper, MultiFieldQA) | QA over one long doc. | Baseline for "answer over one document" workloads (customer-support knowledge base, long PDF). |
| Multi-doc QA (HotpotQA, 2WikiMultihopQA, MuSiQue) | QA over multiple retrieved docs. | Closest naturalistic match to a RAG workload. |
| Summarisation (GovReport, QMSum, MultiNews) | Summarise long inputs. | Baseline for mod-107 ch. 02's ladder quality probe. |
| Few-shot ICL (TREC, TriviaQA, SAMSum) | Classify / answer / summarise under few-shot. | Baseline for mod-107 ch. 06's many-shot ICL curve. |
| Synthetic retrieval (PassageRetrieval, PassageCount) | Positional retrieval over naturalistic passages. | Positional-bias check at naturalistic altitude. |
| Code (LCC, RepoBench-P) | Long-context code tasks. | For long-code / cross-file workloads. |

Install sequence:

1. **Clone the THUDM/LongBench repo and pin.** LongBench and
   LongBench-v2 are different benchmarks; pick deliberately.
   LongBench-v2 (Bai et al. 2024) has harder tasks and longer
   inputs; use it when your workload is at the longer end.
2. **Run only the task families that match your workload
   shape.** The full benchmark is expensive; a context engineer
   typically runs 2–3 task families, not the full set.
3. **Use the repo's scoring scripts.** Each task has its own
   metric (F1 for QA, ROUGE for summarisation, accuracy for
   classification). The repo wraps them.
4. **Record scores against your two baselines:** (a) the task's
   published score for the model you are using and (b) your
   own prior run, if any.

Three readings of a LongBench result:

1. **If your score is within noise of the published number**,
   the model + envelope combination is behaving as the
   benchmark expects. Your mod-107 edits have not degraded the
   naturalistic performance.
2. **If your score is well below the published number**, your
   envelope is *underfitting the model's capability* — the
   mod-107 ladder or the mod-103 retrieval is dropping signal
   the benchmark provides naturally.
3. **If your score is above the published number**, your
   envelope is better than the vanilla long-context baseline
   — the mod-102 / mod-103 engineering is adding value. Document
   the delta.

**Limits of LongBench:** the benchmark is fixed. Workload-
specific adversarial cases will not appear in LongBench; the
Ragas eval set (ch. 02 / 03) is where you carry those. LongBench
is the *calibration* run; the Ragas set is the workload-specific
run.

## Which test to run for which failure mode — the runbook

A condensed runbook for a context engineer on-call for a
long-context regression:

1. **If end-task accuracy dropped on a change that affected only
   the preamble + retrieval,** skip the pressure tests. The
   chapter-02 metrics and chapter-05 attribution will localise
   it faster. Pressure tests are for *length-shaped*
   regressions.
2. **If end-task accuracy dropped after a length-shaped change
   (longer window, bigger ladder, more few-shot, bigger
   tool-def block),** start with **NIAH at the new length**.
   Pass → the model can still read; the regression is
   envelope-content, not length. Fail → the length itself is
   the problem.
3. **If NIAH passed but the workload is multi-hop / aggregation
   / summarisation,** run the matching **RULER** task(s). Pass
   at the operating length → the regression is not raw task-
   shape capability either; chapter-05 attribution is next.
   Fail → the task shape has outrun the model's effective
   length; mod-107 editing is required.
4. **If both NIAH and RULER passed but the regression persists
   on realistic workloads,** run the matching **LongBench**
   task family. This is where naturalistic-vs-synthetic gaps
   surface.
5. **If all three passed and the regression persists,** the
   failure is *not* length-shaped. Return to chapter 02 / 03 /
   05 and look at the envelope content, not the envelope
   length.

Step 5 is the most common step in practice. Most "it's broken
at long context" regressions are actually content regressions
that happen to co-occur with a length change. The pressure
tests exist in part to **rule out length as the cause.**

## A short worked-example reading

A design review ships a 128 k ladder (mod-107 ch. 02); end-task
accuracy on a multi-doc QA eval drops by 6 points. The on-call
runbook:

1. NIAH at 128 k → passes. Model can read at that length.
2. RULER multi-key and multi-value at 128 k → multi-key passes,
   multi-value fails (effective length ~32k on this model).
3. LongBench HotpotQA on the same model → score is below the
   published number by 4 points even at 10 k length.

Reading: **two distinct failures coexist.** The multi-value
RULER fail at 128 k is a length-shaped failure — the ladder
must cap the multi-value-shaped span below 32 k or re-rank it
out of the dead zone. The LongBench HotpotQA under-score is
*not* length-shaped — the retrieval + envelope is dropping
signal independent of length, and ch. 03 Promptfoo + ch. 05
attribution are the next investigation steps. Both findings go
into the design-review report; neither alone would have
localised the regression.

## What this chapter is *not* teaching

- **Not writing new benchmarks.** NIAH, RULER, LongBench are
  installed and run, not re-implemented. Writing a new
  benchmark is `model-evaluation-engineer`'s altitude.
- **Not fixing long-context architecture.** When a probe
  fails, the fix is mod-107 (ladder, map-reduce, compression,
  layout, ICL), not YaRN or ring attention. Architecture fixes
  are the ML-engineering tracks.
- **Not online pressure testing.** Pressure tests are offline
  probes against a model + envelope combination. Online
  long-context quality (does production session-length
  accuracy degrade?) is the observability slice (mod-111) plus
  the `ai-eval-engineer` online-eval seam (chapter 07).
- **Not a comprehensive long-context evaluation methodology.**
  There is a wide and growing literature of long-context
  benchmarks (ZeroSCROLLS, L-Eval, InfiniteBench, Loong, etc.).
  Mod-108 picks three: one simple (NIAH), one diagnostic
  (RULER), one naturalistic (LongBench). An eval-engineering
  program may carry more; `ai-eval-engineer` owns that breadth.

## Summary

- Pressure tests answer a different question than the ch. 02
  metric set: *can the model read this context at all, at this
  length, on this task shape?* Pass criteria are per-test.
- **NIAH** is the baseline position-sweep probe. Must pass at
  your workload's p95 length before any long-context ladder
  claim.
- **RULER** measures effective context length *per task shape*
  across thirteen synthetic probes. Report per-task, not as a
  single number; run the 2–3 tasks whose shape matches your
  workload.
- **LongBench** adds a naturalistic probe at 6–20 k, the length
  most production workloads operate at. Use it to calibrate
  against published numbers.
- The runbook rules length *in or out* of a regression; most
  "long-context" regressions turn out to be content
  regressions that happen to coincide with a length change.
- Capture model id, context length, repo SHA, judge model (if
  used), decoding params, date — every probe result needs the
  metadata to be comparable in a month.

Chapter 05 picks up the attribution layer: when a probe or a
metric points at *some* failure, which specific retrieved
chunk, memory entry, tool definition, or few-shot example was
responsible — and the Phoenix trace-tag scheme that makes that
question answerable.
