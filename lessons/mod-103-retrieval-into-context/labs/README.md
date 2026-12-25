# Labs for mod-103-retrieval-into-context (Retrieval Into Context — The Last-Mile Contract)

Guided, hands-on practice. Labs are shorter than exercises and do
not deliver module artefacts; they are drills that burn one
specific invariant from the chapters into muscle memory before
you tackle the longer exercises.

- [`lab-01-rrf-by-hand.md`](lab-01-rrf-by-hand.md)
  — 45 minutes. Hand-build two toy ranked lists (BM25 and dense)
  over the Checkout-V2 running example, type out the six-line
  `rrf_fuse` helper from chapter 02, print the fused table, and
  run a tiny `rrf_k` sensitivity sweep. Drills the fusion step
  exercise 02 is most likely to get subtly wrong (off-by-one on
  `rank`, flipping sort order, treating the `rrf_k` default as
  magic). Exits with a `rrf_fixture.py` you can import into the
  exercise-02 ranking tests.
- [`lab-02-policy-showdown-on-one-ranked-list.md`](lab-02-policy-showdown-on-one-ranked-list.md)
  — 50 minutes. Implement top-k, token-budget-greedy (with
  per-source cap), and MMR against one hand-tuned twelve-chunk
  ranked list where each policy's characteristic behaviour is
  forced to fire. See the `kept` / `dropped` divergence side by
  side before you wire the policies to a real retriever in
  exercise 03. No eval set and no model call — those arrive in
  the exercise.
- [`lab-03-wrapper-peek-and-token-overhead.md`](lab-03-wrapper-peek-and-token-overhead.md)
  — 40 minutes. Build the chapter-04 `ChunkFormatter` with all
  five styles (plain, numbered, titled, XML, JSON), render the
  same three Checkout-V2 chunks through each, and measure the
  per-style token overhead with `tiktoken`. Trigger the
  `html.escape` path by adding a chunk containing `<` and `&`.
  Exits with a reference formatter you can lift into exercise
  04's `retrieval/formatters.py`; no model call and no eval
  metric — those arrive in the exercise.
