# mod-101-context-engineering-foundations-and-position: Context Engineering Foundations and Role Position

**Estimated effort:** 12 hours

The opening module of the Context Engineer track. Defines the discipline,
positions the role on the level ladder, reads the foundational
context-shaping papers, internalises the industry signal that context
continuity drives agent reliability, bootstraps the cross-provider
toolchain every downstream module uses, and produces a one-page context
slot inventory for one application the learner already knows.

## Learning objectives

- Define context engineering as the discipline that owns the full
  **context envelope** around every LLM call — system prompt, user
  message, tool definitions, tool results, retrieved documents, memory
  state, metadata, formatting, and compression — grounded in Anthropic's
  *Effective context engineering for AI agents* and the OpenAI
  prompt-engineering guide.
- Position the role on the level ladder — what this track owns vs.
  what `prompt-engineer` (lower, Workforce family), `llm-application-developer`
  (level 20), `rag-engineer` (peer, level 30), `applied-ai-engineer`
  (peer, level 30), `ai-eval-engineer` (peer, level 30),
  `fine-tuning-engineer` (peer, level 30), and `agentic-ai-engineer`
  (peer, level 30) each own.
- Read the foundational context-shaping papers — Wei et al.
  *Chain-of-Thought*, Wang et al. *Self-Consistency*, Yao et al.
  *ReAct*, Bai et al. *Constitutional AI* — as the vocabulary every
  downstream module uses.
- Internalise the industry observation (Cognition, Manus) that context
  continuity and curation drive agent reliability more than model
  choice at the frontier.
- Set up the cross-provider toolchain (Anthropic + OpenAI + Google SDK,
  Jinja, Pydantic, DSPy, tiktoken, Anthropic token counting, pgvector)
  that every downstream module exercises.
- Author a one-page **context slot inventory** for one application the
  learner already knows, enumerating every envelope slot, who owns each
  slot today, and the gap this role fills.

## Chapters

- [`01-what-is-context-engineering.md`](01-what-is-context-engineering.md)
  — the twelve-slot envelope and the shift from prompt engineering to
  context engineering.
- [`02-role-position-and-ladder.md`](02-role-position-and-ladder.md)
  — where this role sits in the AI Engineering family, the deferral
  matrix against every peer, and a worked example of who writes what
  on one feature.
- [`03-foundational-papers.md`](03-foundational-papers.md)
  — Chain-of-Thought, Self-Consistency, ReAct, Constitutional AI; what
  each says, what it means for the envelope, and how to read them.
- [`04-industry-signal-cognition-and-manus.md`](04-industry-signal-cognition-and-manus.md)
  — the Cognition *Don't build multi-agents* and Manus *Context
  engineering lessons* essays as design-review reflexes.
- [`05-cross-provider-toolchain-bootstrap.md`](05-cross-provider-toolchain-bootstrap.md)
  — the Python toolchain the rest of the track assumes, with per-library
  smoke-test sketches.
- [`06-context-slot-inventory-method.md`](06-context-slot-inventory-method.md)
  — how to author the one-page inventory, with a worked redacted example.
- [`07-what-this-module-ships.md`](07-what-this-module-ships.md)
  — the five concrete deliverables this module hands forward and the
  quality bar they must clear.

## Exercises

- [`exercise-01`](exercises/exercise-01-read-anthropic-context-engineering-essay-and-annotate.md)
  — Read Anthropic's *Effective context engineering for AI agents* and
  produce an annotated claim-to-slot table.
- [`exercise-02`](exercises/exercise-02-role-scope-and-deferral-contract-vs-peers.md)
  — Draft a deferral contract for one feature, naming what you own
  and what every peer role owns.
- [`exercise-03`](exercises/exercise-03-foundational-papers-reading-ledger.md)
  — Four one-page notes on CoT, Self-Consistency, ReAct, and
  Constitutional AI, each with a small reproduction against your
  toolchain.
- [`exercise-04`](exercises/exercise-04-cross-provider-toolchain-bootstrap-and-smoke-test.md)
  — Stand up the Python toolchain and commit a five-script smoke-test
  suite.
- [`exercise-05`](exercises/exercise-05-context-slot-inventory-for-one-app.md)
  — Author the one-page context slot inventory for a real application.

## Labs and quizzes

- `labs/` — long-form hands-on labs land here on subsequent content
  cycles.
- `quizzes/` — knowledge checks land here on subsequent content
  cycles.

## Resources

See [`resources.md`](resources.md) for primary sources (Anthropic /
OpenAI / Google docs, the four foundational papers, Cognition and Manus
essays, toolchain documentation, Model Context Protocol spec).

## Next

Mod-102 ([`../mod-102-context-envelope-anatomy-and-assembly`](../mod-102-context-envelope-anatomy-and-assembly))
picks up the slot inventory from exercise 05 and turns it into a typed
assembler across Anthropic, OpenAI, and Google.
