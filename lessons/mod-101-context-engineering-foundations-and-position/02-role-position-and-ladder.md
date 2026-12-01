# Role Position On The Level Ladder

## Motivation

Context engineer is an *emerging* role. Companies hiring for it in 2025–2026 are
not all using the title; many postings describe the same work under
"LLM application engineer," "AI engineer," "staff ML engineer (LLMs)," or
"senior prompt engineer." The craft is real, but the role boundaries are still
being drawn in public.

That ambiguity is not neutral for a learner. If you cannot answer "what is in
scope for me and what do I hand off?" during a code review or a design meeting,
you end up either (a) re-doing a peer specialist's work badly, or (b) leaving
a gap no one closes. The goal of this chapter is to give you a crisp,
defensible answer to both halves of that question against every adjacent role
in the AI Engineering, Workforce, ML Engineering, and Governance families.

This matters inside the curriculum too: the ownership rule in
`CURRICULUM.md` and `PREREQUISITES.md` says what this track covers *and*
what it defers out. The chapter below is the human-readable version of that
rule.

## Where this role sits

- **Family:** AI Engineering.
- **Level:** 30 — hands-on engineering specialist.
- **Peers at level 30:** `rag-engineer`, `applied-ai-engineer`,
  `ai-eval-engineer`, `fine-tuning-engineer`, `agentic-ai-engineer`.
- **Immediately below:** `prompt-engineer` (Workforce family; product-side
  prompt-authoring craft) and `llm-application-developer` (level 20; the
  surrounding LLM application).
- **Immediately above:** `ai-infra-security` / `security-learning` (level 35) for
  platform-scale AI security; `agentic-safety-engineer` (level 40) for
  frontier-agent safety; `senior-ai-governance-architect` (level 50) for
  control-library architecture.

A level-30 specialist is expected to ship production work independently in
their specialism, review peers' work in their specialism, and recognise the
seams where it ends and a peer specialism begins. That recognition is the point
of this chapter.

## The deferral matrix

The table reads as *you are the context engineer. On this axis, where does your
work end?* The "owns" column names what the peer actually ships, in the words
of their track's charter; the "seam" column names what you still own from the
context-engineer side.

| Peer role | Family · Level | What **they** own end-to-end | **Your** seam with them |
|---|---|---|---|
| `prompt-engineer` | Workforce · (below level 30) | The prompt text itself: wording, prompt patterns, prompt versioning, prompt-product collaboration, prompt libraries. | Everything else in the envelope: ordering, caching layout, tool definitions, memory, retrieval formatting, evaluation of context-shaped metrics. The prompt-engineer writes slot 1 / slot 2; you own slots 3–12 and the assembly. |
| `llm-application-developer` | AI Engineering · 20 | The surrounding LLM application: framework selection, SDK plumbing, state persistence, user-session shape, deployment surface, feature-level UX. | You plug *into* their application through a stable context-assembly interface. Their code calls your assembler; your assembler does not call their UI. |
| `rag-engineer` | ML Engineering · 30 (peer) | The full retrieval pipeline: ingestion, chunking strategy, embedding model selection, index tuning, retriever, reranker, retrieval MLOps, retrieval-quality eval as a system. | The **last-mile contract**: how retrieved chunks are selected into the envelope, how they are formatted (plain / numbered / XML-wrapped / source-card), the citation scaffold the model must emit, and the context-sliced retrieval eval. You do not own ingestion or the index. Covered in mod-103. |
| `applied-ai-engineer` | AI Engineering · 30 (peer) | Product-feature-level applied-LLM ownership: picking and shipping a specific LLM-powered feature end to end with the business and UX. | You are a specialist they consult or delegate to for envelope depth on their feature. You might be the person inside their feature team, or an adjacent specialist they contract with, depending on org shape. Depth of envelope work vs. breadth of feature ownership. |
| `ai-eval-engineer` | AI Engineering · 30 (peer) | Application-layer evaluation methodology at full depth: judge-vs-human calibration, online eval, eval drift, eval-gated CI/CD across a program, dataset governance. | The **context-shaped slice** of evaluation: context precision / recall / sufficiency / faithfulness-to-context, Needle-In-A-Haystack / RULER / LongBench pressure tests, attribution to specific context items. You hand the broader eval program to them. Covered in mod-108 and mod-111. |
| `fine-tuning-engineer` | ML Engineering · 30 (peer) | Post-training: SFT, preference tuning, LoRA / QLoRA / adapters, RLHF / DPO, distillation, eval of weight-level changes. | You are the usual **first alternative** they are compared to: before new weights, can bigger / smarter / more-structured context get us there? You own that trade-off conversation. Covered in mod-107 and mod-112. |
| `agentic-ai-engineer` | AI Engineering · 30 (peer) | Agent architecture: planner shape, step policy, loop-termination, multi-agent orchestration, long-horizon reliability, agent evaluation. | **Per-step and cross-step envelope** ownership inside their architecture: each step's slot layout, cross-call continuity, subagent handoff, scratchpad persistence, inter-call compaction. You engineer the context inside each loop iteration; they engineer the loop. Covered in mod-110. |
| `ai-risk-engineer` | Governance · 25 (peer-ish) | Harm modelling, risk quantification, risk register, red-team programme ownership across the product. | The **assembly-surface slice** of security: OWASP LLM Top 10 as applied to the envelope (prompt injection, system-prompt leakage, excessive agency, vector weaknesses), the AgentDojo / InjecAgent red-team of the envelope itself, source-provenance + retention controls on memory and retrieval. Program ownership routes to them. Covered in mod-109. |
| `ai-infra-inference-engineer` | AI Infrastructure · 30 (peer) | Inference-runtime performance: KV cache internals, continuous batching, speculative decoding, serving-stack tuning, model-server selection. | **Cache-aware context cooperation**: ordering the envelope so provider prompt caches hit, designing a cache contract they can honour at the infra layer. You cooperate on cost and latency at the context seam. Covered in mod-106. |
| `ai-infra-ml-platform` | AI Infrastructure · 30 (peer) | Self-service ML platform integration: feature stores, model registry, pipeline orchestrator, compute pool. | You consume the platform (observability hooks, cost dashboards, secrets, deployment surface). You do not build it. |
| `ai-infra-security` / `security-learning` | AI Infrastructure · 35 (above) | Platform-scale AI security: model extraction via context leakage, judge supply-chain, eval-set exfiltration, MLSecOps across a platform. | You hand off anything that generalises past one feature's envelope. Your `mod-109` is working depth; theirs is platform depth. |
| `agentic-safety-engineer` | Governance · 40 (above) | Frontier-agent context-safety: dangerous-capability evaluation prompts, agent tripwires, long-horizon jailbreak surfaces. | Enterprise / production-agent context hardening is yours (mod-109, mod-110); frontier model + capability-level work escalates up. |
| `senior-ai-governance-architect` | Governance · 50 (above) | Control-library architecture, policy taxonomy, cross-jurisdiction reconciliation. | You do the NIST AI RMF / EU AI Act Articles 10 & 15 crosswalk for the *envelope controls* in mod-112 and hand the taxonomy to them. |

## A worked example: who writes what on one feature

Suppose the team is shipping an internal "support copilot" feature. A customer
service rep asks the copilot a question about a specific ticket, the copilot
retrieves related runbooks and past tickets, optionally calls two tools
(`lookup_entitlement`, `create_task`), and returns a drafted reply.

Here is how the work factors across roles — using the twelve envelope slots
from mod-101 ch. 01 as the shared vocabulary.

| Decision | Primary owner | Context-engineer seam |
|---|---|---|
| Should the feature exist at all? UX? SLA? | Product + `applied-ai-engineer` | Consumer of their decision. |
| Framework (LangChain / LangGraph / Agents SDK / in-house)? Session store? | `llm-application-developer` | Consumer. |
| Wording of the "you are a support copilot…" system prompt? | `prompt-engineer` | You review for envelope impact (does it reference slots that will be injected?). |
| Which chunker + embedding model + rerank for the runbook corpus? | `rag-engineer` | You set the **chunk-output contract** they produce. |
| How runbook chunks appear inside the system or user content (plain / XML / numbered / source card)? | **context engineer** (you) | — |
| Which of 14 available tools the copilot sees on a given turn (tool selection / pruning)? | **context engineer** (you) | — |
| JSON Schema and field-level descriptions for `lookup_entitlement`? | **context engineer** (you) + `llm-application-developer` on the Python side. | — |
| What the copilot *remembers* across turns in a long ticket thread? | **context engineer** (you); memory backend operated by platform. | — |
| Prompt-cache layout and per-call token budget sheet? | **context engineer** (you) | Cooperates with `ai-infra-inference-engineer`. |
| Needle-In-A-Haystack and context-precision eval over 50 real tickets? | **context engineer** (you) | Hands broader eval program to `ai-eval-engineer`. |
| Red-team against indirect prompt injection in retrieved runbooks? | **context engineer** (you) at feature scope; `ai-risk-engineer` at program scope. | — |
| Long-horizon jailbreak surface across a multi-day session? | `agentic-safety-engineer` (above) | You escalate with context evidence. |
| Should we fine-tune a model on past tickets instead of RAG + bigger context? | `fine-tuning-engineer` + **context engineer** (joint decision) | You bring the "we tried N context layouts and plateaued at X" evidence. |

Reading the table top to bottom, the context engineer does not own the feature
and does not own the retrieval pipeline. They own the envelope of each model
call, the invariants it must satisfy, and the context-shaped evidence that
drives downstream product decisions.

## When there is only one AI engineer

In many teams there is not a separate `rag-engineer`, `ai-eval-engineer`, and
context engineer — there is one person wearing all the hats. The level-30
specialist labels still matter, because they tell you *which hat you are wearing
right now* and therefore which quality bar applies. If you are wearing the
context-engineer hat, the quality bar is the envelope invariants + context-
shaped eval. If you are wearing the retrieval-pipeline hat, it is retrieval
quality metrics as a system. Wearing both is fine; conflating their quality
bars is how features ship with a working embedder and a broken citation
scaffold, or vice versa.

## The deferral contract

Context engineers write and sign a *deferral contract* for each non-trivial
feature or project. Exercise 02 in this module asks you to draft one. It is a
short document — half a page is enough — that names:

1. What this role owns on this feature.
2. What each adjacent role owns, cited by role name.
3. Who signs off on each seam.

The contract is a working artefact, not a legal one. Its purpose is to make the
ownership question answerable *before* code review rather than during a post-
incident review.

## Summary

- Context engineer is a **level-30 specialist** in the AI Engineering family.
- The sharpest delta is against `prompt-engineer`: you own the entire envelope
  (slots 1–12 from ch. 01), not just the prompt text.
- Each peer specialism has a clean seam with you; mod-103 through mod-112 live
  at those seams.
- When one person wears several hats, the role labels tell you which quality
  bar applies to the work in front of you.
- Each feature gets a short **deferral contract** so ownership is explicit
  before the code lands.
