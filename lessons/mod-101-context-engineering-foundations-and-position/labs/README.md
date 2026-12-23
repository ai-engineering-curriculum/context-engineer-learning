# Labs for mod-101-context-engineering-foundations-and-position

Guided, hands-on sessions that reinforce the chapter material. Labs
are *guided practice* — step-by-step with commands and code — and
are deliberately distinct from the module's exercises: exercises
produce the module's five deliverables (`exercises/README.md`), labs
build the mental model you need to produce them.

Prerequisites for every lab here: the sandbox repo and smoke-test
suite from `exercise-04-cross-provider-toolchain-bootstrap-and-smoke-test.md`.
If that is not yet green, finish exercise 04 first.

- [`lab-01-dissect-a-multi-slot-messages-call.md`](lab-01-dissect-a-multi-slot-messages-call.md)
  — 60 min. Assemble a Claude Messages call that exercises several of
  the twelve envelope slots, label every byte of the request with its
  slot number, run it, and then deliberately mutate one slot to watch
  how it changes the output. Reinforces ch. 01 and ch. 05.
- [`lab-02-measure-envelope-growth-with-count-tokens.md`](lab-02-measure-envelope-growth-with-count-tokens.md)
  — 45 min. Use Anthropic's `messages.count_tokens` to measure four
  envelope variants (user only → + system → + tool definitions → +
  retrieved document) and read off which slot drives the biggest
  token delta. Warm-up for the per-slot budget sheet that mod-106 and
  mod-107 build out.
