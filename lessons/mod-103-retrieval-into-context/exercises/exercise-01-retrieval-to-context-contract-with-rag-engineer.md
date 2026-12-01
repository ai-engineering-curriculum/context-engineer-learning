# exercise-01: Retrieval-Into-Context Contract With `rag-engineer`

**Estimated effort:** 2 hours

## Objective

Produce a written, typed ownership contract between you (context engineer)
and your `rag-engineer` peer for one real feature. The deliverable is the
two-surface interface named in chapter 01: a `RetrievedChunk` input that
your peer commits to producing, a `RetrievedSlot` output you commit to
emitting, and a one-page ownership note that walks the chapter 01 table
cell by cell for your feature.

This is the first deliverable of the module. Every subsequent exercise reads
this contract as its spec.

## Prerequisites

- Chapter `01-the-retrieval-into-context-contract.md` read end-to-end.
- The slot inventory you produced in mod-101 exercise 05 open alongside.
- The typed assembler from mod-102 exercise 02 available (you will plug a
  retrieval source behind its existing `RetrievedSlot` field).
- A concrete feature to work on — ideally the same one you used in mod-101
  and mod-102 so the artefacts compose. If not, pick one: product-docs
  assistant, release-notes Q&A, internal-wiki search, an open-source RAG
  example you have cloned, or a toy of your choice.

## What to produce

Two files in your sandbox repo:

```
notes/mod-103/
  retrieval-contract.md        # the ownership note
retrieval/
  __init__.py
  types.py                     # RetrievedChunk, RetrievedSlot, ContextAssembler protocols
  conftest.py                  # a tiny fake retriever for downstream exercises
```

### `retrieval-contract.md` — the ownership note

Required sections, in this order:

1. **Feature summary (≤ 80 words).** What is the feature, who are the users,
   what is the one retrieval-shaped question it answers? One short paragraph.
2. **Ownership table.** Copy the chapter 01 ownership table and *resolve each
   row for this feature* — replace "shared" or "context engineer" with a named
   human (initials are fine). Add a column "notes for this feature" where any
   cell deserves commentary.
3. **The `RetrievedChunk → RetrievedSlot` interface in code.** Reproduce the
   dataclasses from chapter 01, adapted to your feature — any extra fields
   justified in one line each. Commit this to `retrieval/types.py` and
   reference it from the note.
4. **The three ownership questions, applied.** For *three* specific decisions
   this feature will make (e.g., "should we rerank?", "do we need MMR at the
   last mile?", "how many chunks per source?"), walk the three ownership
   questions from chapter 01 and state the owner.
5. **Open seams.** At least one decision where the contract is unclear right
   now. State it explicitly; name what you need from your peer to resolve.
6. **One-paragraph sign-off.** The paragraph from chapter 01 ("I will consume
   a ranked list of ...") adapted to your feature. This is what you would
   paste into a design-review ticket.

### `retrieval/types.py` — the typed interface

A minimal, importable module containing at least:

```python
from dataclasses import dataclass, field
from datetime import date
from typing import Protocol

@dataclass(frozen=True)
class SourceMetadata:
    title: str
    url: str | None = None
    section: str | None = None
    date: date | None = None
    version: str | None = None       # provenance tag — do not omit

@dataclass(frozen=True)
class RetrievedChunk:
    id: str
    text: str
    score: float
    source: SourceMetadata
    token_count: int

@dataclass(frozen=True)
class FormattedChunk:
    index: int                        # 1-based position in the rendered slot
    chunk: RetrievedChunk
    rendered: str                     # the exact bytes the model will see

@dataclass(frozen=True)
class CitationShape:
    style: str                        # "inline" | "footnote" | "after_answer"
    system_instruction: str           # the sentence the system slot must contain

@dataclass(frozen=True)
class RetrievedSlot:
    chunks: list[FormattedChunk]
    ordering_rationale: str
    citation_scaffold: CitationShape
    tokens_used: int
    dropped: list[tuple[str, str]]    # (chunk_id, reason)

class Retriever(Protocol):
    def search(self, query: str, k: int = 40) -> list[RetrievedChunk]: ...

class ContextAssembler(Protocol):
    def assemble_retrieved_slot(
        self, ranked: list[RetrievedChunk], budget_tokens: int
    ) -> RetrievedSlot: ...
```

### `retrieval/conftest.py` — the stub retriever

A tiny deterministic `Retriever` you can use in exercises 03–05 before
exercise 02 is wired up. A handful of hard-coded chunks with sensible
`score`, `source`, and `token_count` values is enough. Keep it checked in;
later exercises will import it.

## Steps

1. Pick the feature. Write the summary paragraph (section 1).
2. Walk the ownership table cell by cell. For every cell marked "shared" or
   whose owner is ambiguous, write a one-line decision for *this* feature.
3. Write the three "applied ownership question" paragraphs.
4. Write `retrieval/types.py`. Compile it (`python -m retrieval.types`
   should import without error). If the dataclasses are painful to use,
   revise them *and* the note together.
5. Write the stub retriever in `conftest.py`. Include at least 10 chunks
   from at least two sources, with varied token counts and at least one
   near-duplicate pair. Downstream exercises need those pairs.
6. Write the one-paragraph sign-off.
7. Commit both files; peer review optional but recommended.

## Acceptance criteria

- `notes/mod-103/retrieval-contract.md` exists and includes all six required
  sections.
- Every row of the ownership table has a resolved owner (named human or
  role); no cell is left as "shared" without commentary.
- `retrieval/types.py` imports cleanly on a fresh Python 3.11+ environment
  and exports at minimum `RetrievedChunk`, `RetrievedSlot`, `Retriever`, and
  `ContextAssembler`.
- `retrieval/conftest.py` provides a `StubRetriever` returning at least 10
  `RetrievedChunk` instances over at least two sources, including at least
  one near-duplicate pair.
- At least one "open seam" is named with a specific thing the context
  engineer needs from the `rag-engineer` to close it.
- The sign-off paragraph can be pasted into a design-review ticket as-is.

## Stretch goals

- Write the ownership note from the `rag-engineer`'s side too (in their
  voice) and have your peer read it back; iterate until both notes agree on
  the seam.
- Extend `RetrievedChunk` with a `freshness_score: float | None` field and
  write one paragraph in the note defending whether freshness belongs at
  the retriever or at the last mile.
- Add a second corpus (a different `source` prefix) to the stub retriever
  and explain in the note how the contract changes when two corpora merge
  at the last mile.
- Author the equivalent contract against a managed reranker surface
  (Cohere, Voyage): what your peer owns changes modestly; name how.
