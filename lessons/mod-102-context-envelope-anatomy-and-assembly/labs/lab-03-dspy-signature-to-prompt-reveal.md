# lab-03: DSPy Signature To Prompt Reveal

**Estimated effort:** 45 minutes

## Objective

See with your own eyes what DSPy's adapter puts on the wire when it
compiles a signature into a provider payload. By the end of the lab
you will have declared a tiny `dspy.Signature`, run it through
`dspy.Predict` against one provider, and used `dspy.inspect_history()`
to print the actual compiled prompt. You will compare that prompt
against a Jinja template that would produce an equivalent payload,
so the trade-off from ch. 04 ("DSPy writes slots 1, 2, 9, 11 on
your behalf; you trade control for consistency across providers")
is concrete rather than abstract.

This lab is deliberately narrower than exercise 03: exercise 03
rewrites a slice of your exercise-02 assembler in DSPy, runs an
optimiser pass against a hand-built trainset, saves the compiled
artefact, and writes a design note. This lab skips the optimiser
and the trainset entirely — the purpose is just to *see* the
signature become a prompt, so when you start exercise 03 you
already have a mental picture of the payload DSPy will compile.

## Prerequisites

- `04-dspy-signature-assembly.md` read end-to-end.
- `pip install dspy` in your sandbox virtualenv. (The modern
  package name is `dspy`; older environments used `dspy-ai`.)
  <!-- needs-research: confirm pip package name against the DSPy release used in your sandbox at the time of the lab. -->
- One provider API key configured for DSPy's `dspy.LM(...)` client
  (Anthropic, OpenAI, or Google — pick whichever you have handy).
- `labs/mod-102/` directory in your sandbox repo.

## Checkpoint at the end

You will be able to answer three questions without opening the DSPy
docs:

- Which of the 12 envelope slots did DSPy write for you on this
  call?
- Where in the compiled prompt do the signature's docstring, input
  field descriptions, and output field types land?
- Which of ch. 04's "pick Jinja + Pydantic when…" conditions would
  push you off DSPy *for this particular prompt*?

## Steps

### 1. Create the lab file

From your sandbox root:

```bash
mkdir -p labs/mod-102
touch labs/mod-102/lab-03-signature-reveal.py
```

### 2. Author the signature + predictor

Type the script below into `labs/mod-102/lab-03-signature-reveal.py`.
The task — "given a ticket body and a few runbook snippets, draft a
response and cite your chunks" — is the running example from
ch. 03 and ch. 04, trimmed so the lab fits in 45 minutes.

```python
"""Lab 03 — DSPy signature-to-prompt reveal.

Declare a minimal signature, run one call through dspy.Predict,
and print the compiled prompt via dspy.inspect_history().
"""

from typing import Literal

import dspy


# Pick ONE of these, matching your available API key.
# dspy.LM() wraps the provider; the signature is provider-agnostic.
LM = dspy.LM("anthropic/claude-sonnet-4-5", max_tokens=512)
# LM = dspy.LM("openai/gpt-4o", max_tokens=512)
# LM = dspy.LM("gemini/gemini-2.5-pro", max_tokens=512)

dspy.configure(lm=LM)


class DraftSupportResponse(dspy.Signature):
    """Draft a response to a support ticket.

    - Follow the policy embedded in the runbook excerpts.
    - Be concise. Cite the runbook chunk id for any claim.
    - If the ticket cannot be answered from the runbooks, say so.
    """

    ticket_body: str = dspy.InputField(
        desc="The sanitised body of the customer's ticket.",
    )
    language: Literal["en", "es", "fr", "de", "ja"] = dspy.InputField()
    runbooks: list[str] = dspy.InputField(
        desc="Up to five retrieved runbook chunks, formatted as "
             "'<chunk id=...>text</chunk>'.",
    )

    draft: str = dspy.OutputField(desc="The draft response to the ticket.")
    citations: list[str] = dspy.OutputField(
        desc="Chunk ids cited by the draft.",
    )


draft_response = dspy.Predict(DraftSupportResponse)


if __name__ == "__main__":
    result = draft_response(
        ticket_body="The dashboard shows a 500 error after SSO login.",
        language="en",
        runbooks=[
            "<chunk id=rb_42>SSO 500 errors usually mean the tenant "
            "has not completed the identity-provider handshake. "
            "Direct the user to /settings/sso and re-run the test.</chunk>",
            "<chunk id=rb_19>Dashboard logs live in /var/log/dash/ on "
            "the application pods.</chunk>",
        ],
    )

    print("=== result.draft ===")
    print(result.draft)
    print("\n=== result.citations ===")
    print(result.citations)

    print("\n=== compiled prompt (dspy.inspect_history()) ===")
    # Print the last N compiled prompts DSPy sent. For this call, N=1.
    dspy.inspect_history(n=1)
```

### 3. Run it

```bash
python labs/mod-102/lab-03-signature-reveal.py
```

Expected output structure (the exact prose depends on the model):

```
=== result.draft ===
To resolve the 500 error after SSO login, ask the user ...
=== result.citations ===
['rb_42']
=== compiled prompt (dspy.inspect_history()) ===
<the provider-formatted prompt DSPy sent, printed by DSPy>
```

The compiled prompt is the artefact you came for. Read it carefully.

### 4. Map the compiled prompt back to the 12 slots

In a scratch doc, annotate the compiled prompt. For each section
DSPy produced, name the envelope slot it lives in on the provider
you chose. You should find:

- **Slot 1 (system).** Instruction block at the top — the
  signature's docstring plus DSPy-generated output-format
  instructions. On Anthropic this is the top-level `system`; on
  OpenAI it's the `developer` / `system` message; on Gemini it's
  `config.system_instruction`.
- **Slot 2 (user).** The user turn, with the input fields labelled
  by name (`[[ ## ticket_body ## ]]`, `[[ ## runbooks ## ]]`, etc.
  depending on the current DSPy adapter).
- **Slot 9 (structured-output schema).** Output field definitions —
  DSPy's way of telling the model which fields to produce and of
  parsing them back. The parsing side is on DSPy's output adapter;
  the on-the-wire side is a format instruction in the system or
  user block.
- **Slot 11 (formatting).** The `[[ ## ... ## ]]` style section
  headers (or equivalent in your DSPy version). These are *the
  DSPy adapter's* delimiters, not yours.

The slots that are **conspicuously absent** from the compiled
prompt — the ones you would own yourself if you had written this
in Jinja + Pydantic:

- Slot 6 (retrieval). You passed the runbooks as input strings;
  DSPy did not fetch anything.
- Slot 7 (memory). Not in-signature.
- Slot 10 (metadata / cache). On the LM object, not inside the
  compiled prompt.
- Slot 12 (compression). Not DSPy's job.

That list is the practical meaning of "DSPy writes slots 1, 2, 9,
11; you still own retrieval, memory, metadata, compression."

<!-- needs-research: the exact delimiter style produced by DSPy's
chat adapter (currently '[[ ## field ## ]]') can change between
DSPy releases. Verify against the compiled prompt your sandbox
printed and update the annotation if the delimiters differ. -->

### 5. Write the Jinja equivalent

Next to your DSPy script, in a comment block or a scratch
`lab-03-jinja-shape.md` file, sketch the **shape** (not full code)
of a Jinja template that would produce the same payload. You do not
need to run it; the sketch is enough. It should have:

- A system block containing the docstring, formatted exactly how
  you want it.
- A user block containing `ticket_body`, `language`, and the
  `runbooks` list with delimiters of *your* choosing.
- An output-format instruction (or a `response_format` /
  `response_schema` field on the provider adapter).

Compare the two shapes side by side in your scratch doc. Note:

- Where the **formatting** differs. DSPy uses `[[ ## field ## ]]`
  (or the current adapter equivalent); you chose, say,
  `<ticket>...</ticket>`.
- Where the **instructions** differ. The compiled prompt has
  DSPy-generated phrasing around the output fields that you did
  not write; your Jinja version has only what you wrote.
- Where the **caching surface** differs. The Jinja version lets
  you place a `cache_control` marker on exactly the policy block;
  the DSPy adapter determines prompt layout, so byte-exact cache
  boundaries are harder to engineer.

### 6. Checkpoint

In your scratch doc, write three lines answering:

1. On this call, which of the 12 slots did DSPy write for you?
   (Expected: 1, 2, 9, 11.)
2. Where in the compiled prompt did the signature's **docstring**
   land, and where did the **output field descriptions** land?
3. Imagine this prompt lives in production and the stable system
   policy must be a byte-exact Anthropic cache segment. Which of
   ch. 04's "pick Jinja + Pydantic when…" conditions fires?
   (Hint: "pixel-perfect cache-boundary control.")

Keep the script and the scratch doc committed in `labs/mod-102/`.
When you start exercise 03 you will come back to this file as the
baseline "what did DSPy do?" reference before adding the optimiser
pass.

## Expected final state

- `labs/mod-102/lab-03-signature-reveal.py` runs end to end
  against one provider and prints both the result fields and the
  compiled prompt.
- Your scratch doc has the slot annotation from step 4 and the
  three-answer checkpoint from step 6.
- You have **not** run an optimiser pass — that is exercise 03.
  The point of the lab was the signature-to-prompt reveal, not
  compilation.
