# Labs for mod-108-context-evaluation-and-attribution (Context Evaluation and Attribution)

Guided, hands-on practice. Labs are shorter than exercises and
do not deliver module artefacts; they are drills that burn one
specific invariant from the chapters into muscle memory before
you tackle the longer exercises. Each lab produces a small
helper you can import into the matching exercise's
deliverable or test suite. None of the labs make API calls or
touch a live model — they drill the arithmetic and the decision
rules the live sweeps in the exercises depend on.

- [`lab-01-metric-to-slot-mapping-by-hand.md`](lab-01-metric-to-slot-mapping-by-hand.md)
  — 40 minutes. Take six canned regression stories (chapter
  01's three worked stories plus three variations) and
  classify each by the Ragas delta signature (which of the
  four metrics moved, and in which direction) to produce the
  envelope slot(s) that own the fix. Deliberately surface
  chapter 01's "story C" — tool-def shortening — where all
  four Ragas numbers are zero and the metric set has a known
  gap, so the lab routes to chapter 05 attribution rather than
  guessing at retrieval. Deliberately inflate the noise band
  3× to see a real regression misclassified as noise (the
  chapter-06 "threshold too loose" shape). Drills the step
  exercise 01's "per-metric reading" and exercise 03's
  "row-level movers" are most likely to get subtly wrong —
  naming the slot the chapter-02 "bad score points at" list
  routes a metric drop to. Produces a `metric_to_slot.py`
  helper for exercise 01's `aggregate.md` and exercise 03's
  `sweep_report.md`.
- [`lab-02-pick-the-right-pressure-test.md`](lab-02-pick-the-right-pressure-test.md)
  — 40 minutes. Take seven canned regression scenarios across
  four workload shapes (multi-doc RAG, agent-with-tool-chain,
  summariser, document-QA) and apply chapter 04's "which test
  to run for which failure mode" runbook to pick the first
  probe — or decide to skip pressure tests entirely in favour
  of chapter 02 / 03 / 05 when the regression is not
  length-shaped. Deliberately shortcut past NIAH on a
  length-shaped multi-doc regression to see RULER budget burn
  to answer a question NIAH would have answered for free.
  Deliberately pick single-NIAH as the only RULER task for a
  multi-doc workload to reproduce the chapter-01 /
  mod-107-quiz-question-3 "92% on single-NIAH at 128k" trap.
  Drills the step exercise 02's RULER-task-choice is most
  likely to get subtly wrong — matching RULER task shape to
  workload shape, not just running whichever task is cheapest.
  Produces a `pressure_test_picker.py` helper for exercise
  02's `report.md` "implications" section.
- [`lab-03-noise-band-to-thresholds.md`](lab-03-noise-band-to-thresholds.md)
  — 45 minutes. Take a canned 10-run no-op baseline-variance
  CSV (same envelope, same dataset, same judge, 10 re-runs),
  compute per-metric mean + stdev + 2× stdev noise band in
  code using only `statistics` from stdlib, translate the
  band into a `thresholds.yaml` with a small safety margin,
  then feed three candidate deltas (a safe PR, a noisy PR
  inside the band, a real recall regression) through the gate
  decision. Deliberately tighten the thresholds inside the
  band to see a no-op PR fail (the chapter-06 "threshold too
  tight" failure mode); deliberately loosen them past the
  band to see a real regression pass (the chapter-06
  "threshold too loose" failure mode); deliberately swap
  Bessel-corrected stdev for population stdev to see the
  ~5% band tightening that flips near-edge decisions. Drills
  the two arithmetic steps exercise 05's threshold table is
  most likely to get subtly wrong — measuring the 2× stdev
  band and picking the margin for it. Produces a
  `noise_band.py` + `gate_decision.py` pair for exercise 05's
  `eval/compute_delta.py`.
