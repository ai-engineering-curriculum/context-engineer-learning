# exercise-02: Memory Tier Taxonomy and Promotion Policy

**Estimated effort:** 2 hours

## Objective

For one real feature, fill in the chapter-03 memory-tier worksheet and
author the promotion / demotion / eviction policy between the tiers. The
deliverable is a one-page written policy *plus* a typed Python
representation of that policy — enough that exercises 03 and 04 can
consume it mechanically.

The deliverable is not "I built a store"; it is "I made the policy
decisions and I wrote them down so the next engineer does not have to
re-derive them."

## Prerequisites

- Chapter `03-memory-tier-taxonomy-and-policy.md` read.
- Exercise 01 complete — you have the chapter-01 types committed and a
  working MemGPT-shaped loop.
- A concrete feature to work on. Reuse the feature you chose in mod-103
  exercise 01 and mod-102 so the artefacts compose. If not, pick one:
  support agent over a known product, personal-assistant toy, a
  coding assistant scoped to one repo, a game NPC, or any application
  that keeps state across sessions.

## What to produce

```
notes/mod-104/
  memory-policy-worksheet.md
memory/
  policy.py                      # typed policy objects the stores read
tests/
  test_memory_policy.py          # unit tests for the gate decisions
```

### `notes/mod-104/memory-policy-worksheet.md` — the worksheet

Required sections, in this order:

1. **Feature summary.** What is the feature, who is the subject (user /
   session / tenant / shared group), what is the one memory-shaped
   problem the feature needs to solve? ≤ 100 words.
2. **Tier table.** The chapter-03 worksheet, filled in:

   | Tier | What it holds in this feature | Lifetime | Written by | Recalled by |
   |---|---|---|---|---|
   | short_term | | | | |
   | summary | | | | |
   | episodic | | | | |
   | semantic | | | | |
   | procedural | | | | |

   Every cell gets a sentence. Blank cells are not acceptable — if a tier
   does not apply to this feature, write "N/A — reason."
3. **Write gates, in order.** For each gate (volatility → event-vs-fact →
   atomic-vs-policy → confidence / PII), name the feature-specific
   decision that gate implements. Example: "volatility: content tagged
   `transient:true` by the upstream tool-caller stays in short-term;
   everything else proceeds."
4. **Promotion events.** For each of:
   - short-term → summary
   - short-term → episodic
   - episodic → semantic
   - episodic → procedural (or "N/A — operator-authored")

   Name the *trigger* and the *transformation* applied. Triggers can be
   hard-coded (age in turns), signal-based (model emits a tool call), or
   periodic (scheduled job).
5. **Demotion events.** Describe at minimum semantic → episodic on
   contradict. If you intend to version procedural memory, describe the
   procedural → semantic demotion too.
6. **Eviction.** Capacity triggers, per-tier TTL defaults (preview of
   chapter 06), and operator-driven eviction. TTL numbers can be
   placeholders flagged as "pending privacy review."
7. **Three worked write examples.** Three concrete pieces of content the
   feature might see — one event, one fact, one policy — and the tier
   each lands in after passing through the four gates in order.
8. **Open seams.** At least one decision that is undefined right now
   (e.g., "procedural memory revision workflow"), with what you need
   from your peers to resolve it.

### `memory/policy.py` — the typed policy

The policy is not just prose; downstream exercises need to call it. A
viable shape:

```python
from dataclasses import dataclass
from typing import Literal

Tier = Literal["short_term", "summary", "episodic", "semantic", "procedural"]
PiiClass = Literal["none", "contact", "sensitive"]

@dataclass(frozen=True)
class TierPolicy:
    tier: Tier
    default_ttl_seconds: int | None            # None = "tied to subject lifetime"
    allowed_pii_classes: frozenset[PiiClass]
    requires_consent_for: frozenset[PiiClass]
    capacity_tokens: int | None                # None = unbounded (platform-constrained)

@dataclass(frozen=True)
class WriteDecision:
    allowed: bool
    target_tier: Tier
    reason: str                                # audit text — why this tier, why now

@dataclass(frozen=True)
class PromotionRule:
    from_tier: Tier
    to_tier: Tier
    trigger: str                               # human-readable; implemented in code
    transformation: str                        # "summarise" / "extract-facts" / "copy"

def classify_write(
    text: str,
    volatility: Literal["session", "cross_session"],
    kind: Literal["event", "fact", "policy"],
    pii_class: PiiClass,
    confidence: float,
    consent: bool,
    policy: dict[Tier, TierPolicy],
) -> WriteDecision: ...
```

Fill in `classify_write(...)` with the gate logic from the worksheet.
Export the list of `PromotionRule` objects for exercises 03 and 04.

### `tests/test_memory_policy.py` — the policy tests

At least the three worked examples from section 7 of the worksheet,
executed as tests against `classify_write(...)`. Each test asserts:

- `allowed` is the expected value.
- `target_tier` is the tier named in the worksheet.
- `reason` references the gate that made the decision.

Plus three negative tests:

- A sensitive-PII fact is never allowed into any persistent tier.
- A low-confidence model inference below the configured threshold is
  rejected or demoted.
- A write missing `subject_id` (not shown in `classify_write` — exercise
  it at the store boundary) raises. (Can be added once exercise 04 wires
  the store.)

## Steps

1. Pick the feature. Write section 1 of the worksheet.
2. Fill the tier table. Start by listing *what the feature actually
   needs* at each tier. If a cell is a stretch, mark the tier N/A and
   justify.
3. Write the write-gate section. Think through at least three content
   examples; they feed into section 7.
4. Author the promotion / demotion / eviction sections. For each trigger,
   be concrete about when it fires — "after 20 turns in FIFO," not
   "eventually."
5. Fill in `memory/policy.py` and the three happy-path tests. Run the
   tests.
6. Add the negative tests and iterate on `classify_write(...)` until
   they pass.
7. Review section 8 (open seams). File at least one as a tracking item.
8. Commit everything.

## Acceptance criteria

- `notes/mod-104/memory-policy-worksheet.md` has all eight required
  sections, no blank cells in the tier table.
- `memory/policy.py` compiles and exports `TierPolicy`, `WriteDecision`,
  `PromotionRule`, `classify_write`, and a `POLICY: dict[Tier, TierPolicy]`
  with values for every tier the worksheet marked present.
- `pytest tests/test_memory_policy.py` runs green with at least six
  tests (three positive worked examples, three negatives).
- Section 7's three worked examples each map to one of the tests by name
  (or an in-note reference comment) so a reviewer can walk from note to
  test.
- At least one "open seam" is named with a specific thing you need from
  a peer to resolve it.

## Stretch goals

- Add a fourth worked example that trips the "procedural write that is
  actually a semantic fact" trap (chapter 03), and route it correctly.
- Add a per-tenant override to `POLICY` — e.g., a tenant whose industry
  requires stricter retention. Demonstrate the override in a test.
- Author the equivalent worksheet for a second feature and compare the
  diffs. The point is to prove the worksheet is portable and that the
  decisions are not accidental.
- Instrument `classify_write(...)` to emit a trace event per decision.
  Use the same trace callback you built in exercise 01 (stretch).
