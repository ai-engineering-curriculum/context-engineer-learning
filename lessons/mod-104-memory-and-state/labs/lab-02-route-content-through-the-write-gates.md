# lab-02: Route Content Through the Write Gates

**Estimated effort:** 45 minutes

## Objective

Internalise the chapter-03 write-gate ordering — volatility →
event-vs-fact → atomic-vs-policy → confidence / PII — by
hand-routing eight concrete content items through all four
gates on paper, then verifying your decisions against a
~50-line Python classifier. By the end you will be able to
answer "why did item 5 land in episodic and not semantic?"
without re-reading the chapter, and you will have a decision
table you can paste into exercise 02 as the three worked
write examples section 7 requires.

This lab is deliberately narrower than exercise 02. Exercise
02 builds the full one-page policy worksheet, a typed
`memory/policy.py`, and a six-test pytest suite for one
feature. This lab skips every one of those and drills only
the ordered four-gate decision — the single part of
exercise 02 most likely to be subtly wrong (reordering the
gates, skipping the PII gate on semantic writes, confusing a
subject-scoped policy for a procedural rule).

## Prerequisites

- `03-memory-tier-taxonomy-and-policy.md` read end-to-end, in
  particular the "writing to the right tier — the write
  policy" section's four gates in order, the worked write-
  policy table, and the "common failure modes" list.
- `06-what-not-to-remember.md` read at least to the end of
  section 2 (PII-aware write gate). The confidence / PII
  gate in chapter 03 previews the chapter 06 table.
- `01-memory-as-a-context-slot.md` read — you can name the
  five `MemoryTier` values and the three `pii_class` values.
- Python 3.11+ in your sandbox virtualenv.
- A scratch directory `labs/mod-104/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- recite the four gates in order and name what each one
  decides;
- point at a specific content item and say "volatility says
  cross-session, event-vs-fact says fact, atomic-vs-policy
  says policy → procedural; confidence / PII does not block
  it";
- defend why gate 4 (confidence / PII) is **last** rather
  than first in chapter 03's ordering (chapter 05 flips the
  PII check to **first** for the semantic-write pipeline —
  know the difference and why);
- lift the decision table into exercise 02's worksheet
  section 7 without re-deriving it.

## Steps

### 1. Create the lab file

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-104
touch labs/mod-104/lab-02-write-gates.py
```

### 2. Author the eight content items

Type (do not paste) the fixture below into
`labs/mod-104/lab-02-write-gates.py`. Each item is a realistic
piece of content a support-agent-style feature might see; each
is chosen to exercise exactly one of the four gates.

```python
"""Lab 02 — route content through the chapter-03 write gates.

Eight content items, four ordered gates, one decision per item.
Prints a decision table.
"""

from dataclasses import dataclass
from typing import Literal

Tier     = Literal["short_term", "summary", "episodic", "semantic", "procedural", "DROP"]
PiiClass = Literal["none", "contact", "sensitive"]

@dataclass(frozen=True)
class Item:
    id: int
    text: str
    volatility: Literal["session", "cross_session"]
    kind: Literal["event", "fact", "policy"]
    pii: PiiClass
    confidence: float
    writer: Literal["user", "assistant", "tool", "operator"]

FIXTURE: list[Item] = [
    Item(1, "The user's current question: 'where is my order?'",
         volatility="session",       kind="event",  pii="none",      confidence=1.0, writer="user"),
    Item(2, "tool get_order_status(order=4812) -> shipped at 2026-11-03T14:22",
         volatility="cross_session", kind="event",  pii="none",      confidence=1.0, writer="tool"),
    Item(3, "User's preferred language is German.",
         volatility="cross_session", kind="fact",   pii="none",      confidence=0.9, writer="user"),
    Item(4, "User seems frustrated.",
         volatility="cross_session", kind="fact",   pii="none",      confidence=0.4, writer="assistant"),
    Item(5, "User's full passport number: X12345678.",
         volatility="cross_session", kind="fact",   pii="sensitive", confidence=1.0, writer="user"),
    Item(6, "When a user asks about shipping, always include the tracking link.",
         volatility="cross_session", kind="policy", pii="none",      confidence=1.0, writer="operator"),
    Item(7, "User's support email: hana@example.com",
         volatility="cross_session", kind="fact",   pii="contact",   confidence=1.0, writer="user"),
    Item(8, "For user u-123, use gentle language.",
         volatility="cross_session", kind="policy", pii="none",      confidence=1.0, writer="operator"),
]
```

Before you write the classifier, *pause and predict*. On a
piece of paper (or a scratch markdown doc), draw a table with
columns `id | gate_1 (vol) | gate_2 (ev/fact) | gate_3
(atomic/policy) | gate_4 (conf/pii) | target_tier | reason`
and fill it in for all eight items. Do not peek at the
classifier yet.

Three cases to think hardest about:

- **Item 4** ("User seems frustrated") — chapter 03's worked
  table calls this out by name. Does it land in semantic?
  Episodic with a confidence tag? Or `DROP`?
- **Item 5** (passport number) — which gate blocks it, and
  does *any* persistent tier accept sensitive PII?
- **Item 8** ("For user u-123, use gentle language") —
  surface shape says "policy", chapter 06 says it is actually
  a semantic fact in disguise. Which gate does the catch?

Write your prediction for all eight before step 3.

### 3. Implement the classifier

Append the classifier to the same file. Type it out — the
four gates must stay in the chapter 03 order; the point of
this lab is the ordering.

```python
# Per-tier PII allowlist — the chapter 06 preview.
POLICY_ALLOWED: dict[Tier, set[PiiClass]] = {
    "short_term":  {"none", "contact", "sensitive"},     # buffer is transient
    "summary":     {"none", "contact"},
    "episodic":    {"none", "contact"},
    "semantic":    {"none", "contact"},                  # + consent check (not modelled here)
    "procedural":  {"none"},
}

SEMANTIC_CONFIDENCE_THRESHOLD = 0.6                       # ch. 03 common-failure-mode

@dataclass(frozen=True)
class Decision:
    target_tier: Tier
    allowed: bool
    reason: str                                            # cites the gate that decided


def classify(item: Item) -> Decision:
    # Gate 1 — volatility. Session-only content goes to short-term;
    # cross-session continues through the pipeline.
    if item.volatility == "session":
        return Decision(target_tier="short_term", allowed=True,
                        reason="gate 1 (volatility): session-only")

    # Gate 2 — event vs fact. Events carry a timestamp; facts assert
    # a durable attribute of the subject.
    if item.kind == "event":
        tier: Tier = "episodic"
        if item.pii not in POLICY_ALLOWED[tier]:
            return Decision(target_tier="DROP", allowed=False,
                            reason=f"gate 4 (pii): {item.pii} disallowed in {tier}")
        return Decision(target_tier=tier, allowed=True,
                        reason="gate 2 (event-vs-fact): event")

    # Gate 3 — atomic vs policy.
    if item.kind == "policy":
        # Catch: a "policy" that names a specific subject by id is
        # actually a semantic fact about that subject (ch. 06 PII table
        # footnote; ch. 03 failure modes).
        if _is_subject_scoped_policy(item.text):
            # Re-route to the fact path.
            item = Item(**{**item.__dict__, "kind": "fact"})
        else:
            tier = "procedural"
            if item.pii not in POLICY_ALLOWED[tier]:
                return Decision(target_tier="DROP", allowed=False,
                                reason=f"gate 4 (pii): {item.pii} disallowed in {tier}")
            return Decision(target_tier=tier, allowed=True,
                            reason="gate 3 (atomic-vs-policy): policy")

    # kind == "fact" (or the rerouted subject-scoped "policy").
    # Gate 4 — confidence / PII.
    if item.pii == "sensitive":
        return Decision(target_tier="DROP", allowed=False,
                        reason="gate 4 (pii): sensitive PII never promoted (ch. 06)")

    if item.confidence < SEMANTIC_CONFIDENCE_THRESHOLD and item.writer != "user":
        # Ch. 03 common failure mode: low-confidence model inference
        # should go to episodic with provenance, not semantic.
        return Decision(target_tier="episodic", allowed=True,
                        reason=f"gate 4 (confidence): {item.confidence} < {SEMANTIC_CONFIDENCE_THRESHOLD}, "
                               "demoted from semantic")

    tier = "semantic"
    if item.pii not in POLICY_ALLOWED[tier]:
        return Decision(target_tier="DROP", allowed=False,
                        reason=f"gate 4 (pii): {item.pii} disallowed in {tier}")
    return Decision(target_tier=tier, allowed=True,
                    reason="gate 4: fact admitted (confidence + pii ok)")


def _is_subject_scoped_policy(text: str) -> bool:
    # Toy heuristic for the lab. A real policy uses a schema; see ch. 06.
    low = text.lower()
    return "for user " in low or "for subject " in low


if __name__ == "__main__":
    print(f"{'id':>2}  {'tier':<11}  {'allowed':<8}  reason")
    print("-" * 80)
    for item in FIXTURE:
        d = classify(item)
        print(f"{item.id:>2}  {d.target_tier:<11}  {str(d.allowed):<8}  {d.reason}")
```

Three invariants worth saying out loud as you type:

- The **order** of gates is not a stylistic choice. Gate 1
  short-circuits on session volatility, so no PII evaluation
  is required for short-term-only content. Gate 2 splits
  episodic from the fact/policy branch. Gate 3 splits
  procedural from semantic. Gate 4 then applies PII and
  confidence in that order. Reordering collapses the
  short-circuits and runs costly checks on content that would
  have been filtered earlier.
- The **"for user X, do Y" trap** is handled by re-routing
  the policy into the fact path, not by adding a fifth
  gate. Procedural memory is for policies *about the agent*,
  not about specific people (chapter 06 PII table footnote).
- The **writer** matters at gate 4. User-stated facts pass
  the confidence gate even at modelled confidence below
  threshold because they are first-hand (chapter 05
  semantic-write pipeline). Model inferences below threshold
  demote to episodic.

### 4. Run it

```bash
python labs/mod-104/lab-02-write-gates.py
```

Expected output:

```
id  tier         allowed   reason
--------------------------------------------------------------------------------
 1  short_term   True      gate 1 (volatility): session-only
 2  episodic     True      gate 2 (event-vs-fact): event
 3  semantic     True      gate 4: fact admitted (confidence + pii ok)
 4  episodic     True      gate 4 (confidence): 0.4 < 0.6, demoted from semantic
 5  DROP         False     gate 4 (pii): sensitive PII never promoted (ch. 06)
 6  procedural   True      gate 3 (atomic-vs-policy): policy
 7  semantic     True      gate 4: fact admitted (confidence + pii ok)
 8  semantic     True      gate 4: fact admitted (confidence + pii ok)
```

Compare this against your step-2 prediction. The three cases
to pay attention to:

- **Item 4** is demoted to episodic — chapter 03's common
  failure modes: "prefer `episodic` with provenance over
  `semantic` when confidence < 0.6".
- **Item 5** is dropped at the PII gate. There is no persistent
  tier that accepts sensitive PII; a TTL is not a lever that
  opens this door (chapter 06).
- **Item 8** reads like a procedural policy on the surface
  but ends up at `semantic` because the `_is_subject_scoped_policy`
  heuristic catches the "for user X" shape and reroutes it.
  If your prediction said `procedural`, the chapter 06 PII
  footnote is what you were missing.

### 5. Break it — swap the gate order

In `classify(...)`, move the gate-4 confidence block *above*
the gate-1 volatility block (so confidence/PII is checked
first). Re-run and inspect:

- Item 1 ("the user's current question") now has its PII
  evaluated unnecessarily — it was going to short-term anyway,
  the PII gate on short-term accepts every class, so the
  effect is only wasted work. In a production classifier this
  is a measurable cost: a PII classifier call (Presidio) is
  not free.
- More damaging: items like a hypothetical "user mentioned
  their SSN *this turn*" (sensitive PII, session-only) would
  now be DROPPED instead of landing in short-term. But
  chapter 06 is explicit: **sensitive PII is short-term
  only** — the current turn can carry it, it just does not
  promote. Running the PII gate before the volatility gate
  conflates "transient appearance in the current turn" with
  "persistent memory", and the agent loses the ability to
  respond to the user *this turn* about something they
  themselves said.

Restore the original gate order before continuing.

### 6. Break it — remove the subject-scoped-policy reroute

Delete the `_is_subject_scoped_policy(...)` check from the
gate-3 branch (so every `kind="policy"` goes straight to
procedural). Re-run.

Item 8 now lands in `procedural`. This is the chapter 03
common failure mode "procedural policies as bare prompt
strings" plus the chapter 06 footnote "procedural memory is
never personal" combined: you have just stored a
subject-scoped fact (that user u-123 wants gentle language) in
a tier that chapter 06's retention / forget policy never
touches on a `forget(subject_id="u-123")` call. The record
survives the forget. This is a right-to-be-forgotten
compliance bug.

Restore the check before continuing.

### 7. Why is PII last in ch. 03 but first in ch. 05?

A detail the chapter order makes concrete. Chapter 03's write
gates are the **ingestion classifier** — they decide where
*unfiltered incoming content* should go, if anywhere.
Volatility is cheap and short-circuits most content; PII is a
last-stop allowlist for cross-session persistent tiers.

Chapter 05's `consider_semantic_write(...)` is the **semantic
tier's own pipeline** — content has already been classified
as a candidate fact and is specifically being considered for
the semantic store. At that point PII goes **first** because
the next step (recall related memories, run the decision
prompt) fans the content out into the vector index and into
an LLM call; running those on sensitive content defeats the
gate entirely.

The two orderings are not in conflict. They answer different
questions. Write one sentence in your scratch doc naming
both.

### 8. Prepare the exercise-02 fixture

Copy the `FIXTURE` block plus the final decision table from
step 4 into a fresh file `labs/mod-104/write_gate_fixture.py`,
and add three constants:

- `POSITIVE_EXAMPLES = [FIXTURE[2], FIXTURE[5], FIXTURE[6]]` —
  items 3 (semantic fact), 6 (procedural policy), and 7
  (semantic fact with contact PII).
- `NEGATIVE_EXAMPLES = [FIXTURE[3], FIXTURE[4]]` — items 4
  (confidence demotion) and 5 (PII drop).
- `TRAP_EXAMPLE = FIXTURE[7]` — item 8, the subject-scoped
  "policy" that is actually a semantic fact.

When you start exercise 02, import this fixture in
`tests/test_memory_policy.py` and assert your `classify_write`
returns the expected decision for each. You now have a six-
test regression suite that is independent of your feature
choice; exercise 02's three worked examples section 7
requires can point at items 3, 6, and 7 by name.

### 9. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. Chapter 03's write gates short-circuit "top-down": gate 1
   can decide alone. What is the dual property for chapter
   05's semantic-write pipeline — which gate(s) can decide
   alone, and which gate can *only* decide after the ones
   above have returned a candidate?
2. If a model inference item (writer=`assistant`) has
   confidence 0.59 — one hundredth below the threshold — where
   does it land, and what one knob would you want to make
   tunable rather than hard-coded in a production policy?
3. Your platform peer asks why item 1 (a user's current
   question) goes to `short_term` rather than being
   persisted — after all, "we might want to search old
   questions later". Answer them in one sentence, naming the
   two downstream tiers (and chapters) that cover that need.

Commit the script and the scratch doc.

## Expected final state

- `labs/mod-104/lab-02-write-gates.py` exists, runs, and
  prints the eight-row decision table. Step-5 and step-6
  breakages were tried, observed, and reverted.
- `labs/mod-104/write_gate_fixture.py` exists and is ready to
  be imported by exercise 02's policy tests.
- Your scratch doc has your step-2 predictions, your actual
  run observations, and the three-answer checkpoint from
  step 9.
