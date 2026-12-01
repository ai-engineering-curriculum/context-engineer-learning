# What This Module Ships

## Motivation

Mod-102 is the first "write real code" module of the Context Engineer
track. Mod-101 produced a slot inventory on paper; mod-102 turns that
inventory into an assembler that writes a working envelope on three
providers, with per-slot invariants, and a documented pre/in/post-call
contract. This chapter names the deliverables so a peer can tell, at a
glance, whether you have the module's output.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Cross-provider envelope shape walkthrough.** A commented notebook or markdown note that shows the same slot inventory rendered as an Anthropic payload, an OpenAI Chat Completions payload, an OpenAI Responses payload, and a Google Gemini payload, side by side. | Exercise 01 | Reference while writing every assembler in the rest of the track. |
| 2 | **Jinja + Pydantic context assembler.** A real repo with typed slot models, Jinja templates, provider adapters (at minimum two of three), per-slot invariants, and a snapshot test. | Exercise 02 | Reused across projects 101, 102, 103. Baseline the DSPy rewrite is compared against. |
| 3 | **DSPy signature-based rewrite.** The same feature (or a scoped slice of it), expressed as DSPy signatures + modules, with one toy optimiser run against a small hand-built example set. | Exercise 03 | Reference during mod-108 (evals), mod-110 (agents). |
| 4 | **Structured-output schemas and validation strategy.** Schemas authored for your feature on each provider surface (`response_format`, `response_schema`, Anthropic tool-as-schema), plus a Pydantic post-hoc validator, plus a documented retry policy. | Exercise 04 | Reused across mod-105, mod-108, project-102. |
| 5 | **Pre/in/post-call contract diagram.** One-page diagram for one real feature, showing the three categories across two or more turns, cache boundaries, slot ownership. | Exercise 05 | Input to mod-104, mod-106, mod-107, mod-110, mod-112. |

Each deliverable is scoped so that a peer who has read mod-101 and mod-102
can read the artefact, understand the design, and run it in a sandbox.

## Quality bar

The bar for each artefact is:

- **Readable by a peer.** A reviewer who did not sit next to you can read
  the Pydantic models, Jinja templates, and provider adapters and tell
  which envelope slot is where.
- **Testable.** The assembler has at least one snapshot test. The
  structured-output validator has at least one unit test (valid input ✓,
  invalid input raises).
- **Provenance preserved.** Every slot in the assembler has a declared
  source and version tag. Nothing is "hard-coded, origin unknown."
- **Three-provider awareness.** Even if your deliverable implements two
  provider adapters, the design-review note names the third and what
  changes.

A good self-check: can you hand deliverables 2–5 to someone who has read
the module and have them extend your assembler to add a new slot (say,
slot 7 memory) without asking you questions? If yes, the module is
shippable; if no, invest another hour before moving to mod-103.

## Not shipped by this module (and why)

- **A retrieval pipeline.** The assembler accepts retrieved chunks as a
  typed list; mod-103 is where the retrieval pipeline that produces them
  lives.
- **A memory service.** The assembler accepts a memory snapshot as a
  typed field; mod-104 is where the memory layer that produces it
  lives.
- **A tool runtime.** The assembler renders tool definitions and tool
  results; mod-105 is where the runtime that calls tools lives.
- **A real eval suite.** Exercise 03's optimiser run is a toy; mod-108
  is where real eval sets and metrics live.
- **Observability instrumentation.** Mod-111 is where this lands.
- **Cross-provider migration tooling.** Mod-106 covers caching and
  budgets in a way that *informs* migration; the migration playbook
  itself is a mod-112 topic.

The point of the "not shipped" list: this module is deliberately small.
Resist the urge to productise.

## How to pace the fourteen hours

A workable split:

- **Hours 1–2.** Read chapters 01 and 02. Do exercise 01 (the cross-provider
  walkthrough) while the role/slot mappings are fresh.
- **Hours 3–6.** Read chapter 03. Build exercise 02 (the Jinja + Pydantic
  assembler) end to end. Snapshot test it.
- **Hours 7–9.** Read chapter 04. Build exercise 03 (the DSPy rewrite).
  Run one tiny optimiser pass.
- **Hours 10–11.** Read chapter 05. Build exercise 04 (schemas + validator
  + retry policy).
- **Hours 12–13.** Read chapter 06. Draft exercise 05 (the one-page
  pre/in/post-call diagram).
- **Hour 14.** Self-review deliverables against the quality bar; file one
  gap as a mod-103 follow-up if any.

## Reading forward

By the end of mod-102 you have:

- a written understanding of every provider's envelope shape,
- a real, typed, tested assembler in a repo you own,
- a DSPy alternative implementation you can defend the trade-off on,
- authored structured-output schemas on three provider surfaces, and
- a one-page contract diagram that will be reused for the rest of the
  track.

The next module (`mod-103-retrieval-into-context`) picks up slot 6 and
mod-104 picks up slot 7. Both read the assembler contract you shipped
here and add a slot producer behind the typed field. If the assembler
contract is firm, the next modules are additive; if it is shaky, you
will refactor the assembler twice in the next three modules.

## Summary

- Mod-102 ships five concrete artefacts: a cross-provider walkthrough,
  a Jinja + Pydantic assembler, a DSPy rewrite, a structured-output
  stack, and a pre/in/post-call contract diagram.
- The quality bar is "a peer can read the artefact and extend the
  assembler without asking you."
- The module is deliberately scoped; retrieval, memory, tools, evals,
  and observability are downstream modules.
- The assembler shipped here is the baseline every project in this
  track reads against.
