# exercise-04: Incident Post-Mortem — Context Slice

**Estimated effort:** 2 hours

## Objective

Produce **deliverable 4** of mod-112: one three-field
post-mortem writeup in the chapter-06 shape over a real or
synthesised production regression on the ex-01 feature,
feeding a mod-111 ex. 04 fixture and landing at least one
control-change PR against the ex-01 design doc, the ex-02
policy, or the ex-05 crosswalk.

This is the exercise where the whole module's bet pays off:
a prior design doc (ex-01), a prior code-review policy
(ex-02), a prior collaboration memo (ex-03), and prior
mod-111 trace shape are the context that make the
three-field writeup *diagnostic* instead of narrative. The
exercise tests whether the artefacts you've built are
load-bearing or decorative.

## Prerequisites

- Chapter [`06-incident-post-mortem-context-slice.md`](../06-incident-post-mortem-context-slice.md)
  read start to finish — the three-field template, the
  timing contract, the chain into design doc / policy /
  crosswalk.
- Mod-111 ch. 05 envelope-diff workflow and mod-111 ex. 04
  fixture-back-feed pipeline available and runnable. Without
  the forensic trace and the fixture pipeline, this
  exercise cannot land its field 2.
- Exercise 01 complete. The design doc §2 slot map is the
  vocabulary for field 1 (`§<N>.<slot>.<item>@<version>`).
- A real incident on the ex-01 feature, OR a synthesised
  regression (see below). Reach into the last quarter's
  production incident log if available; synthesise if not.
- Access to mod-108's `eval_rows.jsonl` for the feature
  (shared with ex-01's §7) and the ability to run the
  mod-108 CI gate twice (baseline + regression).
- `ai-eval-engineer` for the fixture co-sign (real or
  simulated, per ex-01's convention); `ai-risk-engineer`
  if the control change updates §8 of the design doc.

## What to produce

```
notes/mod-112/
  post-mortem/
    post-mortem.md            # the three-field writeup, ch. 06 shape
    mod111-artefacts/
      envelope-diff.md        # the pinned-good vs pinned-bad diff output
      minimal-pair.md         # the single-field-reverted replay result
      fixture-row.jsonl       # the mod-111 ex. 04 fixture row + lineage
      ci-baseline.txt         # mod-108 CI gate: new row passes
      ci-regression.txt       # mod-108 CI gate: reintroduction fails
    control-change-prs/
      pr-1.md                 # at least one control-change PR writeup
      pr-N.md                 # more if the incident touched multiple
                              # surfaces
    synthesis-notes.md        # ONLY if the incident is synthesised
```

### `post-mortem.md` — three-field shape

Exactly the ch. 06 template. Short; one page is enough,
two pages is the maximum.

```
# <incident id or short label> — context slice

## Header
- incident id: <linked ticket / PagerDuty / Jira>
- incident date: YYYY-MM-DD
- context-engineer author: <you>
- co-signers: <ai-eval-engineer>, <ai-risk-engineer if §8>
- design-doc version at incident: v<N> (ex-01's §0 version)
- policy version at incident: v<N> (ex-02's version)

## Field 1 — which envelope field
Named slot reference in `§<N>.<slot>.<item_id>@<version>`
form. One-paragraph narrative citing the ex-01 design doc's
§2 vocabulary. Supporting evidence pointers:
- mod-111 good-trace id: <id>
- mod-111 bad-trace id: <id>
- envelope diff: mod111-artefacts/envelope-diff.md
- minimal-pair replay confirmation: mod111-artefacts/
  minimal-pair.md

## Field 2 — which regression fixture
- row id in eval_rows.jsonl: <N>
- source_trace_id: <bad-trace-id>
- baseline_trace_id: <good-trace-id>
- pinpointed_field: <matches field 1>
- CI baseline (pass): mod111-artefacts/ci-baseline.txt
- CI regression (fail): mod111-artefacts/ci-regression.txt
- owner: <ai-eval-engineer>
- landed in PR: <mod-111 ex. 04 PR link>

## Field 3 — which control change
One or more of (each is a PR, not a plan):
- design-doc edit: <PR link> — updates §<N> to <specific
  change>
- policy change: <PR link> — updates ex-02 policy
  v<N> → v<N+1> to catch this class
- crosswalk change: <PR link> — updates ex-05 crosswalk
  row <X>
- routing change: <PR link> — adds <peer> to the design-
  doc reviewers for §<N>

## Timing against the contract
- incident resolution: T+0, YYYY-MM-DD
- envelope diff: T+<N>, YYYY-MM-DD
- fixture landed: T+<N>, YYYY-MM-DD
- post-mortem draft: T+<N>, YYYY-MM-DD
- co-sign: T+<N>, YYYY-MM-DD
- control-change PRs: T+<N>, YYYY-MM-DD each
Explicit callout if any wall was missed.
```

### `mod111-artefacts/` — the forensic + fixture bundle

Five files that, together, comprise the mod-111 chapters-5
and 6 output. Not optional:

- `envelope-diff.md` — the pinned-good-vs-pinned-bad diff
  output in the mod-111 ch. 05 format. Field-by-field
  across the slot map; the single changed field circled.
- `minimal-pair.md` — the replay result from reverting
  only the pinpointed field. One paragraph: input, output
  (good), output (bad), output (minimal-pair recovered or
  not). If the minimal-pair *did not* recover, the
  pinpointing is wrong; the exercise sends you back to
  the diff.
- `fixture-row.jsonl` — one JSON object, exactly the
  mod-111 ex. 04 shape, with the full lineage metadata
  block.
- `ci-baseline.txt` — the mod-108 CI gate run showing the
  new fixture row passes under the current known-good
  envelope.
- `ci-regression.txt` — the mod-108 CI gate run showing a
  reintroduction of the bad envelope fails, with the
  failing delta localised to this fixture row.

### `control-change-prs/` — specific PRs

One or more files, each describing a concrete control-change
PR. Each file:

```
# <PR title / link>

## Target
one of:
  - design doc §<N> (ex-01)
  - code-review policy (ex-02)
  - crosswalk (ex-05)
  - routing (ex-01 §0 reviewers)

## Change summary
one paragraph describing what the PR changes.

## Why this control change
one paragraph tying this change to the post-mortem field 1
(the slot that regressed). Cite the specific line of the
previous artefact being updated.

## Follow-up and owner
who signs off, when it ships, what the policy / doc /
crosswalk version becomes after merge.
```

### `synthesis-notes.md` — honesty when synthesised

Only if the incident is synthesised. Three paragraphs:

1. **Why synthesise.** No real incident available; drawing
   from analogous public post-mortems; adapting a mod-111
   ch. 05 worked example; etc.
2. **The synthesis's blind spot.** Real incidents include
   messy signals (user reports, cross-team pings,
   dashboard spikes) that synthesis smooths over. Name
   the smoothing.
3. **What would change if real.** Which steps become
   harder, slower, or different when the incident is a
   real page at 2am.

## Steps

1. **Pick the regression.** Preferably real, from the last
   quarter. If synthesised, ground it in a realistic
   failure mode — e.g., "retrieval format change silently
   shipped, caused context-recall drop from 0.87 to 0.79
   over 48 hours." Document the pick in
   `synthesis-notes.md` if synthesised.
2. **Resolve good and bad trace ids.** From your mod-111
   trace store (or the ex-01 feature's observability
   backend). If the trace store doesn't resolve either,
   that is the *first control change* (field 3) — the
   trace shape is insufficient.
3. **Run the envelope diff (mod-111 ch. 05).** Output into
   `envelope-diff.md`. Walk field-by-field; isolate the
   smallest set of changed fields.
4. **Minimal-pair replay.** Revert only the pinpointed
   field; re-run the model; confirm recovery. If recovery
   doesn't happen, the pinpoint is wrong; go back to step
   3.
5. **Build the fixture row (mod-111 ex. 04).** JSON on one
   line with the full lineage metadata.
6. **Run the mod-108 CI gate twice.** Baseline on the
   good envelope — the fixture passes. Regression on a
   reintroduction of the bad envelope — the fixture fails
   and the delta is localised.
7. **Draft the post-mortem writeup.** Three fields; follow
   the shape above.
8. **Propose control changes.** For each surface
   affected: design doc, policy, crosswalk, routing. One
   PR writeup per surface.
9. **Co-sign.** `ai-eval-engineer` co-signs the fixture
   PR. `ai-risk-engineer` co-signs if §8 of the design
   doc is updated.
10. **Record the timing.** Honestly, against the ch. 06
    contract. Missed walls are a finding, not a shame —
    note them and name the cause.
11. **Update the design doc §10.** Add a line linking the
    post-mortem and the control-change PRs.
12. **(Optional) Trigger ex-03 re-opening.** If the
    regression is the third on the same slot and the
    control changes haven't closed it, the ch. 06
    "recurring incident re-opens ch. 05 memo" rule
    kicks in; add that as a field-3 item routing to a
    new ctx-vs-FT memo.

## A reference scaffold

Not a solution. Shape only.

```markdown
# INC-2026-11-27 — retrieval format regression on support-triage-agent

## Header
- incident id: INC-2026-11-27
- incident date: 2026-11-27
- author: ce-X
- co-signers: ee-A (ai-eval-engineer), re-B (ai-risk-engineer)
- design-doc version at incident: support-triage design.md v1.3
- policy version at incident: support-triage policy.md v1.0

## Field 1 — which envelope field
`§2.retrieval.format@v4` — the retrieval slot's chunk
format changed from numbered (`[1]...`) to XML-wrapped
(`<chunk id="1">...`) in PR #4227 (merged 2026-11-25
21:14 UTC). The format change dropped context recall from
0.87 to 0.79 on the eval dataset because the citation
scaffold in the preamble (§2.system_preamble@v7)
still asks for `[ticket:{id}]`, which only
resolved when chunks were numbered; with XML-wrapped
chunks, the model lost the id-to-bracket binding.

Supporting:
- good trace: 0197bf-aa-cafe (one call on 2026-11-24)
- bad trace:  0197c0-bb-dead (one call on 2026-11-27)
- envelope diff: mod111-artefacts/envelope-diff.md
- minimal-pair replay: mod111-artefacts/minimal-pair.md
  (reverting format from XML back to numbered recovered
  context recall to 0.87 in a 5-call sample)

## Field 2 — which regression fixture
- row id: eval_rows.jsonl:#38
- source_trace_id: 0197c0-bb-dead
- baseline_trace_id: 0197bf-aa-cafe
- pinpointed_field: §2.retrieval.format@v4
- CI baseline (pass): mod111-artefacts/ci-baseline.txt
  (new row scores context_recall=0.88 under format=numbered)
- CI regression (fail): mod111-artefacts/ci-regression.txt
  (reintroducing format=XML drops the row to 0.72,
  specifically on this row, with other rows stable)
- owner: ee-A
- landed in PR: #4231 (mod-111 ex. 04 fixture-back-feed)

## Field 3 — which control change
Three PRs:

1. design doc update:
   PR #4232 — updates §3 retrieval contract's "formatting"
   field to explicitly name "numbered chunks with inline
   `[ticket:{id}]` tag"; §2 slot map's retrieval row
   invariant adds "format=numbered". re-signs rag-engineer.

2. policy update:
   PR #4233 — updates ex-02 policy v1.0 → v1.1. Decision
   tree's Q3 adds "any change to retrieval/format.py is
   eval-gate class even if marked trivial." Rationale:
   PR #4227 was mis-classified safe-to-ship.

3. routing update:
   PR #4234 — adds ai-eval-engineer to the required
   reviewer list for retrievers/format.py in CODEOWNERS.

## Timing against the contract
- incident resolution: T+0 (2026-11-27 23:00 UTC, rolled
  back PR #4227)
- envelope diff: T+1 (2026-11-28)
- fixture landed: T+2 (2026-11-29)
- post-mortem draft: T+3 (2026-11-30)
- co-sign: T+4 (2026-12-01, under contract)
- control-change PRs: T+5 for #4232 and #4234; T+10 for
  #4233 (policy change requires full ch. 03 panel re-sign)

No wall missed.
```

Illustrative only. Your incident has its own slot, its
own fixture, and its own control PRs.

## What to read before touching the editor

- Chapter 06 of this module, start to finish — the
  three-field template is the rubric.
- Mod-111 ch. 05 envelope-diff workflow — the mechanical
  procedure for field 1.
- Mod-111 ch. 06 and mod-111 ex. 04 fixture-back-feed
  pipeline — the mechanical procedure for field 2.
- Mod-108 ch. 06 CI gate — you need to run it twice.
- Ex-01's §2 slot map — the vocabulary for field 1.
- Ex-02's policy — the artefact a policy-level control
  change updates.
- Ex-05's crosswalk (if you've drafted it) — the artefact
  a crosswalk-level control change updates.
- Your incident log (or a public analogue if synthesising).

## Acceptance criteria

- **`post-mortem.md` contains all three fields with
  specific content.** Missing a field is a hard fail.
  "We don't know which field" is not an acceptable
  answer; if you don't know, the diff didn't run. If the
  diff can't run, that is itself the first control change.
- **Field 1's slot reference is in
  `§<N>.<slot>.<item_id>@<version>` form**, with a version
  that matches something in ex-01's §2. If the version
  doesn't exist in §2, §2 is insufficient and updating
  §2's versioning is the control change.
- **Field 1's minimal-pair replay is attached** and
  demonstrably recovers the behaviour on the pinpointed
  field. If it doesn't, the pinpoint is wrong; re-run.
- **Field 2's fixture row is in mod-108's shape + mod-111
  metadata block.** JSON on one line. The
  `pinpointed_field` must equal field 1 verbatim.
- **CI baseline and CI regression logs are present**, and
  the regression log shows the delta localised to the
  new fixture row, not diffuse across the dataset.
- **Field 3 has at least one control-change PR writeup**,
  with a specific target (design doc / policy /
  crosswalk / routing), a change summary, and a
  tie-back to field 1.
- **The timing section is honest.** Missed walls are
  noted with cause ("fixture T+3 instead of T+2 because
  trace store took a day to resolve the bad trace;
  separate control change to tighten trace retention").
- **If synthesised, `synthesis-notes.md` is present** and
  explicit about the smoothing.
- **Design doc §10 has a line** linking post-mortem.md
  and the control-change PRs; the ex-01 doc is updated.
- **A co-sign is present or declared simulated.** Real
  `ai-eval-engineer` name or simulation declared in
  `synthesis-notes.md`.

## Stretch goals

- **Second post-mortem on a different slot.** A memory-
  tier regression or a tool-definition drift. The practice
  is in applying the three-field template across slot
  types; different slots surface different control
  changes.
- **Chapter-05 memo re-open.** If your incident is a
  recurrence on the same slot as a prior one, invoke the
  "recurring incident re-opens ctx-vs-FT memo" rule from
  ch. 06. Add a field-3 line routing to a new ex-03 memo;
  draft the first paragraph of that memo in
  `post-mortem.md` as a forward reference.
- **Automated incident-template PR hook.** Sketch a GitHub
  Action (or equivalent) that auto-opens a post-mortem.md
  skeleton in the repo when a PagerDuty incident of a
  specific type closes. Design only, not implementation.
- **Meta-post-mortem on the policy.** After three
  incidents, examine the pattern. Are they all failures
  of the same policy branch? Draft a meta-post-mortem on
  the ex-02 policy itself. This is the ch. 04 "ungraceful
  failure → policy change" case made concrete.
- **Blameless post-mortem conventions.** Write a short
  paragraph at the end of `post-mortem.md` noting one
  thing the author (you) learned about their own prior
  design choice that led to the regression. The point is
  to practice blameless *self*-critique; blameless does
  not mean no learning.
