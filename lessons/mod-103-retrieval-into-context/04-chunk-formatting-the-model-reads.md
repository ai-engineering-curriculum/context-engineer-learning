# Chunk Formatting The Model Actually Reads

## Motivation

Chapter 03 selected 12 chunks and decided their order. That gives you a
`list[RetrievedChunk]`. Nothing in that list is bytes the model reads yet —
every chunk still needs a *wrapper*: whitespace, delimiters, a per-chunk
label, maybe metadata, maybe an XML or JSON frame. The choice of wrapper is
*the* biggest cheap lever this role controls. It changes how the model
groups evidence, how it cites, how it handles conflicts, and how it fails
when content gets near-duplicate.

Anthropic's prompt-engineering guide puts it directly: *use XML tags to
structure long contexts*. OpenAI's prompt-engineering guide reaches the same
practical conclusion through "use delimiters clearly" and recommends
reference-text formatting. Neither claim is a style guide — they are
behavioural recommendations backed by vendor-internal evaluation. Your job is
to run the same eval on *your* corpus with *your* model and defend the
wrapper you picked.

## What a chunk-formatter actually decides

For each chunk, you are choosing:

1. **Delimiters.** What separates one chunk from the next? Newlines? XML
   tags? Markdown headers? A JSON array?
2. **Per-chunk label.** Does the chunk have an identifier the model can refer
   to (`[1]`, `<chunk id="42">`, `"doc_id": "..."`)?
3. **Per-chunk metadata.** Is the chunk's source title / section / date /
   author visible inside slot 6, or only inside the chunk text, or nowhere?
4. **Field ordering.** Does metadata come before or after the chunk text? For
   the citation scaffold (chapter 05), this matters.
5. **Escaping and sanitisation.** What happens if a retrieved chunk contains
   `</chunk>` or a prompt-injection string? This is a context-security
   question (mod-109) that gets *decided* at the formatter.

## Five formats, side by side

Below is the same selected chunk rendered five ways. The content is identical;
the wrapper is not. Later in the chapter we discuss the behavioural delta each
produces.

### 1. Plain concatenation

```
Checkout V2 moved the tax calculation to the server. The tax API is called
once per basket update rather than once per checkout submission, so race
conditions between discount application and tax computation are eliminated.

A remaining caveat is that the client still shows a stale tax line for up to
250ms after a discount is applied; a UI fix is tracked in CKT-1183.

Discounts in V2 are now validated against the live inventory, not the cached
copy. This closes the previously-reported double-discount race.
```

The simplest possible shape. One newline between chunks (or, commonly, a
blank line). The model receives a wall of prose and must treat it as a single
document. **Use as a baseline.**

### 2. Numbered chunks

```
[1] Checkout V2 moved the tax calculation to the server. The tax API is
called once per basket update rather than once per checkout submission, so
race conditions between discount application and tax computation are
eliminated.

[2] A remaining caveat is that the client still shows a stale tax line for
up to 250ms after a discount is applied; a UI fix is tracked in CKT-1183.

[3] Discounts in V2 are now validated against the live inventory, not the
cached copy. This closes the previously-reported double-discount race.
```

A visible per-chunk label the model can cite (`"[2]"`). This is the format
LlamaIndex's default `RefineResponseSynthesizer` and the common
"compact" / "simple-summarize" synthesisers emit. See the LlamaIndex
response-synthesiser docs for the shapes it accepts and produces.

### 3. Titled chunks

```
### Source: Checkout V2 Release Notes, 2025-11-14

Checkout V2 moved the tax calculation to the server. The tax API is called
once per basket update rather than once per checkout submission, so race
conditions between discount application and tax computation are
eliminated.

### Source: Checkout V2 Release Notes, 2025-11-14

A remaining caveat is that the client still shows a stale tax line for up
to 250ms after a discount is applied; a UI fix is tracked in CKT-1183.

### Source: Discount Engine Changelog, 2025-11-10

Discounts in V2 are now validated against the live inventory, not the
cached copy. This closes the previously-reported double-discount race.
```

Metadata is first-class content. The model is told *where each chunk came
from* every time. Works well with the "after-answer" citation scaffold from
chapter 05 because the source strings are already inline.

### 4. XML wrappers

```
<documents>
  <document index="1">
    <source>
      <title>Checkout V2 Release Notes</title>
      <date>2025-11-14</date>
      <url>https://docs.example.com/checkout/v2</url>
    </source>
    <content>
Checkout V2 moved the tax calculation to the server. The tax API is called
once per basket update rather than once per checkout submission, so race
conditions between discount application and tax computation are
eliminated.
    </content>
  </document>
  <document index="2">
    <source>
      <title>Checkout V2 Release Notes</title>
      <date>2025-11-14</date>
      <url>https://docs.example.com/checkout/v2</url>
    </source>
    <content>
A remaining caveat is that the client still shows a stale tax line for up
to 250ms after a discount is applied; a UI fix is tracked in CKT-1183.
    </content>
  </document>
  <document index="3">
    <source>
      <title>Discount Engine Changelog</title>
      <date>2025-11-10</date>
      <url>https://docs.example.com/discount/changelog</url>
    </source>
    <content>
Discounts in V2 are now validated against the live inventory, not the
cached copy. This closes the previously-reported double-discount race.
    </content>
  </document>
</documents>
```

The Anthropic *long-context tips* guidance explicitly recommends XML wrappers
for retrieved content. The `<documents>` / `<document index="...">` pair is
the shape Anthropic's long-context guide uses in its examples; copy it rather
than reinvent one. Works especially well with instructions like "Answer the
question using only the information inside `<documents>`."

### 5. JSON array

```json
{
  "documents": [
    {
      "index": 1,
      "source": {
        "title": "Checkout V2 Release Notes",
        "date": "2025-11-14",
        "url": "https://docs.example.com/checkout/v2"
      },
      "content": "Checkout V2 moved the tax calculation to the server. The tax API is called once per basket update rather than once per checkout submission, so race conditions between discount application and tax computation are eliminated."
    },
    {
      "index": 2,
      "source": {
        "title": "Checkout V2 Release Notes",
        "date": "2025-11-14",
        "url": "https://docs.example.com/checkout/v2"
      },
      "content": "A remaining caveat is that the client still shows a stale tax line for up to 250ms after a discount is applied; a UI fix is tracked in CKT-1183."
    },
    {
      "index": 3,
      "source": {
        "title": "Discount Engine Changelog",
        "date": "2025-11-10",
        "url": "https://docs.example.com/discount/changelog"
      },
      "content": "Discounts in V2 are now validated against the live inventory, not the cached copy. This closes the previously-reported double-discount race."
    }
  ]
}
```

JSON is dense, machine-readable, and lossless for metadata, but it is more
verbose than XML for English text (quoting and escaping) and models trained on
prose can get subtly worse at content extraction when the content is deeply
nested. Useful when the downstream reader is *also* a program (the model is
emitting structured output) and the wrapper symmetry helps.

## What the format actually changes

Across Anthropic's and OpenAI's own guidance plus published prompt-engineering
research, wrappers change four behaviours. The *size* of each effect depends
on your model, your corpus, and your question distribution — exercise 04's
job is to measure them for your feature. The *existence* of these effects is
well-documented.

| Behaviour | Effect of a structured wrapper |
|---|---|
| **Scope anchoring.** Does the model answer from the chunks, or does it drift to its priors? | Tagged / structured wrappers reliably increase faithfulness-to-context — the model is less likely to answer from prior knowledge. (Anthropic long-context guidance; Ragas faithfulness baselines.) |
| **Citation accuracy.** Does the model emit source references matching the chunks? | Per-chunk labels (`[1]`, `index=`) make citation easier; without them the model invents labels or omits citations. (LlamaIndex `CitationQueryEngine` observations.) |
| **Conflict handling.** When two chunks disagree, does the model acknowledge it or silently pick one? | Metadata-rich wrappers (source + date) nudge the model to name the conflict, and let you put a "prefer most recent" rule in the system slot. |
| **Injection resistance.** Does an attacker-controlled chunk subvert instructions? | Explicit wrappers make it clearer that the inner content is *data*, not *instructions*; chapter and mod-109 build on this. |

A fair mental model: the wrapper tells the model "this is reference material,
addressable by number, with stated provenance." Without the wrapper the model
infers that from prose shape alone.

## Choosing a format for your feature

Three questions, in order:

1. **Is the citation scaffold inline-numeric (`[1]`), named (`[Checkout V2]`),
   or after-answer?** The wrapper and scaffold have to agree. See chapter 05.
2. **How much metadata does the model need to see?** If the answer is "just
   title," titled chunks are enough. If the answer is "title, section, date,
   url, author — and distinguish between them," XML or JSON is worth the
   byte cost.
3. **Is the model also producing structured output?** If yes, keeping
   wrappers symmetric with the output schema (JSON in, JSON out; XML in, XML
   emphasised in instructions) usually costs less error than mixing.

Default starting point for most features on a frontier model: **XML-wrapped
chunks with explicit `<source>` and `<content>` fields, numbered chunk
indexes, and the citation scaffold from chapter 05 referencing the index.**
It is the shape Anthropic's long-context tips suggest and the shape that
plays well with both the inline and after-answer scaffolds.

## Measuring the behavioural delta

This is exercise 04. The minimum harness:

- Freeze: model, decoding config, retrieval, selection policy (chapter 03).
- Vary: wrapper format only (plain, numbered, titled, XML, JSON).
- Eval set: 30–100 questions with reference answers and, where possible,
  reference citations.
- Metrics: context precision, faithfulness-to-context, citation precision
  and recall (chapter 05 defines them), token delta (wrappers cost tokens).
- Output: a one-page note showing the metric delta per format, a verdict,
  and the format you ship.

```python
FORMATS = ["plain", "numbered", "titled", "xml", "json"]

@dataclass
class FormatRun:
    name: str
    render: Callable[[list[RetrievedChunk]], str]
    expected_token_overhead: int  # per chunk, roughly
```

Expect the delta to be modest on easy questions and significant on the
long-tail — ambiguous, multi-source, time-sensitive, or citation-required
questions. If every format ties on your eval set, your eval set is too easy
for the measurement; add adversarial items before concluding "no effect."

## A reference formatter

```python
from dataclasses import dataclass
from typing import Literal
import html

@dataclass
class ChunkFormatter:
    style: Literal["plain", "numbered", "titled", "xml", "json"]

    def render(self, chunks: list[RetrievedChunk]) -> str:
        if self.style == "plain":
            return "\n\n".join(c.text for c in chunks)
        if self.style == "numbered":
            return "\n\n".join(f"[{i+1}] {c.text}" for i, c in enumerate(chunks))
        if self.style == "titled":
            lines = []
            for c in chunks:
                lines.append(f"### Source: {c.source.title}, {c.source.date}\n\n{c.text}")
            return "\n\n".join(lines)
        if self.style == "xml":
            parts = ["<documents>"]
            for i, c in enumerate(chunks, start=1):
                parts.append(f'  <document index="{i}">')
                parts.append("    <source>")
                parts.append(f"      <title>{html.escape(c.source.title)}</title>")
                parts.append(f"      <date>{c.source.date}</date>")
                parts.append(f"      <url>{html.escape(c.source.url or '')}</url>")
                parts.append("    </source>")
                parts.append(f"    <content>\n{html.escape(c.text)}\n    </content>")
                parts.append("  </document>")
            parts.append("</documents>")
            return "\n".join(parts)
        if self.style == "json":
            import json
            payload = {
                "documents": [
                    {
                        "index": i,
                        "source": {
                            "title": c.source.title,
                            "date": str(c.source.date),
                            "url": c.source.url,
                        },
                        "content": c.text,
                    }
                    for i, c in enumerate(chunks, start=1)
                ]
            }
            return json.dumps(payload, indent=2)
        raise ValueError(self.style)
```

Three important properties of this implementation:

- **HTML-escape inside XML.** A retrieved chunk that contains `<`, `>`, or
  `&` must not break the wrapper. Escape it; mod-109 will treat this as
  defence-in-depth against stored prompt-injection.
- **No fenced-code inside Markdown-y wrappers unless intended.** A chunk that
  contains triple-backticks can close an outer code fence and confuse the
  model. Prefer XML/JSON over Markdown when chunks contain code.
- **Chunk indexes are 1-based in the rendered text.** Citation styles
  (`[1]`, `[2]`) in the model's output are 1-based by convention; align the
  renderer to that convention and spare yourself an off-by-one.

## System-side companion instructions

A wrapper on its own does not guarantee behaviour. The system slot has to
mention it. A workable minimum (the exact wording is yours; the structure is
the point):

> "You will be given reference documents inside `<documents>`. Each document
> has an `index`, a `<source>` with title/date/url, and `<content>`. Answer
> the user's question using only information inside `<documents>`. When you
> state a fact, cite the supporting documents inline as `[index]` (one or
> more comma-separated). If the documents do not contain the answer, say so
> explicitly; do not answer from prior knowledge."

The system slot and the formatter are versioned together. Changing the
wrapper without updating the instruction is a regression waiting to ship.

## Pitfalls that cost you a sprint

- **Running the wrapper eval without freezing retrieval and selection.** You
  will measure wrapper × selection interactions and blame the wrapper.
- **Letting the model re-number citations.** Keep the indexes you rendered;
  ask the model to cite *those*. Re-numbering breaks replay in mod-111.
- **Forgetting the token overhead.** XML and JSON wrappers add roughly 10–30%
  overhead on English prose (lots of brackets, attribute names, repeated
  keys). Budget for it in chapter 03's token budget.
- **Mixing wrappers across chunks within the same slot.** If some chunks are
  XML and some are Markdown, the model treats them as different content
  classes. Pick one per slot.
- **Including hidden metadata the model sees but you don't realise it sees.**
  Internal IDs, section paths, debug fields leak into answers. Include only
  what the user-facing citation should surface.

## Summary

- Chunk formatting is where selected chunks become model-readable bytes;
  it is the single highest-leverage cheap lever in the retrieval-into-context
  contract.
- Five workable shapes: plain concatenation, numbered chunks, titled chunks,
  XML wrappers, JSON array.
- Default for a frontier model: XML wrappers with numbered indexes,
  `<source>` / `<content>` fields, and companion system-slot instructions.
- Measure the delta per format against a frozen retrieval + selection; don't
  pick a format on aesthetic grounds.
- The wrapper, the system instruction naming it, and the citation scaffold
  from chapter 05 are versioned together.

Chapter 05 picks up the question the wrapper only half-answers: *what shape
of citation must the model emit in its output*, and how do you build the
scaffold — inline tags, footnote tags, or after-answer block — so the
application can trust the citations the model produces.
