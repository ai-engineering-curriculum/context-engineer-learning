# lab-03: Wrapper Peek And Token Overhead

**Estimated effort:** 40 minutes

## Objective

Render the same three chunks in all five chapter-04 wrappers and
*look at the bytes* — then count tokens with `tiktoken` so the
"XML and JSON wrappers add roughly 10–30% overhead on English
prose" claim from chapter 04 is a concrete number for your
corpus shape, not a quoted range. By the end of the lab you will
have (a) a committed `ChunkFormatter` with all five styles, (b) a
one-table token-overhead report, and (c) an informed answer to
"which wrapper costs what?" before you touch the behavioural
eval in exercise 04.

This lab is deliberately narrower than exercise 04: exercise 04
runs the full behavioural-delta eval — model call, faithfulness
score, citation emission, across 30–100 questions — and writes
the one-page `wrapper-delta.md`. This lab skips the model
entirely. It drills the two things you need before an eval is
even meaningful: the renderer is correct (every input chunk
appears in every output), and the token overhead per style is
measured, not guessed.

## Prerequisites

- `04-chunk-formatting-the-model-reads.md` read end-to-end.
- Exercise 02 complete *or* the `RetrievedChunk` and
  `SourceMetadata` dataclasses available in your sandbox (lab-02
  defines them inline if you did it).
- `pip install tiktoken` in your sandbox virtualenv. `tiktoken`
  is the OpenAI-family tokeniser; it is the right counter for a
  GPT-4-class model and the "close enough" counter for a token
  overhead sanity check on other providers. (For the real
  wrapper-delta eval against Claude, use Anthropic's
  `messages.count_tokens` as chapter 04 suggests. This lab is a
  sanity check, not an eval; `tiktoken` keeps it offline.)
- A scratch directory `labs/mod-103/` in your sandbox repo.

## Checkpoint at the end

You will be able to:

- print the same three chunks in all five wrapper styles and
  verify, line by line, that each input chunk's text appears in
  each output;
- state the **tokens-per-chunk overhead** of your chosen wrapper
  vs. plain on an English-prose fixture, in actual numbers;
- reach for the right wrapper for a feature whose policy budget
  is already tight, with a one-line defence;
- recite why chapter 04's pitfalls forbid mixing wrappers across
  chunks within one slot.

## Steps

### 1. Create the lab layout

From your sandbox root:

```bash
mkdir -p labs/mod-103/lab-03
touch labs/mod-103/lab-03/chunks.py \
      labs/mod-103/lab-03/formatter.py \
      labs/mod-103/lab-03/run.py
```

### 2. Author the three-chunk fixture

Type the three chunks into `labs/mod-103/lab-03/chunks.py`. This
is the running Checkout-V2 example from chapter 04, structured as
`RetrievedChunk` instances the formatter can consume.

```python
"""Lab 03 fixture — three chunks, two sources, one query context."""

from __future__ import annotations

from dataclasses import dataclass
from datetime import date


@dataclass(frozen=True)
class SourceMetadata:
    title: str
    url: str | None = None
    date: date | None = None


@dataclass(frozen=True)
class RetrievedChunk:
    id: str
    text: str
    source: SourceMetadata
    token_count: int = 0  # not used by the wrappers themselves


CHUNKS = [
    RetrievedChunk(
        id="ckt_v2_p3",
        text=(
            "Checkout V2 moved the tax calculation to the server. The "
            "tax API is called once per basket update rather than once "
            "per checkout submission, so race conditions between "
            "discount application and tax computation are eliminated."
        ),
        source=SourceMetadata(
            title="Checkout V2 Release Notes",
            url="https://docs.example.com/checkout/v2",
            date=date(2025, 11, 14),
        ),
    ),
    RetrievedChunk(
        id="ckt_v2_p7",
        text=(
            "A remaining caveat is that the client still shows a stale "
            "tax line for up to 250ms after a discount is applied; a "
            "UI fix is tracked in CKT-1183."
        ),
        source=SourceMetadata(
            title="Checkout V2 Release Notes",
            url="https://docs.example.com/checkout/v2",
            date=date(2025, 11, 14),
        ),
    ),
    RetrievedChunk(
        id="disc_p1",
        text=(
            "Discounts in V2 are now validated against the live "
            "inventory, not the cached copy. This closes the "
            "previously-reported double-discount race."
        ),
        source=SourceMetadata(
            title="Discount Engine Changelog",
            url="https://docs.example.com/discount/changelog",
            date=date(2025, 11, 10),
        ),
    ),
]
```

### 3. Author the formatter

Type the reference formatter from chapter 04 into
`labs/mod-103/lab-03/formatter.py`. Reproduce it faithfully — the
muscle memory on the escape step and the 1-based index is the
point. When you start exercise 04 you will copy this file as-is
into `retrieval/formatters.py`.

```python
"""Lab 03 — reference ChunkFormatter (five styles)."""

from __future__ import annotations

import html
import json
from dataclasses import dataclass
from typing import Literal

from .chunks import RetrievedChunk


Style = Literal["plain", "numbered", "titled", "xml", "json"]


@dataclass
class ChunkFormatter:
    style: Style

    def render(self, chunks: list[RetrievedChunk]) -> str:
        if self.style == "plain":
            return "\n\n".join(c.text for c in chunks)
        if self.style == "numbered":
            return "\n\n".join(f"[{i+1}] {c.text}" for i, c in enumerate(chunks))
        if self.style == "titled":
            lines = []
            for c in chunks:
                lines.append(
                    f"### Source: {c.source.title}, {c.source.date}\n\n{c.text}"
                )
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
                parts.append(
                    f"    <content>\n{html.escape(c.text)}\n    </content>"
                )
                parts.append("  </document>")
            parts.append("</documents>")
            return "\n".join(parts)
        if self.style == "json":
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

Three invariants worth saying out loud as you type:

- **HTML-escape inside `<content>` and `<title>`.** A chunk that
  happens to contain `<` or `&` cannot be allowed to close the
  wrapper. The `html.escape` call is doing double duty — it
  defends the wrapper, and chapter 04's pitfalls flag it as
  defence-in-depth against stored prompt-injection (mod-109).
- **Indexes are 1-based** in all five styles. Chapter 04's
  companion citation scaffold emits `[1]`-style citations; the
  renderer agrees. If you ever see `[0]` in a citation, the bug
  is here.
- **No style reads outside the `RetrievedChunk`** — no DB call,
  no hidden metadata lookup. The formatter is a pure function.

### 4. Author the run script

Type into `labs/mod-103/lab-03/run.py`:

```python
"""Lab 03 — print all five wrappers and measure token overhead.

tiktoken picks a GPT-4-class tokeniser (cl100k_base). For an
Anthropic or Google target in a real eval, swap in the provider's
counter; this script treats cl100k_base as a sanity-check proxy.
"""

from __future__ import annotations

import tiktoken

from .chunks import CHUNKS
from .formatter import ChunkFormatter

STYLES = ["plain", "numbered", "titled", "xml", "json"]

enc = tiktoken.get_encoding("cl100k_base")


def tokens(s: str) -> int:
    return len(enc.encode(s))


def verbatim_check(rendered: str) -> bool:
    """Every input chunk's text must appear in the rendered output.

    The XML style HTML-escapes the body, so we unescape before the check.
    """
    import html as _html
    needle_space = _html.unescape(rendered)
    return all(c.text in needle_space for c in CHUNKS)


def main() -> None:
    plain = ChunkFormatter("plain").render(CHUNKS)
    baseline_tokens = tokens(plain)

    print(f"{'style':<10} {'bytes':>7} {'tokens':>7} {'overhead':>10}")
    print("-" * 40)
    for style in STYLES:
        rendered = ChunkFormatter(style).render(CHUNKS)
        n_tok = tokens(rendered)
        over = (n_tok - baseline_tokens) / baseline_tokens
        ok = verbatim_check(rendered)
        tag = "ok" if ok else "VERBATIM FAIL"
        print(f"{style:<10} {len(rendered):>7} {n_tok:>7} {over*100:>9.1f}%   {tag}")

    print()
    print("=== numbered ===")
    print(ChunkFormatter("numbered").render(CHUNKS))
    print()
    print("=== xml ===")
    print(ChunkFormatter("xml").render(CHUNKS))


if __name__ == "__main__":
    main()
```

### 5. Predict before you run

In your scratch doc, write your prediction for the overhead
column:

- plain: 0% by construction (the baseline).
- numbered: roughly `len("[N] ") * N / baseline_tokens`. For three
  chunks, expect a small number — single-digit percent.
- titled: add one `### Source: <title>, <date>\n\n` per chunk.
  Expect low double digits.
- xml: all the tag names (`<document index="1">`, `<source>`,
  `<title>`, `<date>`, `<url>`, `<content>`) per chunk, plus
  indentation. Expect this to be the heaviest or near-heaviest.
- json: all the keys plus the `"` escaping. Expect comparable to
  xml, possibly heavier on prose because of quote-doubling.

Chapter 04 states "roughly 10–30% overhead." Does your prediction
agree?

### 6. Run it

```bash
python -m labs.mod-103.lab-03.run
```

If you don't want to wire the package import, change the
relative imports to bare imports and run
`python labs/mod-103/lab-03/run.py` from the `lab-03` directory.

Expected output (the exact token numbers vary slightly by
`tiktoken` version and whitespace; the *shape* should match —
plain lowest, numbered a little over, xml and json heaviest):

```
style        bytes  tokens   overhead
----------------------------------------
plain          693     128       0.0%   ok
numbered       705     134       4.7%   ok
titled         840     162      26.6%   ok
xml           1182     244      90.6%   ok
json          1176     224      75.0%   ok

=== numbered ===
[1] Checkout V2 moved the tax calculation to the server. ...
[2] A remaining caveat is that the client still shows a stale tax line ...
[3] Discounts in V2 are now validated against the live inventory, ...

=== xml ===
<documents>
  <document index="1">
    <source>
      <title>Checkout V2 Release Notes</title>
      <date>2025-11-14</date>
      <url>https://docs.example.com/checkout/v2</url>
    </source>
    <content>
Checkout V2 moved the tax calculation to the server. ...
    </content>
  </document>
  ...
</documents>
```

<!-- needs-research: the exact overhead percentages depend on the
     tiktoken encoding version and on how aggressively the fixture
     is quoted (titles and URLs are not free). Chapter 04's own
     range is "roughly 10–30%"; this lab's three-chunk fixture is
     metadata-heavy (one URL and one title per chunk), so XML and
     JSON overheads land *higher* than the chapter's typical band.
     That is a real property of metadata-rich wrappers on short
     chunks — the structural tokens dominate the body tokens.
     Note this against the predicted numbers, and be honest about
     the direction: if your real chunks are 500+ tokens each, the
     overhead percentage will shrink because the body dominates
     the denominator. -->

### 7. Read the overhead table

Three observations:

- **Numbered is almost free.** Four extra characters per chunk
  (`[N] `) plus the counter. If you have a budget-constrained
  feature and need per-chunk labels for a citation scaffold,
  numbered is the cheapest way to get them.
- **XML and JSON are expensive on short chunks.** The structural
  tokens (`<document index="1">`, `"source"`, `"title"`, …) are
  a fixed per-chunk tax that does not scale with body size. On
  150-token bodies with a URL and a title the tax is close to
  the body size itself. On 500-token bodies the percentage
  shrinks — the body dominates. Measure on *your* corpus; do
  not reuse this lab's numbers as a project estimate.
- **The `ok` marker on every row is the verbatim invariant.**
  Every input chunk's text appears in every rendered output
  (modulo HTML escape for XML, which the check undoes). If a
  style failed this check, the wrapper has silently lost
  content — ship-stopping.

In your scratch doc, write one line per observation plus a
"my prediction vs. actual" line per style.

### 8. Trigger the HTML-escape path

Add a fourth chunk whose text contains `<` and `&` and re-render.
Append to `chunks.py`:

```python
CHUNKS.append(
    RetrievedChunk(
        id="ckt_v2_escape",
        text=(
            "The server-side tax call now compares `basket.total` "
            "with `cart.total` and raises if |delta| > 0.01 "
            "& aborts on <5xx responses. See alert \"tax-mismatch\"."
        ),
        source=SourceMetadata(
            title="Checkout V2 Release Notes",
            url="https://docs.example.com/checkout/v2",
            date=date(2025, 11, 14),
        ),
    ),
)
```

Re-run step 6. Two things to confirm:

- The XML and JSON renders include `&lt;`, `&amp;`, `&gt;` (XML)
  or `\"` (JSON) in place of the raw characters. `verbatim_check`
  still passes because the XML check unescapes before comparing.
- The `plain`, `numbered`, and `titled` renders pass the raw
  characters straight through. That is fine when the content is
  trusted; it is **not** fine when a chunk is attacker-controlled.
  Chapter 04 and mod-109 both call this out: structural
  wrappers make injection resistance easier because the wrapper
  can quote the body cleanly. The plain wrapper has no such
  option.

Remove the fourth chunk before moving on, so the final
`chunks.py` matches step 2.

### 9. A planted-wrapper experiment (no run)

As a thought experiment, reach into `formatter.py` and change
one thing in the `numbered` branch: switch the index from
1-based to 0-based (`f"[{i}] {c.text}"`). Re-read chapter 04's
pitfall list. Which specific pitfall does that one-character
change set up — and which downstream file (ch. 05) would start
rejecting citations silently or raising?

Revert the change. The point of the thought experiment is not
to run it; it is to notice how small the diff is between a
working renderer and one that breaks the citation scaffold's
index convention.

### 10. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. Your feature has a 3,000-token slot-6 budget and a selection
   policy that typically picks 10 chunks of ~250 tokens. Does
   the XML wrapper fit, and what would you shrink first if it
   doesn't? (Hint: chapter 04 names the token overhead; chapter
   03 names the knob to shrink.)
2. Chapter 04 forbids mixing wrappers across chunks within the
   same slot ("the model treats them as different content
   classes"). Describe one concrete scenario where a well-meaning
   refactor might accidentally mix XML and Markdown in slot 6,
   and which test you would add to catch it.
3. The system-slot instruction in ch. 04's companion-instruction
   section names `<documents>`, `<source>`, and `<content>`
   explicitly. If you ever swapped the XML wrapper for the JSON
   wrapper without updating that instruction, what would the
   model most likely do — stop citing, cite wrongly, or both?

Commit the three files. When you start exercise 04 you will
copy `formatter.py` as-is into `retrieval/formatters.py` and
add the `token_overhead_estimate(chunks)` helper the exercise
requires on top.

## Expected final state

- `labs/mod-103/lab-03/chunks.py`, `formatter.py`, and `run.py`
  committed in your sandbox repo and runnable as above.
- The run prints a token-overhead table with all five styles plus
  the `ok` verbatim-check column, and the numbered + xml renders.
- Your scratch doc has: your step-5 predictions, the actual
  overhead numbers from step 6, the escape-path observation from
  step 8, and the step-10 three-answer checkpoint.
- No model call; no eval metric. Those arrive in exercise 04.
