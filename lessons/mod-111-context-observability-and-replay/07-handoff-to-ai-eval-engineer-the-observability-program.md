# Handoff to `ai-eval-engineer` — The Broader Observability Program

## Motivation — why mod-111 doesn't try to own the whole stack

Chapters 02–06 built the context engineer's observability
posture at the envelope's altitude: the trace shape per call
(ch. 02), the slot-tag schema (ch. 03), the replay checklist
(ch. 04), the envelope-diff workflow for regression
localisation (ch. 05), and the fixture back-feed into the
mod-108 CI gate (ch. 06). Each chapter had a short "what this
chapter is *not* teaching" section that pointed outward. This
chapter makes that routing explicit.

The seam is with `ai-eval-engineer` (peer, level 30, AI
Engineering family). That role owns the broader observability
program: dashboards, alerting SLOs, cost tracking, online
eval, drift monitoring, on-call rotation, incident runbooks.
Mod-111 consumes some of that posture and feeds some data into
it, but it does not centralise it.

The failure mode this chapter is designed to prevent is the
same shape as mod-108 ch. 07's: *collapsing the seam*. A
context engineer who tries to own dashboards and SLO alerts on
top of the chapter-02–06 posture is on-call for work they
don't rotate on; the envelope work slows. A context engineer
who routes the whole stack and never instruments a trace is
blind on regressions. The sweet spot is: the per-call,
per-envelope, per-replay posture at engineering altitude, with
a documented contract to the eval peer at program altitude.

A lighter secondary seam exists with
`model-evaluation-engineer` (peer, level 30, ML Engineering
family) — mod-108 ch. 07 covers that handoff at depth; mod-111
engages it only when a replay-based claim needs statistical
rigour. It is named at the end of this chapter.

## The ownership line

The split, concretely:

| Surface | Context engineer (mod-111) | `ai-eval-engineer` | Shared | Downstream |
|---|---|---|---|---|
| Per-call trace shape — which fields captured, attribute keys, snapshot URI emission (ch. 02) | **Owns** | Consumes | OTel span schema | — |
| Slot-tag schema — which envelope regions get `context.slot=...` (ch. 03) | **Owns** | Consumes (for attribution in online eval) | Schema versioning | — |
| Replay checklist — pinned versions, deterministic reproduction protocol (ch. 04) | **Owns** | Co-uses during incident response | The protocol itself | — |
| Envelope diff workflow — localising a regression to a slot (ch. 05) | **Owns** | — | — | — |
| Fixture catalogue — location, format, lineage, anonymisation (ch. 06) | **Owns the ingest point** | **Owns the lifecycle** (sampling cadence, refresh, retirement) | The catalogue schema | — |
| mod-108 CI gate's fixture sourcing | **Owns** (sources incident-born fixtures) | — | — | — |
| Dashboards — p50/p95 latency, cost/call, error rates, quality over time | — | **Owns** | — | — |
| Alerting rules and SLOs — on-call paging for model/pipeline anomalies | — | **Owns** | — | — |
| Cost tracking — per-feature token spend, rate-of-change | — | **Owns** | — | — |
| Online eval — running judges / rubrics on live traffic | — | **Owns** | — | — |
| Drift monitoring — distribution of queries + answers over time | — | **Owns** | — | — |
| On-call rotation and incident runbooks | — | **Owns** | — | — |
| Dataset lifecycle for the eval-and-fixture surface | — | **Owns** | — | — |
| Judge-vs-human calibration (also mod-108 ch. 07) | — | **Owns** | — | — |
| OTel instrumentation layer — the span and attribute wiring | — | — | **Joint deliverable** (both consume same spans) | — |
| Statistical methodology for dashboard deltas — bootstrap CIs on quality metrics, power analysis on sample sizes | Surfaces data | Owns dashboard | — | **`model-evaluation-engineer`** when a delta goes to a go/no-go |

Two readings of the table:

- **Mod-111 is the *per-call and per-envelope* side; the eval
  peer is the *program and fleet* side.** A context engineer
  reads the dashboard and investigates a specific regression
  with a replay; they do not own the dashboard's SLO alert
  rules.
- **The OTel attribute schema is the shared surface.** Both
  roles depend on it; neither owns it unilaterally. Schema
  changes require a bilateral review — this is the single
  most important contract in the handoff.

## The handoff contract — four fields

Clean seams require explicit contracts. Four fields, same
template as mod-108 ch. 07 and mod-110 ch. 08:

### Field 1 — the trace schema

The exact attribute keys mod-111's instrumentation emits. The
eval peer's dashboards, alerts, and online-eval jobs consume
these keys. If this schema drifts without notice, every
downstream query breaks.

Keys the context engineer commits to emit (chapter 02):

- `gen_ai.*` — the OTel GenAI semantic-convention core
  (request model, token counts, finish reason, latency).
- `context.*` — envelope-level attributes (envelope hash /
  version, total token count, slot count).
- `context.slot.*` — slot-tagged attributes per slot (slot
  name, slot token count, slot source — retrieval / memory /
  tool / user).
- `cache.*` / `gen_ai.usage.cache_*` — prompt-cache
  attributes. The OTel GenAI semconv defines
  `gen_ai.usage.cache_read.input_tokens` (recorded only on a
  cache hit) and `gen_ai.usage.cache_creation.input_tokens`
  (cache write); use these where the instrumentor emits them,
  and add provider-specific keys for cache-break reason and
  cache-point boundary where the semconv does not yet have a
  slot.
- `retrieval.*` — per-retrieval-call attributes (query hash,
  top-k, retriever id, score of top result).
- `context.envelope.snapshot_uri` — the pointer to the stored
  envelope snapshot for replay (chapter 04 dependency).

The eval peer agrees to consume these keys in their
dashboards. Neither side renames or removes a key without a
bilateral schema-change notice.

### Field 2 — the replay checklist

Written down in chapter 04 as the deterministic reproduction
protocol: pinned model version, pinned tool versions, pinned
retrieval index snapshot, the envelope-snapshot URI, the
sampling parameters. The eval peer may need to replay during
incident response (a dashboard SLO fires, they want to
reproduce a bad trace before paging the on-call) or during
dataset backfill (sampling live traffic into an offline eval
set).

The protocol is shared. The context engineer owns the written
checklist and the tooling; the eval peer uses it. Neither
party should maintain a parallel replay path.

### Field 3 — the fixture catalogue

Chapter 06 defines the fixture format: `(envelope_snapshot,
expected_output_or_assertion, lineage_field,
anonymisation_tag)`. The context engineer owns the *ingest
point*: when a production regression is localised (ch. 05) and
turned into a fixture (ch. 06), the fixture lands in the
catalogue with the right lineage.

The eval peer owns the *lifecycle*: sampling cadence (how
many new fixtures per week; where they come from if not
incident-driven), refresh (replacing stale fixtures when the
workload shifts), retirement (deprecating fixtures the model
has memorised or the product has stopped supporting),
anonymisation policy enforcement.

The catalogue schema itself — the four fields and their
semantics — is a joint commitment. Either side proposing a
new lineage field or a new anonymisation tag is a bilateral
change.

### Field 4 — what the context engineer does NOT own

Stated explicitly so the eval peer doesn't assume the context
engineer is on-call for these surfaces:

- **Dashboards.** The context engineer may propose a chart
  (e.g. "we need a per-slot token-count distribution") but the
  dashboard set, its refresh, and its visual language are the
  eval peer's.
- **Alerts and SLOs.** The context engineer is not paged when
  p95 latency crosses the SLO. The on-call is the eval peer's
  rotation.
- **Cost limits.** Rate-of-change alerts on per-feature token
  spend, hard caps, budget enforcement — the eval peer's
  surface. The context engineer owns the *per-envelope cost
  posture* (mod-106's slot budget), not the fleet-level spend.
- **Judge calibration.** Also stated in mod-108 ch. 07; repeated
  here because online-eval judges live on the eval peer's
  dashboards.

Writing the NOT-owned list down matters. The silent assumption
"the context engineer owns everything observability-adjacent"
is the most common form of the ownership collapse in
practice.

## Three failure modes the contract prevents

### Failure 1 — the context engineer owns everything

The engineer builds a dashboard, writes an SLO, takes a pager,
owns the cost budget, and also runs chapters 02–06. They spend
60 % of their time on program-level work; the envelope work
slows; they are on-call for metrics whose rotation they are
not part of. **The fix:** route the program surface; use the
time saved on the per-call and per-envelope posture that is
this role's job.

### Failure 2 — the context engineer owns nothing

The engineer refuses to emit the trace schema because "that's
the eval peer's observability stack". The dashboards exist
but every chart aggregates across envelopes with no slot
decomposition. A quality move is visible but cannot be traced
back to a slot; attribution dies. **The fix:** the
chapters-02–06 posture at engineering altitude is this role's
job, full stop. "Observability is the eval peer's job" does
not relieve the context engineer of emitting
`context.slot.*`.

### Failure 3 — both peers duplicate

The context engineer defines a slot-tag schema v1 for replay
and envelope diff; the eval peer independently defines a
slot-tag schema v1′ for online-eval attribution. The schemas
drift; trace queries that join dashboard traffic to replay
fixtures break; neither party owns the reconciliation. Same
failure mode is available for the fixture catalogue (two
directories, two formats) and the OTel attribute schema (two
emitters). **The fix:** the contract above names the OTel
layer as a joint deliverable and the slot-tag schema / fixture
catalogue schema as context-engineer-sourced but
bilaterally-reviewed. One schema per surface; disagreement is
a single conversation, not a parallel universe.

The template matches mod-108 ch. 07's three failure modes and
mod-110 ch. 08's — this is not coincidence; it is the shape of
every peer-level seam in the track.

## Cadence — per PR / per incident / per quarter

The handoff runs on three clocks:

**Per PR.** The context engineer owns the mod-108 CI gate for
envelope-touching PRs (ch. 06). The eval peer does not review
each PR. Standard chapter-02–06 posture applies; no peer
engagement for a routine ship.

**Per incident.** When a regression fires on the eval peer's
dashboards or an SLO alert pages the on-call, the roles split:

- The eval peer owns the *incident timeline* — the pager, the
  initial triage, the comms, the post-incident review
  structure.
- The context engineer runs *chapter 05 localisation*
  (envelope diff to find the responsible slot) and *chapter
  06 back-feed* (turn the regression into a fixture, land it
  in the mod-108 gate so the regression cannot recur
  silently).
- The replay checklist (field 2) is the shared protocol used
  during triage.

**Per quarter.** A joint review of three surfaces:

- *Fixture catalogue growth* — how many incident-born
  fixtures were added, how many were retired by the eval peer,
  whether the growth rate matches the incident rate.
- *Trace schema drift* — proposals from either side for new
  attribute keys, deprecations, renames. Any schema change
  gets a version bump and a migration plan.
- *Dashboard set coverage* — are there envelope regions or
  slot types that are now in production but have no
  visibility? Context engineer surfaces the gap; eval peer
  decides whether and when to add the chart.

The cadence shape — per PR / per incident / per quarter —
matches mod-108 ch. 07's rhythm with the eval peer. The
difference is that mod-111's per-incident clock is heavier:
observability's primary artefact is produced *during* an
incident, not between them.

## The secondary peer — `model-evaluation-engineer`

A lighter seam, mentioned for completeness. The
`model-evaluation-engineer` role (peer, level 30, ML
Engineering family) is engaged when a replay-based or
observability-sourced claim must survive formal statistical
scrutiny. Examples:

- "This regression costs 2 ± 0.3 points of context recall at α
  = 0.05" — the kind of claim that goes to a go / no-go
  decision, a design review, or an external publication.
- "The dashboard move on p95 quality is above the minimum
  detectable effect size at our fixture-set sample" — a claim
  about whether a dashboard delta is real or noise.
- "The fixture set is adequate to detect a 3-point regression
  with 80 % power" — a sample-size claim about the back-fed
  fixture catalogue.

Mod-108 ch. 07 covers the detailed contract with this peer at
depth: per-row artefacts, pinned versions, paired-vs-unpaired
delta framing. For mod-111, the engagement is per-claim and
rare — the context engineer surfaces the replay data and the
raw per-fixture scores; the eval peer owns the dashboard; the
`model-evaluation-engineer` certifies the statistical claim
when it is being made to someone outside the eval loop.

The engineering heuristics (chapter 06's 2× stdev band
inherited from mod-108) are adequate for the day-to-day CI
gate. Escalate to the statistical peer only when the stakes
reward formal evidence.

## What this chapter is *not* teaching

- **Not the eval-engineer's curriculum.** The dashboard,
  alerting, online-eval, drift-monitoring, and on-call
  methodology is in `ai-eval-engineer-learning`'s own modules;
  mod-111 names the seam and the contract.
- **Not the model-evaluation-engineer's curriculum.** See
  mod-108 ch. 07.
- **Not an SRE playbook.** Incident response at the fleet
  level, pager hygiene, postmortem format — SRE adjacencies
  that neither context engineer nor eval peer owns in full.
  Where the on-call rotation for AI-pipeline incidents
  actually sits (eval peer vs. an SRE / MLOps function) varies
  by organisation; the mod-111 contract only commits to the
  per-call forensic surface.
- **Not a political guide.** Both peers are at level 30, same
  tier as context engineer. The handoff is specialisation-
  shaped, not hierarchy-shaped.

## Summary

- The handoff with `ai-eval-engineer` splits the observability
  stack: mod-111 owns the per-call, per-envelope, per-replay
  posture (trace shape, slot tags, replay checklist, envelope
  diff, fixture ingest); the eval peer owns the program
  surface (dashboards, alerts, cost, online eval, drift,
  on-call, fixture lifecycle).
- The contract is four fields written down: the trace schema,
  the replay checklist, the fixture catalogue, and an
  explicit NOT-owned list. The OTel attribute schema is a
  joint deliverable; neither side mutates it unilaterally.
- Three failure modes the contract prevents — engineer owns
  everything, engineer owns nothing, peers duplicate schemas
  — match the mod-108 ch. 07 and mod-110 ch. 08 template.
- The cadence is per PR (context engineer solo on the CI
  gate), per incident (eval peer on timeline, context
  engineer on ch. 05 localisation + ch. 06 back-feed), per
  quarter (joint review of catalogue growth, schema drift,
  dashboard coverage).
- The secondary peer `model-evaluation-engineer` is engaged
  rarely and per-claim, when a replay-sourced delta goes to a
  go/no-go or external audience.
- Chapter 08 is the module's shipping chapter: the five
  deliverables mod-111 produces, the quality bar on each, the
  pacing split, and the deferrals outward to the peers this
  chapter named.
