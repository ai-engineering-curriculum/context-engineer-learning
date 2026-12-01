# What This Module Ships

## Motivation

Mod-101 is the foundations module. It is deliberately broad and deliberately
short on production artefacts — those arrive in mod-102 and beyond. Still,
a module that ends with "you have read some things" is a module a learner
cannot defend. This chapter names, in one place, the concrete deliverables
you should be able to hand to a peer by the end of the twelve hours.

## The five deliverables

| # | Deliverable | Where it comes from | Where it is used next |
|---|---|---|---|
| 1 | **Annotated copy of Anthropic's *Effective context engineering for AI agents*** — your margin notes mapping every claim to the twelve envelope slots. | Exercise 01 | Reference while writing every project memo in this track. |
| 2 | **Role deferral contract** — a half-page document naming what you own and what you hand off for a specific hypothetical (or real) feature. | Exercise 02 | Used verbatim in project-101 as the "scope" section. |
| 3 | **Foundational papers reading ledger** — four one-page notes (CoT, Self-Consistency, ReAct, Constitutional AI), each with the four-line template from ch. 03. | Exercise 03 | Reference during mod-102, mod-105, mod-109. Review before project-102. |
| 4 | **Working toolchain + smoke tests** — a sandbox repo with the five hello scripts from ch. 05 (Anthropic, OpenAI, Google, token cross-check, pgvector round-trip), each committed and runnable. | Exercise 04 | Every lab after this uses this environment. |
| 5 | **Context slot inventory** — one page, 12 slots × 4 columns + 5-sentence gap paragraph, for one application you know. | Exercise 05 | Input to mod-102, mod-104, mod-106, mod-108, mod-112. Direct input to project-101. |

Each one is a small artefact. Together they are the baseline every downstream
module assumes.

## Quality bar

For each deliverable, the bar is *could a peer who has not seen the module
read this and know what you were working on?* That is the bar that matters
in design review and in a hiring portfolio. If the inventory does not name
the app, a peer cannot read it. If the deferral contract does not name peer
roles by their canonical names, you will fight that confusion for the rest
of the track.

## Not shipped by this module (and why)

- **An assembled context payload.** Mod-102 ships the first typed assembler
  with Jinja + Pydantic and DSPy. The inventory names what *should* be in
  there; the code lives in the next module.
- **A retrieval pipeline.** Mod-103 ships the last-mile contract; the
  pipeline itself belongs to the `rag-engineer` peer track (see
  `PREREQUISITES.md`).
- **A context-shaped eval suite.** Mod-108 ships it. The inventory *names*
  the slots whose changes should be gated by evals; it does not implement
  the gate.
- **Observability.** Mod-111. The smoke-test scripts intentionally do not
  require LangSmith / Langfuse / Phoenix set-up.
- **A production-grade system prompt.** `prompt-engineer` owns prompt text
  as a craft. This track consumes it.

## How to pace the twelve hours

A workable split:

- **Hours 1–2.** Read ch. 01, ch. 02. Draft exercise 02 while the role
  diagram is fresh.
- **Hours 3–6.** Read the four foundational papers; fill in exercise 03 as
  you go.
- **Hours 7–9.** Read ch. 05; run exercise 04; commit the smoke-test repo.
- **Hour 10.** Read Anthropic's *Effective context engineering for AI
  agents* with ch. 01 and ch. 06 open; complete exercise 01's annotation.
- **Hours 11–12.** Pick the application for exercise 05; capture a real
  payload; produce the inventory.

The Cognition and Manus essays (ch. 04) are the lightest read; slot them
wherever they fit and return to them during mod-110.

## Reading forward

By the end of mod-101 you have:

- a defensible definition of the context envelope,
- a defensible position on the ladder,
- a reading ledger of the four foundational papers,
- a working cross-provider toolchain,
- and a one-page inventory of a real application's envelope.

The next module (`mod-102-context-envelope-anatomy-and-assembly`) assumes all
five. If any of them are shaky, invest another hour here before moving on —
mod-102 and everything after lean hard on this baseline.

## Summary

- Mod-101 ships five small, defensible artefacts — not production code.
- They are the input to every downstream module and project in the track.
- The quality bar is "a peer who has not seen the module can read it and
  know what you worked on."
