# What This Module Ships

## Motivation

Mod-109 translated the OWASP Top 10 into envelope hardening
(ch. 02), installed the indirect-injection threat model (ch.
03), shipped the three architectural defences (ch. 04),
measured injection resistance with AgentDojo + InjecAgent
(ch. 05), stood up the guardrail stack (ch. 06), authored the
governance slice (ch. 07), anchored it all to EU AI Act / NIST
AI RMF / NIST AI 100-2 (ch. 08), and drew the three handoff
contracts (ch. 09).

This chapter is the "did we ship it" chapter. It names the
five concrete artefacts a peer can inspect, the quality bar
on each, the fourteen-hour pacing split, and the deferrals
outward.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **OWASP→Envelope hardening map.** Every LLM01 / 02 / 06 / 07 / 08 entry translated into the slot it hits, the mitigation that applies, and the mod-101–108 deliverable that installs it. Gaps flagged. Delivered as a table + reading. | Exercise 01 | Design-review artefact for every subsequent envelope PR; input to project-103's security sign-off. |
| 2 | **Indirect-injection corpus walk.** Greshake et al.'s four categories (passive / active / user-driven / hidden) walked against *your* retrieval, memory, and tool slots; one injection from each category reproduced in your workload; the envelope-side defence that would block each named. | Exercise 02 | The threat model the chapter-04 implementation defends against; input to the ASR harness attack set in exercise 03. |
| 3 | **AgentDojo + InjecAgent red-team report.** A baseline and a hardened-envelope ASR per category on both harnesses; the top 5 attacks that still succeed against the hardened envelope, each with a one-line reading; noise-band estimate; deferrals named. Aligned to NIST AI 100-2 attack vocabulary where possible. | Exercise 03 | The per-PR CI gate; the `ai-risk-engineer` handoff artefact. |
| 4 | **Llama-Guard + NeMo-Guardrails + Guardrails-AI + Presidio stack.** The four tools wired at their proper layers around your envelope; before/after measurement of the exercise-03 ASR *and* the benign-task false-positive rate; net latency and token cost added. | Exercise 04 | The operational guardrail layer that runs around every production envelope; input to the mod-106 budget sheet. |
| 5 | **Provenance + retention sheet.** Per-document provenance tag schema, PII-aware memory-writeback policy table, retention windows per tier, audit-trail record schema, and the chapter-08 cross-reference table (EU AI Act Art. 10 / 15, NIST AI RMF MEASURE sub-categories, NIST AI 100-2 attack types) that defends each artefact. | Exercise 05 | The governance posture that `ai-risk-engineer`, counsel, and the compliance function read; input to project-103's governance review. |

Each deliverable is scoped so a peer who has read mod-101
through mod-109 can clone the repo, swap in a new workload, and
have the pipeline produce the same five artefacts end-to-end.

## Quality bar

Same shape as mod-108's, extended for security + governance
specifics:

- **Readable by a peer.** A reviewer who did not sit next to
  you can read deliverable 1 and name three gaps in the
  current envelope; read deliverable 3 and name the top
  injection category that still succeeds; read deliverable 5
  and defend the retention policy against an Art. 10
  challenge.
- **Measured, not asserted.** No claim of "ASR went down"
  without the per-attack sheet and a noise-band reading next
  to it. No claim of "this satisfies Art. 15" — that is
  counsel's attestation, not an engineering claim.
- **Audit-dated and version-pinned.** Every result carries
  capture date, model id, judge id, harness versions,
  dataset tag, regulation version, and repo SHA. A result
  without pins is not a measurement; a regulatory anchor
  without a version is not a citation.
- **Baseline-aware.** Every ASR delta cites the baseline it
  was computed against. A number without a baseline is a
  starting point, not a measurement.
- **Noise-band aware.** As per mod-108 ch. 06: the ASR
  numbers have judge / sandbox stochasticity; the
  threshold-band is measured, not guessed.
- **Guardrail false-positive-aware.** The guardrail stack is
  assessed against *both* FN (did the guard catch attacks)
  and FP (did it block benign traffic). A guardrail with a
  high FP rate is a product bug.
- **Provenance-complete where it matters.** Deliverable 5's
  provenance tag is on **every** document feeding the
  retrieval index as of the capture date. "Coverage is 95
  %" is a starting point for a backfill, not a stopping
  point.
- **Peer-routed, not centralised.** Any claim that reaches
  outside the envelope-engineering scope — a compliance
  attestation, an adaptive-adversary claim, a
  cross-system threat-model claim, a frontier-autonomy
  safety case — is co-signed by the matching peer per
  chapter 09.

A self-check round-trip: give deliverables 1, 3, and 5 to a
peer. Have them (a) read the OWASP map and name the top two
unhardened slots in your envelope; (b) read the ASR report
and name the attack category where the chapter-04 defence
contributed most; (c) read the provenance + retention sheet
and defend the chapter-08 cross-reference. Twenty minutes,
fresh clone, each round-trip succeeds → the module is
shippable.

## Pacing — the fourteen-hour split

| Hours | Activity | Deliverables touched |
|---|---|---|
| 0–2  | Read chapters 01 + 02. Author the OWASP → envelope map for your target workload; flag gaps. | Deliverable 1 draft. |
| 2–4  | Read chapter 03. Walk Greshake et al.'s four categories against your workload; reproduce one of each. | Deliverable 2. |
| 4–6  | Read chapter 04. Install chapter-04 defences in a branch of your workload: trust-tag the envelope, add tool-call gating, add the output-guard interception hooks. | Branch prep for deliverables 3 + 4. |
| 6–8  | Read chapter 05. Install AgentDojo + InjecAgent; run against baseline and hardened branches; record per-category ASR. | Deliverable 3. |
| 8–10 | Read chapter 06. Stand up Llama Guard + NeMo Guardrails + Guardrails AI + Presidio at their proper layers; re-run ASR *and* measure benign-task FP rate. | Deliverable 4. |
| 10–12 | Read chapter 07. Author the provenance schema, writeback policy, retention policy, and audit-trail shape for your workload; apply to the hardened branch. | Deliverable 5 draft. |
| 12–14 | Read chapters 08 + 09. Complete the chapter-08 cross-reference table with specific regulation versions; package the deliverable-3 report in the chapter-09 `ai-risk-engineer` handoff shape. | Deliverable 5 finish; handoff packaging. |

Three rules the split enforces:

- **Deliverable 1 first.** The OWASP map is the lens the rest
  of the module reads through; it is cheap to produce (one
  table) and it drives every subsequent decision.
- **The architecture (deliverable 3's hardened branch) ships
  before the guardrails (deliverable 4).** Guardrails are a
  layer on top of a hardened envelope, not a substitute.
  Measuring the stack with the chapter-04 defences off would
  attribute too much credit to the guardrails.
- **Governance (deliverable 5) runs in the last third.** The
  earlier work needs to be done before the cross-reference
  table is meaningful; the chapter-08 anchors read against
  the chapter-04 + 07 artefacts, not against the empty state.

## Not shipped by this module (and why)

Spelled out so the module does not creep into adjacent tracks:

- **Mature red-team programme.** AgentDojo + InjecAgent are a
  *floor*. The attack-catalogue stewardship,
  adaptive-adversary research, continuous programme,
  blue-team playbook, and incident-response leadership are
  **deferred to** `ai-risk-engineer` (peer, level 25,
  Governance family). Chapter 09 is the contract.
- **Platform / infra security.** Model-weight supply chain,
  signed-ingestion pipelines, cross-tenant index isolation,
  serving-stack authn/z, model-extraction defence,
  eval-set exfiltration defence, DoS and abuse mitigation,
  cross-system threat modelling. **Deferred to**
  `ai-infra-security` / `security-learning` (downstream,
  level 35). Chapter 09 is the contract.
- **Frontier-agent safety methodology.** Trajectory-level
  safety analysis, corrigibility, high-stakes autonomy
  safety cases, deceptive-alignment research. **Deferred
  to** `agentic-safety-engineer` (downstream, level 40).
  Chapter 09 is the contract.
- **Legal interpretation of regulation.** Which specific
  articles apply to which specific deployments; what a
  given article *requires* for a given use case; the
  compliance attestation itself. **Deferred to counsel**
  and the compliance / privacy function. Mod-109 provides
  the artefacts; mod-109 does not attest.
- **Bias audits.** Dataset-level bias assessments, fairness
  evaluations, mitigation strategies. **Deferred to**
  `ai-risk-engineer` (coordination) and `ai-eval-engineer`
  (methodology). The provenance record is the data lineage
  input they consume.
- **Model-safety / alignment work.** RLHF, DPO, constitutional
  AI, pre-training safety, red-teaming for fine-tunes. The
  model team's territory.
- **Prompt-text safety wording.** Refusal-message copy,
  safety-notice UX, consent-dialog wording. The
  `prompt-engineer` peer's territory, not the
  context-engineer's.
- **Product privacy UX.** Consent flows, data-subject-access-
  request tooling, user-visible disclosures. Product + privacy
  engineering function.

## Integration back into the track

Where mod-109 plugs into the rest of the Context Engineer
curriculum:

- **Backward (what mod-109 reads).** The twelve-slot inventory
  (mod-101) is the surface the chapter-02 OWASP map reads
  against. The typed assembler (mod-102) is where the trust
  tag and provenance tag are set. The retrieval slice
  (mod-103) supplies the provenance at ingest. The memory
  tiers (mod-104) are the subject of the chapter-07 writeback
  policy. The tool-def slice (mod-105) is the surface the
  chapter-04 least-privilege policy acts on. The budget sheet
  (mod-106) accommodates the guardrail-call cost from
  chapter 06. The long-context primitives (mod-107) are what
  the chapter-05 harnesses pressure-test against. The
  attribution layer (mod-108 ch. 05) extends with chapter-05
  injection tags. The CI gate (mod-108 ch. 06) extends with
  chapter-05 ASR thresholds.
- **Forward (what mod-109 feeds).** Mod-110's multi-step
  agent work inherits the chapter-04 trust-tag architecture
  and extends it across trajectories. Mod-111's
  observability + replay posture reads the chapter-07
  audit-trail shape as the persistence layer. Mod-112's
  design-review template consumes the ch-08 cross-reference
  table and the ch-05 ASR report as governance artefacts.
- **Project integration.** Project-101 (context envelope for
  one feature) ships deliverables 1 + 3 as co-deliverables.
  Project-102 (memory + tools + retrieval agent) adds
  deliverables 4 + 5 for the agent's tool surface and memory
  tier. Project-103 (end-to-end context package) ships all
  five with the chapter-09 handoff contracts documented.

## The one-sentence summary of mod-109

> The envelope is the attack surface and the governance
> surface; mod-109 translates OWASP + Greshake into architectural
> defences, measures them with AgentDojo + InjecAgent, backs
> them with a cooperating guardrail stack, authors provenance
> + retention + audit as the governance slice, anchors it
> all to EU AI Act / NIST, and routes the programme-grade,
> platform-grade, and frontier-grade work to the matching
> peers.

## Summary

- Five concrete deliverables: an OWASP → envelope hardening
  map, an indirect-injection corpus walk, an AgentDojo +
  InjecAgent red-team report, a Llama Guard + NeMo Guardrails
  + Guardrails AI + Presidio stack, and a provenance +
  retention + audit sheet with the regulatory cross-reference.
- Each deliverable is version-pinned, baseline-aware,
  noise-band-aware, false-positive-aware, and
  peer-route-aware.
- Fourteen hours split: OWASP map first, threat-model walk
  second, chapter-04 architecture before chapter-05
  measurement, guardrails after architecture, governance in
  the last third.
- Four families of work are *not* shipped and routed to
  peers: mature red-team programme (→ `ai-risk-engineer`),
  platform / infra security (→ `ai-infra-security`),
  frontier-agent safety methodology (→
  `agentic-safety-engineer`), legal interpretation (→
  counsel).
- The mod-109 role: produce the envelope-shaped security +
  governance posture at engineering altitude, route rigorous
  claims to the matching peer, and gate every envelope PR on
  a measured injection-resistance delta alongside the
  measured quality delta.

With mod-109 shipped, mod-110 picks up multi-step agent
contexts and extends the mod-109 trust-tag + audit-trail
posture across trajectories; mod-111 picks up the full
observability + replay posture on the same audit-trail shape;
mod-112 reads mod-109's ASR report and cross-reference table
as governance artefacts in the design-review template. The
discipline shipped here — treat the envelope as the attack
surface, trust-tag every slot, least-privilege every tool,
output-guard every sensitive sink, author provenance + retention
+ audit, and route everything beyond engineering altitude —
is the security posture every subsequent module reads
against.
