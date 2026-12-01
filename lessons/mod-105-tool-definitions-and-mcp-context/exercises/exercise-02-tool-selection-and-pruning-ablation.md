# exercise-02: Tool Selection and Pruning Ablation

**Estimated effort:** 2 hours

## Objective

Starting from the tools and the eval workload shipped in exercise 01,
implement at least two of the chapter-03 selection policies as
`ToolRegistry.select(...)` variants, and run an ablation across them
on the same frozen workload. Commit the metrics table and a short
decision note naming the shipped policy and the known failure modes.

The deliverable is not "the best possible selection policy for every
feature." It is "I measured what pruning does to my workload on at
least one non-trivial axis, I understand the trade-off between quality
and cost, and I can point at the under-selection row and say whether
it is acceptable."

## Prerequisites

- Exercise 01 complete — you have `tools/types.py`, at least three
  `ToolDefinition` objects, `tools/renderer.py`, `tools/delta_harness.py`,
  and the ≥ 20-case workload.
- Chapter `03-tool-selection-and-pruning.md` read.
- At least one additional tool authored to bring the catalogue to
  ≥ 6 tools. (A 3-tool catalogue is too small to see pruning effects.
  If your feature can't absorb more real tools, author plausible
  distractors — a `search_product_docs`, `search_jira`, `send_email`
  — so the selection problem is real.)

## What to produce

```
tools/
  registry.py                   # ToolRegistry implementation with select(...)
  selection/
    __init__.py
    full_catalog.py             # policy A — baseline
    scope_filter.py             # policy B
    semantic.py                 # policy D (if chosen)
    plan_gated.py               # policy C (if chosen; usually skipped unless agent exists)
  fixtures/
    scope_tags.yaml             # scope labels per tool
scripts/
  run_selection_ablation.py     # the ablation across at least two policies
notes/mod-105/
  selection-decision-note.md
```

### `tools/registry.py` — the registry implementation

Flesh out the chapter-01 `ToolRegistry` protocol into a concrete
implementation:

- `register(defn)` — add to an internal dict.
- `get(name)` — look up by name.
- `select(step_context)` — delegate to a selection policy; return a
  `ToolSlot` populated with both `presented` and `pruned`.
- `render(provider, slot)` — reuse `tools/renderer.py` from exercise 01.

Keep the policy itself injectable: `ToolRegistry(policy=full_catalog)`.

### `tools/selection/*.py` — the policies

At least two of these. Policy A (`full_catalog.py`) is always your
baseline. Pick one more from B / C / D depending on what makes sense
for your feature:

- **B — scope filter.** Needs `fixtures/scope_tags.yaml` mapping each
  tool to one or more scope tags, and a `decide_scopes(step_context)`
  function in `scope_filter.py`. Appropriate when tools split along
  tenant, role, or read-vs-write axes.
- **D — semantic.** Needs an index over tool descriptions. Use a
  trivial embedding (OpenAI `text-embedding-3-small`, Voyage, or
  Cohere) + cosine over NumPy if you want to keep it simple, or
  pgvector if you already have the mod-103 stack running. Include a
  "core" set that is always presented (your `ask_user`, `done`,
  `handoff` equivalents).
- **C — plan-phase gated.** Appropriate if you have an existing
  mod-104 / mod-110 agent loop. Requires a `plan_phase` field in
  `step_context` and a `PHASE_TO_TOOLS` map.

Each policy returns both `presented` and `pruned` on the `ToolSlot`.
The pruned list is first-class — it is where `ToolSlot.pruned`
reasons go for mod-111 replay.

### `tools/fixtures/scope_tags.yaml` — the scope tag file

If you implement policy B. One tag set per tool. Example:

```yaml
search_support_tickets: [support, read]
get_ticket: [support, read]
send_followup_email: [support, write]
search_product_docs: [docs, read]
search_jira: [engineering, read]
calculator: [utility, read]
```

Also commit `decide_scopes(step_context) -> frozenset[str]` in
`scope_filter.py`. For the exercise, something as simple as "always
`{support, read, utility}` unless the plan_phase is `send`, then
also `{write}`" is fine.

### `scripts/run_selection_ablation.py` — the ablation

A script that:

1. Loads the catalog (exercise-01 tools + the extras you added).
2. Loads the frozen workload (exercise-01 fixtures; extend if
   necessary so distractor-tool cases exist).
3. Runs the chapter-02 harness under each policy variant.
4. Prints the metrics table:

| Variant | Selection | Arg. grd. | Over-sel | Under-sel | p95 lat | Tokens/call | Est. $/1k |
|---|---|---|---|---|---|---|---|

Under-selection must be an explicit metric — not just "did the model
succeed given what it was shown" but "did the right tool exist in the
slot at all." If the expected tool is missing from `ToolSlot.presented`
for a case, that case is `under_selection = 1`.

### `notes/mod-105/selection-decision-note.md` — the decision note

Required sections:

1. **Policies measured.** One sentence each on what A and your
   chosen non-A policy do.
2. **The ablation table.** Full metrics across both policies on the
   same workload.
3. **The decision.** ≤ 200 words on which policy shipped and the
   known failure modes (especially under-selection rate and any
   latency / token trade-offs).
4. **The fallback / exit guarantee.** One short paragraph confirming
   every slot your policy can produce has a visible exit — an
   `ask_user`, `done`, or `handoff` tool — so the model is not
   trapped. (Add one if you don't have it.)

## Steps

1. Grow the catalogue to ≥ 6 tools if it isn't already. Add
   plausible distractors — the selection problem is not real at
   3 tools.
2. Extend the fixture file with at least 5 cases per added tool so
   the workload actually exercises pruning. Include at least 3
   "ambiguous" cases where two tools could plausibly match.
3. Implement policy A (`full_catalog`) — this is free and your
   baseline.
4. Implement your chosen second policy. Keep it simple; the
   measurement is more interesting than the policy.
5. Run the ablation script. Commit the metrics table to the
   decision note.
6. Add / confirm the visible-exit guarantee in the slot.

## Acceptance criteria

- `tools/registry.py` implements the chapter-01 `ToolRegistry`
  protocol; `select(step_context)` returns a `ToolSlot` with both
  `presented` and `pruned` populated.
- At least two policies implemented, one of which is the baseline
  full catalog. The non-baseline policy is one of B, C, or D.
- `scripts/run_selection_ablation.py` prints the full metrics table
  with an explicit under-selection row. Two runs produce the same
  numbers (determinism).
- `notes/mod-105/selection-decision-note.md` has all four required
  sections. The decision names at least one shipped policy and at
  least one failure mode.
- Every slot the shipped policy can produce includes at least one
  visible-exit tool (`ask_user`, `done`, or `handoff`). A test
  asserts this invariant.
- `ToolSlot.pruned` carries a `(tool_name, reason)` tuple for every
  tool pruned on a given call. Spot-check: pick a case, run
  `select(...)` on it, assert at least one pruned reason is not
  the string `""`.

## Stretch goals

- Implement a third policy and add its column to the table.
- Run the ablation on a larger catalogue (invent additional distractors
  to get to 20+ tools). Note the shape of the under-selection curve.
- Add a "session-sticky" wrapper around your policy — once a tool is
  successfully called in a conversation, pin it. Measure the cache-
  hit implication (mod-106 preview).
- Expose the selection policy to the user: present them with a
  "which tools to use" chooser (like an MCP host does) and record
  which tools they pin. Compare pinned vs. algorithmic selection.
- Instrument `ToolSlot` emission as a JSONL trace. Mod-111 will
  pick this up; a small investment now pays back.
