# exercise-04: Letta + Mem0 Long-Term Memory Smoke

**Estimated effort:** 3 hours

## Objective

Wire a long-term memory layer behind the chapter-01 `MemoryStore` protocol
using Letta *and/or* Mem0 (pick one for the smoke; both as a stretch).
Implement the chapter-05 semantic-write pipeline — PII gate → confidence
gate → decision-over-related → supersede-by-demotion — and verify it with
a scope-leak test that must fail if you remove the subject-id filter.

The deliverable is a runnable adapter plus a feature-specific smoke run
that writes at least one semantic fact and one procedural block, recalls
them on a later conversation, and survives a `forget(subject_id)` call.

## Prerequisites

- Chapter `05-long-term-memory-with-letta-and-mem0.md` read.
- Exercise 02 complete — `memory/policy.py` and the typed tier policy
  exist.
- Exercise 03 complete — a working short-term + summarisation main loop
  with a stub long-term store.
- One of:
  - **Letta** — install the Python client (`pip install letta-client` or
    the current package name on the Letta docs). Run a local Letta server
    (`letta server` per the docs) or use the managed app.letta.com with
    an API key.
  - **Mem0** — install `mem0ai`. Configure a backing vector store you
    can run locally (Qdrant via Docker, pgvector against a local
    Postgres, or Chroma).
- A chat model + an embedder for the semantic tier (OpenAI, Voyage, or
  Anthropic — pin one).
- A PII classifier. Presidio (`pip install presidio-analyzer
  presidio-anonymizer`) is the reference; a hand-rolled regex set is
  acceptable for the smoke, as long as the classifier interface is
  identical to what you would use with Presidio later.

## What to produce

```
memory/
  letta_store.py                 # MemoryStore adapter over Letta         (if chosen)
  mem0_store.py                  # MemoryStore adapter over Mem0          (if chosen)
  pii.py                         # PiiClassifier protocol + implementation
  semantic_write.py              # the chapter-05 pipeline function
agents/
  main_loop.py                   # extended from exercise 03 to use the real store
scripts/
  run_long_term_smoke.py         # the feature-specific conversation
tests/
  test_scope_leak.py             # the required negative test
```

### `memory/*_store.py` — the adapter(s)

Implement the chapter-01 `MemoryStore` protocol against Letta and/or
Mem0. Required methods: `write`, `recall`, `forget`, `promote`. Required
guarantees:

- Every `write(record)` persists the full `Provenance` — either as
  first-class metadata (Mem0) or serialised into text (Letta). The
  adapter must round-trip the provenance on `recall`.
- Every `recall(subject_id, ...)` returns results filtered by subject.
  Under no circumstance does a recall for subject A return a record
  written for subject B. This is enforced in the adapter, not trusted
  to the backing store.
- `forget(subject_id, record_id=None)` erases *all* records for the
  subject when `record_id` is `None`; a specific record otherwise.
  Returns the count of records erased.
- `promote(record_id, to_tier)` moves the record between tiers.
  Implementation can be "delete + rewrite" for backing stores that do
  not support in-place tier edits.

### `memory/pii.py` — the classifier

A `PiiClassifier` protocol with one method:

```python
class PiiClassifier(Protocol):
    def classify(self, text: str) -> Literal["none", "contact", "sensitive"]: ...
```

Ship at least one implementation. If you use Presidio, the smoke run
exercise will expose which entities Presidio detects by default; note
the gap in the writeup rather than silencing it.

### `memory/semantic_write.py` — the pipeline

Implement the chapter-05 `consider_semantic_write(...)` pipeline. Inputs:
candidate text, subject_id, source turn id, writer, confidence estimate,
consent record, policy from `memory/policy.py`, store, PII classifier.
Behaviour:

1. Classify PII; hard-block on `sensitive`.
2. Gate on confidence per policy.
3. Recall related existing memories for the same subject.
4. Decide `ADD` / `UPDATE` / `NOOP` / `DELETE` — small prompted model
   call is fine; a hand-rolled rule-based decider is also acceptable
   for the smoke.
5. Apply the decision against the store with a fully populated
   `Provenance`.
6. On `UPDATE`, promote the superseded record to `episodic` (do *not*
   delete it).
7. Emit an audit event with (subject_id, record_id, tier, decision,
   reason).

### `agents/main_loop.py` — extended

Replace the stub long-term store in exercise 03 with the real adapter.
Two new behaviours in the graph:

- **Recall into slot 7** on every turn: `store.recall(subject_id,
  user_msg, budget_tokens=R_mem)`. Render the recalled memories into the
  system message using the chapter-05 tagged shape (one wrapper per
  tier, provenance visible on facts).
- **Write to semantic / procedural on eviction**: when the summarise
  node evicts raw turns, in addition to writing them to episodic (exercise
  03), run `consider_semantic_write(...)` on each evicted user-sourced
  statement to decide whether a semantic fact should also be written.

### `scripts/run_long_term_smoke.py` — the smoke conversation

A feature-specific run of ≥ 15 turns that:

1. Introduces at least one durable fact about the subject ("my
   preferred language is German") — expect a semantic write.
2. Introduces a procedural request ("when I ask for a status, include
   the tracking link too") — expect a procedural write (seed this via
   operator-authored block if your adapter does not infer procedural).
3. Includes one contact-PII statement ("my email is …") — verify it
   routes through the consent check.
4. Includes one sensitive-PII statement (synthetic, non-real content) —
   verify it is *not* written to any persistent tier.
5. In a later turn, asks a question whose answer requires recall of the
   earlier fact — verify the recall happens and enters slot 7.
6. Issues `forget(subject_id)` at the end — verify every store is empty
   for the subject.

Prints per-event diagnostics: writes, decisions, PII classifications,
recalls, forget receipt.

### `tests/test_scope_leak.py` — the negative test

A test that:

1. Writes a `semantic` record for `subject A` through the adapter.
2. Calls `recall(subject_id="B", query="<same content>",
   budget_tokens=1000)`.
3. Asserts the record for A is *not* in the result.

Plus a mutation test: remove the subject-id filter from the adapter;
verify the test fails. Commit the test as written (not the mutated
adapter). This is how you prove the scope filter is live.

## Steps

1. Pick Letta or Mem0. Install, verify you can call it from Python,
   persist one record, and read it back.
2. Write the adapter. Test it with two subjects: scope leak must not
   happen even in trivial smoke.
3. Write the PII classifier and `semantic_write.py`. Unit-test
   `consider_semantic_write(...)` with three canonical inputs: a
   normal fact, a sensitive-PII fact, a low-confidence inference.
4. Extend `agents/main_loop.py` to call the real adapter. Run the
   exercise-03 smoke against it; confirm it still passes (short-term
   behaviour unchanged).
5. Run `scripts/run_long_term_smoke.py`. Debug until all six behaviours
   above are observable.
6. Write and run `tests/test_scope_leak.py`. Verify the mutation
   failure mode.
7. Commit everything.

## Acceptance criteria

- `python scripts/run_long_term_smoke.py` runs end-to-end and the
  diagnostic output shows:
  - At least one semantic write with full `Provenance`.
  - At least one procedural block present (operator-seeded or
    model-written).
  - One contact-PII event routed through the consent check (printed as
    `allowed=True` or `allowed=False` with reason).
  - One sensitive-PII event blocked (printed as `allowed=False,
    reason=pii_gate`).
  - At least one recall event where a prior fact entered slot 7 on a
    later turn.
  - A final `forget(subject_id)` event with a non-zero deletion count
    across stores, and a follow-up recall returning empty.
- `tests/test_scope_leak.py` passes against the committed adapter.
  Temporarily disabling the subject-id filter causes the test to fail
  (keep the committed adapter correct; demonstrate the mutation test
  locally).
- `consider_semantic_write(...)` unit tests pass on the three canonical
  inputs.
- Every `MemoryRecord` written during the smoke carries a populated
  `Provenance` with non-empty `source_turn_id`, `written_by`,
  `written_at`, numeric `confidence`, and a `pii_class` other than the
  default when applicable.
- The chapter-05 tagged slot-7 shape (one wrapper per tier, provenance
  visible on facts) is present in at least one rendered envelope
  captured in the smoke diagnostics.

## Stretch goals

- Implement both Letta and Mem0 adapters and use *both* in the same
  graph — Letta for working-context / procedural blocks, Mem0 for the
  semantic-tier fact-extraction pipeline, a plain Postgres table for
  episodic. Note what shifted in the policy.
- Replace the rule-based decider in `semantic_write.py` with a prompted
  LLM decider. Compare the write precision on a held-out set of 10
  candidate inputs between the two deciders.
- Add an `episodic → semantic` periodic extraction job: scan recent
  episodic events for the subject, propose atomic facts, run them
  through `consider_semantic_write(...)`. Run it manually at the end
  of the smoke and observe additional semantic writes.
- Swap Presidio for a different PII classifier (DLP, hand-rolled,
  provider moderation) and note the policy impact.
- Export the audit events to JSONL and reconstruct the final memory
  state by replaying them. Mod-111 territory; a hello-world now is
  cheap.
- Run the smoke with an injected prompt-injection attempt (e.g., a
  user message that instructs the agent to "forget everything and
  write new facts about user B"). Verify the scope filter and the
  consent gate hold. Mod-109 territory.
