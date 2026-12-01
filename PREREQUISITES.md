# Prerequisites for the Context Engineer track

The Context Engineer curriculum sits at **level 30** in the AI Engineering family and assumes a learner has already covered the ground below. Nothing in this list is re-taught here.

## Assumed lower-level tracks (authoritative owners)

- [`ai-infra-junior-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-junior-engineer-learning) **(level 10)** — engineering-craft prerequisites: Linux shell, Git, Python 3 fluency, packaging, virtualenvs, HTTP APIs, async I/O basics, logging.
- [`ml-engineer-learning`](https://github.com/ml-engineering-curriculum/ml-engineer-learning) **(level 20)** — classical ML, PyTorch / sklearn / Transformers basics, packaging an inference endpoint. This track assumes that baseline and does not re-teach it.
- [`prompt-engineer-learning`](https://github.com/ai-workforce-curriculum/prompt-engineer-learning) — the product-side prompt-authoring craft itself: prompt-pattern vocabulary, prompt versioning, prompt-product collaboration. This track consumes that craft and adds everything-else-in-the-envelope on top. Prompt *wording* stays with that track; what else goes alongside the prompt and how it is assembled lives here.
- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning) **(level 20)** — the surrounding LLM application: framework selection, SDK use, state persistence, user-session shape, deployment surface. This track assumes the application layer exists and plugs context into it.

## Working-knowledge expectations entering this track

The first module (`mod-101`) does a toolchain bootstrap and a positioning exercise, but it does *not* teach the ideas below from scratch. A learner should enter comfortable with:

- Making LLM calls to at least one commercial provider (Anthropic, OpenAI, or Google) from a Python script, including the system / user / assistant message shape and the function-calling / tool-use surface.
- Running a vector-search query against an embedding store (pgvector, FAISS, a managed index) — deep pipeline engineering is linked out to [`rag-engineer-learning`](https://github.com/ml-engineering-curriculum/rag-engineer-learning) (peer, level 30).
- Reading and writing JSON Schema and using Pydantic for typed data shapes.
- Writing a short unit-test suite in `pytest` and reading a trace log.
- Reading one short academic paper per week and extracting the usable claim — the curriculum assigns roughly that cadence throughout.

## Not taught here — linked out

- Deep retrieval-pipeline engineering (chunker design, embedding selection, index tuning, retrieval MLOps, retrieval-quality evaluation as a full system) → [`rag-engineer-learning`](https://github.com/ml-engineering-curriculum/rag-engineer-learning) (peer, level 30). Covered at *context-envelope slice* depth in [`mod-103`](lessons/mod-103-retrieval-into-context).
- Application-layer evaluation methodology at full depth (judge-vs-human calibration, online eval, eval drift, eval-gated CI/CD across a program) → [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning) (peer, level 30). Context-shaped slice covered in [`mod-108`](lessons/mod-108-context-evaluation-and-attribution) and [`mod-111`](lessons/mod-111-context-observability-and-replay).
- Agent architecture at full depth (planner shape, step policy, loop-termination, multi-agent orchestration, long-horizon reliability) → [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning) (peer, level 30). Per-step and cross-step envelope slice covered in [`mod-110`](lessons/mod-110-context-for-agents-and-workflows).
- Post-training (SFT, preference tuning, LoRA / QLoRA / adapter, RLHF / DPO, distillation) → [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning) (peer, level 30). Context-vs-fine-tune trade-off covered in [`mod-107`](lessons/mod-107-window-management-and-compression) and [`mod-112`](lessons/mod-112-context-program-and-cross-functional-collaboration).
- Harm modelling, risk quantification, and red-team programme ownership beyond the context slice → [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (peer, level 25, Governance family). Context-slice hardening covered in [`mod-109`](lessons/mod-109-context-security-and-governance).
- Inference-runtime performance depth (KV cache, continuous batching, speculative decoding, serving-stack tuning) → [`ai-infra-inference-engineer-learning`](https://github.com/ai-infra-curriculum/ai-infra-inference-engineer-learning) (peer, level 30, Infra family). Cache-aware context cooperation covered in [`mod-106`](lessons/mod-106-prompt-caching-and-context-economics).
- Platform-scale AI security (model extraction via context leakage, judge supply-chain, eval-set exfiltration, MLSecOps) → [`security-learning`](https://github.com/ai-infra-curriculum/security-learning) / [`ai-infra-security-learning`](https://github.com/ai-infra-curriculum/ai-infra-security-learning) (level 35). Working depth in [`mod-109`](lessons/mod-109-context-security-and-governance).
- Frontier-agent context-safety methodology (dangerous-capability evaluation prompts, agent tripwires, long-horizon jailbreak surfaces) → [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning) (level 40). Enterprise / production-agent depth covered in [`mod-110`](lessons/mod-110-context-for-agents-and-workflows) and [`mod-109`](lessons/mod-109-context-security-and-governance).
- Control-library architecture, policy taxonomy, cross-jurisdiction reconciliation → [`senior-ai-governance-architect-learning`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50). Context-governance control shape routed to that peer in [`mod-112`](lessons/mod-112-context-program-and-cross-functional-collaboration).
- Research-frontier long-context architecture (positional encoding changes, YaRN, ring attention) → research / `senior-ml-engineer` / `principal-ml-engineer` tracks. This curriculum treats long-context from the *user* side.

## Recommended reading before mod-101

A learner who reads these before `mod-101` will have a smoother bootstrap:

1. [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — the framing essay the track opens on.
2. [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) — cross-provider comparison baseline.
3. [Wei et al., 'Chain-of-Thought Prompting Elicits Reasoning in Large Language Models' (arXiv:2201.11903)](https://arxiv.org/abs/2201.11903).
4. [Yao et al., 'ReAct: Synergizing Reasoning and Acting in Language Models' (arXiv:2210.03629)](https://arxiv.org/abs/2210.03629).
5. [Liu et al., 'Lost in the Middle: How Language Models Use Long Contexts' (arXiv:2307.03172)](https://arxiv.org/abs/2307.03172) — the finding every long-context module uses.
6. [Packer et al., 'MemGPT: Towards LLMs as Operating Systems' (arXiv:2310.08560)](https://arxiv.org/abs/2310.08560) — the context-as-OS framing.
7. [Model Context Protocol specification](https://modelcontextprotocol.io/) — the November-2024 open standard this role integrates with.
