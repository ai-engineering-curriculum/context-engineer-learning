# quiz-01: Memory and State — Context That Outlives the Call

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-104. The questions test whether you can *use* the slot-7
contract, the MemGPT loop invariants, the five-tier taxonomy
and its write-gate ordering, the LangGraph short-term
primitives, the Letta / Mem0 long-term pipeline, and the
retention / forget policy — not whether you can recall exact
wording.

## Prerequisites

- All seven chapters read at least once:
  - `01-memory-as-a-context-slot.md`
  - `02-memgpt-virtual-context-management.md`
  - `03-memory-tier-taxonomy-and-policy.md`
  - `04-short-term-memory-with-langchain-and-langgraph.md`
  - `05-long-term-memory-with-letta-and-mem0.md`
  - `06-what-not-to-remember.md`
  - `07-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 10 / 12; if
you miss a question, re-read the chapter named in the
explanation before moving on. The answer key at the bottom
cites the chapter each answer comes from.

## Questions

### 1. In a design review, a platform peer argues that memory is "just another retrieval source — we can reuse the slot-6 pipeline." Ch. 01 rejects this framing on several axes. Which pair of differences does the chapter name as the specific reason memory needs a *sharper* contract than retrieval?

- A. Retrieval is slower than memory, and memory is cheaper per token.
- B. Memory is read-write (the application writes it back) and is scoped to a subject (user / tenant / session), so a bad write persists for that subject across every future call — unlike retrieval, where a bad chunk loses one turn and the index gets re-chunked next run.
- C. Memory requires a dense embedding; retrieval does not.
- D. Retrieval is subject-scoped; memory is corpus-scoped.

### 2. You are reviewing a PR that adds a `MemoryStore` adapter. The adapter's `write(...)` method accepts a `MemoryRecord` without a `subject_id` field — the author has moved subject identity "up the stack, where the service layer sets it." Under the ch. 01 interface, what is the specific problem with this shape?

- A. Nothing — as long as the service layer sets the scope, the store does not need it.
- B. `subject_id` is defined by ch. 01 as the **partition key**, a required field on every `MemoryRecord`, enforced in the type. Moving it out of the record means a write with a missing scope silently becomes a cross-subject write, and this is the single most common memory-incident failure mode.
- C. The problem is that `MemoryRecord` is `frozen=True` and cannot be mutated after construction.
- D. `subject_id` has to live on `Provenance`, not on the record itself.

### 3. Packer et al.'s MemGPT loop, reproduced in ch. 02, has the agent *not* return text to the user on a turn where the model emitted a memory tool call. Instead the loop applies the tool, re-renders the envelope, and re-invokes the model. Why is this "tool-call bounce" required (rather than just appending the tool result and letting the model continue inline)?

- A. Provider SDKs require a separate HTTP round-trip per tool call.
- B. So the model can see its own memory edit on the next turn and decide what to say *given* the edit. Returning text on the same turn makes the memory mutation invisible to the response and lets the model answer from pre-edit state.
- C. The FIFO queue would otherwise overflow before the response is rendered.
- D. Because the OS metaphor requires a context switch between tool and model turns.

### 4. Ch. 02 is explicit that MemGPT's eviction is **write-first**. Which of the following sequences actually matches that discipline?

- A. Delete the oldest K FIFO messages. If the summary later turns out to need them, call `conversation_search` to pull them back.
- B. Summarise the oldest K FIFO messages into `working_context["summary"]`, then also copy the raw originals into recall / episodic storage, and *only then* drop them from the FIFO.
- C. Summarise the oldest K messages into a new summary that fully replaces the prior summary, and drop the originals.
- D. Flush the FIFO to disk unchanged; summarise lazily on the next recall query.

### 5. Ch. 03 orders the write gates for a new piece of content as (1) volatility → (2) event-vs-fact → (3) atomic-vs-policy → (4) confidence / PII. A model emits an inferred attribute about the user — "user seems frustrated" — with modelled confidence 0.4. Walk it through the gates. Where does ch. 03's worked table route it?

- A. Semantic — it is a fact about the subject.
- B. Procedural — it is a rule about how to behave with this user.
- C. *Do not write*, or write to episodic with `confidence=0.4` and a provenance tag — the confidence / PII gate rejects the write as a persistent semantic fact because the model's self-rated confidence is below the semantic threshold (ch. 03 recommends preferring episodic over semantic when confidence < 0.6).
- D. Short-term only — the summariser will eventually promote it.

### 6. A teammate proposes modelling "for user u-123, use a gentle tone" as a **procedural** memory entry. Ch. 03 (and ch. 06) object to this specifically. What is the objection?

- A. Procedural memory cannot be subject-scoped, so there is nowhere to attach `u-123`.
- B. Procedural memory is reserved for policies *about how the agent behaves*; a rule that reads "for user X, do Y" is actually a semantic fact about user X and belongs in semantic memory (where the chapter-06 retention and forget policies apply — procedural memory is explicitly "not personal data").
- C. The agent cannot read procedural blocks at runtime.
- D. Procedural memory is operator-authored only and does not accept runtime writes.

### 7. Ch. 04 recommends `trim_messages(..., strategy="last", include_system=True, start_on="human", token_counter=...)`. The team's first draft omits `start_on="human"`. Which specific bug does `start_on="human"` prevent?

- A. The trimmed window starting mid-sentence inside a long user turn.
- B. Dropping an assistant turn (with its `tool_calls`) without also dropping the matching tool-result user turn (or vice versa), leaving the model with an inconsistent history where a tool call has no result or a tool result has no call.
- C. The system message being silently removed under budget pressure.
- D. The tokeniser double-counting markdown delimiters on human turns.

### 8. Ch. 04 says the LangGraph pattern-2 summariser should be **incremental** — `call_summariser(prior_summary, new_turns) → new_summary` — rather than re-run from scratch over the whole history on each eviction. Which combination of reasons does the chapter give?

- A. Re-summarising from scratch is forbidden by the LangGraph `SummarizationNode` API.
- B. It wastes tokens on the summariser call, and it is non-deterministic — the summary drifts across turns as the summariser re-interprets older content, eroding earlier content the earlier summary had captured.
- C. Only incremental summarisation can be persisted by `BaseCheckpointSaver`.
- D. Re-summarising from scratch violates GDPR Article 17.

### 9. Ch. 05's `consider_semantic_write(...)` pipeline runs four decisions in a specific order before a semantic write happens. A proposed implementation runs the decision step (ADD / UPDATE / NOOP / DELETE over related memories) *before* the PII and confidence gates "to save on the related-memory recall for content we would reject anyway." Why does ch. 05 insist the order is PII → confidence → decision → supersede-by-demotion?

- A. Reordering changes the recall latency.
- B. Sensitive PII must never reach a persistent store, including transiently for "deciding" — the PII gate is a hard block on the write path. The confidence gate also drops low-confidence inferences that have no business reaching the decision step. Reordering means sensitive content fans out into the related-memory query and the decision prompt, which defeats the gate.
- C. The decision step's LLM call is cheaper after the PII gate.
- D. Mem0's API does not accept an out-of-order pipeline.

### 10. Ch. 05 ships a worked example of the rendered slot-7 bytes. A reviewer proposes collapsing the wrappers — `<memory_summary>`, `<memory_facts>`, `<memory_events>`, `<memory_procedures>` — into a single `<memory>…</memory>` block "so the model doesn't waste tokens on nested tags." What does ch. 05 say about one-wrapper-per-tier?

- A. It is purely cosmetic; the tags are stripped by the tokeniser.
- B. One wrapper per tier is deliberate: the model can tell summary from fact from event from procedure, which matters for how the model attributes its own answers and for citation precision (ch. 05 mod-103 argument). Collapsing the wrappers loses that signal.
- C. The wrappers exist to help the vector index; they can be removed from the prompt.
- D. Nested XML is required by the Anthropic Messages API for memory content.

### 11. Ch. 06's PII table is explicit about **sensitive** PII (health, finance, credentials, biometrics, GDPR Art. 9 categories). A proposal is to write sensitive-PII content to the semantic tier "with a shorter TTL" so the agent can personalise. What is the chapter's verdict?

- A. Allowed, provided the TTL is below 24 hours.
- B. Allowed in semantic if the user has given consent to a specific use.
- C. Refused across every persistent tier. Sensitive PII is **short-term-only** — it can appear in the current turn's message buffer because the user said it, but it is never promoted to summary, episodic, semantic, or procedural. The chapter-04 eviction loop drops it instead of archiving it; TTL is not a lever that opens this door.
- D. Allowed in episodic because episodic is a time-ordered log, not a durable fact store.

### 12. A reviewer reads the `forget_subject(subject_id)` implementation and sees it only calls `long_term_store.forget(...)`. They ask whether that is a complete right-to-be-forgotten fan-out. Ch. 06 gives a specific answer. What is missing from this implementation?

- A. Nothing — `long_term_store.forget` is defined to cascade across every tier automatically.
- B. The LangGraph checkpointer (short-term + summarisation buffer state) and any auxiliary subject-keyed stores — vector shards, consent records, learned classifier state keyed to the subject — plus the audit-event emission. `forget(...)` is a *fan-out* across every store the feature touches, not a single-store call; a forget that misses the checkpointer leaves active-session personal data intact.
- C. The audit log itself should also be erased on forget.
- D. The LLM provider's conversation history should be erased via the provider API.

## Answer key

1. **B.** Ch. 01's "Memory vs. retrieval — three real differences" table names direction (read-write vs. read-only), scope (user / session vs. corpus-wide), governance load (PII, retention, RTBF, user-scoping), and failure cost of a bad write ("high — a wrong 'fact' about a user persists across sessions"). The same chapter's opening gloss is explicit: "a memory layer that silently writes a wrong fact about a user is a *persistent* bug that compounds across sessions."

2. **B.** Ch. 01's `MemoryRecord` definition carries `subject_id` as a required field; the same chapter lists "`subject_id` is separate from everything else … mix tenants in one subject and you have a data-leak incident" as one of the three things to notice about the interface. Ch. 06 reinforces this at the policy layer ("every write and every read takes a `subject_id`. No `global memory` calls exist in the interface. A write with a missing scope is an error, not a fallback to `global`.").

3. **B.** Ch. 02's "four details that are easy to miss" names this explicitly: "Tool calls bounce. The loop does not return text to the user on a turn where the model chose to call a memory tool. Instead it re-invokes the model so the model can see its own edit and decide what to say next." The same chapter's pitfall list echoes the failure mode — "not showing the model its own memory edit."

4. **B.** Ch. 02's "eviction is write-first" principle: "Before deleting old turns, the oldest-K are summarised *into* working context, and the raw originals are copied into recall storage so semantic search can still find them. Eviction is never pure deletion." A re-states it in the summary ("summarise into working context and archive originals before deleting raw turns").

5. **C.** Ch. 03's worked write-policy table lists exactly this content — "User seems frustrated (model inference)" — as "*do not write* OR episodic with confidence 0.4" with the rationale "Low confidence; risk of persistent mislabel." The chapter's failure-modes section repeats the rule: "Writing every model inference into semantic memory produces a store full of confabulations. Gate on confidence; prefer `episodic` with provenance over `semantic` when confidence < 0.6."

6. **B.** Ch. 03's procedural-tier gloss draws the exact distinction: "Procedural memory is often confused with system-prompt content. The distinction: system prompt is static, authored, released with the application; procedural memory is dynamic, grown, specific to a subject or to observed patterns." Ch. 06 sharpens it in the PII table footnote — "Procedural memory is never personal. Procedural policies are rules about *how the agent behaves*, not facts about a specific person. If a rule reads like `for user Hana, do X,` it is actually a semantic fact about Hana, not a procedure." That fact also then falls under the chapter-06 retention / forget policy.

7. **B.** Ch. 04's pitfalls section names this directly: "Trimming inside a tool-call exchange. Dropping an assistant turn that contained tool calls without dropping its tool results (or vice versa) leaves the model with an inconsistent history. `trim_messages(start_on="human")` avoids this; hand-rolled trimming must check pairing." `include_system=True` prevents a *different* bug (silent system-message drop), so C is a real but separate invariant.

8. **B.** Ch. 04's pattern-2 decisions and pitfalls name both effects: "The summariser is incremental. `call_summariser(prior_summary, new_turns)` takes the previous summary as input and emits an updated one. A from-scratch summarisation on every eviction event erodes earlier content" and "Re-summarising from scratch every turn. Non-incremental summarisation (1) wastes tokens on the summariser call and (2) is non-deterministic; the summary drifts across turns."

9. **B.** Ch. 05's "semantic-write pipeline in one page" lists the four invariants in strict order: "PII gate first. Sensitive PII never becomes a persistent memory, regardless of confidence. Confidence gate second. Low-confidence model inferences do not turn into facts. Decision over related memories. … Supersede by demotion, not deletion." Ch. 06 reinforces that the PII gate is a hard block ("the fact that *a* classifier sits in front of the write gate is non-negotiable"). Running the decision before the gates fans the content out into recall and into the decision prompt — exactly what the PII gate is designed to prevent.

10. **B.** Ch. 05's "Recall into slot 7 — the shape of the rendered bytes" calls out the decision explicitly: "One wrapper per tier. The model can tell summary from fact from event from procedure. This matters for how the model attributes its own answers (and for citations — mod-103 chapter 05 argues this at length)." The chapter also mandates "provenance exposed on facts" and "no subject_id in the body."

11. **C.** Ch. 06's PII-write-gate table maps sensitive PII to ✔ for short-term only and ✘ for summary / episodic / semantic / procedural; the prose is explicit: "Sensitive PII is short-term-only. It can appear in the current turn's message buffer because the user said it, but it does not get promoted into any persistent tier. The chapter 04 eviction loop drops it instead of archiving it." TTL applies only to records that are allowed to be written at all.

12. **B.** Ch. 06's RTBF section lists the fan-out as "short-term buffer … summarisation buffer … episodic records … semantic records … Procedural records *that refer to this subject by id* … The full list is why `forget(...)` is a *fan-out*, not a single-store call." The same section's reference implementation hits the LangGraph checkpointer first, then the long-term store, then "any derived indexes — vector shards, summary caches, learned classifier state keyed by this subject," then emits an audit event. The audit log itself is *retained*, not erased (option C is wrong) — the chapter is explicit that "the fact *that* a forget event happened is retained, with just enough metadata … to prove the erasure."
