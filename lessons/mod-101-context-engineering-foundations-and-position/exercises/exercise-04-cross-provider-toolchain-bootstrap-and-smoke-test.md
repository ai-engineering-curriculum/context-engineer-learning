# exercise-04: Cross Provider Toolchain Bootstrap And Smoke Test

**Estimated effort:** 2 hours

## Objective

Stand up the cross-provider Python toolchain the rest of this track
assumes, and commit a small, reproducible **smoke-test suite** that proves
it works end to end on your machine. The suite is intentionally small —
five scripts — so you can re-run it whenever a provider SDK, model id, or
key rotates.

Chapter `05-cross-provider-toolchain-bootstrap.md` is the reference. This
exercise turns it into committed code.

## Prerequisites

- Python 3.11+ available on your machine.
- API accounts (and funded billing) for: Anthropic, OpenAI, Google
  (AI Studio API key *or* Vertex via `gcloud`).
- Docker *or* local PostgreSQL available for the pgvector step.

## What to produce

A fresh Git repository (or a sub-directory of your existing sandbox repo)
named `context-engineer-sandbox` with this layout:

```
context-engineer-sandbox/
├── pyproject.toml
├── .env.example           # names the env vars, no secrets
├── README.md              # 10 lines: how to run the smoke tests
├── smoke/
│   ├── 01_anthropic_hello.py
│   ├── 02_openai_hello.py
│   ├── 03_google_hello.py
│   ├── 04_token_count_cross_check.py
│   └── 05_pgvector_round_trip.py
└── notes/
    └── mod-101/           # reserved for exercises 01, 03, 05
```

Each smoke script must:

- be runnable as `python smoke/0X_*.py` from the repo root,
- read its secrets from environment variables (via `.env` or shell),
- print the one result line that proves the call succeeded (the expected
  output is described in ch. 05),
- exit non-zero if anything fails (let exceptions propagate).

The `README.md` documents:

- which env vars to set,
- how to start the pgvector container (one command),
- how to run all five smoke tests (one command, e.g.,
  `for s in smoke/*.py; do python $s; done`),
- the expected one-line output of each script.

## Steps

1. **Create the repo and env.** `uv init` or `python -m venv .venv`; pin
   Python 3.11+.
2. **Install dependencies.** Use the `pyproject.toml` from ch. 05 as a
   starting point. Lock a set of versions that resolves cleanly today
   (`uv lock` or `pip freeze > requirements.txt`); do not front-run
   bleeding-edge pre-releases.
3. **Set up API keys.** Export `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`,
   `GOOGLE_API_KEY` in your shell or in a git-ignored `.env`. Commit a
   `.env.example` with the keys **named but blank**.
4. **Stand up pgvector.** Either run the `pgvector/pgvector:pg16`
   container from ch. 05 or install the extension on an existing
   PostgreSQL.
5. **Author each smoke script.** Follow the sketches in ch. 05. Keep them
   under 30 lines each. Do not add retry/backoff or pretty output — this
   is a pass/fail smoke test.
6. **Run the suite end to end.** Capture the output in a transcript and
   paste it into the README's "Expected output" section (or link to a
   log file).
7. **Verify re-runnability.** Clone the repo to a fresh directory or
   container, follow your README verbatim, and confirm all five scripts
   pass. If a step is under-documented, fix the README before closing
   the exercise.

## Acceptance criteria

- The repo exists with the layout above.
- `pip install -e .` (or `uv sync`) resolves without errors on
  Python 3.11+.
- All five smoke scripts run successfully against your accounts and print
  the expected one-line output.
- The pgvector round-trip script does not depend on any data pre-loaded
  outside the script itself (it creates its table, inserts, queries,
  drops).
- The `.env.example` file lists every required env var but contains no
  real secrets.
- The `README.md` is ≤ one page and lets a new machine reproduce the
  smoke run in under 15 minutes.

## Stretch goals

- Add `smoke/06_anthropic_cache_write_and_hit.py`: call the Anthropic
  Messages API twice with the same long system block + `cache_control`
  marker; parse the response usage headers and print the cache-write
  tokens on the first call and the cache-read tokens on the second.
  (Used in mod-106.)
- Add `smoke/07_structured_output.py`: call OpenAI Responses or
  `chat.completions` with a JSON Schema "structured output" declaration
  and confirm the parsed object matches your Pydantic model. (Used in
  mod-102.)
- Add `smoke/08_mcp_echo_server.py`: run a minimal MCP server that
  exposes one `echo(text: str)` tool and have a client call it. Use the
  official `modelcontextprotocol` Python SDK. (Used in mod-105.)
- Wrap the suite in a GitHub Actions workflow that runs on `push` and
  requires `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` / `GOOGLE_API_KEY`
  secrets. Note explicitly in the workflow comments that CI will consume
  provider credits on every run — some learners will choose to skip CI
  for cost reasons; the choice itself is worth documenting.
