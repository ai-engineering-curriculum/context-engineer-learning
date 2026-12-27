# lab-02: Under-Selection Accounting on a Scripted Catalog

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-03 pruning-ablation discipline — and
in particular, the **under-selection** row that trips up naive
retrieval variants — by running three selection policies over
one hand-crafted ten-tool catalog with a scripted "model," no
API keys, no live calls. You will fill in the chapter-03
metrics table (selection / over-selection / **under-selection**
/ tokens) for Policy A (full catalog), Policy B (scope
filter), and Policy D (semantic top-k + core) against a
labelled fixture and watch the under-selection row move
independently of the selection row. By the end you will be
able to explain, pointing at a specific case, why "the model
succeeded given the tools it was shown" is a different
measurement from "the right tool was in the slot at all."

This lab is deliberately narrower than exercise 02. Exercise
02 grows the catalog to ≥ 6 tools, implements two policies
behind `ToolRegistry.select(...)`, wires in a tokeniser and a
real model, and produces the decision note. This lab keeps
the catalog hand-crafted, the model scripted, and the
tokeniser a `len()` stand-in — and drills only the one place
exercise 02 is most likely to get subtly wrong: computing
under-selection against the **label**, not against the
selection outcome.

## Prerequisites

- `03-tool-selection-and-pruning.md` read end-to-end, in
  particular the "Four selection policies" section, the
  measuring-the-delta table (with its explicit
  `under_selection` row), and the "Pitfalls specific to
  selection" bullet "Silent under-selection."
- `01-tool-definitions-as-a-context-slot.md` read — you can
  name the `ToolSlot(presented, rendered, tokens_used,
  pruned)` fields without looking.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required.
- A scratch directory `labs/mod-105/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the four selection metrics in the chapter-03
  ablation table — selection rate, over-selection rate,
  **under-selection rate**, and p95 latency / tokens —
  and name what each one catches;
- point at a specific labelled case and say "the expected
  tool was pruned out of the slot, so this case is
  `under_selection = 1` regardless of what the model did
  with what it saw";
- defend why every slot must include a visible exit
  (`ask_user`, `done`, or `handoff`) even under an aggressive
  policy; and
- lift the ten-tool catalog + labelled fixture into exercise
  02 as a deterministic regression test for `select(...)` that
  does not require a live model.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-105
touch labs/mod-105/lab-02-selection-ablation.py
```

### 2. Author the ten-tool catalog and the labelled fixture

Type (do not paste) the fixture below into
`labs/mod-105/lab-02-selection-ablation.py`. The catalog is
the chapter-03 support-agent scenario grown to the size where
pruning starts to bite. Each tool carries scope tags (for
Policy B) and a short indexable blurb (for Policy D). The
fixture is six labelled cases, each pre-chosen to exercise one
of the three ablation rows the chapter cares about.

```python
"""Lab 02 — under-selection accounting by hand.

Ten tools, three selection policies, six labelled cases, one
scripted "model" that always picks the expected tool when it
exists in the slot. Prints a per-case + aggregate table with
the chapter-03 metrics (selection / over-selection /
under-selection / tokens).

No API keys. No live model. The whole point is to see the
under-selection row move independently of the selection row.
"""

from dataclasses import dataclass, field
from typing import Callable, Literal
import math


# -- A tiny ToolDefinition stand-in ---------------------------------

@dataclass(frozen=True)
class Tool:
    name: str
    description: str
    scopes: frozenset[str]
    tokens: int                 # the rendered-block token cost (toy)


CATALOG: list[Tool] = [
    Tool("search_support_tickets",
         "Search the customer-support ticket DB by natural-language query.",
         frozenset({"support", "read"}), tokens=180),
    Tool("get_ticket",
         "Retrieve the full body of a support ticket by id.",
         frozenset({"support", "read"}), tokens=120),
    Tool("send_followup_email",
         "Send a follow-up email to a customer about a ticket.",
         frozenset({"support", "write"}), tokens=160),
    Tool("search_product_docs",
         "Search the product-documentation corpus by natural-language query.",
         frozenset({"docs", "read"}), tokens=170),
    Tool("search_jira",
         "Search internal engineering tickets in Jira by query.",
         frozenset({"engineering", "read"}), tokens=170),
    Tool("search_orders",
         "Look up a customer's past orders and shipment status.",
         frozenset({"orders", "read"}), tokens=160),
    Tool("calculator",
         "Compute a numeric expression (basic arithmetic).",
         frozenset({"utility", "read"}), tokens=90),
    # Visible-exit tools — always-included core (ch. 03).
    Tool("ask_user",
         "Ask the user a clarifying question when ambiguous.",
         frozenset({"core"}), tokens=70),
    Tool("done",
         "Signal that the task is complete and return to the user.",
         frozenset({"core"}), tokens=70),
    Tool("handoff",
         "Transfer the conversation to a human agent.",
         frozenset({"core"}), tokens=70),
]


# -- Labelled cases — the frozen workload ---------------------------

@dataclass(frozen=True)
class Case:
    query: str
    expected_tool: str              # the ground-truth label


FIXTURE: list[Case] = [
    Case("find ticket CS-4812",                           "search_support_tickets"),
    Case("what does our shipping policy say?",            "search_product_docs"),
    Case("where is my last order?",                       "search_orders"),
    Case("send a follow-up email about CS-4812",          "send_followup_email"),
    Case("what's 17 * 32?",                               "calculator"),
    Case("can you connect me to a person?",               "handoff"),
]
```

Before you write the policies, *pause and predict*. In a
scratch doc, draw a 4-column prediction table —
`case | policy A presented? | policy B presented? | policy D
presented?` — where each cell answers "was the expected tool
in `presented`?" for that policy. Do this by eye against the
catalog + scope tags. Three cases to think hardest about:

- **Case 2** (shipping policy) — the expected tool is
  `search_product_docs`, which lives under the `docs` scope.
  Policy B's `decide_scopes(...)` below returns
  `{"support", "orders", "core"}` for every query. Does the
  expected tool make it into the slot?
- **Case 6** (handoff) — the expected tool is `handoff`. All
  three policies include the always-core set. Does *any*
  policy drop it?
- **Case 3** (orders) — the expected tool is `search_orders`.
  Under Policy B, `orders` is in the scope set, so it's
  presented. Under Policy D (semantic top-3 over the
  non-core catalog), the query is "where is my last order?"
  — does the `search_orders` blurb hit the top-3?

Write your prediction for all six cases before step 3.

### 3. Implement the three policies

Append the policies and the scripted model to the same file.
Type them out. Each policy returns a `ToolSlot`-shaped tuple
`(presented, pruned)`. The scripted model's rule is the
cleanest possible thing: **it picks the expected tool iff
the expected tool is in `presented`; otherwise it picks the
first non-core tool in `presented` if any, else `ask_user`**.
That isolates selection-rate movement from
under-selection: when the right tool is there, the model
nails it; when the right tool is missing, the model does
*something* but not the right thing.

```python
# -- Policies -------------------------------------------------------

@dataclass(frozen=True)
class ToolSlot:
    presented: list[Tool]
    pruned: list[tuple[str, str]]       # (tool_name, reason)
    tokens_used: int


def policy_A_full_catalog(case: Case) -> ToolSlot:
    """Policy A — ch. 03 baseline. Everything goes in."""
    return ToolSlot(
        presented=list(CATALOG),
        pruned=[],
        tokens_used=sum(t.tokens for t in CATALOG),
    )


# Policy B — ch. 03 scope filter.
CORE = {"ask_user", "done", "handoff"}


def decide_scopes(case: Case) -> frozenset[str]:
    # Toy rule: all queries run against support + orders + core.
    # Deliberately does NOT include docs/engineering/utility — Case 2
    # (shipping docs) and Case 5 (calculator) will under-select.
    return frozenset({"support", "orders", "core"})


def policy_B_scope(case: Case) -> ToolSlot:
    scopes = decide_scopes(case)
    presented, pruned = [], []
    for t in CATALOG:
        if t.scopes & scopes:
            presented.append(t)
        else:
            pruned.append((t.name, f"scope miss (tool scopes {sorted(t.scopes)} "
                                   f"vs. slot scopes {sorted(scopes)})"))
    return ToolSlot(presented=presented, pruned=pruned,
                    tokens_used=sum(t.tokens for t in presented))


# Policy D — ch. 03 semantic top-k + always-included core.
# Toy similarity: count of shared lowercased tokens between query
# and tool description. Real stacks use embeddings (mod-103).

def _similarity(query: str, text: str) -> int:
    q = set(query.lower().split())
    d = set(text.lower().split())
    return len(q & d)


def policy_D_semantic(case: Case, k: int = 3) -> ToolSlot:
    non_core = [t for t in CATALOG if t.name not in CORE]
    core     = [t for t in CATALOG if t.name     in CORE]
    ranked = sorted(non_core, key=lambda t: _similarity(case.query, t.description),
                    reverse=True)
    top_k = ranked[:k]
    presented = core + top_k
    pruned = [(t.name, f"semantic rank {i+k+1} (below top-{k})")
              for i, t in enumerate(ranked[k:])]
    return ToolSlot(presented=presented, pruned=pruned,
                    tokens_used=sum(t.tokens for t in presented))


# -- Scripted model -------------------------------------------------

def scripted_model(case: Case, slot: ToolSlot) -> str:
    """Picks the expected tool iff it's in the slot; else a non-core
    distractor; else ask_user."""
    names = {t.name for t in slot.presented}
    if case.expected_tool in names:
        return case.expected_tool
    distractors = [t.name for t in slot.presented if t.name not in CORE]
    return distractors[0] if distractors else "ask_user"


# -- Metrics --------------------------------------------------------

@dataclass
class Metrics:
    selection: float = 0.0
    over_selection: float = 0.0
    under_selection: float = 0.0
    mean_tokens: float = 0.0


def run_policy(policy: Callable[[Case], ToolSlot], label: str) -> Metrics:
    hits = over = under = 0
    tok_sum = 0
    for case in FIXTURE:
        slot = policy(case)
        tok_sum += slot.tokens_used
        expected_in_slot = case.expected_tool in {t.name for t in slot.presented}
        chosen = scripted_model(case, slot)
        if chosen == case.expected_tool:
            hits += 1
        elif expected_in_slot:
            over += 1              # expected WAS in the slot, model picked a neighbour
        else:
            under += 1             # expected was NOT in the slot — a label-level fail
    n = len(FIXTURE)
    return Metrics(selection=hits/n, over_selection=over/n,
                   under_selection=under/n, mean_tokens=tok_sum/n)


if __name__ == "__main__":
    print(f"{'policy':<14}  {'select':>7}  {'over':>7}  {'under':>7}  {'tokens/call':>12}")
    print("-" * 56)
    for label, p in [("A — full",     policy_A_full_catalog),
                     ("B — scope",    policy_B_scope),
                     ("D — semantic", policy_D_semantic)]:
        m = run_policy(p, label)
        print(f"{label:<14}  {m.selection:>7.2f}  {m.over_selection:>7.2f}  "
              f"{m.under_selection:>7.2f}  {m.mean_tokens:>12.0f}")
```

Three invariants worth saying out loud as you type:

- Under-selection is computed **against the label**, not
  against the model's choice. A case where the expected tool
  is pruned out of the slot is `under_selection = 1` even if
  the model's reply looks superficially sensible. The
  chapter-03 pitfall "Silent under-selection" is this
  measurement gap made concrete.
- Over-selection is "the right tool *was* there and the
  model picked a neighbour" — a different failure mode from
  under-selection, and the one that grows with catalog size.
  With the scripted model, over-selection is zero by
  construction: the point is to isolate the other two rows.
- The always-core set (`ask_user`, `done`, `handoff`) is
  included in both Policy B and Policy D. This is the
  chapter-03 "visible-exit guarantee" — every slot the policy
  can produce must contain an escape hatch.

### 4. Run it

```bash
python labs/mod-105/lab-02-selection-ablation.py
```

Expected output (shape; numbers depend on your exact
descriptions, but the relative ordering of the rows is the
point):

```
policy          select     over    under   tokens/call
--------------------------------------------------------
A — full          1.00     0.00     0.00          1260
B — scope         0.67     0.00     0.33           760
D — semantic      0.83     0.00     0.17           660
```

Compare this against your step-2 prediction. The rows to pay
attention to:

- **Policy A** nails every case (selection = 1.00) but costs
  1260 tokens per call — every tool is rendered on every
  turn. This is the chapter-03 baseline.
- **Policy B** drops Case 2 (docs) and Case 5 (calculator)
  out of the slot — the expected tool isn't even presented,
  so those are `under_selection` and the model has no way to
  recover. Selection and under-selection add to 1.00 here.
- **Policy D** rescues most of them by ranking semantically,
  but if your toy similarity function misses one (typically
  "find ticket CS-4812" because the token "ticket" isn't in
  the `search_support_tickets` description — or "connect me
  to a person" vs. `handoff`), that case joins the
  under-selection row. **This is the single most important
  observation of the lab:** Policy D looks "better" than B on
  tokens, but it is only better on *selection* if you
  explicitly report `under_selection`. Collapse the two rows
  into one and you cannot see the trade-off.

If your Policy D under-selection comes out as 0.00, tweak
either (a) the tool descriptions so the shared-token overlap
drops below `k=3` for one case, or (b) lower `k=3` to `k=2`
until the under-selection row fires. The lab needs the row
to move to teach the lesson.

### 5. Break it — hide under-selection

Edit the `run_policy(...)` loop so the `else` branch (expected
tool not in slot) counts *neither* `over` *nor* `under` — in
other words, treat "the model didn't pick the expected tool,
regardless of why" as a single failure count and report it
under `selection`. Re-run.

The output now shows `select = 0.67` for both B and D and
hides the fact that B's failures are irrecoverable (the tool
wasn't even there) while D's might be recoverable (bigger `k`,
better index, different embedding). The chapter-03 pitfall
"Silent under-selection" is exactly this measurement
collapse: "a tool-retriever that misses 8 % of the time
*silently* removes the right tool from the menu, and the
model cannot recover from that. Always report under-selection
explicitly."

Restore the two-branch logic before continuing.

### 6. Break it — drop the visible-exit guarantee

Remove the `core` append in `policy_D_semantic(...)` so the
semantic policy only returns the top-3 by similarity. Re-run
on Case 6 ("can you connect me to a person?").

If `handoff` is not in the semantic top-3 — and under the toy
similarity function it won't be — Case 6 is now
`under_selection`, and critically there is no `ask_user` /
`done` / `handoff` in the slot at all. The chapter-03
rule-of-thumb — "**the model must have a visible exit from
any state it can reach.** If pruning can produce a slot in
which the model cannot do the right thing, include
`ask_user` or `handoff` in the slot as the escape hatch" — is
exactly what Line `presented = core + top_k` was enforcing.
Dropping it means the model's only option on Case 6 is to
pick one of three unrelated search tools, which is the
chapter-03 "hallucinated calls on the unhappy path" failure
mode.

Restore the `core + top_k` line before continuing.

### 7. Prepare the exercise-02 fixture

Copy the `CATALOG` + `FIXTURE` blocks into a fresh file
`labs/mod-105/selection_fixture.py` and add three constants:

- `EXPECTED_POLICY_A_SELECTION = 1.00`
- `EXPECTED_POLICY_B_UNDER_SELECTION >= 1/3`  (B drops at
  least the docs + utility cases)
- `EXPECTED_HAS_VISIBLE_EXIT = True`  (every slot every
  policy produces contains at least one of `ask_user` /
  `done` / `handoff`)

When you start exercise 02, import this fixture in
`tests/test_selection.py` and assert the three constants
against your real `select(...)` implementation. You now have
a deterministic regression test for the chapter-03
discipline that does not require a live model or a real
embedder.

### 8. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. Your teammate reads the Policy B column and says "67 %
   selection is unacceptable, let's add the `docs` scope to
   `decide_scopes(...)` always." Which two rows of the table
   would move, and which chapter-03 metric are they
   deliberately trading off against each other?
2. The chapter says `select(...)` is called on **every turn**.
   Rewrite the Policy D loop so it caches the ranked list per
   conversation (session-sticky). Name the specific metric
   from mod-106 (cache hit rate / token prefix stability) that
   you would expect to improve.
3. Your platform peer asks whether under-selection at 0 %
   means "the policy is perfect." Answer them in one sentence
   naming the *other* row of the table they should be looking
   at (hint: the row that tends to grow as the catalog grows).

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-105/lab-02-selection-ablation.py` exists, runs,
  and prints the three-row metrics table. Step-5 and step-6
  breakages were tried, observed, and reverted.
- `labs/mod-105/selection_fixture.py` exists and is ready to
  be imported by exercise 02's selection tests.
- Your scratch doc has your step-2 prediction table, your
  actual run observations, and the three-answer checkpoint
  from step 8.
