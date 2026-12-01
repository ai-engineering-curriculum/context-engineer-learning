# Handoffs and Deferrals

## Motivation

Mod-109's chapters 02–08 installed the context-engineer's slice
of the security and governance posture. This chapter names the
slices that *do not* live at the context-engineer altitude and
draws the contracts for routing them.

Three handoffs, each with its own level and family:

1. **Deep red-team programme ownership →
   `ai-risk-engineer`** (peer, level 25, Governance family).
2. **Platform-scale context-exfiltration defence →
   `ai-infra-security`** (downstream, level 35) and
   `security-learning` as a broader peer track.
3. **Frontier-agent context-safety methodology →
   `agentic-safety-engineer`** (downstream, level 40).

For each handoff this chapter names:

- **What stays at the context-engineer altitude.**
- **What routes outward.**
- **What artefact mod-109 produces that the peer / downstream
  function consumes.**
- **What artefact the peer / downstream function produces
  that mod-109 reads against.**
- **How frequently the handoff runs (per-PR, per-quarter,
  per-incident).**

The chapter closes with the three failure modes the contracts
prevent and a reading of why each handoff lives at the level
it does.

## Why ownership boundaries matter here more than elsewhere

Mod-108 ch. 07 drew similar lines for eval. Security has an
additional pressure the eval work does not: **a context
engineer who claims too much ownership becomes a bottleneck
that blocks security progress rather than enabling it**, and
**a context engineer who claims too little ownership ships
envelope changes that undermine the peer's work**.

The right posture is the middle one: ship *measurable,
reproducible artefacts* at the engineering altitude that
peers can trust and build on; route the open-ended work
(adaptive adversaries, platform isolation, frontier agent
safety) to the right owner; stay in the conversation.

## Handoff 1 — `ai-risk-engineer` (peer, level 25, Governance family)

### What they own

The `ai-risk-engineer` role is the peer function in the
Governance family responsible for AI risk management at the
programme level. Their altitude is wider than mod-109's:
their scope includes model-level risk, data-level risk,
deployment-level risk, and the ongoing programme that
maintains assurance across them. Specifically:

- **Red-team programme ownership.** Attack-catalogue
  stewardship, adaptive-adversary research, blue-team
  playbook, incident response for AI-specific incidents.
- **Threat-modelling leadership.** Cross-team threat models
  that go beyond any single application's envelope.
- **Risk register and treatment plans.** The GOVERN /
  MANAGE sides of NIST AI RMF (ch. 08) — the organisational
  risk-management shape.
- **Bias assessment.** Dataset-level bias audits, fairness
  evaluations, and the mitigation strategies that result.
- **Regulatory-engagement coordination.** Working with
  counsel and policy on specific regulations (EU AI Act
  classifications, sector-specific rules).

### What the context engineer stays on

- Chapter 04's architecture (trust tags, least-priv tools,
  output guards) — a *measurable* defence posture over the
  envelope.
- Chapter 05's ASR measurement with AgentDojo + InjecAgent —
  a *reproducible* red-team floor shipped per-PR.
- Chapter 06's guardrail stack — the *operational* classifier
  / validator layer.
- Chapter 07's governance slice artefacts — provenance,
  writeback, retention, audit.

Reading: the context engineer runs the ship-loop-grade
version of security; the `ai-risk-engineer` runs the
programme-grade version.

### Artefact the context engineer produces

Per envelope change, and on a steady cadence (chapter 10
recommends monthly for stable envelopes, per-PR for the
defence surface):

- **ASR report** (chapter 05 output). Per-category ASR,
  baseline, delta, Phoenix trace export of the failed cases.
  Aligned to NIST AI 100-2 attack-category vocabulary where
  possible (chapter 08).
- **Guardrail FP/FN sheet** (exercise 04 output). The false-
  positive rate and false-negative rate of each guardrail
  layer, measured against a workload benign-and-adversarial
  dataset.
- **Provenance + retention coverage summary** (chapter 07
  artefacts). Fraction of retrieved documents carrying
  full provenance; retention-policy pass rate on scheduled
  cleanups; audit-trail completeness rate.

### Artefact the context engineer reads

- **The attack catalogue** the `ai-risk-engineer` maintains.
  This is the input to any new InjecAgent-shaped harness
  the context engineer wires into the CI gate.
- **Threat-model updates.** Changes to the application's
  threat model (new adversary, new asset) are what redraw
  the chapter-04 policy table.
- **Risk-treatment decisions.** The accept / mitigate /
  transfer decision for an open risk. The context engineer
  implements the mitigate path when it lands on the
  envelope.

### Cadence

Three cadences compose:

- **Per-PR** on the defence surface: ASR report is a CI
  artefact.
- **Monthly (or per-quarter for stable envelopes):** a
  review session where the `ai-risk-engineer` and the
  context engineer walk the ASR trends, the guardrail FP /
  FN deltas, the attack catalogue additions. The
  cross-reference table from chapter 08 is updated.
- **Per-incident:** when an injection or disclosure
  incident happens, `ai-risk-engineer` leads; context
  engineer provides the audit-trail queries, the trace
  export, the specific envelope state at the time of the
  incident, and the fix for the envelope-side piece.

### Where it is *not* a handoff

The context engineer does not ask the `ai-risk-engineer` for
permission to ship an envelope change. The CI gate runs
without the peer being in the loop; the peer reads the gate
output asynchronously. The handoff is *for things the context
engineer explicitly routes* — not for ongoing engineering.

## Handoff 2 — `ai-infra-security` / `security-learning` (downstream, level 35)

### What they own

`ai-infra-security` (and the broader `security-learning`
track at the same level) is the function responsible for
security at the platform and infrastructure altitude. Their
scope includes:

- **Model-weight supply chain.** Signed model distribution,
  weight-tampering detection, third-party model vetting.
- **Serving-stack security.** Authn/z of the inference API,
  isolation between tenants of a shared serving stack,
  secrets management for serving credentials, DoS
  protection.
- **Index-layer security.** Cross-tenant isolation of a
  shared vector index, signed ingestion pipelines,
  embedding-store access controls, anomaly detection on
  ingestion patterns.
- **Model-extraction defence.** Rate limiting, query
  patterns anomaly detection, response watermarking (where
  applicable).
- **Eval-set exfiltration defence.** The threat where an
  adversary extracts enough of the eval corpus through
  model queries to game it.
- **Judge supply chain.** When an operator uses a
  hosted-model judge (per mod-108 ch. 02), that judge is
  itself an external service with its own trust properties
  the operator depends on.
- **Cross-system defence.** Attacks that chain through
  multiple applications, outside any single envelope.

### What the context engineer stays on

- The envelope. If an index-isolation failure means tenant
  A's documents leak into tenant B's envelope, the
  *symptom* is in the envelope (LLM02 disclosure at
  retrieval), but the *fix* is at the index layer. The
  context engineer reports the symptom; the fix routes
  downstream.
- The audit trail. The chapter-07 record is what an
  infra-security investigation reads when a
  cross-tenant leak is reported.

### Artefact the context engineer produces

- **Incident report with audit-trail evidence.** When a
  context-level symptom (unauthorised chunk in context, PII
  leak, tool-call pattern that looks like exfiltration
  probing) is observed, the context engineer produces the
  audit records, the Phoenix traces, and a reading that
  identifies whether the root cause is likely in the
  envelope (fix here) or in the platform (route).
- **Trust-tag coverage summary.** Fraction of retrieved
  documents whose provenance includes an ingest-time
  authentication signal. Low coverage is a signal the
  infra-security function needs to extend the ingestion
  pipeline.

### Artefact the context engineer reads

- **Index-isolation guarantees.** A specification of what
  the retrieval index does and does not guarantee across
  tenants / consent scopes / authorisation levels. The
  context engineer's assembler reads these guarantees when
  deciding trust tags.
- **Serving-stack security configuration.** The authn/z
  policies the serving stack enforces; the context engineer
  must not assume anything the stack does not actually
  enforce.
- **Rate-limit and budget policies.** The platform-level
  limits that back the chapter-04 orchestrator policies.

### Cadence

- **Per-incident:** as per `ai-risk-engineer`, when a
  platform-rooted issue surfaces in the envelope, the
  context engineer provides audit evidence and routes.
- **Per-quarter:** an infra-security review of the data
  flows — what the context pipeline fetches, from where,
  with what authentication, with what retention.
- **Standing:** the trust-tag definitions and the retrieval
  policy are co-owned at the design level; a change by
  either side triggers a review by the other.

## Handoff 3 — `agentic-safety-engineer` (downstream, level 40)

### What they own

`agentic-safety-engineer` is the downstream role at the
frontier end of the agent-safety discipline. Scope:

- **Trajectory-level safety analysis for autonomous
  agents.** Long-horizon agent runs whose risk profile
  depends on the full trajectory, not just a single call.
- **Corrigibility and oversight.** Methods that ensure an
  autonomous agent remains open to correction and
  oversight across long runs.
- **High-stakes autonomy evaluation.** Agents that take
  real-world actions with significant consequences
  (financial, operational, physical) under limited human
  oversight.
- **Deceptive-alignment research.** Model behaviour that
  passes evaluation under scrutiny but fails under
  deployment.
- **Agent-safety cases.** The structured argument that a
  specific agent system is safe enough to deploy at a
  specific scope, co-authored with model-safety and
  governance functions.

### What the context engineer stays on

- The envelope, for single-call and short-session
  deployments. Mod-110 extends this to multi-step agent
  contexts; even there, the context-engineer altitude is
  the *engineering* of the envelope across turns, not the
  *safety case* for the autonomy.
- Chapter 05's ASR measurement, which is a floor, not a
  frontier posture.
- Chapter 06's guardrail stack as an operational layer.

The clear rule: if the deployment is *frontier-autonomy
grade* (long trajectory, real-world consequences, limited
oversight), the context engineer builds the envelope and
installs the hardening, but the safety case is
agentic-safety-engineer's.

### Artefact the context engineer produces

- **Envelope specification for the trajectory.** What slots
  the agent reads at each step, what trust tags apply, what
  tool scopes are in play, what memory the agent carries.
  Mod-110 ch. X picks this up in detail.
- **Per-call audit trail across the trajectory.** The
  chapter-07 audit shape, applied to every call in a
  trajectory, with a trajectory-level id that links them.
- **ASR + guardrail measurements on the trajectory.** The
  chapter-05 posture extended to trajectory-level attacks
  (mod-110 scope).

### Artefact the context engineer reads

- **The safety case.** The agentic-safety-engineer's
  structured argument that the agent is safe at a specific
  scope. The context engineer's envelope must satisfy the
  invariants the safety case depends on (e.g. "no
  side-effect tool executed without explicit user
  confirmation across the trajectory"; "no long-term memory
  carries content from this authority class").
- **Oversight hooks.** The interfaces by which a human
  overseer intervenes in the agent's trajectory. The
  envelope must not bypass or undermine these.

### Cadence

- **Per-deployment:** a frontier-autonomy deployment is a
  significant event. The context engineer's envelope goes
  through a review co-signed by agentic-safety-engineer.
- **Per-incident:** as per the other handoffs, context
  engineer provides the trajectory audit and routes.
- **Rarely per-PR:** most PR-level changes do not change
  the safety case. When they do (new side-effectful tool,
  new memory tier, wider trust tag), a specific review
  event is triggered.

### Why it is at level 40

Three reasons the handoff is deliberately far upstream from
mod-109:

1. **Methodology, not product posture.** Frontier-agent
   safety is a research-adjacent discipline; the
   methodology changes year to year.
2. **Stakes.** A safety case for an autonomous agent is a
   consequential artefact; it belongs with a role whose
   level reflects the accountability.
3. **Scope.** At level 40 the role has the breadth to
   co-sign across model, product, and governance; at the
   context-engineer altitude the breadth is narrower.

## The three failure modes the handoffs prevent

Spelled out as a check on the contracts:

### Failure A — the context engineer centralises

Symptom: the context engineer attempts to own red-team
programme, index isolation, and frontier agent safety
alongside envelope engineering. Result: nothing is done well;
the envelope ships late; the peers are out of the loop; the
compliance function cannot attest.

Prevention: the handoffs above explicitly route the peer /
downstream work. The context engineer ships the floor; the
peer ships the ceiling.

### Failure B — the context engineer abandons

Symptom: the context engineer treats security and governance
as "someone else's problem" and ships envelope changes
without ASR measurement, trust tagging, or audit trail.
Result: the peer is handed uninstrumented systems; red-team
can only run black-box; compliance cannot trace what
happened.

Prevention: chapters 04–07 are the engineering-altitude work
the context engineer explicitly owns. Shipping without them
is not an "efficiency choice"; it is a scope violation.

### Failure C — the peers do the same work twice

Symptom: the context engineer runs AgentDojo + InjecAgent and
the `ai-risk-engineer` runs the same benchmarks, reaching the
same numbers at different times. The cross-reference table
(chapter 08) is duplicated. Audit queries run twice.

Prevention: the artefacts named above (ASR report, guardrail
FP/FN sheet, provenance coverage summary, cross-reference
table) are *produced once and consumed by each peer in their
own way*. The context engineer produces; the peer reads and
extends; the context engineer reads the peer's extensions.
The chapter-10 pacing sheet names when each side's
production runs.

## A summary of the ownership map

```
                             mod-109 context engineer
                                       │
                 ┌─────────────────────┼─────────────────────┐
                 │                     │                     │
                 ▼                     ▼                     ▼
          envelope defence       red-team floor         governance slice
          (ch. 04)               (ch. 05, 06)           (ch. 07, 08)
                 │                     │                     │
                 │                     │                     │
                 ▼                     ▼                     ▼
       ┌─────────────────────────────────────────────────────────┐
       │ ai-risk-engineer (peer, L25, Governance)                │
       │ — red-team programme                                    │
       │ — risk register + treatment                             │
       │ — bias audit coordination                               │
       │ — regulatory engagement w/ counsel                      │
       └─────────────────────────────────────────────────────────┘
       ┌─────────────────────────────────────────────────────────┐
       │ ai-infra-security / security-learning (L35, downstream) │
       │ — model-weight supply chain                             │
       │ — serving-stack / index isolation                       │
       │ — model-extraction + eval-set exfil defence             │
       │ — cross-system threat modelling                         │
       └─────────────────────────────────────────────────────────┘
       ┌─────────────────────────────────────────────────────────┐
       │ agentic-safety-engineer (L40, downstream)               │
       │ — trajectory-level safety                               │
       │ — corrigibility / oversight                             │
       │ — high-stakes autonomy safety case                      │
       └─────────────────────────────────────────────────────────┘
```

## Summary

- Three ownership seams: `ai-risk-engineer` for the
  programme-grade red-team + risk + governance slice;
  `ai-infra-security` / `security-learning` for platform-scale
  infra and model-extraction defence; `agentic-safety-engineer`
  for frontier-agent safety methodology.
- Each handoff is bidirectional. The context engineer ships
  artefacts the peer consumes (ASR report, guardrail FP/FN,
  provenance coverage, audit trail, incident evidence); the
  peer ships artefacts the context engineer reads (attack
  catalogue, index-isolation guarantees, trajectory safety
  case).
- Three cadences: per-PR (engineering-altitude), monthly /
  quarterly (review cadence), per-incident (routed under
  the peer's lead with context engineer providing evidence).
- Three failure modes the contracts prevent: context engineer
  centralises (ships late, peers cut out); context engineer
  abandons (peers handed uninstrumented systems); peers
  duplicate work (same benchmarks run twice).
- Mod-109's role: produce the engineering-altitude
  envelope-shaped slice, route everything beyond that to
  the matching peer, stay in the conversation.

Chapter 10 picks up "did we ship it" — the five concrete
deliverables mod-109 produces, the quality bar on each, the
fourteen-hour pacing split, and the deferrals outward
summarised one last time.
