# quiz-01: Foundations And Position

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-101. The questions test whether you can *use* the vocabulary and
decisions this module teaches — not whether you can recall exact
wording.

## Prerequisites

- All seven chapters read at least once:
  - `01-what-is-context-engineering.md`
  - `02-role-position-and-ladder.md`
  - `03-foundational-papers.md`
  - `04-industry-signal-cognition-and-manus.md`
  - `05-cross-provider-toolchain-bootstrap.md`
  - `06-context-slot-inventory-method.md`
  - `07-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer key
covered until you are done. A passing score is 10 / 12; if you miss a
question, re-read the chapter named in the explanation before moving
on. The answer key at the bottom cites the chapter each answer comes
from.

## Questions

### 1. Which of the following is **not** one of the twelve envelope slots named in ch. 01?

- A. Tool definitions
- B. Memory state
- C. Compression
- D. The user's browser cookies

### 2. The team wants to move the long, stable policy block *before* the shorter persona block inside the `system` list so that prompt caching hits more reliably. Under the ownership rule in ch. 01 and ch. 02, whose call is this primarily?

- A. The `prompt-engineer`, because it changes what the system prompt says.
- B. The context engineer, because slot order and cache layout are envelope decisions.
- C. The `llm-application-developer`, because the application code sends the request.
- D. The `ai-infra-inference-engineer`, because caches live in the inference stack.

### 3. Ch. 01 names four properties a context engineer cares about for every slot in the envelope. Which of the following is **not** one of them?

- A. Content
- B. Order
- C. Price per million tokens
- D. Lifetime

### 4. Ch. 01 cites three shifts between 2023 and 2026 that pushed context from a prompt-engineer concern to its own engineering surface. Which option below is one of those three shifts?

- A. Context windows grew by roughly two orders of magnitude.
- B. Open-weights models eclipsed hosted frontier models.
- C. Developers stopped writing Python for LLM apps.
- D. RLHF was replaced by purely supervised fine-tuning.

### 5. A `rag-engineer` and a context engineer are collaborating on the support copilot from ch. 02. Which decision below sits on the **context engineer** side of the seam, not the `rag-engineer` side?

- A. Which embedding model to select for the runbook corpus.
- B. How the reranker is tuned and which chunk size to use.
- C. Whether retrieved chunks appear in the system block as plain prose, a numbered list, or XML-wrapped source cards — and which citation scaffold the model must emit.
- D. How the ingestion pipeline deduplicates runbook revisions.

### 6. Ch. 02 calls the context engineer the fine-tuning engineer's "usual first alternative." What does that actually mean on a feature team?

- A. The context engineer writes the SFT / preference datasets for the tuning job.
- B. The context engineer is the person who owns the "can bigger / smarter / more structured context get us there before we spend budget on new weights?" conversation, and brings the evidence from the context layouts they tried.
- C. The context engineer signs off on every LoRA checkpoint before it ships.
- D. The two roles split evaluation work evenly on every feature.

### 7. Which of the four foundational papers most directly justifies treating a written *constitution / policy text* as a first-class envelope slot owned by the context engineer (with post-training handed off to `fine-tuning-engineer`)?

- A. Chain-of-Thought Prompting (Wei et al., 2022)
- B. Self-Consistency (Wang et al., 2022)
- C. ReAct (Yao et al., 2022)
- D. Constitutional AI (Bai et al., 2022)

### 8. Ch. 03 lists several reading anti-patterns. Which statement is treated as an anti-pattern in that chapter?

- A. Noting a paper's preconditions before adopting its recipe.
- B. Pairing paper reading with a toolchain reproduction in a notebook.
- C. Treating "think step by step" / chain-of-thought as a slot you must always include on top of modern reasoning models, without re-evaluating.
- D. Reading the whole paper end-to-end once before taking notes.

### 9. According to ch. 04, the central failure mode the Cognition essay *Don't build multi-agents* diagnoses in most multi-agent frameworks is:

- A. Model latency ballooning across subagent hops.
- B. Context fragmentation across hops — subagents don't see the thread the main agent was in, so their locally plausible decisions become globally incompatible.
- C. Infrastructure cost of running many models in parallel.
- D. Lack of shared Python packages between agents.

### 10. Manus's rule "mask tools, do not pop them" from ch. 04 means which of the following?

- A. On every turn, delete tool definitions the agent is not expected to use so the `tools` array stays short.
- B. Keep the `tools` array stable across turns and hide currently-unavailable tools via system guidance or a tool-policy field — because rebuilding the array breaks prompt caches and confuses the model.
- C. Remove any tool whose last call failed, until an operator re-enables it.
- D. Pop the `tools` array before each cache write and rebuild it after to force a fresh cache segment.

### 11. Ch. 05 is explicit about one case where `tiktoken` is the wrong tool. Which case?

- A. Counting tokens for a GPT-4o call before sending it.
- B. Budgeting the token cost of a Claude envelope (system list + tool definitions + user message).
- C. Comparing two prompt variants that both target an OpenAI model.
- D. Local analysis of text that will be sent to an OpenAI endpoint without a network round-trip.

### 12. Ch. 06 defines the one-page context slot inventory. What is the correct shape of the inventory?

- A. Four rows (one per envelope property: content / order / lifetime / invariants) and no gap paragraph.
- B. Seven rows (one per chapter of mod-101) and a three-sentence summary.
- C. Twelve rows (one per envelope slot) across four columns (content / source of truth / owner today / gap), followed by a gap paragraph of about five sentences.
- D. Twenty rows (one per peer-role row in the ch. 02 deferral matrix) with a RACI column.

## Answer key

1. **D.** Browser cookies are not an envelope slot. Ch. 01's table of twelve names system prompt, user message, prior turns, tool defs, tool results, retrieved documents, memory, few-shots, structured output, metadata, formatting, and compression.

2. **B.** Ch. 01 explicitly separates "the words inside the system blocks" (prompt engineer) from "the choice to split the system into two text blocks so the second is a separate cache segment from the first" (context engineer). Ch. 02 reinforces this — the context engineer owns slot ordering and prompt-cache layout; the inference engineer *cooperates* on the cache contract but does not author it.

3. **C.** Ch. 01 names content, order, lifetime, and invariants as the four properties. Per-token price is an economic concern treated in mod-106 but is not one of the four envelope properties.

4. **A.** Ch. 01's "Why the envelope is now first-class" section cites (1) windows growing by two orders of magnitude, (2) tool use and agents arriving, and (3) prompt caching changing the cost model. Options B–D are not among them.

5. **C.** Ch. 02's deferral matrix row for `rag-engineer` places chunk-format, retrieval formatting, and the citation scaffold on the context-engineer side — the "last-mile contract." Ingestion, the embedding model, reranker tuning, and index work belong to the `rag-engineer`.

6. **B.** Ch. 02's `fine-tuning-engineer` row states that the context engineer owns the "before new weights, can bigger / smarter / more-structured context get us there?" trade-off conversation. The other options are not what the chapter claims.

7. **D.** Ch. 03's row for Bai et al. names the constitution / policy text as an envelope slot the context engineer owns and routes the post-training half to `fine-tuning-engineer`. Mod-109 picks this up directly.

8. **C.** Ch. 03's "Anti-patterns to avoid" section lists "Treating 'chain-of-thought' as a slot you must always include" as an anti-pattern, because modern Anthropic and OpenAI reasoning models already do substantial internal reasoning. A, B, and D are either explicitly recommended (end-to-end read first, then pair reading with the toolchain) or endorsed (note preconditions).

9. **B.** Ch. 04 summarises the Cognition essay's backbone as: context fragments across hops, locally plausible decisions in subagents become globally incompatible, and handoffs are the failure surface. Latency, compute cost, and package sharing are not the argument.

10. **B.** Ch. 04 paraphrases Manus's rule as "Hide tools via system guidance or a tool-policy field, not by rebuilding the `tools` array," because changing the list across turns breaks caches and confuses the model.

11. **B.** Ch. 05's "Common pitfalls" is explicit: `tiktoken` is for OpenAI-family models only; use Anthropic's `count_tokens` endpoint for Claude envelopes and Google's token counting for Gemini.

12. **C.** Ch. 06 defines the inventory as twelve rows × four columns (content / source of truth / owner today / gap) plus a roughly five-sentence gap paragraph, fitting on one printed page.
