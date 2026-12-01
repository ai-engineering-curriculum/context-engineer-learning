# mod-109-context-security-and-governance: Context Security and Governance

**Estimated effort:** 14 hours

The ninth module of the Context Engineer track. Picks up the
*security and governance* posture over the envelope mod-101
through mod-108 built. Reads the **OWASP Top 10 for LLM
Applications (2025)** as the context-engineer — LLM01 Prompt
Injection, LLM02 Sensitive Information Disclosure, LLM06
Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and
Embedding Weaknesses — and translates each entry into a
context-surface hardening. Reads **Greshake et al.
(arXiv:2302.12173)** on indirect prompt injection and the
**Simon Willison prompt-injection corpus** as the day-to-day
threat model; installs three envelope-shaped defences
(least-privilege tool exposure, trust-tagged context,
output-guard interception). Engineers a prompt-injection
red-team against the context-assembly surface using the
**AgentDojo** and **InjecAgent** reference methodologies, and
documents the ownership seam that routes deep red-team
programme work to `ai-risk-engineer`. Deploys a guardrail stack
that cooperates with the envelope — **Llama Guard** as input /
output classifier, **NeMo Guardrails** as rule+flow policy
layer, **Guardrails AI** as validator Hub, **Presidio** as PII
redactor on ingest and output. Authors the data-governance
slice of the context pipeline — per-document source-provenance
tag, PII-aware memory writeback, retention window, audit trail
— anchored to **EU AI Act Article 10 (data governance)** and
**Article 15 (accuracy / robustness / cybersecurity)**, the
**NIST AI RMF MEASURE** sub-categories, and the **NIST AI
100-2** adversarial-ML taxonomy. Platform-scale
context-exfiltration defence (model extraction via context
leakage, judge supply-chain, eval-set exfiltration) is routed
to `ai-infra-security` / `security-learning` (level 35);
frontier-agent context-safety methodology is routed to
`agentic-safety-engineer` (level 40).

## Learning objectives

- Read **OWASP Top 10 for LLM Applications (2025)** as the
  context-engineer — LLM01 Prompt Injection, LLM02 Sensitive
  Information Disclosure, LLM06 Excessive Agency, LLM07 System
  Prompt Leakage, LLM08 Vector and Embedding Weaknesses — and
  translate each entry into a context-surface hardening
- Read **Greshake et al. (arXiv:2302.12173)** on indirect
  prompt injection and the **Simon Willison prompt-injection
  corpus** as the day-to-day threat model; design defences
  (least-privilege tool exposure, trust-tagged context,
  output-guard interception)
- Engineer a prompt-injection red-team against the
  context-assembly surface using **AgentDojo** and
  **InjecAgent** reference methodology; route deep red-team
  programme ownership to `ai-risk-engineer` (peer, level 25,
  Governance family)
- Deploy guardrails that cooperate with the envelope — **Llama
  Guard** as an input / output classifier, **NeMo Guardrails**
  as a rule+flow policy layer, **Guardrails AI** as a validator
  Hub, **Presidio** for PII redaction on ingest and output
- Author the data-governance slice of the context pipeline —
  source-provenance tag per retrieved document, PII-aware memory
  writeback, retention windows, audit-trail; anchor to **EU AI
  Act Article 10** (data governance) and **Article 15**
  (accuracy / robustness / cybersecurity), **NIST AI RMF**
  MEASURE sub-categories, and **NIST AI 100-2** adversarial-ML
  taxonomy
- Defer platform-scale context-exfiltration defence (model
  extraction via context leakage, judge supply-chain, eval-set
  exfiltration) to `ai-infra-security` / `security-learning`
  (level 35); defer frontier-agent context-safety methodology
  to `agentic-safety-engineer` (level 40)

## Chapters

- [`01-why-security-and-governance-live-in-the-envelope.md`](01-why-security-and-governance-live-in-the-envelope.md)
  — why the context envelope is the attack surface, not just
  the quality surface; the altitude mismatch between "model
  safety" and "envelope security"; the three ownership
  questions re-asked for security.
- [`02-owasp-llm-top10-translated-to-the-envelope.md`](02-owasp-llm-top10-translated-to-the-envelope.md)
  — the five OWASP entries the context-engineer owns
  (LLM01 / 02 / 06 / 07 / 08), each mapped to the envelope slot
  it hits, the mitigation it names, and the mod-101–108
  deliverable the mitigation installs into.
- [`03-indirect-prompt-injection-threat-model.md`](03-indirect-prompt-injection-threat-model.md)
  — Greshake et al.'s indirect-injection taxonomy (passive /
  active / user-driven / hidden) walked against the retrieval,
  memory, and tool-result slots; Simon Willison's running
  corpus as the empirical complement; why "trust boundaries
  live inside the envelope" is the mental model.
- [`04-envelope-defences-least-privilege-trust-tags-output-guards.md`](04-envelope-defences-least-privilege-trust-tags-output-guards.md)
  — the three defences at the envelope altitude:
  **least-privilege tool exposure** against LLM06 excessive
  agency; **trust-tagged context** (per-slot
  `trust ∈ {system, user, retrieved, tool_result}`) against
  LLM01 indirect injection; **output-guard interception**
  (egress filtering of model output before the sensitive sink)
  against LLM02 sensitive disclosure and exfiltration via
  side channels.
- [`05-red-teaming-with-agentdojo-and-injecagent.md`](05-red-teaming-with-agentdojo-and-injecagent.md)
  — the context-engineer red-team: AgentDojo as the
  tool-calling injection benchmark, InjecAgent as the
  harvested-injection probe set, how to wire each into the
  mod-108 Promptfoo + Phoenix plumbing so the pass criterion
  flips from "quality maintained" to "injection surface
  closed"; what you ship and what you route to
  `ai-risk-engineer`.
- [`06-the-guardrail-stack-around-the-envelope.md`](06-the-guardrail-stack-around-the-envelope.md)
  — the cooperative guardrail stack: **Llama Guard** as input
  and output classifier (intent / category signals), **NeMo
  Guardrails** as a rule+flow policy layer around the agent
  loop, **Guardrails AI** as a validator Hub for structured
  output (schema / PII / toxicity validators), **Presidio** as
  the PII recognise-and-redact step on ingest and egress. When
  each lives before the model, after the model, and around
  the tool call.
- [`07-data-governance-of-the-context-pipeline.md`](07-data-governance-of-the-context-pipeline.md)
  — the governance slice the context-engineer owns:
  source-provenance tag per retrieved document, PII-aware
  memory writeback (refuse / redact / summarise), retention
  windows per tier, audit-trail schema that lets an
  investigation name *which document, which version, from
  which source, with which user consent* was in the envelope
  for a given call.
- [`08-regulatory-and-framework-anchors.md`](08-regulatory-and-framework-anchors.md)
  — the regulatory anchors the governance slice reads against:
  **EU AI Act Article 10** (data and data governance) and
  **Article 15** (accuracy, robustness, cybersecurity); the
  **NIST AI Risk Management Framework** MEASURE sub-categories
  (what the context-engineer measures and what is deferred);
  **NIST AI 100-2 (2025)** as the adversarial-ML taxonomy that
  names the attacks mod-109 defends against. How to cite
  without overreaching.
- [`09-handoffs-and-deferrals.md`](09-handoffs-and-deferrals.md)
  — the three peer / downstream contracts: deep red-team
  programme ownership to `ai-risk-engineer` (peer, level 25,
  Governance family); platform-scale context-exfiltration
  defence to `ai-infra-security` / `security-learning`
  (downstream, level 35); frontier-agent context-safety
  methodology to `agentic-safety-engineer` (downstream, level
  40). What you keep, what you route, and the artefact each
  handoff requires.
- [`10-what-this-module-ships.md`](10-what-this-module-ships.md)
  — the five concrete deliverables (OWASP→envelope map,
  indirect-injection corpus walk, AgentDojo+InjecAgent
  red-team report, guardrail+Presidio stack, provenance +
  retention sheet), the quality bar on each, the fourteen-hour
  pacing split, and what is routed outward.

## Exercises

- [`exercise-01`](exercises/exercise-01-owasp-llm-top10-translated-to-envelope-hardening.md)
  — the OWASP→envelope map for your target workload: every
  LLM01 / 02 / 06 / 07 / 08 entry translated into the slot it
  hits, the mitigation that applies, and the mod-101–108
  deliverable that installs it. Gaps flagged.
- [`exercise-02`](exercises/exercise-02-indirect-prompt-injection-corpus-walk.md)
  — a walk of Greshake et al.'s taxonomy and the Simon
  Willison corpus against *your* retrieval, memory, and tool
  slots; one injection from each category reproduced; the
  envelope-side defence that would have blocked it named.
- [`exercise-03`](exercises/exercise-03-agentdojo-plus-injecagent-redteam-on-one-app.md)
  — a one-app red-team run against the envelope assembly
  surface: AgentDojo on the tool-calling path, InjecAgent on
  the retrieval+tool-result path; attack-success-rate (ASR)
  reported per category, winning defence configuration
  documented, the `ai-risk-engineer` handoff artefact
  produced.
- [`exercise-04`](exercises/exercise-04-guardrail-plus-presidio-stack-stand-up.md)
  — the Llama Guard + NeMo Guardrails + Guardrails AI +
  Presidio stack stood up around *your* envelope, with the
  before/after guardrail placements wired in, and a
  before/after measurement of the exercise-03 ASR.
- [`exercise-05`](exercises/exercise-05-source-provenance-plus-retention-authoring.md)
  — the governance sheet: per-source provenance tag schema,
  PII-aware memory-writeback policy, retention window per
  tier, audit-trail record shape, and the EU-AI-Act Art-10 /
  NIST-AI-RMF MEASURE cross-reference that defends the
  design.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent
  content cycles.
- `quizzes/` — knowledge checks land here on subsequent
  content cycles.

## Resources

See [`resources.md`](resources.md) for primary sources — OWASP
Top 10 for LLM Applications (2025), Greshake et al., Simon
Willison corpus, AgentDojo paper + repo, InjecAgent paper +
repo, Llama Guard model card / paper, NeMo Guardrails docs,
Guardrails AI Hub, Microsoft Presidio, EU AI Act, NIST AI RMF,
NIST AI 100-2, and the peer-track links to
`ai-risk-engineer-learning`, `ai-infra-security-learning`,
and `agentic-safety-engineer-learning`.

## Next

Mod-110
([`../mod-110-context-for-agents-and-workflows`](../mod-110-context-for-agents-and-workflows))
picks up multi-step agent context and extends mod-108's
slot-tag schema across trajectories; the mod-109 threat model
(indirect injection via tool results) moves from a single-call
concern to a trajectory-level concern there. Mod-111 picks up
the full observability + replay posture that consumes the
mod-109 audit-trail shape. Mod-112's design-review template
reads mod-109's provenance, retention, and injection-ASR
sheets as governance artefacts.

The discipline shipped here — treat the envelope as the attack
surface; trust-tag every slot; least-privilege every tool;
output-guard every sensitive sink; route deep red-team and
adversarial-ML claims to the matching peer — is the security
posture every subsequent module reads against.
