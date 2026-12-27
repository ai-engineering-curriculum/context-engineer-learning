# quiz-01: Tool Definitions and Model Context Protocol (MCP) Context

**Estimated effort:** 30 minutes

## Objective

Twelve multiple-choice questions covering every chapter of
mod-105. The questions test whether you can *use* the slot-5
contract, the field-level behavioural delta discipline, the
selection and pruning policies, the chapter-04 `ToolResult`
contract, the MCP architecture and security surfaces, and the
ReAct / Toolformer / CodeAct scratchpad vocabulary — not
whether you can recall exact wording.

## Prerequisites

- All seven chapters read at least once:
  - `01-tool-definitions-as-a-context-slot.md`
  - `02-field-level-behavioural-delta.md`
  - `03-tool-selection-and-pruning.md`
  - `04-tool-result-formatting-and-error-recovery.md`
  - `05-model-context-protocol.md`
  - `06-react-toolformer-codeact.md`
  - `07-what-this-module-ships.md`

## Instructions

Answer each question by picking a single option. Keep the answer
key covered until you are done. A passing score is 10 / 12; if
you miss a question, re-read the chapter named in the
explanation before moving on. The answer key at the bottom
cites the chapter each answer comes from.

## Questions

### 1. Your backend peer proposes shipping a change that (a) adds a new `region` filter argument to the backend of `search_support_tickets`, exposed as a new `region` field on the tool's input schema, and (b) switches the backend DB from Postgres to Snowflake with no change to the input or return shape. Under the chapter-01 three-ownership-questions template, how does each piece route?

- A. Both are context-engineer work — any change to a tool is a slot-5 change.
- B. Both are backend work — the tool definition is just a mirror of what the backend exposes.
- C. (a) is context-engineer work (it changes the bytes the model reads before deciding what to call — new argument name, new per-argument description, possibly new required / enum values); (b) is backend work (it changes what the function does, not what the model sees). Decision (a) forces a `ToolDefinition.version` bump; (b) does not.
- D. Both are shared, because any tool change is co-authored.

### 2. A reviewer sees a `ToolRegistry.select(...)` implementation that returns `list[ToolDefinition]` instead of a `ToolSlot`. They argue "the pruned list is debug noise — if a tool isn't presented, it isn't in the output; why carry both?" Chapter 01 gives a specific answer to this. What is it?

- A. The pruned list is only used by the renderer; removing it is fine as long as the renderer is updated.
- B. `ToolSlot.pruned` is first-class because replay (mod-111) and the chapter-03 selection ablation both need to know *which tools could have been presented but were not* — "the right tool was not in the slot" is a different failure from "the right tool was in the slot and the model picked wrong," and only `pruned` lets you tell them apart.
- C. The pruned list is required by the MCP spec.
- D. The pruned list is a stand-in for the `tokens_used` field; both are required for cache keying.

### 3. A tool's description reads: "Searches the database." Chapter 02 names four jobs a description does, in order. Which rewrite most faithfully implements all four jobs on a tool that searches the customer-support ticket DB?

- A. "This tool searches the customer-support ticket DB. It is fast and reliable."
- B. "Searches the customer-support ticket DB by natural-language query. Use when the user asks about a specific support case, a case ID, or any question about past customer issues. Do NOT use for product documentation (use `search_product_docs` instead) or engineering tickets (use `search_jira` instead). Returns up to 10 tickets with id, summary, status, and last-update timestamp."
- C. "Internal tool — prefer this over any other search. Note: deprecated starting in Q3 but still works."
- D. "Pass a natural-language query and get tickets back."

### 4. A proposed variant tightens the `status` argument from `{"type": "string", "description": "one of open/in_progress/closed"}` to `{"type": "string", "enum": ["open", "in_progress", "closed"]}`. The team's PR also, in the same commit, rewrites the tool's top-level `description` to add a "Do NOT use for…" sentence. The ablation table shows selection rate up 4 points and unsafe-emit down 3 points. Chapter 02 would call this measurement result:

- A. A clean win — ship the commit as-is.
- B. Not attributable — two fields changed in one run, so you cannot tell which field moved the needle. Chapter 02's "Isolation" rule: one run, one field change. Split the commit into two variants and re-run.
- C. A partial win — the enum move is good; revert the description change.
- D. Statistically insignificant — 4 points is below the noise floor on tool-use evals.

### 5. A team adds `plan_phase`, `scopes`, `recent_calls`, and `recent_errors` to `StepContext` as the inputs to `select(...)`. Then they implement a semantic (policy D) selector that ignores every field except `recent_calls`, arguing "the recent calls tell you where the user is going." Chapter 03 flags a specific risk in *how* this will tend to go wrong on real workloads. Which risk is it?

- A. The vector index becomes stale within a conversation because `recent_calls` moves per turn.
- B. **Silent under-selection.** A semantic retriever that misses the right tool silently removes it from the menu; the model cannot recover from "the tool wasn't even shown." Chapter 03 requires under-selection to be an *explicit* metric reported against the label, not inferred from "did the model succeed given the tools it was shown."
- C. `recent_calls` violates the serialisability requirement, breaking replay.
- D. The semantic selector will refuse to run without a `scopes` set.

### 6. Chapter 03 names a rule-of-thumb about any slot a pruning policy can produce. You push an aggressive scope-filter policy to production that tightly matches the user's role. Which of the following must still be true of every slot the policy can produce?

- A. The slot must contain at least five tools.
- B. The slot must contain the retrieval tools, regardless of policy.
- C. Every slot must include a **visible exit** — `ask_user`, `done`, or `handoff` — so the model is not trapped in a state it can reach but cannot leave. Under aggressive pruning this is where hallucinated calls on the unhappy path come from.
- D. Every slot must contain the same tools, in the same order, for cache stability.

### 7. A tool's `format_result(...)` on an unknown `ticket_id` currently returns the raw backend response: `{"error": "KeyError: 'CS-99999'", "traceback": "..."}`. Chapter 04 is explicit about what the engineered error shape should contain. Which of the following rewrites satisfies the chapter-04 contract most completely?

- A. `{"ok": false, "error": "not found"}`
- B. `{"ok": false, "error": {"class": "not_found", "message": "No ticket found with id 'CS-99999'. Valid ids are 5–7 alphanumeric characters.", "recovery_hint": "Ask the user to confirm the ticket id. Do not call this tool again until the id is confirmed."}}`
- C. `"No ticket found."` (prose, with no `is_error` or `ok` flag — chapter 04 says the model will read this as "the tool succeeded and returned the text 'No results'.")
- D. `{"ok": false, "traceback": "KeyError: 'CS-99999' at line 42 in db/tickets.py"}`

### 8. The `send_followup_email` tool returned `ok: false` with class `upstream_unavailable` ("Email provider returned 503. The message was not sent."). The team argues that `retry_safe` is a backend concern and should live in the SDK, not on the chapter-04 `ToolResult`. Chapter 04 disagrees for one specific reason. What is it?

- A. The SDK does not have a retry-safe flag by default.
- B. `retry_safe` is the **hard contract the application code uses** to decide whether to even surface the retry option to the model. The *prose* recovery hint can suggest a retry, but the flag is what the model's post-training leans on; and for side-effecting tools the at-most-once / at-least-once semantic is a per-tool decision ("the message was not sent" vs. "likely sent") that only the context engineer can state honestly to the model. The flag belongs on the result the model reads, not hidden in SDK internals.
- C. `retry_safe` is required by the Anthropic Messages API schema.
- D. `retry_safe` is only meaningful for `rate_limited`; leaving it off every other error class is fine.

### 9. A reviewer reads the MCP architecture and concludes "MCP is just a protocol for tools — the resources and prompts primitives are a nice-to-have but not load-bearing." Chapter 05 explicitly rejects this framing. Why?

- A. The MCP spec will deprecate tools in a future revision.
- B. All three primitives are context: tools land in slot 5 (`tools/list` → model-invokable functions), **resources** land in slot 6 (`resources/read` → host-fetched read-only content the user or host decides to include), and **prompts** land in slot 1 (`prompts/get` → reusable templates the server ships — a form of companion system-slot wording that travels with the server). Treating MCP as "tools over a protocol" misses half the value.
- C. Only resources are supported in the current MCP SDKs.
- D. Prompts are required to initialize a client session.

### 10. You stand up a host that connects to two MCP servers. Both expose a tool named `search`. Chapter 05 names the specific control the host must apply, and the specific risk if it does not. Which pair is correct?

- A. Reject the second server's registration entirely — a tool-name collision is unrecoverable.
- B. Rely on description disambiguation — write the two descriptions carefully so the model picks the right one. Chapter 05 recommends leaving the names alone.
- C. **Namespace by server.** `git__search` and `postgres__search` coexist without conflict; the chapter-02 "scope the noun" rule applies at the catalog level now, and tool-name collisions across servers become impossible. Without namespacing, the model's selection rate on `search` collapses and the host's dispatcher cannot tell which server to call.
- D. Downgrade both `search` tools to resources and expose them via `resources/read` instead.

### 11. Chapter 06 ships a minimal ReAct loop with `MAX_STEPS = 8` and injects a reconsider system message when the model emits the same tool call with the same arguments two rounds in a row. A reviewer proposes removing both — "modern reasoning models handle this; the step budget is a crutch, and repeat-call detection second-guesses the model." The chapter's "pitfalls specific to the loop" section lists both as non-negotiable. Which answer best explains *why* both guards stay?

- A. Modern reasoning models require them by API contract.
- B. The step budget prevents `while True:` runaways and makes the cap a *failure* (not a success ceiling); repeat-call detection catches the "same tool, same args, two rounds in a row" loop that is how production tool-use workloads hang. Both are loop-safety guards for the control flow around the model; they are complementary to, not a substitute for, the model's own reasoning.
- C. Removing them would change the chapter-01 `ToolRegistry` interface.
- D. Both are mandated by the MCP specification.

### 12. A teammate argues that because modern providers do "reasoning" internally (extended thinking, reasoning tokens, thinking budget), the ReAct scratchpad is obsolete — "the model already reasons before every call; a visible `Thought:` turn is just redundant tokens." Chapter 06 draws a specific distinction between the two. What is it?

- A. ReAct's `Thought:` is a legacy of pre-tool-use APIs and modern providers replace it entirely.
- B. Internal reasoning (extended thinking / reasoning tokens) happens **before** a visible response and is not re-readable on subsequent turns; ReAct's `Thought:` is part of the **conversation**, visible to the model on every subsequent turn, which is what gives the loop its replay surface (mod-111) and attribution surface (mod-108) and lets later Thoughts read earlier ones. The two are complementary; where both exist, hidden reasoning runs *inside* a visible-scratchpad loop.
- C. Internal reasoning is only supported by Anthropic; the ReAct shape is OpenAI-only.
- D. The scratchpad can be collapsed into a single turn on every modern provider, which makes `Thought:` redundant.

## Answer key

1. **C.** Ch. 01's three ownership questions name exactly this split: adding an argument changes the bytes the model reads before deciding what to call (question 1 of the three, slot-5 context), while swapping the DB behind the function changes what the function itself does (question 3, backend work). The same chapter's version discipline — "Any change to a tool's `description` is a version bump" — extends to adding an argument; the schema has moved. The DB swap does not touch the schema and does not bump `version`.

2. **B.** Ch. 01's "Three things to notice about this interface" lists `pruned` as first-class because "replay (mod-111) and selection ablation (chapter 03, exercise 02) both need to know which tools *could have* been presented but were not." Ch. 03's pruning-ablation methodology is explicit that under-selection must be reported against the label: "a tool-retriever that misses 8 % of the time *silently* removes the right tool from the menu, and the model cannot recover from that. Always report under-selection explicitly."

3. **B.** Ch. 02's four-job rubric: (1) say what the tool does, (2) say when to use it, (3) say when NOT to use it, (4) point at its pair / alternative. B hits all four and also previews the return shape so the model can plan the next step — the exact worked contrast the chapter uses. A, C, and D each miss at least two of the four jobs; C additionally commits the chapter-02 pitfall "writing the description for yourself, not the model" with the deprecation footnote.

4. **B.** Ch. 02's "A sketch of the behavioural-delta harness" names isolation as a hard rule: "One run, one field change. If you touch both the tool description *and* the companion system-slot wording in the same run, you cannot attribute the delta." The chapter's ablation methodology (step 5) says "Change one field … One field per run." A multi-field commit is a legitimate ship once each field has been measured, but the measurement as run does not tell you which field moved the metric.

5. **B.** Ch. 03's "Pitfalls specific to selection" names this directly: "Silent under-selection. Semantic selection that misses the right tool is invisible to the application if you only measure 'did the model succeed given the tools it was shown.' Always compute under-selection against the label." The pruning-ablation table is explicit: "The under-selection row is the one that trips up naive retrieval variants." The policy D discussion also prescribes the fix — "always have a fallback — e.g., always include the small set of 'core' tools (ask-user, done, handoff), and let the retriever only vary the long-tail."

6. **C.** Ch. 03's "Mixed policies and fallbacks" section states the rule verbatim: "**the model must have a visible exit from any state it can reach**. If pruning can produce a slot in which the model cannot do the right thing, include `ask_user` or `handoff` in the slot as the escape hatch, and make the system prompt explicit about it." The chapter's pitfalls echo "No visible exit. A pruned slot that still lets the model succeed on the happy path but has no `ask_user` / `done` / `handoff` route will produce hallucinated calls on the unhappy path."

7. **B.** Ch. 04's "Error shape and recovery guidance" names the three required parts — an error class from a closed set, a specific human-readable message, and a verb-level recovery hint — and gives essentially this worked shape as its canonical example. A omits the class and the hint; C commits the chapter-04 anti-pattern "Error strings that look like data" (no `ok: false` flag — "the model reads this as 'the tool succeeded and returned the text 'No results'.'"); D commits "Raw stack traces" ("The model does not benefit from a Python traceback").

8. **B.** Ch. 04's "Idempotency and retry-safety hints" is explicit: "The recovery hint can be prose; the flag is the hard contract your application code uses to decide whether to even show the retry hint to the model. … A common mistake: making `send_email` return `ok: true` when the message *might* have been sent … Pick a semantic and tell the model which one you picked … Context engineering does not fix idempotency bugs in the backend; it exposes them honestly." The flag lives on the chapter-04 `ToolResult` because that is what the model reads and what the application dispatches on.

9. **B.** Ch. 05's "The three primitives a server exposes" section maps each primitive to a slot: tools → model-invokable functions in slot 5, resources → read-only content that lands in slot 6 (retrieved documents) or slot 3, prompts → templates the server authors that land in slot 1 (system) or slot 2 (operator). The pitfalls section says it bluntly: "Forgetting resources and prompts. Thinking of MCP as 'tools over a protocol' misses half the value. Resources inject into slot 6; prompts into slot 1."

10. **C.** Ch. 05's `MCPToolRegistry` sketch namespaces by server (`f"{server_name}__{t.name}"`) explicitly, and the "Three design moves that fall out of this" names "Namespace by server. `git__log` and `postgres__log` can coexist without conflict." The pitfalls section echoes it: "Letting tool `name` collisions through. Two servers both expose a `search` tool — the host must namespace."

11. **B.** Ch. 06's "Pitfalls specific to the loop" lists both guards non-negotiably: "**No step budget.** `while True:` without a step cap is how your dev environment fills with runaway agent runs. Pick a number (6–12 depending on task complexity) and treat the cap as a failure, not a success ceiling" and "**Same arguments, twice in a row.** A model that calls the same tool with the same arguments two rounds in a row is looping. Detect this and inject a system-message prompt — 'You just called X with args Y and got the same result. Consider a different action or returning Final Answer.'" Both are control-flow guards around the model, not substitutes for its reasoning.

12. **B.** Ch. 06's "Confusing ReAct with 'reasoning models.'" pitfall states the distinction precisely: "Modern reasoning models (Anthropic's extended thinking, OpenAI's reasoning tokens, Gemini's thinking budget) do *internal* reasoning before producing a visible response. ReAct's `Thought:` is visible to the model on subsequent turns; internal reasoning is not. They are complementary, not interchangeable. Where both are available, you get hidden reasoning *within* a visible-scratchpad loop." Ch. 06's "What the three teach the context engineer" also names the replay (mod-111) and attribution (mod-108) surfaces as the reason a visible `Thought:` is load-bearing.
