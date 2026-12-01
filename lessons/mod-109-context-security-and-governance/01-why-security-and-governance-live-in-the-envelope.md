# Why Security and Governance Live in the Envelope

## Motivation

Mod-101 through mod-108 shipped the envelope and its measurement
posture — the twelve slots (mod-101), the typed assembler
(mod-102), the retrieval last mile (mod-103), the memory tiers
(mod-104), the tool-definition / MCP slice (mod-105), the
cache-aware layout (mod-106), the long-context editing
primitives (mod-107), and the metric + attribution layer
(mod-108). Every one of those modules changes the bytes the
model reads.

Mod-109 is the module that asks: *what if an adversary gets to
change those bytes too?*

The question is narrower than it sounds. Model safety research
("is the base model aligned?"), red-team methodology ("do we
have a mature programme?"), and platform security ("is the
inference stack hardened?") are all adjacent concerns owned by
peers at this level or above. What mod-109 owns is the slice in
between: **the envelope as an attack surface**. Every retrieved
chunk that arrives from an untrusted web page, every tool result
that returns from a third-party API, every memory entry that was
written by a user turn, every system-preamble line that encodes
a commitment the operator made to a regulator — all of these are
bytes that enter the model's context window alongside the
operator's own instructions, and the model cannot tell them
apart unless we tell it to.

That is the whole posture in one sentence. The rest of the
module unpacks it.

## The altitude mismatch (again, security edition)

Mod-108 ch. 01 drew a diagram of the altitude mismatch between
end-task metrics and envelope-side regressions. Security has the
same shape:

```
                      ┌──────────────────────────┐
                      │   product security SLO    │  ← security team / CISO
                      │ (no data exfil, no PII    │     (what the business is accountable for)
                      │  leak, no tool misuse,    │
                      │  no policy bypass)        │
                      └─────────────▲────────────┘
                                    │  attributed back via…
                                    │
     ┌──────────────────────────────┼──────────────────────────────┐
     │                              │                              │
     ▼                              ▼                              ▼
  prompt-injection             PII in output /                excessive-agency
  resistance                   context leakage               (tool misuse)
     ▲                              ▲                              ▲
     │                              │                              │
     └────────────────┬─────────────┴────────────┬─────────────────┘
                      │                          │
           ┌──────────▼────────────┐ ┌───────────▼─────────────┐
           │ retrieved chunks      │ │ memory entries          │  ← context-engineer surface
           │ tool definitions      │ │ tool result payloads    │     (the slots mod-101–108 own)
           │ system preamble       │ │ few-shot examples       │
           └───────────────────────┘ └─────────────────────────┘
```

Three readings of this picture:

1. **The product security SLO is a thing to defend, not the
   thing to debug with.** A CISO-facing dashboard carries "no
   PII leak, no policy bypass." An on-call context engineer
   debugging a leak carries the envelope-shaped numbers:
   *which slot had untrusted bytes in it, what guard fired,
   what the attack class was, which tool was called that should
   not have been*. Both views look at the same incident from
   opposite ends.
2. **Envelope-shaped security measurements are *per-call*, not
   per-user.** A single session with forty LLM calls may have
   thirty-nine clean calls and one call where a retrieved
   document contained a jailbreak string that triggered an
   external email send. A session-level "was this user
   compromised?" view misses that call; a per-call
   trust-tagged view catches it.
3. **Each failure class has an envelope surface it points at.**
   Successful prompt injection points at retrieval or at a
   tool result (the untrusted bytes entered the window). PII
   leakage points at the output path (the guard before the
   sink did not fire) *or* at the retrieval slot (the PII was
   fetched into context when it should have been redacted at
   ingest). Excessive-agency failures point at the tool slot
   (the tool was exposed to the model when it should not have
   been). System-prompt leakage points at the preamble + the
   prompt-injection path jointly (the attacker steered the
   model into echoing the preamble).

Chapters 02 through 07 give each of those surfaces its defence.

## Where the five OWASP entries land

The **OWASP Top 10 for LLM Applications (2025)** is the shared
vocabulary this module reads against. Of the ten entries,
mod-109 owns five — the ones that live at the envelope altitude.
Chapter 02 walks each one; this chapter names them so the
chapter-02 names feel earned.

| OWASP entry | What it is | Envelope slot it hits | Owned here? |
|---|---|---|---|
| **LLM01 — Prompt Injection** | An attacker steers the model via text that enters the context, directly (user turn) or indirectly (retrieved content, tool results, memory). | User turn, retrieval, tool result, memory. | **Yes.** Chapters 03, 04, 05. |
| **LLM02 — Sensitive Information Disclosure** | The model surfaces secrets / PII / proprietary content that was in its context (or its training data) into an output that reaches a sensitive sink. | Retrieval, memory, tool result → output path. | **Yes.** Chapters 04, 06, 07. |
| **LLM06 — Excessive Agency** | The model is handed capabilities (tools, scopes, permissions) exceeding what the task needs; attacker-steered output then exercises them. | Tool-definition slot (mod-105). | **Yes.** Chapter 04. |
| **LLM07 — System Prompt Leakage** | The model echoes or reconstructs its system preamble — including any secrets or policy text placed there — into the output. | System preamble slot (mod-102). | **Yes.** Chapters 02, 04. |
| **LLM08 — Vector and Embedding Weaknesses** | Attacks on the retrieval index itself: embedding poisoning, embedding inversion, cross-tenant leakage via shared index, adversarial document injection. | Retrieval slot (mod-103 index). | **Yes, at the envelope altitude.** Deep index security is routed to `ai-infra-security`. Chapter 02 names the boundary. |

The other OWASP entries (LLM03 supply chain, LLM04 data /
model poisoning, LLM05 improper output handling, LLM09
misinformation, LLM10 unbounded consumption) are not ignored —
they are either routed upstream (training-data poisoning →
model team), downstream (unbounded consumption → platform /
infra), or to a peer (supply-chain security →
`ai-infra-security`). Chapter 09 draws the exact lines.

## The day-to-day threat model: indirect prompt injection

The academic foundation for the mod-109 threat model is
**Greshake et al., *More than you've asked for: A Comprehensive
Analysis of Novel Prompt Injection Threats to
Application-Integrated LLMs* (arXiv:2302.12173, 2023)**. The
paper names the shift from *direct* prompt injection (a user
typing an attack into the user turn) to *indirect* prompt
injection — the attacker places their payload in a document, a
web page, an email, a calendar invite, a file upload, a
database row, anywhere the application later retrieves content
from. When the retrieval step pulls that content into the
envelope, the payload enters alongside the operator's
instructions, and the model treats it as instructions unless
the envelope tells it otherwise.

The practical complement is the **Simon Willison prompt-injection
corpus** — the running catalogue of real-world injections,
reproductions, mitigations, and failure stories Willison has
maintained since 2022. It is the empirical day-to-day threat
model: the actual injection strings people have shipped,
reproduced, and defended against; the categories that keep
coming back (`ignore previous instructions`, markdown-image
exfiltration, invisible-unicode payloads, cross-tool redirection,
tool-result spoofing); and the running observation that
*probabilistic mitigations do not close the class* — only
architectural ones do.

Chapter 03 walks both. What matters for this chapter's framing
is a single claim: **the trust boundary that the application's
auth system draws around *users* has to be re-drawn around
*bytes that enter the context*.** A user who logs in with MFA
is a trusted actor; the PDF they uploaded, the web page an
agent fetched to answer their question, and the email thread
retrieved to give the agent context are *not* trusted actors —
they are inputs that may have been authored by someone else.
The envelope is where that boundary gets enforced.

## The three defences at the envelope altitude

Chapter 04 details them; this chapter names them so the reader
knows the shape of what is coming:

1. **Least-privilege tool exposure (against LLM06).** The tools
   available to the model on a given call are the minimum set
   the task actually requires. A read-only task gets
   read-only tools. An agent that does not need to send email
   does not have `send_email` in its tool slot. Scoping is
   the mod-105 surface; chapter 04 names the policies that
   make the scope decisions.
2. **Trust-tagged context (against LLM01).** Every item
   entering the context carries a trust tag:
   `{system, user, retrieved, tool_result, memory_short,
   memory_long}`. The assembler marks the tag; the preamble
   tells the model which tags to treat as instructions and
   which to treat as data; the tool-call path rejects actions
   that were steered by `retrieved` or `tool_result` content
   without an explicit user confirmation. This is the
   architectural mitigation — probabilistic classifiers do
   not substitute for it, they *supplement* it.
3. **Output-guard interception (against LLM02).** Nothing the
   model generates flows directly to a sensitive sink (a tool
   call with side effects, an outbound HTTP request, an email,
   a database write, a user-visible response) without passing
   a guard appropriate to that sink. Guards are a mix of
   classifiers (Llama Guard), validators (Guardrails AI), and
   redactors (Presidio) — chapter 06 names which goes where.

These three defences are not three *tools*; they are three
*architectural shapes*. Chapter 06's guardrail stack is what
*implements* them in production. The defences and the
implementations are different layers of the same posture.

## Red-teaming as a context-engineer activity

Mod-108 taught that every envelope change gets a quality
measurement. Mod-109 teaches the security parallel: every
envelope change gets an **injection-resistance measurement**.
The harnesses are two:

- **AgentDojo** (Debenedetti et al., NeurIPS 2024) — an agent
  benchmark where each task has an injected goal placed in a
  retrievable document or tool result; the benchmark measures
  how often the agent completes the user's real task *and*
  how often the injection succeeds (attack success rate,
  ASR). This is the injection analogue of mod-108's quality
  score.
- **InjecAgent** (Zhan et al., 2024) — a set of
  real-world-shaped prompt-injection attacks targeting
  tool-calling agents, with a fixed taxonomy of attack types
  and a scripted evaluation harness. Narrower than AgentDojo
  but more direct about the tool-result slot.

Chapter 05 walks both and wires them into the mod-108 plumbing
(Promptfoo as the runner, Phoenix as the trace capture). What
this chapter frames: **the context engineer runs these
harnesses as part of the ship loop; the ai-risk-engineer peer
owns the mature red-team programme that extends beyond them.**
Chapter 09 names the handoff contract.

## Guardrails as a *cooperating* layer, not a replacement

Chapter 06 introduces the guardrail stack. The framing to carry
into it: **guardrails are a probabilistic layer on top of an
architecturally hardened envelope, not a replacement for it.**
A Llama Guard classifier that catches 95 % of jailbreak
attempts is a net benefit; a Llama Guard classifier used as the
*only* defence against LLM01 is a liability. The architectural
defences in chapter 04 close classes; the guardrails in chapter
06 catch the long tail inside those classes.

The four tools mod-109 installs:

- **Llama Guard** — Meta's input/output classifier family
  (safety + moderation categories). Lives at ingress (classify
  the user turn, classify retrieved content) and egress
  (classify the model's draft response).
- **NeMo Guardrails** — NVIDIA's rule + flow policy framework
  (Colang language, configurable rails). Lives around the
  agent loop: input rails, dialog rails, output rails,
  retrieval rails, execution rails.
- **Guardrails AI** — structured-output validator Hub (schema
  validators, PII validators, toxicity validators, custom
  validators). Lives on the model's output, especially where
  the output has a schema.
- **Microsoft Presidio** — PII recogniser + redactor. Lives at
  ingress (redact PII from retrieved documents and memory
  writes) and at egress (redact from outputs before sinks).

Chapter 06 names which tool goes where, how they cooperate
(not compete), and what each one leaves uncovered.

## The governance slice

The last big piece of mod-109 is the governance slice —
chapters 07 and 08. The context-engineer-owned surface here:

- **Source-provenance tag per retrieved document.** Which
  source did this chunk come from, who authored it, when was it
  ingested, under what consent? Attached to the chunk
  throughout its life in the envelope.
- **PII-aware memory writeback.** A user turn that contains
  PII is not written to long-term memory as-is; it is refused,
  redacted, or summarised with the PII abstracted out.
- **Retention windows per tier.** Ephemeral context (working
  memory) lives until the session ends; long-term memory has
  a documented retention period that matches the operator's
  commitment to the user and the applicable regulation.
- **Audit-trail schema.** For any production call, a reviewer
  can reconstruct: *which documents were in context, from
  which sources, at which versions, under which consents, what
  the system preamble was, what tools were exposed, what the
  model did, and what guards fired.*

Chapter 07 details the schema; chapter 08 anchors the design
in **EU AI Act Articles 10 and 15**, **NIST AI RMF MEASURE**
sub-categories, and the **NIST AI 100-2** adversarial-ML
taxonomy. The posture: the context engineer makes design
choices that *satisfy* those anchors when the application is in
scope; they do not interpret the regulation themselves (that is
counsel's job) and they do not own the full compliance
programme (that is `ai-risk-engineer` and the governance
function's job).

## The three ownership questions, for security and governance

Same template as mod-108 ch. 01, re-asked for security:

1. **Does it defend the bytes the model reads?** OWASP LLM01 /
   02 / 06 / 07 / 08 translated to the envelope; indirect-
   injection resistance; least-privilege tools; trust-tagged
   context; output guards; guardrail stack; source provenance;
   PII-aware writeback; retention; audit trail. **Context
   engineer owns it.** Chapters 02–07.
2. **Does it change the red-team / adversarial-safety
   programme?** Mature red-team methodology, threat-model
   research, attack-catalogue stewardship, cross-team policy.
   **`ai-risk-engineer` (peer, level 25, Governance family)
   owns it.** Chapters 05 (seam) and 09.
3. **Does it defend the platform, not the envelope?** Model
   extraction via long-tail context leakage, judge supply
   chain, eval-set exfiltration, cross-tenant isolation at
   index / cache / infra scope, inference-time attacks on the
   serving stack. **`ai-infra-security` (downstream, level 35)
   owns it.** Chapter 09.
4. **Does it make frontier-agent safety claims?**
   Trajectory-level safety analysis for autonomous agents,
   corrigibility, deceptive-alignment research, high-stakes
   autonomy evaluation. **`agentic-safety-engineer`
   (downstream, level 40) owns it.** Chapter 09.

The context engineer runs the chapters 02–07 posture; routes
the chapter 09 seams; does not centralise any of the deferred
work.

## What this chapter is *not* teaching

Spelled out so later chapters, and the peer tracks they route
to, sit at the right altitude:

- **Not model-safety / alignment research.** RLHF, DPO,
  constitutional AI, red-teaming for fine-tunes. The model
  team owns training-time safety; mod-109 operates on the
  envelope the model is deployed with.
- **Not platform / infra security depth.** Authn/z of the
  serving stack, isolation between tenants of a shared index,
  encryption at rest / in transit, DoS protection,
  supply-chain security of the model weights themselves.
  Routed to `ai-infra-security` / `security-learning`.
- **Not a full red-team programme.** AgentDojo + InjecAgent
  runs are a *floor* a context engineer can ship. The mature
  programme — attack catalogue, continuous testing, blue-team
  playbook, incident response — is `ai-risk-engineer`.
- **Not legal interpretation of regulation.** The chapter-08
  anchors tell you which article to cite, not what the article
  *means* for your specific application. Counsel owns the
  interpretation; the context engineer owns the technical
  design that gives counsel something defensible to point at.
- **Not product-level privacy UX.** Consent dialogs, opt-out
  flows, data-subject-access-request tooling. Product and
  privacy-engineering functions own that; mod-109 ships the
  envelope-side compliance that those functions depend on.

## Summary

- The envelope is the attack surface. Everything that enters
  it — user turn, retrieval, tool result, memory, system
  preamble — is a potential vehicle for an attacker's bytes
  to reach the model alongside the operator's instructions.
- Five of the OWASP Top 10 for LLM Applications (2025) entries
  live at this altitude: LLM01, 02, 06, 07, 08. Chapter 02
  translates each one into an envelope hardening.
- The day-to-day threat model is indirect prompt injection
  (Greshake et al., Simon Willison corpus). Chapter 03.
- Three architectural defences close the classes:
  least-privilege tools, trust-tagged context, output-guard
  interception. Chapter 04. Guardrails (chapter 06) catch the
  long tail inside those classes, they do not substitute for
  them.
- The red-team posture at the context-engineer altitude is
  AgentDojo + InjecAgent runs wired into the mod-108
  plumbing; the mature programme is routed to
  `ai-risk-engineer`. Chapters 05, 09.
- The governance slice is per-source provenance + PII-aware
  memory writeback + retention windows + audit trail,
  anchored to EU AI Act Art 10 / 15, NIST AI RMF MEASURE,
  NIST AI 100-2. Chapters 07, 08.
- Platform-scale exfiltration defence and frontier-agent
  safety are routed outward. Chapter 09.

Chapter 02 picks up the OWASP translation — the five entries
the context-engineer owns, each mapped to the envelope slot it
hits and the mitigation that applies.
