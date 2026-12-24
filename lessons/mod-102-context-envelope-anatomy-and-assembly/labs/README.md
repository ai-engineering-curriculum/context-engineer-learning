# Labs for mod-102-context-envelope-anatomy-and-assembly (Context Envelope Anatomy and Assembly)

Guided, hands-on practice. Labs are shorter than exercises and do
not deliver module artefacts; they are drills that burn one
specific invariant from the chapters into muscle memory before you
tackle the longer exercises.

- [`lab-01-spot-the-role-trap.md`](lab-01-spot-the-role-trap.md)
  — 45 minutes. Deliberately violate four invariants from ch. 01
  and ch. 02 (`role: "system"` inside Anthropic `messages`, a
  broken `tool_use` / `tool_result` pairing, an OpenAI `tool`
  message with no preceding `tool_calls`, and tools redeclared as
  prose in the system prompt). Watch three fail loudly and one
  succeed with silent misbehaviour, then name the invariant each
  trap violates.
- [`lab-02-strict-undefined-and-typed-slots.md`](lab-02-strict-undefined-and-typed-slots.md)
  — 45 minutes. Build a single-file Jinja + Pydantic renderer (not
  the full exercise-02 package) and feed it three fixtures — one
  valid, one missing a required Pydantic field, one that violates
  a `StringConstraints` bound — plus a bypass case that exercises
  `StrictUndefined` directly. Observe which error fires at which
  layer and map each to one of ch. 03's three Jinja hygiene rules.
- [`lab-03-dspy-signature-to-prompt-reveal.md`](lab-03-dspy-signature-to-prompt-reveal.md)
  — 45 minutes. Declare a minimal `dspy.Signature`, run one
  `dspy.Predict` call, and print the compiled prompt with
  `dspy.inspect_history()`. Annotate the compiled prompt against
  the twelve envelope slots so ch. 04's "DSPy writes slots 1, 2,
  9, 11 on your behalf" is concrete instead of abstract. Does
  not run the optimiser — that is exercise 03.
