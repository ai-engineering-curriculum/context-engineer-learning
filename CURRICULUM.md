# Context Engineer Curriculum

<!-- aicg:orientation:start -->
> **Start here:** [Module 00: Your Relationship to the Model](lessons/00-your-relationship-to-the-model/README.md). Where this role sits relative to the model, what it owns, and who it works with across the sibling curricula.
<!-- aicg:orientation:end -->

**Role level:** 30 (hands-on engineering specialist — AI Engineering family)
**Family:** AI Engineering
**Status:** planned — modules and projects below are the planned scope authored from [`.aicg/curriculum-plan.json`](.aicg/curriculum-plan.json). Lessons and projects will be drafted by subsequent autonomous content cycles.

## Overview

This track teaches the *engineering craft* of context end-to-end for a hands-on specialist at level 30: treating the full context envelope around every LLM call — system prompt, user message, tool definitions, tool results, retrieved documents, memory, metadata, formatting, and compression — as the first-class engineering surface the model's behaviour is actually conditioned on.

The flow of the curriculum is: position the discipline and the role on the level ladder → engineer the context envelope across providers (Anthropic, OpenAI, Google) → own the retrieval-into-context last mile → engineer short- and long-term memory (MemGPT-style virtual context management with Letta / Mem0 / LangGraph) → engineer the tool slice and Model Context Protocol (MCP) integration → own cache-aware context layout and token economics → manage finite context with window strategies, summarisation ladders, and LLMLingua-style compression → evaluate context quality (Ragas / Promptfoo / Needle-In-A-Haystack / RULER / LongBench) and attribute wins to specific context items → harden the assembly surface against prompt injection and data exfiltration per OWASP LLM Top 10, NIST AI 100-2, and MITRE ATLAS → engineer context across multi-step agent runs and subagent handoffs → instrument context pipelines (LangSmith / Langfuse / Phoenix with OpenTelemetry GenAI conventions) for reproducible replay → run a context-engineering program at team scope with context design docs, cross-functional review, and a RMF / EU AI Act crosswalk.

It is a **hands-on engineering specialist track at level 30**, positioned in the **AI Engineering family**. The differentiator against `prompt-engineer` (lower, Workforce family — product-side prompt-authoring craft) is that this role owns *everything else in the envelope* and the assembly machinery. The differentiator against `rag-engineer` (peer, level 30 — retrieval-pipeline engineering) is ownership of the *context-envelope slice* of retrieval, not the pipeline itself. The differentiator against `applied-ai-engineer` (peer, level 30 — product-feature-level LLM craft) is specialist depth on the envelope rather than feature-level ownership. The differentiator against `ai-eval-engineer` (peer, level 30 — application-layer evaluation engineering) is specialist depth on context-shaped metrics and attribution rather than the full eval harness. The differentiator against `agentic-ai-engineer` (peer, level 30 — agent architecture) is per-step and cross-step envelope ownership rather than agent-architecture ownership. And the differentiator against `fine-tuning-engineer` (peer, level 30 — post-training) is that this role is the usual *first* alternative considered — bigger, smarter, more-structured context before new weights.

Total planned commitment: **160 hours across 12 modules** + **100 hours across 3 projects** = **260 hours**.

## Ownership rule

Following the project-wide ownership rule, this curriculum:

- **Owns** the engineering craft of the context envelope end-to-end — context-envelope anatomy and assembly, retrieval-into-context last mile, memory and state, tool definitions and MCP integration, prompt caching and token economics, context window management and compression, context evaluation and attribution, context security and governance, context across multi-step agent runs, context observability and replay, and a context-engineering program at team scope.
- **Defers down** to [`prompt-engineer-learning`](https://github.com/ai-workforce-curriculum/prompt-engineer-learning) for the product-side prompt-authoring craft itself (prompt text, prompt versioning, prompt-product-collaboration); to [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) (level 20) for the surrounding LLM application; to [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning) (level 20) for classical ML / PyTorch / sklearn / MLflow / packaging fundamentals; to [`ai-infra-junior-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-junior-engineer-learning) (level 10) for engineering-craft prerequisites (Linux, Git, Python, packaging, HTTP APIs).
- **Defers sideways** to [`rag-engineer-learning`](https://github.com/ml-engineering-curriculum/rag-engineer-learning) (peer, level 30) for the full retrieval pipeline (ingest, chunker, embedder, index, retriever, reranker, retrieval MLOps); to [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (peer, level 30) for application-layer evaluation methodology depth; to [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning) (peer, level 30) for product-feature-level applied-LLM ownership; to [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) (peer, level 30) for post-training as an alternative to richer context; to [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) (peer, level 30) for agent architecture; to [`ai-infra-ml-platform-learning`](https://github.com/ai-infra-curriculum/ai-infra-ml-platform-learning) (peer, level 30, Infra family) for self-service platform integration; to [`ai-infra-inference-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-inference-engineer-learning) (peer, level 30) for inference-runtime performance depth; to [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25, Governance family) for harm-modelling and risk-register depth.
- **Defers up** to [`security-learning`](https://github.com/ai-infra-curriculum/security-learning) and [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning) (level 35) for deep ML/AI security at platform scale; to [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning) (level 40) for frontier-agent context-safety and dangerous-capability depth; to [`senior-ai-governance-architect-learning`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50) for control-library architecture.
- **Out of scope** to legal counsel (this role does not deliver legal opinion), to SOC / DFIR (SOC-side incident handling), and to applied research on frontier context-length architectures (lab / `senior-ml-engineer` / `principal-ml-engineer`).

See [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) for the requirements-to-coverage map and the cited public references the catalog is grounded in.

## Module Plan

| Module | Title | Hours | Status |
|---|---|---|---|
| mod-101-context-engineering-foundations-and-position | Context Engineering Foundations and Role Position | 12 | planned |
| mod-102-context-envelope-anatomy-and-assembly | Context Envelope Anatomy and Assembly | 14 | planned |
| mod-103-retrieval-into-context | Retrieval Into Context — The Last-Mile Contract | 14 | planned |
| mod-104-memory-and-state | Memory and State — Context That Outlives the Call | 14 | planned |
| mod-105-tool-definitions-and-mcp-context | Tool Definitions and Model Context Protocol (MCP) Context | 14 | planned |
| mod-106-prompt-caching-and-context-economics | Prompt Caching and Context Economics | 12 | planned |
| mod-107-window-management-and-compression | Window Management, Long Context, and Compression | 14 | planned |
| mod-108-context-evaluation-and-attribution | Context Evaluation and Attribution | 14 | planned |
| mod-109-context-security-and-governance | Context Security and Governance | 14 | planned |
| mod-110-context-for-agents-and-workflows | Context for Agents and Multi-Step Workflows | 14 | planned |
| mod-111-context-observability-and-replay | Context Observability and Replay | 10 | planned |
| mod-112-context-program-and-cross-functional-collaboration | Context Engineering Program and Cross-Functional Collaboration | 14 | planned |

## Project Plan

| Project | Title | Hours | Status |
|---|---|---|---|
| project-101-context-envelope-for-one-feature | Context Envelope Engineering for One Product Feature | 30 | planned |
| project-102-memory-tools-and-retrieval-for-a-tool-calling-agent | Memory + Tools + Retrieval Context Stack for a Tool-Calling Agent | 35 | planned |
| project-103-end-to-end-context-engineering-package-for-one-production-agent | End-to-End Context Engineering Package for One Production-Shape Agent | 35 | planned |

## Module summaries

### mod-101 — Context Engineering Foundations and Role Position
Define context engineering as the discipline that owns the full context envelope around every LLM call, grounded in Anthropic's *Effective context engineering for AI agents* and the OpenAI prompt-engineering guide. Position the role on the level ladder against `prompt-engineer`, `llm-application-developer`, `rag-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, `fine-tuning-engineer`, `agentic-ai-engineer`, and `ai-risk-engineer`. Read the foundational context-shaping papers (Chain-of-Thought, Self-Consistency, ReAct, Constitutional AI) and the industry writing (Cognition, Manus). Bootstrap the cross-provider toolchain (Anthropic + OpenAI + Google SDKs, Jinja, Pydantic, DSPy, tiktoken, pgvector). Author a one-page context-slot inventory for one application.

### mod-102 — Context Envelope Anatomy and Assembly
Internalise the message-role conventions for Anthropic Messages, OpenAI Chat Completions / Responses, and Google Gemini. Author context-assembly code with Jinja templates + Pydantic-typed variables + per-slot invariants; rewrite the same assembler in DSPy signatures. Author structured-output schemas (JSON Schema, OpenAI Structured Outputs) and defend the choice between schema-constrained decoding, post-hoc validation, and retry-on-invalid. Distinguish pre-call, in-call, and post-call context and write the assembly contract each requires.

### mod-103 — Retrieval Into Context — The Last-Mile Contract
Diagram the retrieval-into-context contract against `rag-engineer` (peer, level 30). Engineer a hybrid retrieval last mile (BM25 + dense + optional rerank) at just the depth this role needs — pgvector + OpenAI / Voyage embeddings + Cohere Rerank. Author context-selection policies (top-k, token-budget-greedy, MMR) and defend against an eval. Design chunk formatting (plain, numbered, titled, XML/JSON-wrapped) and measure the behavioural delta. Design the citation scaffold the application needs the model to emit.

### mod-104 — Memory and State — Context That Outlives the Call
Read MemGPT as the context-as-OS framing and implement the virtual-context-management loop in minimal form. Distinguish the memory tiers (short-term, summarisation buffer, episodic, semantic, procedural) and author the promotion / demotion / eviction policy. Engineer short-term memory with LangChain / LangGraph primitives; engineer long-term memory with Letta + Mem0. Decide what to *not* remember — retention windows, right-to-be-forgotten erasure, PII-aware memory writeback, user-scoped vs. tenant-scoped memory.

### mod-105 — Tool Definitions and Model Context Protocol (MCP) Context
Author tool definitions as first-class context — field-level descriptions, JSON Schema types, argument names, docstrings. Engineer tool selection and pruning; measure the latency / quality delta. Design tool-result formatting, truncation, error shape, failure-recovery guidance. Stand up an MCP server + client, exposing tools and resources into the envelope through the open protocol rather than hand-wired function calls. Read ReAct + Toolformer + CodeAct and implement a minimal ReAct scratchpad.

### mod-106 — Prompt Caching and Context Economics
Read the Anthropic, OpenAI, and Google prompt-cache docs and defend an envelope layout against the write-cost / read-savings math. Order the envelope so provider caches hit — long-lived preamble before short-lived content, tool definitions before dynamic retrieval, stable system before volatile user. Author a per-call token-budget sheet (prompt, completion, cache-write, cache-read). Decide the cost / latency / quality trade-off with product. Document the cooperation contract with `ai-infra-inference-engineer` (peer, level 30).

### mod-107 — Window Management, Long Context, and Compression
Internalise *Lost in the Middle* (Liu et al. 2023) and the RULER / LongBench benchmarks. Engineer sliding-window buffers, summarisation ladders, recursive summarisation, and map-reduce composition. Apply LLMLingua / LongLLMLingua compression. Compare Claude 200k+, GPT 128k+, Gemini 1M+ long-context layouts. Reason about many-shot ICL as a budget trade-off and route the fine-tune decision to `fine-tuning-engineer` (peer, level 30). Research-frontier long-context architecture defers to `senior-ml-engineer` / `principal-ml-engineer`.

### mod-108 — Context Evaluation and Attribution
Author the context-shaped metric set — context precision, context recall, context sufficiency, faithfulness-to-context — with Ragas and Promptfoo. Run the long-context pressure tests (Needle-In-A-Haystack, RULER, LongBench). Attribute wins / losses to specific context items with Arize Phoenix traces. Ship an eval-gated-context-change CI job. Hand off deep eval-engineering to `ai-eval-engineer` (peer, level 30) and statistical methodology to `model-evaluation-engineer` (peer, level 30).

### mod-109 — Context Security and Governance
Read OWASP Top 10 for LLM Applications as the context engineer — LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding Weaknesses. Read Greshake et al. on indirect prompt injection + the Simon Willison corpus. Red-team the assembly surface with AgentDojo + InjecAgent methodology; route deep red-team programme ownership to `ai-risk-engineer` (peer, level 25). Deploy Llama Guard + NeMo Guardrails + Guardrails AI + Presidio. Author the data-governance slice (source provenance, PII-aware memory, retention, audit trail) anchored to EU AI Act Articles 10 / 15, NIST AI RMF, and NIST AI 100-2. Platform-scale depth defers to `ai-infra-security` / `security-learning` (level 35); frontier depth to `agentic-safety-engineer` (level 40).

### mod-110 — Context for Agents and Multi-Step Workflows
Engineer per-step context envelopes across a multi-step agent run — planner, actor, reflection, replanning. Design cross-call context continuity (scratchpad persistence, tool-result memory, failed-step annotation, step-summary compaction). Engineer subagent context handoff through LangGraph / Letta / MCP primitives. Internalise the Cognition *Don't build multi-agents* and Manus *Context engineering lessons* industry arguments. Draw the ownership line vs. `agentic-ai-engineer` (peer, level 30) and `agentic-safety-engineer` (level 40).

### mod-111 — Context Observability and Replay
Instrument the context pipeline with LangSmith / Langfuse / Arize Phoenix following OpenTelemetry GenAI semantic conventions. Design a trace shape sufficient to reproduce a production regression from the trace alone (pinned provider, model version, decoding config, full envelope, deterministic retrieval re-run). Diff envelopes between runs (good vs. bad) and pinpoint the failing field. Feed regressions back into the eval suite as fixtures. Hand off the broader observability program (dashboards, alerts, cost tracking) to `ai-eval-engineer` (peer, level 30).

### mod-112 — Context Engineering Program and Cross-Functional Collaboration
Author a *context design doc* template and run one through peer review with `prompt-engineer`, `rag-engineer`, `ai-eval-engineer`, `ai-risk-engineer`, and `llm-application-developer`. Own the context slice of code review and post-incident reviews. Collaborate on the context-vs-fine-tune decision with `fine-tuning-engineer` (peer, level 30). Crosswalk the context-governance control shape to NIST AI RMF MEASURE / MANAGE and EU AI Act Articles 10 / 15; route control-library architecture to `senior-ai-governance-architect` (level 50) and program-level risk ownership to `ai-risk-engineer` (peer, level 25). Position the discipline inside the hiring market and plan the IC signalling portfolio.

## Project summaries

### project-101 — Context Envelope Engineering for One Product Feature (30h)
Pick one concrete LLM-powered product feature. Design the full envelope as a *first* deliverable (slot map, per-slot invariants, caching layout, citation scaffold) before writing any assembly code. Implement the assembler (Jinja + Pydantic + DSPy signatures) and compare against a plain-concatenated baseline on token cost, latency (cold vs. warm cache), and a 25+ -case Ragas + Promptfoo eval suite. Deliver `/context-envelope/` with slot-map doc, assembler code, eval harness, cost / latency report, and a 1-page design memo. Integrates modules 101, 102, 103, 106, and 108.

### project-102 — Memory + Tools + Retrieval Context Stack for a Tool-Calling Agent (35h)
Pick one tool-calling agent scenario (≥5 real tools). Engineer the full context stack — tool definitions with per-field behavioural-delta evidence, a tool-selection policy, MCP server(s) exposing ≥2 tools as the standard, a memory tier (Letta or Mem0 + LangGraph) with promotion / eviction and retention clock, hybrid retrieval last mile, ReAct-style scratchpad, and inter-call compaction. Instrument with Arize Phoenix on OTel GenAI conventions. Ship an evaluation report over 30+ scenarios with attribution and a baseline (no memory, no pruning, no MCP) comparison. Deliver `/agent-context-stack/`. Integrates modules 103, 104, 105, 108, 110, and 111.

### project-103 — End-to-End Context Engineering Package for One Production-Shape Agent (35h)
Pick one production-shape agentic feature and compose the full context-engineering package: context design doc with signatures from `prompt-engineer`, `rag-engineer`, `ai-eval-engineer`, `ai-risk-engineer`, and `llm-application-developer`; envelope slot map + caching layout; retrieval-into-context contract; memory tier policy; MCP-sourced tool catalog with selection policy; long-conversation window-management and compression policy; context-shaped eval suite (Ragas + Promptfoo + NIAH + RULER slice) with Phoenix attribution dashboard; context-hardening pass (OWASP LLM Top 10, AgentDojo / InjecAgent red-team, Llama Guard + NeMo Guardrails + Presidio, signed source provenance); multi-step + subagent context contract; mock incident + post-mortem + regression fixture; two-page executive summary with RMF / EU AI Act crosswalk; delegation contract naming `ai-eval-engineer` (peer, level 30), `rag-engineer` (peer, level 30), `agentic-ai-engineer` (peer, level 30), `ai-risk-engineer` (peer, level 25), `ai-infra-security` (level 35), `agentic-safety-engineer` (level 40), and `senior-ai-governance-architect` (level 50) for the follow-ups this role cannot close alone. Deliver `/context-engineering-package/`. Integrates every module.
