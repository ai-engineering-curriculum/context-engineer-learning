# What This Module Ships

## Motivation

Mod-111 drew the line between attribution and replay (ch. 01),
picked an OpenTelemetry GenAI-conventions backend posture
(ch. 02), instrumented the context pipeline against the mod-108
ch. 05 slot-tag schema (ch. 03), specified a trace shape that
survives a replay-checklist pass (ch. 04), walked the envelope
diff from two pinned replays to a pinpointed field (ch. 05), fed
one regression back into the mod-108 eval fixture set (ch. 06),
and routed the broader observability program to the
`ai-eval-engineer` peer (ch. 07).

This chapter is the "did we ship it" chapter. It names the five
concrete artefacts a peer can inspect, the quality bar on each,
the ten-hour pacing split, and the deferrals outward.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **An OTel-instrumented app with the slot-tag schema.** One real application — RAG pipeline, agent, or chat workflow, your choice — instrumented end-to-end with `openinference` + the mod-108 ch. 05 slot-tag schema, emitting `gen_ai.*`-attributed spans per the OTel GenAI semantic conventions. One call produces one coherent span tree. Model id, provider, decoding config, envelope snapshot pointer, retrieval i/o, tool-call spans all captured. | Exercise 01 (ch. 03) | Baseline instrumentation surface for deliverables 2–4; the trace substrate every downstream mod-111 artefact reads against. |
| 2 | **A replay-checklist-pass trace.** One trace captured against the app above where a reviewer with only the trace id can (a) fetch the envelope snapshot, (b) re-run retrieval against the pinned corpus, (c) invoke the pinned model + decoding config, (d) diff the replayed output against the stored output within a documented bound. The ch. 04 checklist is written down and every line is checked. | Exercise 02 (ch. 04) | The forensic primitive the diff workflow (deliverable 3) and the regression back-feed (deliverable 4) both depend on. |
| 3 | **An envelope-diff writeup.** Two replayable traces — a pinned good run and a pinned bad run — plus a diff writeup that walks the ch. 05 localisation workflow (envelope-field diff → retrieval diff → tool-def diff → decoding-config diff → model-version diff) to the pinpointed field. Every step's diff is shown; the fallthrough case (none of the above) is explicitly ruled out. | Exercise 03 (ch. 05) | Design-review evidence for a context-engineer-authored regression claim; feeds the mod-108 CI gate when the root cause is a context-slot change. |
| 4 | **A regression-to-fixture PR.** One commit lands a new row in mod-108's `eval_rows.jsonl` (or the project's equivalent eval dataset) with the ch. 06 extended metadata block (`source_trace_id`, `source_envelope_hash`, `discovered_at`, `discovered_by`, `root_cause_slot`, `linked_incident`), the lineage field populated, and the mod-108 CI gate passing on `main` + failing on a reintroduction of the regressing envelope change. | Exercise 04 (ch. 06) | The ratchet that closes the loop from one production incident to one gated regression. The mod-108 merge gate from mod-108 ch. 06 is the enforcement surface. |
| 5 | **A handoff doc to `ai-eval-engineer`.** Written down, following the four-field contract shape from ch. 07 (what mod-111 produces, what the peer consumes, where the boundary sits, how the handoff is reviewed). Signed off by the `ai-eval-engineer` peer — or, absent an actual peer, by the person who would play that role on the reviewer's team — acknowledging which fields on the trace schema are theirs to extend. | Chapter 07 | The contract that keeps mod-111's forensic posture out of dashboard-engineering territory and routes the broader observability program (dashboards, alerts, cost tracking, SLOs, online eval, drift) to the peer. Consumed by mod-112 in the design-review template. |

Each deliverable is scoped so a peer who has read mod-101
through mod-111 can clone the repo, swap in a new target
application, and have the pipeline produce the same five
artefacts end-to-end.

## Quality bar

Same shape as mod-108 ch. 08's quality bar, narrowed for the
forensic posture:

- **Readable by a peer with only the trace id.** A reviewer who
  did not sit next to you can, given deliverable 2's trace id,
  pull the envelope snapshot, re-run retrieval, invoke the
  pinned model, and diff the output. No head-state transfer.
  Deliverable 3's diff writeup is self-contained: the two
  trace ids plus the writeup localise the field without a
  side-channel conversation.
- **Replay-bounded, not replay-asserted.** No claim of "this
  trace is replayable" without a replayed output and a
  documented equivalence bound (exact-bytes where decoding
  config permits, metric-equivalent otherwise). The bound is
  written down next to the trace, not assumed.
  <!-- needs-research: the exact equivalence-bound shape the OTel GenAI spec recommends; ch. 04 picks an engineering-grade bound but the spec itself is still evolving. -->
- **Version-pinned on every surface the model can see.** Model
  id with full version string, provider, decoding config,
  tokenizer version where available, tool-definition hashes,
  retrieval corpus snapshot id, embedding model id, chunker
  config. A trace missing any of these is not a replayable
  trace; it is a log line.
- **Slot-tag-attributed.** Every span carries the mod-108 ch. 05
  slot tag that identifies which envelope slot the content came
  from. Deliverable 3's diff reads back to a slot; deliverable
  4's fixture row's `root_cause_slot` points at a mod-101
  slot-inventory entry.
- **Fixture-anchored.** Deliverable 4's new eval row has
  lineage back to deliverable 2's trace id. A regression claim
  without a replayable trace behind it is not a regression — it
  is a hypothesis.
- **Peer-routed, not centralised.** Any claim that reaches
  outside the forensic loop — a dashboard metric, an SLO, an
  online-eval gate, a statistical-significance claim on a
  replay-derived delta — is routed to the matching peer per
  deliverable 5.

A self-check round-trip: give deliverables 2, 3, and 4 to a
peer. Have them (a) run the ch. 04 replay checklist against the
trace id and land inside the equivalence bound; (b) read the
diff writeup and name the pinpointed field without opening the
app source; (c) check out the regressing envelope change on a
branch and confirm the mod-108 CI gate fails. Thirty minutes,
fresh clone, each round-trip succeeds → the module is shippable.

## Pacing — the ten-hour split

| Hours | Activity | Deliverables touched |
|---|---|---|
| 0–1 | Read chapters 01 + 02. Align on OTel GenAI conventions + backend choice. Confirm the target app and the `openinference` instrumentation path. | Prep for deliverable 1. |
| 1–4 | Read chapter 03. Instrument the target app with `openinference` + the mod-108 ch. 05 slot-tag schema. Verify one call produces one readable span tree against the OTel spec. | Deliverable 1. |
| 4–6 | Read chapter 04. Pick one trace from deliverable 1. Write down the replay checklist. Walk every line: envelope snapshot, retrieval re-run, pinned-model invoke, output diff within bound. | Deliverable 2. |
| 6–7.5 | Read chapter 05. Produce two replayable traces (good + bad) against the same envelope slot. Walk the diff localisation workflow. Writeup. | Deliverable 3. |
| 7.5–9 | Read chapter 06. Promote the regressing envelope state into a new row in `eval_rows.jsonl` with the extended metadata block. Verify the mod-108 CI gate passes on `main` and fails on the regressing change. | Deliverable 4. |
| 9–10 | Read chapter 07. Write the four-field handoff doc. Route it to the `ai-eval-engineer` peer (or the person playing that role). | Deliverable 5. |

Three rules the split enforces:

- **Deliverable 1 first and alone.** Everything downstream reads
  against a span tree that already conforms to the OTel GenAI
  conventions + the mod-108 slot-tag schema. Skimping on
  instrumentation here is paid for three times over in
  deliverables 2, 3, and 4.
- **One trace, two uses.** The same single trace that passes
  deliverable 2's replay checklist is the "good" side of
  deliverable 3's diff. Do not synthesise a second instrumented
  app; reuse the first.
- **Deliverable 4 last on the context-engineer side.** The
  fixture back-feed depends on a replayable bad trace
  (deliverable 2 shape) and a localised root cause
  (deliverable 3 output). Attempting it earlier burns a row on
  a half-diagnosed regression.

## Not shipped by this module (and why)

Spelled out so the module does not creep into adjacent tracks:

- **Full observability program.** Dashboards, alerts, cost
  tracking, SLOs, online eval, drift monitoring, incident
  playbooks at program scope. **Deferred to**
  `ai-eval-engineer` (peer, level 30). Mod-111 ships the
  per-call replayable trace; the peer builds the program-level
  posture on top of those traces. Chapter 07 is the contract.
- **Statistical rigour on replay-derived claims.** Bootstrap
  confidence intervals, power analysis, significance testing on
  a replay-based regression claim. **Deferred to**
  `model-evaluation-engineer` (peer, level 30, ML Engineering
  family). Mod-111 ships the engineering-grade equivalence
  bound from ch. 04; a rigorous interval around a replay-derived
  delta is routed per mod-108 ch. 07's `model-evaluation-engineer`
  contract, reused here.
- **Model-side regression debugging.** If the ch. 05 diff lands
  on the model-version-change case (example C), the subsequent
  prompt-side investigation — rewording, few-shot repair,
  system-message shape — belongs to `prompt-engineer`
  (workforce family). The product-outcome analysis of the
  regression (did users notice, did task success drop) belongs
  to `applied-ai-engineer` (workforce family). Mod-111 ships
  the pinpoint; the downstream fix is on the peer.
- **Deep red-team / adversarial trace analysis.** If a replay
  reveals a prompt-injection vector or a sensitive-information
  disclosure path, the broader red-team program — probe
  authoring, injection-surface sweep, severity triage —
  **deferred to** `ai-risk-engineer` (peer, level 25,
  Governance family). Mod-111's role is to make the trace
  replayable; the mod-109-referenced peer runs the program.
- **Agent-trajectory replay at scale.** Replaying a single
  multi-turn agent run end-to-end is in scope for mod-111 —
  the spans fan out, but the per-call shape from ch. 03 still
  applies at every step. Building a trajectory-replay harness
  that handles branching, tool-call retries, sub-agent spawns,
  and long-horizon state at scale **deferred to** mod-110 within
  this track and the `agentic-ai-engineer` peer. Mod-111's
  single-call replay primitive is the substrate mod-110's
  trajectory-replay harness extends.
- **Prompt-text evaluation on replayed runs.** Replaying a run
  and then sweeping prompt wording against the replayed
  envelope is a `prompt-engineer`-lane activity. Mod-111 ships
  the replay; the sweep across text variants is downstream.
- **Benchmarks and leaderboards on the replayed model.**
  HELM, MMLU, Arena, LMSys, etc. **Deferred to**
  `model-evaluation-engineer`. Mod-111 cites the pinned model
  id and version as a replay surface, not as a leaderboard
  claim.

## Integration back into the track

Where mod-111 plugs into the rest of the Context Engineer
curriculum:

- **Backward (what mod-111 reads).** The twelve-slot inventory
  (mod-101) — which the slot-tag schema points at. The typed
  assembler (mod-102) — where the envelope snapshot is captured
  before the model call. The retrieval contract (mod-103) —
  where the corpus snapshot id and the chunker config come
  from. The memory tiers (mod-104) — which memory-read spans
  carry. The tool-def slice (mod-105) — which the tool-def
  hashes read against. The cache-boundary layout (mod-106) —
  which cache-hit / cache-miss spans tag. The long-context
  primitives (mod-107) — which decoding-config pins read. The
  mod-108 ch. 05 slot-tag schema and the mod-108 ch. 06 CI gate
  + `eval_rows.jsonl` fixture set — which deliverables 1 and 4
  extend directly. The mod-109 red-team posture — which deep
  adversarial replay analysis routes back into. The mod-110
  agent-trajectory primitives — which the single-call replay
  primitive feeds forward into.
- **Forward (what mod-111 feeds).** Mod-112 picks up the
  handoff doc (deliverable 5) and the fixture back-feed
  discipline (deliverable 4) as inputs to the context
  design-review template, treating each as an artefact a
  design review can inspect.
- **Project integration.** Project-101 (context envelope for
  one feature) ships deliverable 1 (OTel-instrumented app with
  slot tags) as a co-deliverable. Project-102 (memory + tools
  + retrieval agent) adds deliverables 2 and 3 (a replayable
  trace and a diff writeup) for the agent surface.
  Project-103 (end-to-end context package) ships all five,
  with deliverable 4 (the regression-to-fixture PR) and
  deliverable 5 (the handoff doc) as the program-facing
  discipline.

## Summary

- Five concrete deliverables: an OTel-instrumented app with the
  slot-tag schema, a replay-checklist-pass trace, an envelope-
  diff writeup, a regression-to-fixture PR, and a handoff doc to
  `ai-eval-engineer`.
- Each deliverable is version-pinned on every model-visible
  surface, slot-tag-attributed, and replay-bounded with a
  documented equivalence claim. A trace missing a model id,
  decoding config, corpus snapshot, or slot tag is not a
  replayable trace; it is a log line.
- Ten hours split: instrumentation first (3 h), replay shape
  next (2 h), diffing (1.5 h), fixture back-feed (1.5 h),
  handoff writeup last (1 h), after a 1 h reading-and-alignment
  anchor.
- Five families of work are *not* shipped here and routed to
  peers: full observability program (→ `ai-eval-engineer`),
  statistical rigour on replay deltas (→
  `model-evaluation-engineer`), model-side regression
  debugging (→ `prompt-engineer` + `applied-ai-engineer`),
  adversarial trace analysis (→ `ai-risk-engineer` via mod-109),
  trajectory-replay-at-scale (→ mod-110 + `agentic-ai-engineer`).
- The mod-111 role: produce the forensic per-call primitive at
  engineering altitude, route the program-level posture to the
  eval-engineer peer, and close the loop from one production
  incident to one gated regression.

## Next

Mod-112 picks up program and cross-functional collaboration:
the context design-review template, the cross-functional
rituals, and the artefacts a context engineer carries into
reviews with `applied-ai-engineer`, `prompt-engineer`,
`ai-eval-engineer`, and `ai-risk-engineer` peers. Mod-111's
deliverable 5 (the handoff doc) is one of the inputs mod-112's
design-review template consumes; deliverable 4 (the
regression-to-fixture PR) is the shape of the ratchet mod-112
expects every context-side change to leave behind. With
mod-111 shipped, the trace-and-replay surface is in place; the
remaining work is the organisational discipline that keeps the
surface populated.
