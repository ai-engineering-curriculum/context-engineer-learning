# AI Engineering · Context Engineer — Learning Repository

<!-- aicg:site-banner -->
> 🎓 Part of the free, open-source **AI Career Curriculum** ecosystem — [Infrastructure](https://github.com/ai-infra-curriculum) · [ML Engineering](https://github.com/ml-engineering-curriculum) · [AI Engineering](https://github.com/ai-engineering-curriculum) · [Governance](https://github.com/ai-governance-curriculum) · [Startup](https://github.com/ai-startup-curriculum) · [Workforce](https://github.com/ai-workforce-curriculum).
<!-- /aicg:site-banner -->

Context Engineer is a 2026-emerging specialization that treats the composition of the full context envelope around every LLM call — system prompt, user message, tool definitions, tool results, retrieved documents, memory, metadata, formatting, and compression — as the first-class engineering surface the model's behavior is actually conditioned on. A hands-on engineering specialist at **level 30** in the **AI Engineering family**, peer to `rag-engineer`, `applied-ai-engineer`, `ai-eval-engineer`, `fine-tuning-engineer`, and `agentic-ai-engineer`; delta against `prompt-engineer` is that this role owns *everything else in the envelope* and the assembly machinery.

> **Status**: curriculum plan authored (2026-12-01). `.aicg/job-requirements.json` + `.aicg/curriculum-plan.json` + `JOB_REQUIREMENTS.md` + `CURRICULUM.md` + `PREREQUISITES.md` + `VERSIONS.md` are the first-cycle artefacts; lesson and project drafting continues in subsequent autonomous content cycles. See [`CURRICULUM.md`](CURRICULUM.md) for the module plan and [`JOB_REQUIREMENTS.md`](JOB_REQUIREMENTS.md) for the requirements-to-coverage map.

## Scope

12 modules (160h) + 3 projects (100h) = **260 hours** planned. Opening module positions the role on the level ladder; subsequent modules cover context envelope anatomy, retrieval into context, memory and state, tool definitions and Model Context Protocol (MCP), prompt caching and token economics, window management and compression, context evaluation and attribution, context security and governance, context across multi-step agent runs, context observability and replay, and a cross-functional context-engineering program.

## Layout

```
context-engineer-learning/
├── lessons/mod-XXX-*/        modules with lectures, exercises, labs, quizzes
├── projects/project-XXX-*/   multi-module capstones
├── CURRICULUM.md             role-level coverage map
├── PREREQUISITES.md          assumed entry skills
├── VERSIONS.md               release history
└── README.md                 this file
```

## Paired Solutions Repo

[`context-engineer-solutions`](https://github.com/ai-engineering-curriculum/context-engineer-solutions) carries the reference implementations.

---

<!-- aicg:maintained-by -->
Maintained by [VeriSwarm.ai](https://veriswarm.ai)
