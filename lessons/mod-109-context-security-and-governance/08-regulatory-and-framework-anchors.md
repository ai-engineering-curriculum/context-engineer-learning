# Regulatory and Framework Anchors

## Motivation

Chapter 07 shipped four technical artefacts: per-document
provenance, PII-aware memory writeback, retention windows per
tier, and an audit-trail record shape. Chapter 08 anchors those
artefacts in the regulatory and framework language a design
review, a security questionnaire, or an audit will cite.

Three bodies of text a context engineer should be able to
reference by name:

- **EU AI Act (Regulation (EU) 2024/1689)** — the EU's
  binding regulation for AI systems. Article 10 covers data
  and data governance; Article 15 covers accuracy, robustness,
  and cybersecurity. Both apply to **high-risk AI systems**
  as defined in Annex III and the related Articles. The
  Act's phased application started 2 August 2024; the
  high-risk-system obligations are phased in through 2026.
  (See resources.md for the exact article text; verify
  against the Official Journal at capture date.)
- **NIST AI Risk Management Framework (AI RMF 1.0)** —
  NIST's voluntary framework for managing AI risk.
  Organises work into four core functions: GOVERN, MAP,
  MEASURE, MANAGE. The MEASURE function is the one a
  context engineer's technical posture reads most directly
  against. Companion materials (AI RMF Playbook,
  Generative-AI Profile NIST AI 600-1) extend the framework
  for generative applications.
- **NIST AI 100-2 (2025) — *Adversarial Machine Learning: A
  Taxonomy and Terminology of Attacks and Mitigations*.**
  NIST's reference taxonomy for adversarial-ML attacks,
  including the generative-AI-specific additions (prompt
  injection, model theft via query, membership inference).
  The taxonomy the mod-109 threat model names its attacks
  against.

The posture of this chapter: **cite accurately, do not
overreach.** A context engineer is not counsel; a context
engineer does not opine on whether a system is "AI Act
compliant" or "RMF-conformant." A context engineer *can*
point at a design and say: "this provenance record exists in
order to satisfy the Art. 10 requirement for traceability of
training data and data used in operation; counsel will want
to confirm whether our use case falls under the high-risk
category; here is where to find the record if they conclude
it does."

## The posture: how a context engineer cites regulation

Three rules the chapter installs:

1. **Cite the specific article or sub-category, not the
   framework.** "NIST AI RMF" is too broad. "NIST AI RMF
   MEASURE 2.6 (deployed system performance)" or a specific
   AI RMF Playbook sub-category is citable. "EU AI Act" is
   too broad; "EU AI Act Art. 10(3) (quality criteria for
   training, validation, and testing data)" is citable.
2. **Cite the article; let counsel interpret.** A context
   engineer's claim is "this design artefact *supports* the
   requirements in this article." It is not "this design
   *satisfies* the requirement." Interpretation is counsel's.
3. **Pin the version.** The EU AI Act was adopted in 2024 and
   phases in through 2027; its implementing acts and
   harmonised standards continue to publish. The NIST AI RMF
   is at version 1.0 (January 2023), with the generative-AI
   profile (AI 600-1) added in 2024. NIST AI 100-2 was
   updated in 2025. Every citation captures the version +
   date at authoring time.

With these rules in hand, the chapter walks each anchor and
the artefacts it supports.

## EU AI Act — Article 10 (Data and data governance)

### What the article covers

Article 10 of the EU AI Act, applicable to high-risk AI
systems, requires that training, validation, and testing
datasets (and, in operation, the data processed) be subject to
*data-governance and management practices* appropriate to the
system's intended purpose. These practices address, among
others:

- Design choices for the data.
- Data collection processes and provenance.
- Data preparation and processing.
- Assumptions about the information the data represents.
- Assessment of availability, quantity, and suitability.
- Examination of possible biases.
- Appropriate measures to identify, prevent, and mitigate
  biases.
- Identification of gaps and shortcomings.
- Processing of special categories of personal data (with
  the Art. 10(5) safeguards).

The bullets above summarise the data-governance and
management practices named in Art. 10(2) of Regulation (EU)
2024/1689; Art. 10 runs through six numbered paragraphs
covering, in order, the overall quality-criteria requirement
(1), governance practices (2), representativeness and error
criteria (3), characteristics of the operating context (4),
processing of special categories of personal data (5), and
non-training-based systems (6). Verify against the Official
Journal text when citing.

The article is about *data governance over the lifecycle* — not
just at training, not just at inference, but across both. In a
context-engineered system, "data processed in operation"
plainly includes the retrieval corpus, user content fed to
memory, tool-result content ingested into context, and the
preamble.

### Which chapter-07 artefacts anchor to it

| Art. 10 topic | Mod-109 ch. 07 artefact |
|---|---|
| Data collection processes and provenance | **Source-provenance tag** per retrieved document: records author, ingest timestamp, source authority, consent scope. |
| Data preparation and processing | **Normalisation record** in the provenance (which transforms ran at ingest, for which an auditor can cross-check against the ingest pipeline). |
| Assessment of availability, quantity, suitability | **Per-retrieval metadata** (chunk count, authority mix) logged at call time. |
| Examination of possible biases | Routed to `ai-risk-engineer` and eval teams; the provenance record provides the input they need (which sources dominate retrieval for which queries). |
| Appropriate measures to identify / prevent / mitigate biases | Routed; the context engineer provides the data lineage, not the mitigation decisions. |
| Processing special categories of personal data | **PII-aware memory writeback** policy with per-entity dispositions. |

The pattern: the context engineer's artefacts *supply the
evidence* that the Art. 10 obligations can be satisfied; the
compliance function *determines whether they are* for a given
high-risk classification.

### What this does not claim

The provenance + writeback artefacts do not themselves attest
compliance. A full Art. 10 compliance posture includes bias
audits, representativeness assessments, and documented
data-governance practices in addition to the technical lineage
layer. Chapter 09 names the routing.

## EU AI Act — Article 15 (Accuracy, robustness, cybersecurity)

### What the article covers

Article 15, also applicable to high-risk AI systems, requires
systems to be designed and developed such that they achieve
appropriate levels of **accuracy, robustness, and
cybersecurity**, consistent throughout the lifecycle. Specific
expectations include:

- Levels of accuracy and relevant metrics declared in the
  accompanying instructions for use.
- Robustness against errors, faults, or inconsistencies.
- Resilience against attempts by third parties to alter use
  or performance by exploiting system vulnerabilities.
- Technical solutions to prevent or control attacks trying to
  manipulate the model (data poisoning, model poisoning,
  adversarial examples, confidentiality attacks, model
  flaws) — the text explicitly names these in the current
  published version.

The AI-specific attack types above (data poisoning, model
poisoning, adversarial examples / model evasion,
confidentiality attacks, model flaws) are the ones enumerated
in Art. 15(5) of Regulation (EU) 2024/1689; verify the exact
wording against the Official Journal when citing.

### Which chapter-02–07 artefacts anchor to it

| Art. 15 topic | Mod-109 artefact |
|---|---|
| Accuracy and declared metrics | Mod-108 context-shaped metric set (precision, recall, faithfulness, sufficiency) as the engineering baseline; the model provider's own accuracy claims as the declared metric. |
| Robustness against inconsistency / fault | Chapter 04 architectural defences (trust tags, output guards); chapter 06 guardrail stack. |
| Resilience against third-party alteration | Chapter 04 trust-tag defence against LLM01; chapter 06 output-guard stack. |
| Technical solutions against data poisoning, adversarial examples, confidentiality attacks | **Chapter 04** (envelope-side); **Chapter 05** (measurement via AgentDojo + InjecAgent); **Chapter 06** (guardrails); **NIST AI 100-2** as the taxonomy naming the attacks defended against. |
| Lifecycle consistency | **Chapter 07 audit trail** carries the lifecycle record; **CI gate** (chapter 05) enforces consistency across changes. |

Reading: Article 15 is the article that most of chapters
02–06 anchors to. The full defence-in-depth posture mod-109
installs — architecture + measurement + guardrails + audit —
is the context engineer's contribution to the Art. 15
requirements. The declaration of accuracy metrics and the
overall compliance attestation are compliance-function
responsibilities.

## NIST AI Risk Management Framework — the MEASURE function

### What the framework covers

NIST AI RMF 1.0 organises AI risk-management work into four
core functions:

- **GOVERN** — organisational policies, roles,
  accountabilities.
- **MAP** — understanding the context and risks of the
  system.
- **MEASURE** — quantitative and qualitative assessment of
  risks.
- **MANAGE** — ongoing risk response and mitigation.

Each function has **categories** (two-letter codes, e.g.
MEASURE 1, MEASURE 2, …) and **sub-categories** (numbered,
e.g. MEASURE 2.6, MEASURE 2.7, …). The AI RMF Playbook gives
suggested actions per sub-category; the Generative-AI Profile
(**NIST AI 600-1**, 2024) extends the categories to
generative-AI-specific risks.

The `MEASURE X.Y` sub-category numbering reflects AI RMF 1.0
(NIST AI 100-1, January 2023) plus the Generative-AI Profile
(NIST AI 600-1, July 2024); the Playbook's 72 core
sub-categories currently carry stable numbering, but re-check
the mapping if NIST publishes a revision.

### Which sub-categories the context engineer reads against

Not all of MEASURE belongs to the context engineer. The ones
that most closely correspond to mod-109 deliverables:

| MEASURE sub-category (area) | Mod-109 posture |
|---|---|
| Suitable methods / metrics identified and applied | Mod-108 context-shaped metric set; chapter 05 ASR per category. |
| AI system evaluated regularly (pre- and post-deployment) | Mod-108 eval-gated CI; chapter 05 ASR gate. |
| Trustworthiness characteristics — robustness, security | Chapters 02–06; the posture as a whole. |
| Trustworthiness characteristics — privacy | Chapter 07 governance slice (provenance, PII writeback, retention, audit). |
| Trustworthiness characteristics — fairness | Routed outward — bias assessment is `ai-risk-engineer` + eval function. |
| Measurement of potential adverse impacts | Chapter 05 ASR + chapter 06 guardrail false-positive rate. |
| Feedback and change management | CI gate (chapter 05) + audit trail (chapter 07). |

The context engineer's MEASURE contribution: the technical
measurements on the envelope (quality, injection resistance,
guardrail false-positive rate, provenance coverage, retention
compliance). The organisational-level MEASURE activities
(risk register, treatment plans, acceptance criteria) are
`ai-risk-engineer` and the governance function.

### AI 600-1 — the Generative-AI Profile

The Generative-AI Profile extends AI RMF 1.0 with twelve
generative-AI-specific risks (CBRN info, confabulation,
dangerous content, data privacy, environmental, human-AI
configuration, information integrity, information security,
IP, obscene content, value chain and component integration).
Several of these directly map to mod-109 artefacts:

- **Confabulation** (hallucination) → mod-108 faithfulness.
- **Data privacy** → chapter 07 governance slice.
- **Information security** → chapters 02–06 security
  posture.
- **Value chain and component integration** → OWASP LLM03
  supply chain, routed to `ai-infra-security`.

The AI 600-1 document is useful as a *vocabulary* a context
engineer can use to describe what their artefacts cover; it
is not itself a requirement to satisfy (the RMF is
voluntary).

## NIST AI 100-2 — the adversarial-ML taxonomy

### What the document is

**NIST AI 100-2, *Adversarial Machine Learning: A Taxonomy
and Terminology of Attacks and Mitigations*** is NIST's
reference taxonomy for adversarial-ML threats. The 2025
revision expands on earlier versions with:

- A classification of attacks by attacker goal (availability,
  integrity, privacy), capability (white-box / black-box /
  gray-box), and knowledge (chosen input, chosen model
  state, etc.).
- Specific coverage of **generative-AI attacks**, including
  prompt injection (direct and indirect), model extraction
  via query, membership inference, training-data extraction.
- Named mitigations and a mapping of threat types to
  mitigation classes.

The current revision at authoring time is **NIST AI
100-2e2025**, *Adversarial Machine Learning: A Taxonomy and
Terminology of Attacks and Mitigations*, published March 24,
2025 (<https://csrc.nist.gov/pubs/ai/100/2/e2025/final>).

### How the mod-109 threat model aligns

The taxonomy is what a chapter-05 ASR report cites when
naming the attack classes it measured. Rough mapping (verify
against the taxonomy text):

| AI 100-2 attack class | Where mod-109 covers it |
|---|---|
| Prompt injection (direct) | Chapter 02 LLM01; chapter 04 output guards; chapter 06 input rail. |
| Prompt injection (indirect) | Chapter 02 LLM01; chapter 03 threat model; chapter 04 trust tags + tool gates. |
| Model extraction via query | Routed to `ai-infra-security`; mod-109 does not own the defence. |
| Training-data extraction | Routed to model team + `ai-infra-security`; mod-109 chapter 07 audit trail may support investigation. |
| Membership inference | Routed; mod-109 does not own the defence. |
| Data poisoning (operation-time via retrieval ingest) | Chapter 02 LLM08; chapter 07 provenance; chapter 04 trust tags. |

Using the taxonomy as the vocabulary: when you report ASR per
category in chapter 05, align the categories you report
against the AI 100-2 attack classes where possible. That
alignment is what makes the ASR numbers comparable with the
broader security community's language.

## Where the anchors intersect

The three bodies of text are not independent; they overlap in
useful ways:

```
                 EU AI Act Art. 10
              (data governance,
               provenance, PII)
                      │
                      │ supports ──────┐
                      │                │
                      │                ▼
                      │        NIST AI RMF MEASURE
                      │        (privacy, information
                      │         integrity, fairness)
                      │
                      │ supports ──────┐
                      │                │
                      │                ▼
                      │        NIST AI 600-1
                      │        (generative-AI profile:
                      │         data privacy,
                      │         confabulation)
                      │

                 EU AI Act Art. 15
             (accuracy, robustness,
              cybersecurity)
                      │
                      │ supports ──────┐
                      │                ▼
                      │        NIST AI RMF MEASURE
                      │        (robustness, security,
                      │         resilience)
                      │
                      │ supports ──────┐
                      │                ▼
                      │        NIST AI 100-2
                      │        (adversarial-ML taxonomy:
                      │         prompt injection,
                      │         model extraction, etc.)
```

Reading the picture: Articles 10 and 15 are the binding
requirements (for in-scope high-risk systems in the EU). The
NIST documents are the voluntary / technical frameworks that
*provide the vocabulary and the implementation reference* for
satisfying those requirements. A context engineer anchors
their artefacts to the specific sub-categories; a compliance
function reads the anchors and attests at the Act level.

## A cross-reference table — the design-review artefact

The exercise 05 deliverable includes a cross-reference table.
Shape:

| Artefact (ch. 07) | EU AI Act | NIST AI RMF | NIST AI 100-2 |
|---|---|---|---|
| Source-provenance tag per document | Art. 10 (data governance) | MEASURE (privacy, information integrity) | — |
| PII-aware memory writeback | Art. 10(5) (special categories of personal data) | MEASURE (privacy); AI 600-1 (data privacy) | — |
| Retention windows per tier | Art. 10 + national data-protection law | GOVERN (policies) | — |
| Audit-trail record | Art. 15 (lifecycle robustness); Art. 10 (traceability) | MEASURE (deployed system performance); MANAGE (feedback) | (reporting vocabulary) |
| Trust-tagged context (ch. 04) | Art. 15 (robustness, cybersecurity) | MEASURE (security, resilience) | Prompt injection (indirect) |
| Least-privilege tools (ch. 04) | Art. 15 (cybersecurity) | MANAGE (risk response) | — |
| Output-guard interception (ch. 04/06) | Art. 15 (robustness) | MEASURE (adverse impacts) | — |
| ASR measurement (ch. 05) | Art. 15 (accuracy / robustness metrics) | MEASURE (suitable methods identified and applied) | Prompt injection (vocabulary for categories) |

The table is not a compliance claim. It is a *mapping* that
tells the design reviewer "if the question is Art. 15
cybersecurity, look at these artefacts"; it is the input a
compliance function reads before they attest.

## The posture, reinforced

Three reminders:

1. **A context engineer anchors; counsel attests.** The
   anchors above tell a reviewer which artefacts belong to
   which obligation. They do not tell the reviewer whether
   the system satisfies the obligation. Counsel, with input
   from `ai-risk-engineer` and the governance function,
   makes that call.
2. **Scope matters.** The EU AI Act obligations above apply
   to **high-risk AI systems**. A system not in scope has
   different obligations (or none under this regulation),
   though other regulations may still apply (GDPR, sector
   regulations, national law). The in-scope / out-of-scope
   determination is counsel's.
3. **Regulatory anchors move.** The EU AI Act implementing
   acts, harmonised standards, and application timelines
   continue to publish through 2026 and beyond. NIST
   updates. The anchors cited here are the 2024–2025 state;
   re-verify at every audit cycle.

## What exercise 05 ships

Preview:

- The four chapter-07 artefacts, instantiated for a workload.
- The cross-reference table above, with specific citations
  for the pinned regulation / framework version.
- A one-page "design-review talk-back" that a context
  engineer can bring to a legal / privacy / `ai-risk-
  engineer` conversation, naming the artefacts and the
  anchors but not claiming compliance.

## Summary

- Three bodies of text to cite accurately: the EU AI Act
  (binding for in-scope high-risk systems, Articles 10 and
  15 most relevant), NIST AI RMF 1.0 + AI 600-1 (voluntary,
  MEASURE function most relevant), NIST AI 100-2 (taxonomy
  for naming the attacks defended against).
- EU AI Act Art. 10 anchors the provenance + PII writeback +
  retention artefacts; Art. 15 anchors the chapter 02–06
  security posture + the chapter 07 audit trail.
- NIST AI RMF MEASURE sub-categories are the sub-granularity
  a context engineer reads against; the AI 600-1
  generative-AI profile adds the vocabulary for
  gen-AI-specific risks.
- NIST AI 100-2 is the taxonomy a chapter-05 ASR report
  aligns its attack categories against.
- The posture: anchor artefacts to specific
  articles / sub-categories / attack classes; let counsel,
  `ai-risk-engineer`, and the governance function attest
  against the anchors; do not make compliance claims at the
  context-engineer altitude.
- A cross-reference table (shipped in exercise 05) is the
  design-review artefact that lets a reviewer go from
  "which obligation?" to "which artefact?" without
  spelunking.

Chapter 09 draws the exact lines: what the context engineer
keeps, what routes to `ai-risk-engineer` (peer, level 25,
Governance family), what routes to `ai-infra-security` /
`security-learning` (downstream, level 35), and what routes
to `agentic-safety-engineer` (downstream, level 40).
