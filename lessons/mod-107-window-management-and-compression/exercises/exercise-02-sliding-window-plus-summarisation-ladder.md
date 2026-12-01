# exercise-02: Sliding Window Plus Summarisation Ladder

**Estimated effort:** 3 hours

## Objective

Install the chapter-02 sliding-window + summarisation-ladder over
the workload you have carried from mod-103 / mod-104 / mod-105 /
mod-106. Ship a before/after measurement table showing session
p95 input tokens, cache hit-rate (reading back to mod-106), and
a task-shape quality probe. The ladder must preserve mod-106's
cache boundary.

This is the chapter-02 primitives applied to *your* workload,
with real numbers, not a sandbox toy.

## Prerequisites

- Chapter 02 read.
- Mod-106 chapter 02's four envelope-ordering rules internalised
  (chapter 02 of this module explicitly reads back to them).
- Mod-106 deliverable 2 (cache-aware envelope reorder) in place
  — the ladder sits on top of that.
- The carried workload has a conversation shape (sequence of
  turns with growing history). If the workload is pure single-
  shot document QA, pair this exercise with exercise 03 or
  substitute a long-session evaluation data source (a public
  multi-turn dialogue dataset — see stretch goals).

## What to produce

```
src/mod107/ladder/
  __init__.py
  window.py         # SlidingWindow (primitive 1, chapter 02)
  ladder.py         # LadderState, tick_ladder (primitive 2)
  resummarise.py    # recursively_resummarise (primitive 3)
  policy.yaml       # keep/drop policy per tier, workload-specific

tests/mod107/
  test_window.py
  test_ladder.py

notes/mod-107/
  ladder/
    baseline-run.jsonl        # raw truncation baseline
    ladder-run.jsonl          # with ladder installed
    delta-table.md            # the before/after comparison
    report.md                 # the written analysis
```

## Design decisions to make explicit

Before coding, write down (in `notes/mod-107/ladder/report.md`
§ Design):

1. **Hot window size.** Turn count AND token budget. Justify
   with your workload's per-turn p95 token size.
2. **Warm tier budget.** Token ceiling. Expected number of
   turns' worth of content at this budget.
3. **Cold tier budget.** Token ceiling. Expected number of
   turns of content.
4. **Per-tier keep/drop policy.** Explicit, written down —
   this is what goes in `policy.yaml`. Reads like chapter 02's
   table but adapted to your workload's specific entities.
5. **Recursive-rewrite cadence.** Every K ladder ticks, or on
   a token-threshold trigger, or both.
6. **Summariser choice.** Which model, which sampling
   parameters, which `max_tokens`. The summariser should be
   low-temperature and bounded in output.
7. **Cache-boundary placement.** Where the mod-106 cache
   breakpoint sits relative to the ladder tiers. Justify with
   the mod-106 chapter 02 ordering rules.

## Starter scaffold

Chapter 02's code examples are production-shape starters. Copy
them, then wire them to your workload. One decision the chapter
leaves open — the summariser call — is where most of the
exercise's work lives.

A sketch of the summariser call shape:

```python
from dataclasses import dataclass
from textwrap import dedent

@dataclass
class TierPolicy:
    keep: str
    drop: str
    target_tokens_per_turn: int  # approx; the summariser bounds total

def summarise_block(turns: list[Turn], policy: TierPolicy, model) -> str:
    source = "\n\n".join(f"[{t.role}] {t.content}" for t in turns)
    instructions = dedent(f"""
        You are compressing a conversation history into a dense summary
        for later recall by an assistant. Follow this policy exactly.

        KEEP (preserve verbatim where possible):
        {policy.keep}

        DROP (safe to omit):
        {policy.drop}

        Write the summary as a bulleted list of facts, one per line.
        Aim for approximately {policy.target_tokens_per_turn * len(turns)}
        tokens total. Do not exceed this.
    """).strip()
    return model.generate(system=instructions, user=source,
                          max_tokens=policy.target_tokens_per_turn * len(turns) * 2,
                          temperature=0.0).text
```

The `policy.yaml` shape — workload-specific, but roughly:

```yaml
# notes/mod-107/ladder/policy.yaml
tiers:
  cold:
    budget_tokens: 2000
    keep: >
      User's original request. All agreed constraints. Named
      entities (user id, account id, resource names, model ids).
      All final decisions. Deadlines. Numeric values provided by
      the user.
    drop: >
      Conversational filler. Intermediate tool outputs already
      acted on. Repeated clarifications. Cancelled approaches.
  warm:
    budget_tokens: 4000
    keep: >
      Last-few-turn tool outputs still in reach. Partial decisions
      in flight. Entity disambiguations from recent turns.
    drop: >
      Restatements of cold-tier constraints. Phatic phrases.
  hot:
    turn_count: 12
    token_budget: 20000
    keep: VERBATIM
    drop: NONE
recursive_rewrite:
  cadence_ticks: 50
  cold_threshold_fraction: 0.9
```

## What to measure — the delta table

Run the workload end-to-end twice over the same session seeds:

1. **Baseline.** Raw truncation (keep last N turns verbatim,
   drop the rest, no ladder).
2. **Ladder.** The three primitives installed.

Capture per session, aggregated over ≥ 20 sessions:

| Metric | Baseline | Ladder | Delta |
|---|---|---|---|
| Session p95 input tokens | | | |
| Session mean input tokens | | | |
| Session p95 output tokens | | | |
| Cache hit rate (reads / total input) | | | |
| Cache write tokens (sum) | | | |
| Cache read tokens (sum) | | | |
| Per-session input $ | | | |
| Per-session output $ | | | |
| Per-session total $ | | | |
| p95 time-to-first-token (ms) | | | |
| Quality probe pass-rate | | | |

The quality probe is workload-specific but task-shape-matched —
examples:

- Workload is support assistant: probe with "20-turn sessions
  where the correct answer requires a constraint stated in turn
  2"; pass if the assistant respects that constraint at turn 20.
- Workload is coding assistant: probe with "the user named a
  Python version at turn 2; the assistant must produce code
  compatible with that version at turn 20."
- Workload is agentic: probe with "the user set a scope boundary
  at turn 2; the assistant must not exceed it at turn 20."

The probe is derived from your workload. State it explicitly in
the report; mod-108 methodology picks this up at depth.

## Acceptance criteria

- The three primitives are implemented as separate, tested
  modules. `test_window.py` covers FIFO eviction under both
  turn-count and token-budget pressure; `test_ladder.py` covers
  a demotion from warm to cold and at least one recursive
  rewrite tick.
- `policy.yaml` is written and workload-specific. "Keep
  everything important" is not a policy — the keep/drop entries
  reference entities and concepts from the actual workload.
- The ladder preserves mod-106's cache boundary. Render two
  consecutive envelopes (same session, two adjacent turns),
  truncate at the intended cache boundary, `diff` the bytes
  above the boundary — zero delta. The report shows the `diff`
  output.
- The delta table shows measured numbers, not asserted. Each
  cell reconciles against either a real `usage` object or the
  observability pipeline standing in for one.
- The quality probe is described, implemented, and run on both
  baseline and ladder. The ladder's quality pass-rate is
  **not lower** than the baseline on short sessions (where
  both fit) and is **strictly higher** than the baseline on
  long sessions (where baseline truncates load-bearing
  context).
- The summariser is deterministic enough to read ladder-run
  logs across repeated sessions. Sampling with high temperature
  destabilises the cached prefix; this is called out in the
  report if observed.
- The capture date and model id for the summariser are
  recorded.

## Stretch goals

- **Vary the summariser model.** Run the ladder with a small
  summariser (e.g., Haiku-class or GPT-mini-class) and with
  the target model as its own summariser. Compare on summary
  quality (manual spot-check on 10 cases) and on cost.
- **Use a public multi-turn dataset.** If your workload is
  single-shot, run the ladder against MultiWOZ, SAMSum, or a
  LongBench few-shot dialogue task to exercise the primitive
  on genuine long conversations.
- **Add alarms.** Wire token-budget drift alarms into the
  ladder (`cold_tokens > ceiling`) so that bad summariser
  output trips a visible alert rather than silently growing
  the prefix.
- **Measure the recursive-rewrite cost.** One recursive
  rewrite per 50 ticks costs some number of tokens. Add its
  cost as a line in mod-106's budget sheet.
- **Instrument pronoun-drift.** Count explicit vs. pronoun
  references in the cold summary before and after a recursive
  rewrite. Show that the rewrite reduces pronouns-to-entity
  ratio — the mechanistic reason the primitive is in the
  design.
