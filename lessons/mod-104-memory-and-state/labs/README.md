# Labs for mod-104-memory-and-state (Memory and State — Context That Outlives the Call)

Guided, hands-on practice. Labs are shorter than exercises and
do not deliver module artefacts; they are drills that burn one
specific invariant from the chapters into muscle memory before
you tackle the longer exercises. Each lab also produces a small
fixture file you can import into the matching exercise's test
suite.

- [`lab-01-trace-the-eviction-loop.md`](lab-01-trace-the-eviction-loop.md)
  — 45 minutes. Hand-trace the chapter-02 MemGPT control loop
  over an 8-turn fixture, predicting threshold triggers,
  tool-call bounces, and write-first eviction before running
  a ~90-line stub-model simulator. Deliberately break the
  write-first ordering and the tool-call bounce to watch each
  pitfall surface. Produces a fixture for exercise 01's
  regression tests.
- [`lab-02-route-content-through-the-write-gates.md`](lab-02-route-content-through-the-write-gates.md)
  — 45 minutes. Route eight content items through the
  chapter-03 four-gate write policy (volatility → event-vs-
  fact → atomic-vs-policy → confidence / PII) on paper, then
  verify against a ~50-line classifier. Break the gate
  ordering and the subject-scoped-policy reroute to see the
  chapter-03 common failure modes fire. Produces a fixture
  for exercise 02's `tests/test_memory_policy.py`.
- [`lab-03-render-slot-7-by-hand.md`](lab-03-render-slot-7-by-hand.md)
  — 45 minutes. Render the slot-7 bytes from a four-record
  fixture across four tiers, following chapter 05's "one
  wrapper per tier, provenance visible on facts, no
  subject_id in the body" shape. Deliberately break the
  HTML-escape, collapse the wrappers, and move the
  subject_id into the body to see each decision's incident
  mode. Produces a `render_memory_slot(...)` helper for
  exercise 04's `agents/main_loop.py`.
