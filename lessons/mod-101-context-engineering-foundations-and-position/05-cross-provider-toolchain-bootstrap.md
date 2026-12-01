# Cross-Provider Toolchain Bootstrap

## Motivation

Every downstream module in this track exercises the same core toolchain. The
goal of this chapter is to get it installed, authenticated, and smoke-tested
*once* so that the rest of the curriculum can assume it works. You are not
learning to use each library here — you are standing them up and confirming
"hello world" against every one.

If you already have an Anthropic / OpenAI / Google Cloud key, Python 3.11+,
and a working Postgres with pgvector, this chapter will take about an hour.
From scratch, budget two to three hours (API console sign-ups, billing
enablement, Postgres install).

Exercise 04 drives the full bootstrap as a deliverable. This chapter is the
reference it points back to.

## What to install and why

| Category | Tool | Why we need it |
|---|---|---|
| **Python** | 3.11+ | Modern SDKs and type hints assume it. |
| **Env manager** | `uv` or `venv` + `pip` | Reproducible environments across modules. |
| **Provider SDKs** | `anthropic`, `openai`, `google-genai` | The three providers whose context conventions this track teaches. |
| **Templating** | `jinja2` | Context assembly in mod-102 and every project. |
| **Typed data** | `pydantic` (v2) | Typed envelope slot models and structured output validation. |
| **Prompt programming** | `dspy-ai` | Signatures and optimisers in mod-102, mod-108. |
| **Token accounting** | `tiktoken` | OpenAI-side local token counting for budgets in mod-106. |
| **Anthropic token counting** | `anthropic` (the `count_tokens` endpoint) | Authoritative token counts for Claude envelopes. |
| **Vector store** | PostgreSQL + `pgvector` | Retrieval-into-context work in mod-103 and projects. |
| **Vector client** | `psycopg[binary]` or `sqlalchemy` + `pgvector` Python | Talking to the vector store. |
| **HTTP client** | `httpx` | Debugging provider calls when the SDK is not enough. |
| **Observability (later)** | `langsmith` **or** `langfuse` **or** `arize-phoenix` | Not required for mod-101; installed in mod-111. Pick one you have access to. |

### A reference `pyproject.toml` (suggested, not required)

Every learner can structure their workspace differently; the shape below is
what the exercises assume:

```toml
[project]
name = "context-engineer-sandbox"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
  "anthropic>=0.40",
  "openai>=1.50",
  "google-genai>=0.3",
  "jinja2>=3.1",
  "pydantic>=2.6",
  "dspy-ai>=2.4",
  "tiktoken>=0.7",
  "psycopg[binary]>=3.1",
  "pgvector>=0.3",
  "httpx>=0.27",
]
```

<!-- needs-research: confirm minimum versions against the versions pinned in each module's labs before publishing a tagged release. The ranges above are "recent enough to have the Messages / Responses / Gemini 2 APIs and pgvector 0.5+". Downstream modules pin exact versions in their labs. -->

## API accounts you need

- **Anthropic.** Console at `console.anthropic.com`; generate an API key; set
  `ANTHROPIC_API_KEY`.
- **OpenAI.** Platform at `platform.openai.com`; generate an API key; set
  `OPENAI_API_KEY`.
- **Google.** Either Google AI Studio (API-key path) at `aistudio.google.com`
  with `GOOGLE_API_KEY`, or Vertex AI via `gcloud` — both are supported by the
  `google-genai` SDK. The curriculum assumes the API-key path by default.

Store keys in a `.env` file at the repo root (git-ignored) or in your shell
profile; never in code.

## PostgreSQL + pgvector

Two workable paths:

1. **Local Postgres with `pgvector`.** If you already run Postgres, install
   the `pgvector` extension and `CREATE EXTENSION vector;` in a scratch
   database.
2. **Container.** Pull `pgvector/pgvector:pg16` (or the version aligned with
   your platform) and run it on port 5432. A one-liner:
   ```bash
   docker run --name pgv \
     -e POSTGRES_PASSWORD=context \
     -p 5432:5432 \
     -d pgvector/pgvector:pg16
   ```

Confirm the extension is available by connecting with `psql` and running
`SELECT * FROM pg_extension WHERE extname = 'vector';` — you should see one
row after a `CREATE EXTENSION vector;`.

## Smoke tests

The smoke test for mod-101 is intentionally small: one minimal call per
provider, one token-count check, one vector round-trip. Exercise 04 asks you
to commit all four scripts to your sandbox repo. A sketch of what each should
contain follows.

### 1. Anthropic Messages hello

```python
import os, anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY
resp = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=64,
    system="Reply with the single word OK.",
    messages=[{"role": "user", "content": "ping"}],
)
print(resp.content[0].text)
```

Expected: `OK` (give or take trailing punctuation). If the call errors on the
model name, pin the latest Sonnet or Haiku that your account has access to;
exact model IDs rotate, so the point here is the shape, not the id.

### 2. OpenAI Responses hello

```python
from openai import OpenAI

client = OpenAI()  # reads OPENAI_API_KEY
resp = client.responses.create(
    model="gpt-5",
    input="Reply with the single word OK.",
    max_output_tokens=64,
)
print(resp.output_text)
```

If your organisation is still on Chat Completions, substitute the equivalent
`client.chat.completions.create(...)` call. Both are maintained; Responses is
the current default surface.

### 3. Google Gemini hello

```python
from google import genai

client = genai.Client()  # reads GOOGLE_API_KEY
resp = client.models.generate_content(
    model="gemini-2.5-pro",
    contents="Reply with the single word OK.",
)
print(resp.text)
```

### 4. Token counting cross-check

```python
import tiktoken, anthropic

text = "Reply with the single word OK."

enc = tiktoken.encoding_for_model("gpt-4o")
print("openai tokens:", len(enc.encode(text)))

client = anthropic.Anthropic()
resp = client.messages.count_tokens(
    model="claude-sonnet-4-5",
    messages=[{"role": "user", "content": text}],
)
print("anthropic tokens:", resp.input_tokens)
```

The two numbers will not match — tokenisers differ — and that is the point.
Mod-106 unpacks why the per-provider token count is the only budget that
matters.

### 5. pgvector round-trip

```python
import psycopg
from pgvector.psycopg import register_vector

with psycopg.connect("postgresql://postgres:context@localhost:5432/postgres") as conn:
    conn.execute("CREATE EXTENSION IF NOT EXISTS vector;")
    register_vector(conn)
    conn.execute("DROP TABLE IF EXISTS smoke;")
    conn.execute("CREATE TABLE smoke (id int, embedding vector(3));")
    conn.execute("INSERT INTO smoke VALUES (1, '[1,2,3]'), (2, '[1,2,4]');")
    row = conn.execute(
        "SELECT id FROM smoke ORDER BY embedding <-> '[1,2,3]' LIMIT 1;"
    ).fetchone()
    print("nearest id:", row[0])
```

Expected: `nearest id: 1`.

## The library-by-library cheat sheet

| Library | What you must be able to do by end of mod-101 | Where it goes deep |
|---|---|---|
| `anthropic` | Call `messages.create` with a `system` list, `tools`, and `cache_control`. Call `messages.count_tokens`. | mod-102, mod-105, mod-106 |
| `openai` | Call `responses.create` (or Chat Completions). Declare a JSON-Schema structured output. Pass a `tools` array. | mod-102, mod-105 |
| `google-genai` | Call `models.generate_content` with `system_instruction`, a `tools` list, and a response schema. | mod-102, mod-105 |
| `jinja2` | Render a template that takes a typed Pydantic model and produces the final system / user strings. | mod-102, project-101 |
| `pydantic` | Define a model that represents one envelope slot and validate it. | mod-102, mod-108 |
| `dspy-ai` | Declare one `Signature` and run it. (Optimisers wait for mod-108.) | mod-102, mod-108 |
| `tiktoken` | Count tokens for a given OpenAI-family model. | mod-106, mod-107 |
| `anthropic` token counting | Count tokens for a given Claude envelope including tool defs. | mod-106, mod-107 |
| `pgvector` / `psycopg` | `CREATE EXTENSION`, insert a vector, ANN query it. | mod-103, project-102 |

Observability tools (LangSmith, Langfuse, Phoenix) and the broader MCP
toolchain install in the modules that actually use them. Do not try to stand
them all up here; you will lose a day you did not need to lose.

## Common pitfalls

- **Billing not enabled.** The API key exists but any call returns 402 / "no
  credits." Fund the account before starting mod-102 labs.
- **Model name drift.** Model IDs are versioned and sunset. If `claude-sonnet-4-5`
  or `gpt-5` do not resolve on your account, use the most capable id your
  account has access to; the exercises are id-agnostic.
- **`google-genai` vs. `google-generativeai`.** There are two generations of
  Google's Python SDK. This track uses `google-genai` (the current one). If
  your imports look like `import google.generativeai as genai`, you are on
  the older SDK; migrate.
- **`pgvector` extension not installed.** `CREATE EXTENSION vector;` must
  succeed. On managed Postgres, the extension must be allow-listed by the
  provider — check before committing to that provider.
- **Tokeniser mismatch.** `tiktoken` is for OpenAI-family models only. Do not
  use it to budget Claude or Gemini calls; use Anthropic's `count_tokens`
  endpoint for Claude and Google's token counting for Gemini.

## Summary

- Install one Python env with the core SDKs (Anthropic / OpenAI / Google),
  Jinja, Pydantic, DSPy, tiktoken, and `pgvector` + `psycopg`.
- Smoke-test each via a minimal hello and one pgvector round-trip.
- Observability and MCP tooling arrive in later modules; do not front-load
  them.
- Exercise 04 asks you to commit these smoke tests to your sandbox repo as
  proof the environment is ready for mod-102.
