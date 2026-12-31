# lab-02: Pick The Right Pressure Test By Hand

**Estimated effort:** 40 minutes

## Objective

Internalise the chapter-04 "which test to run for which failure
mode" runbook by taking a short set of canned regression
scenarios, picking the right pressure test (or deciding to skip
pressure tests entirely in favour of chapter 02 / 03 / 05) — on
paper — then verifying your pick against a small Python runbook
function. No API keys, no live model. By the end of the lab you
will be able to look at a regression intake and say "that's a
NIAH question" or "that's a RULER VT question" or "that is not
length-shaped at all — return to the metric set" without
re-reading chapter 04, and you will have a reusable
`pressure_test_picker.py` helper you can lift into exercise 02's
`report.md` write-up.

This lab is deliberately narrower than exercise 02. Exercise 02
installs NIAH + RULER end-to-end against a live model and ships
the deliverable-2 report. This lab skips the live benchmark run
and drills only the step the ch-04 runbook is most likely to get
subtly wrong: deciding *whether a pressure test is the right
tool at all* — and, when it is, picking the specific RULER task
whose shape matches the workload (not single-NIAH, which almost
never is).

## Prerequisites

- `04-long-context-pressure-tests.md` read end-to-end,
  especially the "three tests, mapped to failure modes" table,
  the "RULER task family" table, and the "which test to run for
  which failure mode — the runbook" section.
- `01-why-context-eval-needs-its-own-metric-set.md` skimmed —
  enough to remember that pressure tests answer a different
  question than the Ragas metric set.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-108/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the ch-04 runbook's step order (envelope-content-only
  → skip pressure tests; length-shaped change → NIAH first;
  NIAH-pass + multi-hop / aggregation workload → matching
  RULER task; both pass + regression persists → LongBench
  family; all three pass → return to chapter 02 / 03 / 05);
- match a workload shape to the right RULER task (multi-doc
  QA → multi-key / multi-value; agent-with-tool-chain → VT /
  multi-query; summariser → CWE / FWE / aggregation; document
  QA → QA / multi-value); specifically name why single-NIAH
  on its own is almost never the right call when the workload
  needs the model to *combine* retrieved facts;
- recognise the common anti-shape — "the regression coincided
  with a length change but is actually content-shaped" — and
  route it to chapter 05 attribution rather than to a NIAH
  heatmap;
- lift the `pressure_test_picker.py` helper into exercise 02's
  `report.md` "implications" section so each design-review
  entry carries the runbook step that produced it.

## Steps

### 1. Create the lab files

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-108
touch labs/mod-108/lab-02-pressure-test-picker.py
touch labs/mod-108/lab-02-scenarios.md
```

### 2. Read the canned regression scenarios

Write the following table into
`labs/mod-108/lab-02-scenarios.md`. Seven scenarios, each with
the shape of the change and the observed regression. The
runbook's job is to pick the test (or skip).

| # | Workload shape | What changed | Observed regression |
|---:|---|---|---|
| 1 | Multi-doc RAG over policy corpus. | New grounding sentence added to the preamble; retrieval top-k and chunker unchanged. | Faithfulness dropped 0.08; recall / precision flat. |
| 2 | Multi-doc RAG over policy corpus. | Ladder change grew the retrieval block from ~20k to ~96k tokens. | End-task accuracy dropped 6 points on multi-doc QA; Ragas recall only barely moved. |
| 3 | Agent that chains 4–8 tool calls per session; sessions typically carry 40–50 KB of tool state. | Tool-def block grew from 3k tokens to 11k tokens after a new MCP server was added. | Tool-choice accuracy unchanged aggregate, but long-session accuracy (tool chains with 6+ steps) dropped. |
| 4 | Summariser over 300-page policy documents. | Chunker target raised from 32k to 96k; map step feeds longer chunks. | Summaries degraded (ROUGE-L down 4 points) on documents longer than ~150 pages. |
| 5 | Multi-doc RAG over policy corpus. | Chunker changed from fixed-size 200-token to header-split 400-token. Ragas recall up, precision slightly down. | End-task accuracy flat in aggregate; one row shape (multi-sentence acronyms) regressed. |
| 6 | Document-QA workload over a single long PDF (~80k tokens). | Model version bumped (same provider). Context length unchanged. | QA accuracy dropped on questions whose answer appears after the ~50k token mark. |
| 7 | Multi-doc RAG over policy corpus. | Retrieval candidate pool size changed from 100 to 20; top-k unchanged at 5. | Ragas recall dropped 0.11; sufficiency dropped 0.14; no length change. |

Now, *on paper*, for each scenario pick the ch-04 runbook step
that applies and name the specific pressure test (if any) that
would answer the question first. Write your prediction table in
the scenarios file *before* touching code:

| # | Length-shaped? | First probe | Chosen RULER task(s) / LongBench family | Runbook step |
|---:|---|---|---|---|
| 1 |   |   |   |   |
| 2 |   |   |   |   |
| ... |   |   |   |   |

Three patterns to look for before you reach for the picker:

- **Scenario 1 is envelope-content-only.** Preamble change,
  same length. Chapter 04's runbook step 1: skip pressure
  tests. The chapter-02 Ragas sheet (faithfulness moved) and
  chapter-05 attribution are the right tools; a NIAH heatmap
  learns nothing new here.
- **Scenario 2 is length-shaped and multi-hop.** The runbook
  routes to NIAH at the new length first (rule length in / out),
  then — on NIAH-pass — to RULER multi-key / multi-value
  because the workload is multi-doc QA. LongBench HotpotQA is
  the naturalistic calibrator if RULER also passes.
- **Scenario 7 is not length-shaped at all.** Chapter 04 is
  explicit: pressure tests are for *length-shaped* regressions.
  A candidate-pool shrink is a retrieval change; the chapter-02
  recall metric is already pointing at the slot (and
  sufficiency is corroborating the corpus-coverage angle).
  Running NIAH here is a wrong-tool call.

### 3. Implement `pick_pressure_test()`

Type (do not paste) the helpers below into
`labs/mod-108/lab-02-pressure-test-picker.py`. The picker is a
direct encoding of ch-04's runbook + RULER task-family table.

```python
"""Lab 02 — pick the right pressure test by hand.

Pure logic from chapter 04's 'which test to run for which failure
mode' runbook and the RULER task-family table. No API keys, no
live model. For each regression scenario, returns the first
probe to run (NIAH / RULER task / LongBench family) or routes to
'content — return to ch. 02 / 03 / 05' when the regression is
not length-shaped.
"""

from dataclasses import dataclass
from enum import Enum


class WorkloadShape(Enum):
    MULTI_DOC_RAG = "multi_doc_rag"             # ch. 04: multi-key + multi-value + single-NIAH
    AGENT_TOOL_CHAIN = "agent_tool_chain"        # ch. 04: VT + multi-query + single-NIAH
    SUMMARISER = "summariser"                    # ch. 04: CWE/FWE + aggregation + single-NIAH
    DOCUMENT_QA = "document_qa"                  # ch. 04: QA + multi-value + single-NIAH


# Chapter 04's table: per workload shape, the three RULER tasks that
# match the workload shape. single-NIAH is the baseline in each (ch. 04:
# "single-NIAH is almost never the right one on its own").
RULER_BY_WORKLOAD = {
    WorkloadShape.MULTI_DOC_RAG: ["single-NIAH", "multi-key", "multi-value"],
    WorkloadShape.AGENT_TOOL_CHAIN: ["variable-tracking", "multi-query", "single-NIAH"],
    WorkloadShape.SUMMARISER: ["CWE / FWE", "aggregation", "single-NIAH"],
    WorkloadShape.DOCUMENT_QA: ["QA", "multi-value", "single-NIAH"],
}

# Chapter 04's naturalistic calibrator per workload shape.
LONGBENCH_BY_WORKLOAD = {
    WorkloadShape.MULTI_DOC_RAG: "LongBench multi-doc QA (HotpotQA / 2WikiMultihopQA / MuSiQue)",
    WorkloadShape.AGENT_TOOL_CHAIN: "LongBench few-shot (TREC / TriviaQA / SAMSum) if the chain is ICL-like; otherwise no direct match — route to chapter 05",
    WorkloadShape.SUMMARISER: "LongBench summarisation (GovReport / QMSum / MultiNews)",
    WorkloadShape.DOCUMENT_QA: "LongBench single-doc QA (NarrativeQA / Qasper / MultiFieldQA)",
}


@dataclass(frozen=True)
class Scenario:
    workload: WorkloadShape
    length_changed: bool             # did the envelope length move materially?
    multi_hop_or_aggregation: bool   # does the workload need the model to combine facts?
    niah_passed_at_new_length: bool | None = None   # None if NIAH not yet run
    ruler_passed_at_operating_length: bool | None = None


def pick_pressure_test(s: Scenario) -> dict:
    """Walk chapter 04's runbook; return the first probe to run.

    Returns a dict with:
      - `step`: the ch-04 runbook step that fired (1-5).
      - `probe`: the concrete test to run next (or 'content').
      - `rationale`: the one-line reason this is the right step.
    """
    # Step 1 — envelope-content-only change: skip pressure tests.
    if not s.length_changed:
        return {
            "step": 1,
            "probe": "content — return to ch. 02 (Ragas) / ch. 03 (Promptfoo) / ch. 05 (Phoenix attribution)",
            "rationale": "Chapter 04: pressure tests are for length-shaped regressions. A same-length envelope change has its signal in the metric set, not in NIAH / RULER.",
        }

    # Step 2 — length-shaped change: NIAH at the new length first.
    if s.niah_passed_at_new_length is None:
        return {
            "step": 2,
            "probe": "NIAH at the new (post-change) p95 length, position-swept",
            "rationale": "Chapter 04: NIAH rules length *in or out*. A pass means the model can still read at the new length; a fail means the length itself is the regression and the mod-107 ladder must cap below it.",
        }

    if s.niah_passed_at_new_length is False:
        return {
            "step": 2,
            "probe": "NIAH confirmed fail — length itself is the regression; mod-107 ladder / layout must cap below the first failing length",
            "rationale": "Chapter 04: NIAH failing at the operating length is a design-review red flag. The fix is in mod-107, not in further probes.",
        }

    # Step 3 — NIAH passed; if the workload is multi-hop / aggregation /
    # summarisation, run the matching RULER task(s). The baseline single-NIAH
    # alone is almost never the right call.
    if s.ruler_passed_at_operating_length is None and s.multi_hop_or_aggregation:
        tasks = RULER_BY_WORKLOAD[s.workload]
        return {
            "step": 3,
            "probe": f"RULER tasks for this workload shape: {', '.join(tasks)}",
            "rationale": "Chapter 04: NIAH-pass does not entitle multi-hop / aggregation claims. Run the matching RULER task(s) at the operating length and 2x / 0.5x waypoints.",
        }

    if s.ruler_passed_at_operating_length is False:
        return {
            "step": 3,
            "probe": "RULER confirmed fail — task shape has outrun effective length; mod-107 editing required",
            "rationale": "Chapter 04: the task-shape capability has outrun the model's effective length at this length. Fix in mod-107 (ladder, map-reduce, compression, layout), not in further probes.",
        }

    # Step 4 — both pressure synthetics passed; run the naturalistic calibrator.
    return {
        "step": 4,
        "probe": LONGBENCH_BY_WORKLOAD[s.workload],
        "rationale": "Chapter 04: NIAH and RULER both passed but the regression persists on realistic workloads. LongBench is where naturalistic-vs-synthetic gaps surface.",
    }


FIXTURE_SCENARIOS = {
    "01 preamble change (same length)": Scenario(
        workload=WorkloadShape.MULTI_DOC_RAG,
        length_changed=False,
        multi_hop_or_aggregation=True,
    ),
    "02 ladder grew 20k to 96k (multi-doc)": Scenario(
        workload=WorkloadShape.MULTI_DOC_RAG,
        length_changed=True,
        multi_hop_or_aggregation=True,
    ),
    "03 tool-def block 3k to 11k (agent chains)": Scenario(
        workload=WorkloadShape.AGENT_TOOL_CHAIN,
        length_changed=True,
        multi_hop_or_aggregation=True,
    ),
    "04 chunker 32k to 96k (summariser)": Scenario(
        workload=WorkloadShape.SUMMARISER,
        length_changed=True,
        multi_hop_or_aggregation=True,
    ),
    "05 chunker 200 to 400 (same aggregate length)": Scenario(
        workload=WorkloadShape.MULTI_DOC_RAG,
        length_changed=False,          # per-chunk size up, aggregate length roughly the same
        multi_hop_or_aggregation=True,
    ),
    "06 model-version bump, same length": Scenario(
        workload=WorkloadShape.DOCUMENT_QA,
        length_changed=False,           # length unchanged; model changed
        multi_hop_or_aggregation=False,
    ),
    "07 candidate-pool shrink 100 to 20": Scenario(
        workload=WorkloadShape.MULTI_DOC_RAG,
        length_changed=False,
        multi_hop_or_aggregation=True,
    ),
}


if __name__ == "__main__":
    print("pressure-test runbook, per fixture scenario:\n")
    for name, scenario in FIXTURE_SCENARIOS.items():
        result = pick_pressure_test(scenario)
        print(f"  scenario {name}")
        print(f"    runbook step: {result['step']}")
        print(f"    probe:        {result['probe']}")
        print(f"    rationale:    {result['rationale']}\n")
```

### 4. Run it

```bash
python labs/mod-108/lab-02-pressure-test-picker.py
```

Expected output (abridged):

```
pressure-test runbook, per fixture scenario:

  scenario 01 preamble change (same length)
    runbook step: 1
    probe:        content — return to ch. 02 (Ragas) / ch. 03 (Promptfoo) / ch. 05 (Phoenix attribution)
    rationale:    Chapter 04: pressure tests are for length-shaped regressions. ...

  scenario 02 ladder grew 20k to 96k (multi-doc)
    runbook step: 2
    probe:        NIAH at the new (post-change) p95 length, position-swept
    rationale:    Chapter 04: NIAH rules length *in or out*. ...

  scenario 03 tool-def block 3k to 11k (agent chains)
    runbook step: 2
    probe:        NIAH at the new (post-change) p95 length, position-swept
    rationale:    ...
...
```

Compare these against your step-2 prediction. Three points
worth saying out loud:

- **Scenario 1 and scenario 5 both return "content".** One is
  a preamble change with unchanged aggregate length; the other
  is a chunker swap whose aggregate length is roughly
  unchanged even though per-chunk size moved. Chapter 04 is
  explicit: pressure tests probe length; if length did not
  move materially, the signal is in the metric set, not in a
  heatmap. Running NIAH here would answer a question nobody
  asked.
- **Scenario 2 and scenario 3 both stop at step 2 — NIAH
  first.** Length moved; the next question is "can the model
  still read at the new length". The runbook forbids
  shortcuts past NIAH on length-shaped changes; it is the
  cheapest probe and it rules length in or out before any
  RULER / LongBench spend.
- **Scenario 7 is the quiet one.** The regression looks
  length-adjacent (retrieval knob changed), but no length
  actually moved — the candidate-pool shrink changes what is
  retrieved, not how long the envelope is. The runbook routes
  to content. Chapter 04 names this trap: "Most 'long-context'
  regressions turn out to be content regressions that happen
  to coincide with a length change." Scenario 7 is the
  simplest version of that trap.

### 5. Break it — pretend NIAH does not need to be run when length changed

Edit `pick_pressure_test(...)` to skip from `step 1` straight to
`step 3` when `length_changed and multi_hop_or_aggregation`
(effectively "jump to RULER without running NIAH first"):

```python
    if s.length_changed and s.multi_hop_or_aggregation:
        tasks = RULER_BY_WORKLOAD[s.workload]
        return {"step": 3, "probe": f"RULER tasks: {tasks}", ...}
```

Re-run. Scenario 2 now jumps to "RULER multi-key / multi-value /
single-NIAH" without the NIAH step. This is the ch-04 anti-shape:
if NIAH fails at the new length, the model cannot *read* there,
and no amount of RULER or LongBench spend answers the question
of whether the length itself is the regression. NIAH is cheap
(≈100 calls) and rules out the biggest branch before expensive
RULER / LongBench runs; shortcut it and you burn RULER budget to
learn something NIAH would have told you for free. Revert before
continuing.

### 6. Break it — pick single-NIAH as the only RULER task for a multi-doc workload

Change `RULER_BY_WORKLOAD[WorkloadShape.MULTI_DOC_RAG]` to
`["single-NIAH"]`. Re-run. Scenario 2's step-3 probe now reads:

```
    probe:        RULER tasks for this workload shape: single-NIAH
```

The runbook is still formally correct — it suggests running a
RULER task — but the chosen task does not match the workload
shape. Chapter 04 is explicit: "Task shape dominates length
alone. The same model that aces single-NIAH at 128k can
collapse on multi-key at 32k." A multi-doc QA workload whose
pressure test is single-NIAH only is reproducing exactly the
quiz-question-3 trap from mod-107 ("the model scored 92% on
single-needle NIAH at 128k"). Restore the three-task table
before continuing.

### 7. Prepare the exercise-02 fixture

Copy `Scenario`, `WorkloadShape`, `RULER_BY_WORKLOAD`,
`LONGBENCH_BY_WORKLOAD`, and `pick_pressure_test()` into a fresh
file `labs/mod-108/pressure_test_picker.py`. When you start
exercise 02, use `pick_pressure_test()` in `report.md`'s
"implications" section — for each mod-107 primitive (ladder,
map-reduce, compression, layout) write the runbook step that
produced the pressure-test choice alongside the probe. Also
commit a tiny `tests/test_pressure_test_picker.py` that asserts:

- envelope-content-only scenarios (`length_changed=False`)
  return step 1 regardless of workload shape;
- length-shaped scenarios with no NIAH result yet return
  step 2;
- length-shaped scenarios with NIAH-pass on a multi-hop
  workload return step 3 with a RULER task list;
- the RULER task list for `WorkloadShape.MULTI_DOC_RAG` always
  includes both `"multi-key"` and `"multi-value"` (chapter 04's
  multi-doc QA mapping);
- the RULER task list for `WorkloadShape.AGENT_TOOL_CHAIN`
  includes `"variable-tracking"` (chapter 04's agent mapping);
- after both NIAH-pass and RULER-pass, step 4 returns the
  `LongBench` family matching the workload shape.

You now have a deterministic, API-free regression test that
protects the chapter-04 runbook from silent drift.

### 8. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate running exercise 02 picks single-NIAH as the only
   probe because "the sweep is cheap and we need a baseline".
   Using scenario 2 of this lab and the chapter-04 RULER
   section, name the two specific question shapes single-NIAH
   does *not* answer for a multi-doc RAG workload — and name
   the two RULER tasks that do.
2. Your exercise-02 report must choose a length to run NIAH /
   RULER at. The team proposes "the model's advertised maximum,
   so the result is reusable across projects". Using
   chapter 04's "length means your workload's p95, not the
   advertised max" rule, name the specific failure mode this
   proposal reproduces — and the concrete derivation the report
   should carry instead.
3. Your platform peer argues "pressure tests are pointless once
   we have Ragas + Promptfoo: if the Ragas sheet is clean, the
   model is reading fine." Answer them in one sentence citing
   scenario 3 and the chapter-01 reading of pressure tests as
   a different altitude — specifically, "can the model read
   this context at all" vs. "is the context any good".

Commit the script, the scenarios file, and the scratch doc.

## Expected final state

- `labs/mod-108/lab-02-pressure-test-picker.py` exists, runs,
  and prints the seven-scenario runbook classification.
  Step-5 and step-6 breakages were tried, observed, and
  reverted.
- `labs/mod-108/pressure_test_picker.py` exists (the helpers
  lifted out) and is ready to be imported by exercise 02's
  `report.md` write-up.
- `labs/mod-108/lab-02-scenarios.md` has your step-2
  prediction table, your actual run observations, and the
  three-answer checkpoint from step 8.
