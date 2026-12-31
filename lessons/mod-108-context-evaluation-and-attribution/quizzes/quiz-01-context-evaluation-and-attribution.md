# quiz-01: Context Evaluation and Attribution

**Estimated effort:** 30 minutes

## Objective

Ten multiple-choice questions covering every chapter of mod-108.
The questions test whether you can *use* the context-shaped
metric set (precision / recall / faithfulness / sufficiency),
the Ragas dataset row shape and judge-choice discipline, the
Promptfoo three-axis sweep and one-axis-per-PR rule, the
"which pressure test for which failure mode" runbook, the
Phoenix slot-tag schema and the three canonical attribution
queries, the measured 2× stdev CI gate, and the two peer
handoffs to `ai-eval-engineer` and
`model-evaluation-engineer` — not whether you can recall exact
wording.

## Prerequisites

- All eight chapters read at least once:
  - `01-why-context-eval-needs-its-own-metric-set.md`
  - `02-ragas-and-the-context-shaped-metric-set.md`
  - `03-promptfoo-and-envelope-variant-sweeps.md`
  - `04-long-context-pressure-tests.md`
  - `05-phoenix-and-trace-tag-attribution.md`
  - `06-eval-gated-context-changes.md`
  - `07-handoffs-to-eval-and-model-eval-peers.md`
  - `08-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 8 / 10; if
you miss a question, re-read the chapter named in the
explanation before moving on. The answer key at the bottom
cites the chapter each answer comes from.

## Questions

### 1. A team ships a chunk-format change: retrieved chunks are reformatted from `## Title\n\nbody` to `{"title": ..., "body": ...}`. The end-task answer-accuracy eval drops by 2 points. A context engineer runs the ch-02 Ragas metrics and reads: precision unchanged, recall unchanged, **faithfulness drops**, sufficiency unchanged. Which reading of the Ragas numbers is correct, per chapter 01's "story A" worked example?

- A. The regression is in retrieval: the new chunk format broke the retriever's ranking. Fix lives in mod-103.
- B. **The regression is in the model's response to the format change, not in retrieval. Three of the four Ragas numbers are envelope-shaped (precision / recall / sufficiency) and none moved; faithfulness is the one that points at the model given the envelope. The fix lives at the chunk-format boundary (mod-103) or in the preamble grounding instructions (mod-102), not in the retriever itself.**
- C. All four Ragas numbers are noisy enough that a 2-point end-task drop cannot be attributed. Abandon the investigation.
- D. The chunk-format change silently changed the embedding model; re-embed and re-run.

### 2. A reviewer sees a Ragas sheet with `context_recall = 0.72` across 50 rows and asks: "is that good?" A context engineer who has internalised chapter 02's noise-reading discipline answers which way?

- A. "Yes — 0.72 is above the Ragas documentation's recommended threshold of 0.65."
- B. "It depends on the corpus coverage. Re-run with `reference_contexts` populated and the number will be more reliable."
- C. **"A single absolute like 0.72 is weakly informative. Ragas numbers are LLM-judged and therefore noisy at three layers (judge sampling, claim decomposition, dataset aging); the informative statement is a *delta* against a baseline run with the same judge / pins / dataset, read against the measured noise band for this metric. 'Context recall is 0.72' alone is a sample, not a measurement."**
- D. "Yes — faithfulness and sufficiency have both passed the same bar, so the composite score is above target."

### 3. A Promptfoo config under review has four variants (v0 baseline, v1 new chunker, v2 new chunker + re-ordered tool-def block, v3 everything in v2 plus a bigger few-shot bank). The CI gate reports "v3 wins mean recall by +0.08; ship v3." Chapter 03 names a specific disqualifier here. Which is it?

- A. 0.08 is below the typical Ragas judge noise floor; the win is noise.
- B. **The sweep combined three axes (chunker, tool-def ordering, few-shot `K`) in one config. Chapter 03's one-axis-per-sweep rule is explicit: when you change more than one variable at once, the win is *unattributable* — v3 might be winning because of the chunker, the re-ordering, the bigger few-shot bank, or any combination. Ship the three single-axis sweeps separately first; combine only when each axis is characterised.**
- C. Mean recall should never be used as a comparison metric; always gate on faithfulness.
- D. Four variants is too many; Promptfoo caps clean sweeps at three.

### 4. A design review is comparing two chunkers on the same corpus and judge. Variant A is 200-token fixed chunks; variant B is 400-token header-split chunks. Both variants pass 4/5 rows ("pass rate = 80%"). The per-row deltas are: three big wins for B (+0.17, +0.18, +0.36 on recall), one big loss for B (−0.35 on recall for an "acronym from day 3" query), and one no-op. A reviewer who has internalised chapter 03's output-reading discipline reaches which conclusion?

- A. Pass-rate ties → declare a draw and ship whichever is cheaper.
- B. **The row-level deltas are where the story is — B strictly dominates A on three rows and loses badly on one. The pass-rate match is a trap (chapter 03 names "pass rate alone is a trap"), and the failing row is the attribution lead. Ship B *and* open the losing row in Phoenix (chapter 05) to understand why the larger chunk compressed the acronym out. The sweep is not finished until the one losing row has an explanation.**
- C. B loses on one row, which is enough to reject it; ship A.
- D. Rerun the whole sweep with a stricter judge to break the tie.

### 5. A workload is a multi-doc RAG system targeting a 128k window. End-task accuracy drops after a ladder change pushed the retrieval block to ~96k tokens. A context engineer picks up the chapter-04 runbook. In what order should NIAH, RULER, and LongBench be run — and when should pressure tests be skipped entirely in favour of chapter 02 / 03 / 05?

- A. Run LongBench first (naturalistic), then RULER (synthetic), then NIAH (baseline). Skip pressure tests if the ladder change was documented.
- B. **Skip pressure tests entirely if the change was envelope-content-only (preamble + retrieval content, same length). Pressure tests are for *length-shaped* regressions. When the length did change: run NIAH at the new length first — pass rules out raw read-at-position, fail says the length itself is the problem. On NIAH-pass + a multi-hop / aggregation / summarisation workload, run the matching RULER task(s) next. If both pass and the regression persists on realistic workloads, run the matching LongBench family. If all three pass and the regression persists, the failure is not length-shaped — return to ch. 02 / 03 / 05 on content.**
- C. Run all three in parallel; take the most pessimistic answer.
- D. Pressure tests should be run at the model's advertised maximum length, not at the workload's operating length, so the result is reusable across projects.

### 6. A context engineer is instrumenting the mod-102 assembler for Phoenix attribution. A teammate proposes a simpler design: "render the envelope first; downstream, in the model-call wrapper, parse the rendered string by heading markers and emit a `context.item.*.slot` attribute for each parsed block." Chapter 05 names this as a specific hygiene bug. Which is it?

- A. "Unversioned items" — fix by adding a `content_hash` to each parsed block.
- B. "Scores without envelope snapshot" — fix by also storing the rendered envelope.
- C. **"Tagging after rendering." Parsing the rendered string is lossy: formatting changes break the parser, compressed items (mod-107 ch. 04) often cannot be parsed back to slots at all, and items without heading markers (a system preamble inside a tool-def block, say) will be mis-classified. Chapter 05's rule: tag *before* rendering, inside the assembler, which is the only place with access to the typed items. Each `SlotItem` emits its `(slot, item_id, version, position, source)` attributes on the current span before `render(items)` is called.**
- D. "Session-scoped queries need `session.id`" — fix by promoting the tags to the parent span.

### 7. A CI gate design memo proposes thresholds: `context_recall.delta_min = −0.10` and `faithfulness.delta_min = −0.10`. The underlying noise-floor run (10 re-runs of the same baseline) measured stdev of 0.021 for recall and 0.018 for faithfulness. Chapter 06 argues both numbers are wrong, in opposite directions. Which statement captures the chapter's argument most completely?

- A. Both thresholds are too strict; loosen them to `−0.20` so the gate does not block on judge noise.
- B. **Both thresholds are too loose. Chapter 06's method sets the fail threshold at the 2× stdev band (plus a small margin): recall's 2× stdev is 0.042, so the gate should be around `−0.05`; faithfulness's 2× stdev is 0.036, so the gate should be around `−0.04`. A band at `−0.10` admits real regressions that a tighter band would catch — and conversely, dropping the threshold below the measured band (say `−0.01`) would block on judge noise. The band width is the noise floor, and both edges of "defensible" are bounded by the measurement, not by guesses.**
- C. Both thresholds are correct; recall and faithfulness should always carry the same threshold for consistency.
- D. Recall's threshold is right at `−0.10`; faithfulness should instead gate on absolute score, not delta.

### 8. A context engineer is being asked by product leadership: "Our CI gate says the new ladder is +0.06 on context_recall with a 2× stdev band of ±0.04 — is that move *real*, or is it luck?" The engineer wants to answer honestly and route per chapter 07. Which response matches the chapter's two-peer contract?

- A. "Engage `ai-eval-engineer` for a kappa study against human raters before answering."
- B. **"At engineering altitude, +0.06 exceeds the 2× stdev band (0.04), so it is likely real — that's the gate's job. If the number is about to be cited externally (a blog post, a customer case study, a design review with a sceptical reviewer), escalate to `model-evaluation-engineer` (peer, level 30, ML Engineering family) for a bootstrap CI or a Wilcoxon signed-rank test on the paired per-row deltas — the per-claim handoff cadence. If the judge for this metric was recently swapped by the eval peer, also engage `ai-eval-engineer` to confirm kappa is where it was calibrated; a judge swap invalidates prior comparisons."**
- C. "The 2× stdev heuristic is not a valid statistical test; the question cannot be answered until bootstrap CIs are added to the CI gate for every PR."
- D. "The context engineer owns this question end-to-end; neither peer is involved for +0.06 deltas regardless of audience."

### 9. A context engineer is scoping project-103's handoff. Two concrete questions arrive on the same day: (a) "Which judge model should we use for the new structured-extraction metric?" (b) "Is the +0.09 context-precision delta on the ladder A/B statistically significant at α = 0.05?" Chapter 07 routes each. Which pairing is correct?

- A. Both route to `ai-eval-engineer`; `model-evaluation-engineer` is only engaged for benchmark construction.
- B. Both route to `model-evaluation-engineer`; `ai-eval-engineer` only owns dataset lifecycle.
- C. **(a) routes to `ai-eval-engineer` — judge choice (and the kappa-vs-humans calibration behind it) is their deliverable at depth. (b) routes to `model-evaluation-engineer` — a formal significance claim with a declared α is their deliverable at depth (Wilcoxon signed-rank on paired per-row deltas, or a bootstrap CI). The two peers sit at the same level 30 tier as the context engineer; the handoffs are specialisation-shaped, not hierarchy-shaped, and keeping the two seams distinct is what chapter 07's "peers do the same work twice" failure mode prevents.**
- D. (a) routes to `model-evaluation-engineer` (statistics of judge selection); (b) routes to `ai-eval-engineer` (owns all A/B outcomes).

### 10. A peer is reviewing the mod-108 shipping artefacts against the chapter-08 quality bar. Deliverable 3 (Promptfoo envelope sweep) has a comparison table with "variant B wins +0.12 on context_recall", no `pins.yaml`, and no re-run of the baseline on the same CI run as the candidate. The peer withholds sign-off and cites two specific bar items. Which pair is the peer correctly invoking?

- A. "Readable by a peer" and "Peer-routed, not centralised."
- B. **"Audit-dated and version-pinned" and "Baseline-aware." Chapter 08's quality bar is explicit: every result must carry capture date, model id, judge id, Ragas / Promptfoo version, dataset tag, and repo SHA (a result without pins is not a measurement), *and* every delta must cite the baseline it was computed against (a re-run or a hash-keyed cache, not a quote from last month). A +0.12 claim without pins fails the first bar; a +0.12 claim without a same-run baseline fails the second.**
- C. "Noise-band aware" and "Attribution-tagged where it matters."
- D. "Measured, not asserted" and "Peer-routed, not centralised."

## Answer key

1. **B.** Ch. 01's "story A" names this exact case. The four context-shaped questions split across the envelope and the model: context precision / recall / sufficiency point at the envelope; faithfulness points at the model's behaviour *given* the envelope. Three envelope-shaped metrics unchanged + faithfulness dropped is the model-behaviour signature; the fix is at the format boundary (mod-103) or the grounding preamble (mod-102), not retrieval.

2. **C.** Ch. 02's "where the metrics are noisy" section names the three noise layers (judge / decomposition / dataset) and the three rules that follow — `N ≥ 25` rows, report distributions, treat deltas against a measured noise band. The chapter is explicit: "a single run is a sample, not a measurement" and "treat deltas, not absolutes." A single absolute like 0.72 is weakly informative without a baseline + a band.

3. **B.** Ch. 03's three-axes picture is explicit about the one-variable-per-sweep rule: "If you change both the ladder AND the chunker in the same sweep, the win is unattributable. Ship one variant per axis; combine only when the single-axis results are in." v3 combines three axes in one cell, so a +0.08 win on v3 cannot be traced to any of its three changes. The chapter also names the pass-rate trap as the second common misreading and the baseline-is-always-a-variant rule as the third.

4. **B.** Ch. 03's "reading the Promptfoo output" section walks exactly this table and lands these readings: "The row-level deltas are where the story is," "Pass rate alone is a trap" (both variants pass 4/5), and "The failing row is the attribution lead" (the acronym-from-day-3 row is the lead for ch. 05's Phoenix investigation). The ship decision is "net win with a known one-row regression that must be explained in Phoenix", not "draw by pass-rate."

5. **B.** Ch. 04's runbook is explicit: "If end-task accuracy dropped on a change that affected only the preamble + retrieval, skip the pressure tests." Then: NIAH at the new length first (rules length in or out); RULER tasks matching the workload shape if NIAH passed and the task is multi-hop / aggregation / summarisation; LongBench on the matching family if both pass; if all three pass and the regression persists, the failure is not length-shaped — return to chapter 02 / 03 / 05. The chapter notes that step 5 (return to content) is the most common step in practice because most "long-context" regressions turn out to be content regressions co-occurring with a length change.

6. **C.** Ch. 05's "attribution hygiene" section names "Bug 1 — tagging after rendering" as the first recurring failure mode: the rendered string is lossy, formatting changes break the parser, and compressed items (mod-107 ch. 04) often cannot be parsed back to slots at all. The chapter's rule: "Always tag before rendering," inside the mod-102 assembler, which is the only place with access to the typed items and their `(slot, item_id, version, position, source)` attributes.

7. **B.** Ch. 06's threshold-setting method is explicit: measure the noise band (2× stdev of a 10-run no-op baseline) first, then set the fail threshold at the band edge plus a small margin. Both bounds are measurement-driven: tighter than the band blocks on judge noise; looser than the band lets real regressions through. The chapter's reference table lines up with exactly these numbers — context_recall at 2× stdev = 0.042 produces a `−0.05` threshold with safety margin, and so on per metric.

8. **B.** Ch. 07's "when to escalate" rules: engage `model-evaluation-engineer` when the claim is about to be published externally or presented to a sceptical audience (per-claim cadence — bootstrap CI, Wilcoxon on paired per-row deltas); engage `ai-eval-engineer` when the judge is being chosen or changed, or if drift / calibration is suspected. The engineering-grade 2× stdev reading is sufficient for the merge gate's own decision; the peer handoff is on the outward-facing claim, not on the ship/no-ship loop.

9. **C.** Ch. 07's two tables route exactly this split. The `ai-eval-engineer` table owns judge choice ("Judge-vs-human calibration study" against ch. 02; "The claim 'the judge agrees with humans at kappa ≥ 0.75' is theirs, not ours"). The `model-evaluation-engineer` table owns significance testing against ch. 03 ("Significance testing for A/B deltas … The claim 'variant B beats variant A at α = 0.05' is theirs"). The chapter's third failure mode ("peers do the same work twice") is specifically what the distinct-seams contract prevents.

10. **B.** Ch. 08's quality bar lists "Audit-dated and version-pinned" ("Every result carries capture date, model id, judge id, Ragas / Promptfoo version, dataset tag, and repo SHA. A result without pins is not a measurement.") and "Baseline-aware" ("Every delta cites the baseline it was computed against. A number without a baseline is a starting point, not a measurement.") as distinct bar items. A sweep with no `pins.yaml` fails the first; a sweep whose baseline is quoted rather than re-run on the same CI run fails the second. The other bar items (readable-by-a-peer, measured-not-asserted, noise-band-aware, attribution-tagged, peer-routed) are not the ones this specific gap invokes.
