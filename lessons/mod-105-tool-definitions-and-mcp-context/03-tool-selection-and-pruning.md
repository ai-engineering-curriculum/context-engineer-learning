# Tool Selection and Pruning

## Motivation

Chapter 02 defended the fields inside one tool definition. This chapter
defends the set of tools that enter slot 5 on a given call. "More tools"
is not a free move — every tool in the slot costs tokens on every call,
reshapes the model's priors, raises the wrong-tool rate, and often
dilutes the model's attention away from the few tools that actually
matter for this step.

A practical rule, widely confirmed on production tool-use workloads: a
model routinely asked to pick from 30+ tools picks worse, slower, and
more expensively than a model routinely asked to pick from 5 — even when
those 5 are a subset of the 30 and are the *correct* 5 for the step.

Tool selection and pruning is the discipline of presenting **only the
tools this step needs**, by policy, and measuring the quality / latency /
cost delta. This chapter covers the policies, the measurement, and the
pitfalls.

## The problem, in one picture

```
catalog (registry)                 slot-5 on this call
  ┌──────────────┐                   ┌──────────────┐
  │ 47 tools     │   ── select() ──▶ │ 4–8 tools    │
  │ (full menu)  │   step_context     │ (the step)   │
  └──────────────┘                   └──────────────┘
         ▲                                   │
         │                                   ▼
   authored once                     the model sees these
   in a registry                     on this call only
```

The catalog is stable per service / per agent. The slot-5 render is
per-step. `select(step_context) -> ToolSlot` from chapter 01 is the
decision function. This chapter is about *how* that function decides.

## Why pruning matters, measurably

Ablations on real stacks tend to show the same shape (vendor case
studies and published agent benchmarks document this
qualitatively — verify the exact magnitude on your own workload with
chapter 02's harness):

- **Selection accuracy declines with catalog size.** Models confuse
  neighbouring tools more as the set grows — especially tools with
  similar names or overlapping descriptions.
- **Latency grows.** Rendering 40 tools into the tool block adds tokens
  on every prompt. Where cache-coherent prefixes still help (mod-106),
  longer prefixes still take longer to fill. Where they don't, the cost
  is on every single call.
- **Token cost compounds.** Tools are repeated on every turn of a multi-
  turn conversation. A 2,000-token tool block × 20 turns = 40,000 input
  tokens per conversation.
- **Loop / retry rate grows.** A larger menu increases the chance the
  model picks a nearby-wrong tool, gets a confusing result, and retries.

Exercise 02 is where you measure these on your workload. Do not accept
them on authority.

## Four selection policies

A context engineer picks between four policies, in increasing engineering
cost. Pick the simplest that clears the eval.

### Policy 1 — Static full catalog

Present every tool, every call. The default on most quickstart
tutorials.

- **When to use:** catalog ≤ ~8 tools *and* every tool is plausibly
  relevant to every call *and* total token footprint is small.
- **When to avoid:** anything larger than that. Default to a selection
  policy once the catalog crosses roughly a dozen tools.
- **Baseline for ablation:** this is always variant A in exercise 02.

### Policy 2 — Rule-based / scope filters

Tools tagged by scope; the application decides which scopes apply.

```python
def select(step_context: dict) -> ToolSlot:
    scopes = decide_scopes(step_context)        # e.g. {"support", "read-only"}
    tools = [t for t in registry.all() if t.scope_tags & scopes]
    return ToolSlot(presented=tools, rendered=..., tokens_used=...,
                    pruned=[(t.name, "scope miss") for t in registry.all()
                            if t.name not in {u.name for u in tools}])
```

- **When to use:** the tool set splits along obvious axes (read vs.
  write, tenant, feature flag, user role, plan tier). Scope is cheap and
  interpretable.
- **When to avoid:** the right scope depends on the *content* of the
  user's query, not on static state.
- **Testability:** easy. Scope tags are data; the decision is a boolean
  function of state.
- **Governance affordance:** this is also how you implement
  authorization-by-tool-set. The mod-109 handoff lives here.

### Policy 3 — State-driven / plan-step gated

Tools gated by *where the agent is in its plan*. The plan says "I am in
the research step"; the slot presents only research tools.

```python
def select(step_context: dict) -> ToolSlot:
    phase = step_context["current_phase"]   # "research" | "draft" | "review" | "send"
    allowed = PHASE_TO_TOOLS[phase]
    tools = [registry.get(name) for name in allowed]
    return ToolSlot(...)
```

- **When to use:** a multi-step agent (mod-110) where phase transitions
  are explicit and the catalog is phase-ordered.
- **When to avoid:** single-turn / reactive workloads where phases are
  not defined.
- **Risk:** stale phase state → the model is asked to act without the
  right tools. Make phase transitions observable (mod-111).

### Policy 4 — Retrieval-indexed / semantic selection

The catalog is indexed; a retriever picks the top-k tools semantically
similar to the user's query / plan step.

```python
def select(step_context: dict) -> ToolSlot:
    query = step_context["user_query"] + " " + step_context.get("plan_summary", "")
    hits = tool_index.search(query, k=6)
    tools = [registry.get(h.tool_name) for h in hits]
    return ToolSlot(...)
```

- **When to use:** very large catalogs (dozens to hundreds). This is the
  MCP-host pattern — the host knows about many servers' tools; it
  presents only the relevant ones.
- **When to avoid:** small, well-scoped catalogs where the retrieval
  overhead is not justified.
- **Dependencies:** needs an index over tool descriptions, which means
  mod-103's vocabulary (embeddings, BM25, rerank) applies. Co-authored
  with `rag-engineer`.
- **Failure mode:** tools the model needs but did not retrieve. Always
  have a fallback — e.g., always include the small set of "core" tools
  (ask-user, done, handoff), and let the retriever only vary the
  long-tail.

Many production systems combine (2) + (4): scope-filter first, semantic
rank within the scope. Chapter 05 shows the MCP host doing this.

## The step-context input

`select(step_context)` is only as good as the context it is given. The
useful fields, in roughly descending priority:

- **The current user query / turn.** Directly feeds semantic selection.
- **Scopes from application state.** Tenant, user role, feature flags,
  consent flags.
- **Plan phase from the agent / workflow.** When mod-110 is driving.
- **Previous tool calls in this conversation.** "The user just called
  `search_tickets`; promote `get_ticket` in the next slot."
- **Previous tool errors.** "The last `send_email` failed with auth; do
  not re-present it this turn."
- **Cache-coherence hints.** Mod-106 cares about which tool-block prefix
  can be reused across turns; selection should prefer stability over
  marginal relevance when the delta is small.

A deliberately minimal structure:

```python
@dataclass(frozen=True)
class StepContext:
    user_query: str
    conversation_so_far: list[dict]
    plan_phase: str | None
    scopes: frozenset[str]
    recent_calls: list[tuple[str, dict]]       # (tool_name, args)
    recent_errors: list[tuple[str, str]]       # (tool_name, error_class)
```

The step-context object lands under `step_context: dict` in the chapter-01
`select(...)` signature. Keep it serialisable so mod-111's replay can
reconstruct the slot decision.

## Measuring the delta — the pruning ablation

This is the twin of chapter 02's field-level ablation, with the field
under test being "the set of presented tools."

Three or four variants, same workload:

| Variant | Tools presented | Notes |
|---|---|---|
| A — full catalog | all registered tools | baseline |
| B — rule-based scope filter | tools passing the scope filter | measures (2) |
| C — plan-phase gated | tools gated by the current phase | measures (3); needs a plan |
| D — semantic top-6 + core | semantic top-6 + fixed core set | measures (4) |

Metrics per variant, on the same frozen workload:

| Metric | What it measures |
|---|---|
| **Selection rate** | Did the model call the expected tool for this query? (Falls to 0 if the tool was pruned incorrectly.) |
| **Argument grounding** | Did it fill the arguments correctly? |
| **Over-selection rate** | How often did it call a nearby-wrong tool that happened to be in the slot? |
| **Under-selection / fallback rate** | How often was the right tool not presented at all? |
| **p50 / p95 latency per call** | Including tool-block render time. |
| **Tokens per call (input + output)** | Including the tool block. |
| **Dollar cost per 1 000 calls** | At your provider's prices. Mod-106 refines. |

The under-selection row is the one that trips up naive retrieval
variants: a tool-retriever that misses 8 % of the time *silently*
removes the right tool from the menu, and the model cannot recover from
that. Always report under-selection explicitly.

A worked example of the table a team might produce for a 47-tool
catalog (specific numbers illustrative — produce your own on your stack):

<!-- needs-research: real production ablation numbers from a public case study. The qualitative shape below is standard; the exact magnitudes depend on catalog. -->

| Variant | Selection | Arg. grd. | Over-sel | Under-sel | p95 latency | Tokens/call | $/1k |
|---|---|---|---|---|---|---|---|
| A — full catalog | 0.62 | 0.74 | 0.18 | 0.00 | 2.8 s | 5 400 | $X |
| B — scope filter | 0.78 | 0.81 | 0.09 | 0.02 | 2.0 s | 2 100 | $Y |
| D — semantic + core | 0.83 | 0.84 | 0.05 | 0.04 | 1.9 s | 1 800 | $Z |

The *trade* is readable off the table: policy D gives the best selection
and the lowest cost, at the price of a 4 % under-selection rate. Whether
that is acceptable is a product decision, and it must be stated in the
exercise-02 decision note.

## Mixed policies and fallbacks

Pure policies are rare in production. Common mixes:

- **Scope filter + always-included core.** Scope filter the long tail;
  always include `done`, `ask_user`, and `handoff`. Chapter 06 uses this
  shape.
- **Semantic + scope + always-included.** Three-layer sieve. Scope first
  (cheap, interpretable), semantic within scope (dynamic), always-core on
  top (safety net).
- **Phase gate + semantic within phase.** Agents with plans use the
  phase as a coarse filter; within a phase, semantics handles the fine
  grain.
- **Session-sticky selection.** Once a tool has been successfully called
  in a conversation, pin it for the rest of the session. Avoids cache
  thrash (mod-106) and avoids the model "forgetting" a useful tool is
  available.

Rule of thumb for fallbacks: **the model must have a visible exit from
any state it can reach**. If pruning can produce a slot in which the model
cannot do the right thing, include `ask_user` or `handoff` in the slot as
the escape hatch, and make the system prompt explicit about it.

## The MCP connection, previewed

Chapter 05 covers MCP in depth. A preview: MCP servers each expose a
list of tools (plus resources, plus prompts). An MCP *host* — Claude
Desktop, an IDE extension, or your own agent framework — discovers these
tools and must present *some* of them to the model.

The host is doing exactly the selection problem this chapter describes.
Common host behaviours:

- **Present all tools from all connected servers.** Default in early MCP
  hosts; breaks down past a few servers.
- **User-pinned tools.** The user explicitly picks which servers'
  tools should be live.
- **Semantic routing across servers.** The host indexes tool
  descriptions across all connected servers and routes dynamically.

Exercise 02 takes the MCP host shape explicitly as one of the ablation
targets.

## Pitfalls specific to selection

- **Silent under-selection.** Semantic selection that misses the right
  tool is invisible to the application if you only measure "did the model
  succeed given the tools it was shown." Always compute under-selection
  against the label.
- **Selection thrash across turns.** If the slot's presented set changes
  between turns, mod-106's cache for the tool prefix invalidates. Prefer
  a sticky policy within a conversation unless the variance is genuinely
  value-creating.
- **Scope-tag drift.** Tools are added to the registry without scope
  tags; scope filters silently drop them from the slot. Enforce "every
  registered tool has at least one scope tag" as a registration
  invariant.
- **Semantic selection run on the user query alone.** For multi-turn
  conversations, the latest user message is often not enough context.
  Feed the recent conversation plus the plan summary.
- **No visible exit.** A pruned slot that still lets the model succeed
  on the happy path but has no `ask_user` / `done` / `handoff` route
  will produce hallucinated calls on the unhappy path. Always include
  the exits.
- **Treating selection as a one-time decision.** The right slot at turn
  1 is not necessarily the right slot at turn 5. `select(...)` is called
  on every turn; make it cheap enough to run every turn.

## Where this hands off

- **Mod-106.** Cache layout around slot 5. Any selection policy that
  varies the presented set across turns affects cache hit rate; the
  token-per-call numbers measured here feed mod-106's cost model.
- **Mod-108.** Selection rate, argument grounding, under-selection, and
  loop rate are the eval metrics proper. Mod-108 takes the exercise-02
  harness and adds statistical rigour (confidence intervals,
  stratification, drift detection).
- **Mod-109.** Scope-filter policies are governance surfaces. Who can
  *see* which tools is a controls question (RBAC for tool sets). The
  risk register maps here.
- **Mod-110.** Phase-gated selection is the shape used inside agent
  loops. Mod-110 reads this chapter's `select(...)` contract.
- **Mod-111.** `ToolSlot.pruned` is the replay surface — the record of
  which tools *could have* been presented but were not. Mod-111 traces it.

## Summary

- Slot 5 should contain only the tools the step needs. Larger tool sets
  cost more tokens, confuse selection, and dilute attention.
- Four policies: full catalog (default for ≤ ~8 tools), rule-based scope
  filter, plan-phase gated, retrieval / semantic selection. Production
  stacks usually combine (2) + (4) with a fixed "always-included" core.
- `select(step_context)` consumes user query, scopes, plan phase, recent
  calls, recent errors, and cache-coherence hints. Keep the step context
  serialisable for replay.
- Measure the selection delta the same way chapter 02 measured the field
  delta: frozen workload, labelled expected calls, one variable at a
  time, report selection / grounding / over- / under-selection /
  latency / tokens / cost.
- Always provide the model a visible exit from any slot it can reach —
  `ask_user`, `done`, or `handoff` — especially under aggressive
  pruning.
- Pitfalls: silent under-selection, selection thrash, scope-tag drift,
  semantic selection over too little context, missing exits, treating
  selection as a one-time decision.

Chapter 04 picks up the other half of the slot-5 cycle: how the tool's
*result* is formatted back into the envelope so the model routes the
next step correctly.
