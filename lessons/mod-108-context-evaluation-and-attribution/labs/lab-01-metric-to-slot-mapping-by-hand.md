# lab-01: Metric-To-Slot Mapping By Hand

**Estimated effort:** 40 minutes

## Objective

Internalise the chapter-01 four-metric → envelope-slot mapping
by taking a short set of canned regression stories (ch-01's
three worked stories plus a handful more), classifying each
one into the metric that catches it and the mod-slot that owns
the fix — on paper — then verifying your predictions against a
small Python classifier. No API keys, no live model. By the
end of the lab you will be able to look at a Ragas sheet and
say "that's a retrieval problem" or "that's a preamble
problem" or "no Ragas metric caught this; it's an attribution
question" without re-reading chapter 01, and you will have a
reusable `metric_to_slot.py` helper you can lift into the
exercise-01 and exercise-03 aggregate reports.

This lab is deliberately narrower than exercise 01. Exercise 01
runs the full Ragas sheet against a live workload and produces
the deliverable-1 artefact. This lab skips the live run and
drills only the step exercise 01's "per-metric reading" section
is most likely to get subtly wrong: naming which envelope slot a
bad score points at — and recognising the ch-01 "story C" shape
where the Ragas set has a gap and the attribution layer (ch. 05)
is the right next step.

## Prerequisites

- `01-why-context-eval-needs-its-own-metric-set.md` read
  end-to-end, especially the "four context-shaped questions"
  table and the three worked stories (A — chunk-format change;
  B — ladder prune; C — tool-definition shortening).
- `02-ragas-and-the-context-shaped-metric-set.md` read, at
  least the "four metrics, one at a time" subsections —
  specifically the "bad score points at" lists.
- `05-phoenix-and-trace-tag-attribution.md` skimmed — enough
  to recognise that the ch-01 metric set has gaps on
  tool-def / memory / ordering and that attribution is the
  bridge.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-108/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the chapter-01 four-metric → envelope-slot mapping
  (precision → retrieval + rerank + chunker; recall →
  retrieval + chunker + ladder prune; faithfulness → preamble
  + ordering; sufficiency → corpus + top-k + memory);
- point at a "which metrics moved / which did not" signature
  and name the slot that owns the fix, citing the chapter-02
  "bad score points at" list for that metric;
- recognise a ch-01 "story C" shape — where no Ragas metric
  catches the regression because the envelope slot is a
  tool-def / memory / ordering surface the metric set does not
  cover cleanly — and route it to chapter 05's attribution
  layer instead of guessing at retrieval;
- lift the `metric_to_slot.py` classifier into exercise 01's
  `aggregate.md` "per-metric reading" write-up and exercise
  03's `sweep_report.md` "row-level movers" write-up.

## Steps

### 1. Create the lab files

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-108
touch labs/mod-108/lab-01-metric-to-slot.py
touch labs/mod-108/lab-01-stories.md
```

### 2. Read the canned regression stories

Write the following table into
`labs/mod-108/lab-01-stories.md`. Six short stories: the three
from chapter 01 plus three variations. Each story names what
changed and what the Ragas sheet shows between the baseline
run and the candidate run.

| # | What changed in the envelope | Precision Δ | Recall Δ | Faithfulness Δ | Sufficiency Δ |
|---:|---|---:|---:|---:|---:|
| 1 | Chunks reformatted from `## Title\n\nbody` to JSON `{"title":..., "body":...}`. | 0.00 | 0.00 | **−0.09** | 0.00 |
| 2 | Mod-107 cold-tier ladder rewrite installed; "original constraint" questions regressed. | **+0.05** | **−0.12** | 0.00 | −0.01 |
| 3 | Tool `list_files` description shortened from three paragraphs to one sentence; a subset of agent runs call the wrong tool. | 0.00 | 0.00 | 0.00 | 0.00 |
| 4 | Retrieval top-k raised from 5 to 15 to "get more context in"; aggregate accuracy flat, latency up. | **−0.14** | +0.02 | −0.02 | +0.01 |
| 5 | Retrieval unchanged, but the grounding sentence in the system preamble ("Answer only from the provided documents; cite the source id.") was accidentally dropped in a refactor. | 0.00 | 0.00 | **−0.11** | 0.00 |
| 6 | Corpus not updated to include a new policy document users are asking about; new question shape is "what's the new on-call rotation policy?" | 0.00 | **−0.08** | 0.00 | **−0.19** |

Now, *on paper*, for each story predict the envelope slot that
owns the fix — and name the Ragas metric that would most likely
lead the investigation to it. For story 3, note the specific
reason no Ragas metric caught the regression and what the
chapter-01 recommendation is instead. Write your prediction
table in the stories file *before* touching code:

| # | Signature (which metrics moved) | Slot(s) owning the fix | Lead metric (or "attribution") |
|---:|---|---|---|
| 1 |   |   |   |
| 2 |   |   |   |
| 3 |   |   |   |
| 4 |   |   |   |
| 5 |   |   |   |
| 6 |   |   |   |

Three patterns to look for before you reach for the classifier:

- **Story 1 is faithfulness-only.** Chapter 01: "Faithfulness
  is about the model; the other three are about the
  envelope." When only faithfulness moves, the regression is
  in the model's response to the envelope — chunk format
  (mod-103) or preamble grounding (mod-102), not retrieval.
  Story 5 has the same signature from a different cause
  (preamble drop) — both land on faithfulness as the lead.
- **Story 2 is recall down, precision up.** Chapter 02's
  "bad score points at" list for recall includes "the
  ladder's cold-tier rewrite collapsed the supporting detail"
  verbatim. Precision going up is consistent with a tighter
  slice; recall going down names what the ladder dropped.
- **Story 3 has four zero deltas.** This is chapter 01's
  "story C" — tool-def shortening — and the chapter names it
  as the case where no Ragas metric points at the regression,
  which is why the ch. 05 attribution layer exists. The
  lead here is *not* a Ragas metric; it is the Phoenix
  attribution query Q3 ("which tool version").

### 3. Implement `classify_regression()`

Type (do not paste) the helpers below into
`labs/mod-108/lab-01-metric-to-slot.py`. The classifier is a
direct encoding of the chapter-01 table + the chapter-02
"bad score points at" lists.

```python
"""Lab 01 — metric-to-slot mapping by hand.

Pure logic from chapter 01's four-metric → envelope-slot mapping
and chapter 02's per-metric 'bad score points at' lists. No API
keys, no live model. Classifies a short fixture of regression
stories by their Ragas delta signature and returns the mod-slot
most likely to own the fix (or 'attribution' when no Ragas
metric points at it, per chapter 01's 'metric set has gaps'
subsection).
"""

from dataclasses import dataclass


# Chapter-06 reference 2x stdev band (per-metric). Anything inside
# the band is indistinguishable from judge noise. Tune for your
# own workload with a measured noise-floor run (lab-03).
NOISE_BAND = {
    "precision":    0.028,
    "recall":       0.042,
    "faithfulness": 0.036,
    "sufficiency":  0.030,
}


@dataclass(frozen=True)
class RagasDelta:
    """One row of a baseline-vs-candidate Ragas comparison.

    Each field is the candidate mean minus the baseline mean for
    that metric, on the same dataset + judge + pins (chapter 03's
    one-axis rule).
    """
    precision:    float
    recall:       float
    faithfulness: float
    sufficiency:  float


def _moved(value: float, band: float) -> int:
    """Classify a delta as -1 (down), 0 (inside noise), or +1 (up)."""
    if value <= -band:
        return -1
    if value >= band:
        return +1
    return 0


def classify_regression(delta: RagasDelta) -> dict:
    """Map a Ragas delta signature to the mod-slot owning the fix.

    Returns a dict with:
      - `signature`: which metrics moved (and in which direction).
      - `lead_metric`: the Ragas metric to open first, or
         'attribution' when no metric moved outside the noise band.
      - `slot`: the chapter-01 / chapter-02 slot(s) that own the
         fix.
      - `rationale`: the chapter-02 'bad score points at' line
         that applies.
    """
    p = _moved(delta.precision,    NOISE_BAND["precision"])
    r = _moved(delta.recall,       NOISE_BAND["recall"])
    f = _moved(delta.faithfulness, NOISE_BAND["faithfulness"])
    s = _moved(delta.sufficiency,  NOISE_BAND["sufficiency"])

    signature = {"precision": p, "recall": r, "faithfulness": f, "sufficiency": s}

    # Chapter-01 story A / preamble-drop case: only faithfulness moves.
    if f == -1 and p == 0 and r == 0 and s == 0:
        return {
            "signature": signature,
            "lead_metric": "faithfulness",
            "slot": "preamble (mod-102) or chunk-format (mod-103) or ordering (mod-107 ch. 01)",
            "rationale": "Faithfulness is about the model given the envelope; the three envelope-shaped metrics are unchanged.",
        }

    # Chapter-01 story B: recall down, precision up or flat.
    if r == -1 and p in (0, +1) and f == 0:
        return {
            "signature": signature,
            "lead_metric": "recall",
            "slot": "retrieval (mod-103) or ladder keep/drop policy (mod-107 ch. 02)",
            "rationale": "The ladder's cold-tier rewrite collapsed the supporting detail, or retrieval top-k cut the gold chunk.",
        }

    # Chapter-02 precision-down case: top-k too generous, re-rank miscalibrated.
    if p == -1 and r in (0, +1):
        return {
            "signature": signature,
            "lead_metric": "precision",
            "slot": "retrieval top-k + re-rank (mod-103) or ladder keep-policy (mod-107 ch. 02)",
            "rationale": "Noise chunks are in the window; re-rank missing or keep-policy too lenient.",
        }

    # Chapter-02 sufficiency-down (often paired with recall): corpus coverage.
    if s == -1:
        return {
            "signature": signature,
            "lead_metric": "sufficiency",
            "slot": "corpus coverage (mod-103 ingest) or memory layer (mod-104)",
            "rationale": "The retrieved contexts do not carry enough signal in aggregate; the answer may not be in the corpus at all.",
        }

    # Chapter-01 story C: no Ragas metric moved. The metric set has a gap on
    # tool-def / memory / ordering / cache slots — attribution is the bridge.
    if p == 0 and r == 0 and f == 0 and s == 0:
        return {
            "signature": signature,
            "lead_metric": "attribution",
            "slot": "tool_def (mod-105) / memory (mod-104) / ordering (mod-107) / cache (mod-106) — Ragas has gaps here",
            "rationale": "Chapter 01's story C: no Ragas number points at this. Open Phoenix with the chapter-05 attribution query matching the suspected slot (Q1 chunk, Q2 ordering, Q3 tool version).",
        }

    # Residual: two or more metrics moved in a way the simple rules do not
    # cover. Report the signature; route to a human read of the per-row CSV.
    return {
        "signature": signature,
        "lead_metric": "multi-metric",
        "slot": "multiple — read per-row CSV before naming a slot",
        "rationale": "More than one envelope-shaped metric moved outside the noise band; the slot is not uniquely attributable from the aggregate.",
    }


FIXTURE_STORIES = {
    "01 chunk-format JSON":         RagasDelta(precision=0.00, recall=0.00,  faithfulness=-0.09, sufficiency=0.00),
    "02 cold-tier ladder rewrite":  RagasDelta(precision=+0.05, recall=-0.12, faithfulness=0.00,  sufficiency=-0.01),
    "03 tool-def shortening":       RagasDelta(precision=0.00, recall=0.00,  faithfulness=0.00,  sufficiency=0.00),
    "04 top-k raised 5 to 15":      RagasDelta(precision=-0.14, recall=+0.02, faithfulness=-0.02, sufficiency=+0.01),
    "05 preamble grounding drop":   RagasDelta(precision=0.00, recall=0.00,  faithfulness=-0.11, sufficiency=0.00),
    "06 corpus missing policy":     RagasDelta(precision=0.00, recall=-0.08, faithfulness=0.00,  sufficiency=-0.19),
}


if __name__ == "__main__":
    print("metric-to-slot classification, per fixture story:\n")
    for name, delta in FIXTURE_STORIES.items():
        result = classify_regression(delta)
        print(f"  story {name}")
        print(f"    signature:   {result['signature']}")
        print(f"    lead metric: {result['lead_metric']}")
        print(f"    slot(s):     {result['slot']}")
        print(f"    rationale:   {result['rationale']}\n")
```

### 4. Run it

```bash
python labs/mod-108/lab-01-metric-to-slot.py
```

Expected output (abridged):

```
metric-to-slot classification, per fixture story:

  story 01 chunk-format JSON
    signature:   {'precision': 0, 'recall': 0, 'faithfulness': -1, 'sufficiency': 0}
    lead metric: faithfulness
    slot(s):     preamble (mod-102) or chunk-format (mod-103) or ordering (mod-107 ch. 01)
    rationale:   Faithfulness is about the model given the envelope; the three envelope-shaped metrics are unchanged.

  story 02 cold-tier ladder rewrite
    signature:   {'precision': +1, 'recall': -1, 'faithfulness': 0, 'sufficiency': 0}
    lead metric: recall
    slot(s):     retrieval (mod-103) or ladder keep/drop policy (mod-107 ch. 02)
    rationale:   The ladder's cold-tier rewrite collapsed the supporting detail, or retrieval top-k cut the gold chunk.

  story 03 tool-def shortening
    signature:   {'precision': 0, 'recall': 0, 'faithfulness': 0, 'sufficiency': 0}
    lead metric: attribution
    slot(s):     tool_def (mod-105) / memory (mod-104) / ordering (mod-107) / cache (mod-106) — Ragas has gaps here
    rationale:   Chapter 01's story C: no Ragas number points at this. Open Phoenix with the chapter-05 attribution query matching the suspected slot (Q1 chunk, Q2 ordering, Q3 tool version).
...
```

Compare these against your step-2 prediction. Three points
worth saying out loud:

- **Story 1 (chunk-format) and story 5 (preamble grounding drop)
  share a signature** — faithfulness-only moved — but the fix
  lives in different slots (chunk format in mod-103 vs. preamble
  in mod-102). The Ragas metric set does not disambiguate; the
  chapter-05 attribution query Q2 (lost-in-the-middle, grouped
  by `context.item.*.slot`) or a `git diff` on the envelope
  templates does. The metric *leads the investigation*; the
  attribution layer *resolves the slot*.
- **Story 3 (tool-def shortening) returns `attribution`,
  not a Ragas metric.** This is chapter 01's "metric set has
  gaps" subsection working as designed: the Ragas numbers
  cover the retrieved-chunks slot well and leave gaps on
  tool_def / memory / ordering / cache. Tool-choice accuracy
  conditioned on tool-definition version is the attribution
  query, not a Ragas delta.
- **Story 6 (corpus missing policy)** shows the recall /
  sufficiency pairing. Recall is "did the needed facts make
  it in"; sufficiency is "was the context enough in aggregate".
  Both move when the corpus itself is missing content —
  recall partially (some rows had partial coverage),
  sufficiency more strongly (aggregate signal is absent).
  Chapter 02: sufficiency's bad-score list names "corpus
  itself does not contain the answer" first.

### 5. Break it — raise the noise band too far

Edit `NOISE_BAND` to multiply every band by 3 (e.g., recall from
0.042 to 0.126, faithfulness from 0.036 to 0.108). Re-run:

```
  story 01 chunk-format JSON
    signature:   {'precision': 0, 'recall': 0, 'faithfulness': 0, 'sufficiency': 0}
    lead metric: attribution
    ...
```

The faithfulness `−0.09` is now inside the (inflated) band, so
story 1 is misclassified as "no Ragas metric moved" and routes
to attribution. This is chapter 06's point: a threshold band
too loose lets real regressions through. The noise band is a
measurement, not a guess — lab 03 is the drill that produces
it from a 10-run no-op baseline. Restore `NOISE_BAND` before
continuing.

### 6. Break it — collapse story 3 onto retrieval

Add a new "story 3b" that cheats the Ragas gap by assuming
"story 3 must have been retrieval":

```python
FIXTURE_STORIES["03b wrong-slot guess"] = RagasDelta(
    precision=0.00, recall=0.00, faithfulness=0.00, sufficiency=0.00,
)
# Imagine the engineer, seeing all-zeros, "concludes" it was retrieval
# and re-tunes top-k. Nothing changes. The next run shows the same
# wrong-tool-choice failures. The chapter-05 attribution query would
# have pointed at `tool_def.version` instead.
```

Re-run; the classifier correctly returns `attribution` and the
rationale names the ch. 05 queries. The failure here is not in
the classifier; it is in the engineer's habit of reading
all-zeros as "the metric is clean" instead of "the metric has a
gap". Chapter 01 names this as the exact reason the attribution
layer exists. Remove story 3b before continuing.

### 7. Prepare the exercise-01 / exercise-03 fixture

Copy `RagasDelta`, `NOISE_BAND`, and `classify_regression()`
into a fresh file `labs/mod-108/metric_to_slot.py`. When you
start exercise 01, use `classify_regression()` in
`aggregate.md`'s "per-metric reading" write-up — for each of
the three worst rows (the "three rows to open in Phoenix"
section), run its per-row delta through the classifier and
quote the slot in your one-line hypothesis. When you start
exercise 03, use it on the sweep's "row-level movers" so each
regression row carries a slot hypothesis alongside the delta.
Also commit a tiny `tests/test_metric_to_slot.py` that asserts:

- `classify_regression(RagasDelta(0, 0, -0.09, 0))["lead_metric"] == "faithfulness"`
  (chapter-01 story A / preamble drop signature);
- `classify_regression(RagasDelta(+0.05, -0.12, 0, 0))["lead_metric"] == "recall"`
  (chapter-01 story B signature);
- `classify_regression(RagasDelta(0, 0, 0, 0))["lead_metric"] == "attribution"`
  (chapter-01 story C — Ragas gap);
- `classify_regression(RagasDelta(-0.14, +0.02, 0, 0))["lead_metric"] == "precision"`;
- `classify_regression(RagasDelta(0, -0.08, 0, -0.19))["lead_metric"] == "sufficiency"`
  (sufficiency dominates when it and recall both move).

You now have a deterministic, API-free regression test that
protects the chapter-01 four-metric → slot mapping from silent
drift across Ragas releases.

### 8. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. A teammate running exercise 01 reports "faithfulness is the
   only metric that moved; dropped by 0.08. The fix must be in
   retrieval top-k." Using story 1 and story 5 of this lab,
   name specifically why "faithfulness-down" does *not* imply
   "retrieval" — and name the two concrete slots chapter 01
   routes faithfulness drops to.
2. Your exercise-03 sweep reports all four Ragas deltas inside
   the noise band on a sweep where the one axis was
   tool-definition length (full docstring → one sentence →
   none). The team concludes "no regression, ship the shortest
   tool-def to save tokens." Using story 3 and the
   chapter-01 "metric set has gaps" subsection, name the
   specific risk this reading misses and the chapter-05
   attribution query that would catch it.
3. Your platform peer argues "we should fold precision and
   recall into a single F1-shaped composite so the dashboard
   has fewer numbers." Answer them in one sentence citing
   chapter 01's envelope-vs-model split and why each of the
   four metrics has to be read *separately* for the slot
   mapping to work (i.e., why the composite destroys the
   attribution signal this lab's classifier depends on).

Commit the script, the stories file, and the scratch doc.

## Expected final state

- `labs/mod-108/lab-01-metric-to-slot.py` exists, runs, and
  prints the six-story classification. Step-5 and step-6
  breakages were tried, observed, and reverted.
- `labs/mod-108/metric_to_slot.py` exists (the helpers lifted
  out) and is ready to be imported by exercise 01's
  `aggregate.md` write-up and exercise 03's `sweep_report.md`
  "row-level movers" write-up.
- `labs/mod-108/lab-01-stories.md` has your step-2 prediction
  table, your actual run observations, and the three-answer
  checkpoint from step 8.
