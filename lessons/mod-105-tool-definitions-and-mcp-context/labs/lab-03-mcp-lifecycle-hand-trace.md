# lab-03: Hand-Trace One MCP Init-List-Call Cycle

**Estimated effort:** 50 minutes

## Objective

Internalise the chapter-05 MCP lifecycle by hand-authoring
the JSON-RPC 2.0 messages for a single
`initialize → initialized → tools/list → tools/call → shutdown`
cycle against a tiny stdio-transport echo server you write in
~60 lines — no MCP SDK, no model, no network. You will
produce a per-message trace with the expected `jsonrpc`,
`id`, `method`, `params`, and either `result` or `error`
fields, confirm that each wire message matches the spec's
required shape, and feel the two-side handshake move. By the
end you will be able to point at a specific byte sequence on
the wire and say "this is the `notifications/initialized`
notification; it has no `id` because it is a notification,
not a request" without re-reading the spec.

This lab is deliberately narrower than exercise 04. Exercise
04 stands up a real MCP server with a real SDK, exposes ≥ 2
tools and a resource, implements a client, and wires both
behind `MCPToolRegistry`. This lab skips every SDK call and
drills only the JSON-RPC wire shapes — the single piece
exercise 04 is most likely to get subtly wrong (confusing
requests with notifications, forgetting to pin the protocol
revision in `initialize`, mishandling a `tools/call` error so
it round-trips as a successful result instead).

## Prerequisites

- `05-model-context-protocol.md` read end-to-end, in
  particular "The lifecycle" section and the "A minimal
  server, in Python" + "A minimal client, in Python"
  sketches. You can name the three primitives and the two
  transports without looking.
- Python 3.11+ in your sandbox virtualenv. No third-party
  packages are required — the whole lab uses the `json` and
  `subprocess` modules.
- A scratch directory `labs/mod-105/` in your sandbox repo.
- A browser tab open on the MCP spec:
  <https://modelcontextprotocol.io/specification>. You will
  cross-reference one or two message shapes against the spec
  explicitly.

## Checkpoint at the end

You will be able to:

- recite the five lifecycle phases from chapter 05
  (`initialize` → `notifications/initialized` → discovery
  (`tools/list` / `resources/list` / `prompts/list`) →
  use (`tools/call` / `resources/read`) → shutdown) and name
  what each one changes about the session state;
- point at the `id` field on a JSON-RPC message and say
  "this is a request (`id` present) / a notification (`id`
  absent) / a response (same `id` as the matching request)";
- state why the protocol-revision string is pinned on
  `initialize` and what breaks if the client silently accepts
  whatever the server reports;
- cite the one-line change to a tool-call response that turns
  a successful round-trip into a JSON-RPC error round-trip —
  and how that maps to the chapter-04 `ToolResult.ok = false`
  branch on the host side.

## Steps

### 1. Create the lab files

From the root of your sandbox repo:

```bash
mkdir -p labs/mod-105
touch labs/mod-105/lab-03-mcp-echo-server.py
touch labs/mod-105/lab-03-mcp-trace-client.py
```

### 2. Author the echo server (stdio, newline-delimited JSON)

Type (do not paste) the server below into
`labs/mod-105/lab-03-mcp-echo-server.py`. It is a toy
stdio-transport server that answers exactly four methods —
`initialize`, `tools/list`, `tools/call`, and `shutdown` —
and treats the `notifications/initialized` notification as a
no-op. One tool is exposed (`echo`). The server returns
JSON-RPC errors for any unknown method and for calls to
unknown tools.

The point is **not** to be a real MCP server. It is to
produce byte-for-byte JSON-RPC traffic that *looks like* what
the chapter-05 reference client would exchange with a real
server, without pulling in the SDK.

```python
"""Lab 03 — MCP echo server (toy stdio transport, no SDK).

Speaks just enough JSON-RPC 2.0 to answer the five-phase
chapter-05 lifecycle: initialize, initialized, tools/list,
tools/call, shutdown.

Reads newline-delimited JSON on stdin; writes newline-
delimited JSON on stdout. Logs state transitions to stderr.
"""

import json
import sys


PROTOCOL_REVISION = "2025-06-18"     # pin a known revision — see ch. 05 pitfalls
SERVER_NAME       = "lab-echo-server"
SERVER_VERSION    = "0.1.0"


TOOLS = [{
    "name": "echo",
    "description": "Echo the input text back verbatim. Use for connection smoke tests only.",
    "inputSchema": {
        "type": "object",
        "properties": {"text": {"type": "string", "description": "What to echo back."}},
        "required": ["text"],
    },
}]


def send(msg: dict) -> None:
    sys.stdout.write(json.dumps(msg) + "\n")
    sys.stdout.flush()


def log(where: str) -> None:
    sys.stderr.write(f"[server] {where}\n")
    sys.stderr.flush()


def rpc_result(id_, result):    return {"jsonrpc": "2.0", "id": id_, "result": result}
def rpc_error (id_, code, msg): return {"jsonrpc": "2.0", "id": id_,
                                        "error": {"code": code, "message": msg}}


state = {"initialized": False, "shutdown": False}


def dispatch(msg: dict) -> dict | None:
    method = msg.get("method")
    mid    = msg.get("id")
    params = msg.get("params", {})

    # Notifications have no id. They never get a response.
    if mid is None:
        if method == "notifications/initialized":
            state["initialized"] = True
            log("received notifications/initialized -> live")
        return None

    # Requests get a response.
    if method == "initialize":
        # Spec requires the client to send its protocolVersion and capabilities.
        client_rev = params.get("protocolVersion")
        log(f"initialize from client protocolVersion={client_rev!r}")
        return rpc_result(mid, {
            "protocolVersion": PROTOCOL_REVISION,
            "capabilities": {"tools": {}},
            "serverInfo": {"name": SERVER_NAME, "version": SERVER_VERSION},
        })

    if not state["initialized"]:
        return rpc_error(mid, -32002, "Server not initialized (expected notifications/initialized)")

    if method == "tools/list":
        return rpc_result(mid, {"tools": TOOLS})

    if method == "tools/call":
        name = params.get("name")
        args = params.get("arguments", {})
        if name == "echo":
            text = args.get("text", "")
            return rpc_result(mid, {
                "content": [{"type": "text", "text": text}],
                "isError": False,
            })
        # Unknown tool -> JSON-RPC error. Ch. 05: error shape translates.
        return rpc_error(mid, -32602, f"Unknown tool: {name!r}")

    if method == "shutdown":
        state["shutdown"] = True
        log("shutdown requested -> exiting after response")
        return rpc_result(mid, {})

    return rpc_error(mid, -32601, f"Method not found: {method!r}")


def main() -> None:
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        try:
            msg = json.loads(line)
        except json.JSONDecodeError:
            # Parse errors on a request we cannot id are hard to answer
            # under the spec; log and continue.
            log(f"parse error on line: {line!r}")
            continue
        response = dispatch(msg)
        if response is not None:
            send(response)
        if state["shutdown"]:
            return


if __name__ == "__main__":
    main()
```

Three invariants worth saying out loud as you type:

- **Every JSON-RPC message has `"jsonrpc": "2.0"`.** The
  chapter-05 transport section is explicit; a message
  without it is not a valid JSON-RPC message.
- **Requests have an `id`; notifications do not.** The
  server knows to reply (or not) by checking `msg.get("id")
  is None`. The chapter-05 lifecycle lists
  `notifications/initialized` specifically as a
  notification — the client sends it, no response comes
  back, and from that point on the session is live.
- **Errors go on a separate `error` key, not inside
  `result`.** `rpc_error(...)` returns `{"error": {"code":
  ..., "message": ...}}` with no `result` field. Chapter 05's
  "`Error shape translates`" bullet applies: JSON-RPC errors
  from MCP map into the chapter-04 `ToolResult` shape
  before they enter the envelope.

### 3. Author the trace client

Type (do not paste) the client below into
`labs/mod-105/lab-03-mcp-trace-client.py`. It launches the
server as a subprocess over stdio, sends the five-phase
lifecycle messages in order, prints every byte on the wire
with a direction arrow, and exits cleanly. No SDK.

```python
"""Lab 03 — MCP trace client (toy, no SDK).

Launches lab-03-mcp-echo-server.py as a subprocess over stdio,
sends the chapter-05 lifecycle message-by-message, prints
every byte in both directions, and exits.
"""

import json
import subprocess
import sys
from pathlib import Path


SERVER = [sys.executable, str(Path(__file__).parent / "lab-03-mcp-echo-server.py")]
CLIENT_PROTOCOL_REVISION = "2025-06-18"


def send(proc: subprocess.Popen, msg: dict) -> None:
    line = json.dumps(msg)
    print(f"-> {line}")
    proc.stdin.write(line + "\n")
    proc.stdin.flush()


def recv(proc: subprocess.Popen) -> dict:
    line = proc.stdout.readline().strip()
    print(f"<- {line}")
    return json.loads(line)


def main() -> None:
    proc = subprocess.Popen(
        SERVER, stdin=subprocess.PIPE, stdout=subprocess.PIPE,
        stderr=sys.stderr, text=True,
    )

    try:
        # Phase 1 — initialize (request). Note the pinned revision.
        send(proc, {"jsonrpc": "2.0", "id": 1, "method": "initialize",
                    "params": {
                        "protocolVersion": CLIENT_PROTOCOL_REVISION,
                        "capabilities": {},
                        "clientInfo": {"name": "lab-trace-client", "version": "0.1.0"},
                    }})
        init_resp = recv(proc)
        assert init_resp["result"]["protocolVersion"] == CLIENT_PROTOCOL_REVISION, (
            "chapter-05 pitfall: client silently accepted a different revision"
        )

        # Phase 2 — initialized (notification: no id).
        send(proc, {"jsonrpc": "2.0", "method": "notifications/initialized"})

        # Phase 3 — tools/list (request).
        send(proc, {"jsonrpc": "2.0", "id": 2, "method": "tools/list"})
        tools_resp = recv(proc)
        for t in tools_resp["result"]["tools"]:
            assert t.get("description"), (
                "chapter-02 craft: MCP tool must carry a non-empty description"
            )

        # Phase 4 — tools/call (request, happy path).
        send(proc, {"jsonrpc": "2.0", "id": 3, "method": "tools/call",
                    "params": {"name": "echo", "arguments": {"text": "ping"}}})
        ok = recv(proc)
        assert ok["result"]["content"][0]["text"] == "ping"

        # Phase 4b — tools/call (request, error path: unknown tool).
        send(proc, {"jsonrpc": "2.0", "id": 4, "method": "tools/call",
                    "params": {"name": "not_a_tool", "arguments": {}}})
        err = recv(proc)
        assert "error" in err and "result" not in err, (
            "chapter-05 '`Error shape translates`': unknown-tool round-trips as a "
            "JSON-RPC error, not a successful result with isError=true"
        )

        # Phase 5 — shutdown (request).
        send(proc, {"jsonrpc": "2.0", "id": 5, "method": "shutdown"})
        recv(proc)

    finally:
        proc.stdin.close()
        proc.wait(timeout=2)


if __name__ == "__main__":
    main()
```

Before you run it, *pause and predict*. On a scratch doc,
sketch the eight wire messages you expect to see in order,
noting for each:

- Does it have an `id` (request / response) or not (notification)?
- Is the direction `->` (client → server) or `<-` (server → client)?
- Does the response have `result` or `error`?

Three cases to think hardest about:

- The **second** message is `notifications/initialized`. How
  many bytes will the server send back in response?
- The **fifth** `tools/call` with `name: "not_a_tool"`: the
  spec allows two shapes — a successful result with
  `isError: true` inside, or a JSON-RPC-level `error`. Which
  one does this server use, and how would the host-side
  mapping in chapter-05's `MCPToolRegistry` translate each?
- The **final** `shutdown` reply: what does the server's
  `result` field contain, and why is it an empty object
  rather than `null`?

Write your eight-row prediction before step 4.

### 4. Run the trace

```bash
python labs/mod-105/lab-03-mcp-trace-client.py
```

Expected output (exact JSON shape varies with field
ordering; the sequence and direction arrows are the point):

```
-> {"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2025-06-18", "capabilities": {}, "clientInfo": {...}}}
<- {"jsonrpc": "2.0", "id": 1, "result": {"protocolVersion": "2025-06-18", "capabilities": {"tools": {}}, "serverInfo": {...}}}
-> {"jsonrpc": "2.0", "method": "notifications/initialized"}
-> {"jsonrpc": "2.0", "id": 2, "method": "tools/list"}
<- {"jsonrpc": "2.0", "id": 2, "result": {"tools": [{"name": "echo", "description": "...", "inputSchema": {...}}]}}
-> {"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "echo", "arguments": {"text": "ping"}}}
<- {"jsonrpc": "2.0", "id": 3, "result": {"content": [{"type": "text", "text": "ping"}], "isError": false}}
-> {"jsonrpc": "2.0", "id": 4, "method": "tools/call", "params": {"name": "not_a_tool", "arguments": {}}}
<- {"jsonrpc": "2.0", "id": 4, "error": {"code": -32602, "message": "Unknown tool: 'not_a_tool'"}}
-> {"jsonrpc": "2.0", "id": 5, "method": "shutdown"}
<- {"jsonrpc": "2.0", "id": 5, "result": {}}
```

Compare this against your step-3 prediction. Three
observations the output makes concrete:

- **`notifications/initialized` has no response.** The client
  sends it and immediately moves on. If your prediction said
  "server replies with ok" — that would be a protocol
  violation. Notifications are one-way.
- **The `id` on each response matches the request's `id`.**
  JSON-RPC correlates request ↔ response by id; concurrent
  requests can interleave as long as ids match.
- **Errors use `error`, not `result`.** On `id: 4`, the
  message has an `error` key and *no* `result` key. Chapter
  05's host-side `MCPToolRegistry` is the place that maps
  this JSON-RPC error into a chapter-04 `ToolResult` with
  `ok = false` and the appropriate `ErrorClass` — for an
  unknown tool, `validation_error`.

### 5. Break it — unpin the protocol revision

In the client, change
`CLIENT_PROTOCOL_REVISION = "2025-06-18"` to
`CLIENT_PROTOCOL_REVISION = "1999-01-01"` (anything the
server isn't going to match). Re-run.

The server still answers — *it reports its own revision*,
not the client's — and without the `assert init_resp["result"]
["protocolVersion"] == CLIENT_PROTOCOL_REVISION` check, the
client would happily proceed on a mismatched revision. The
assertion fires instead, surfacing the chapter-05 pitfall
"Not pinning the protocol revision. The spec evolves …
Pin and upgrade intentionally."

Two things worth noticing:

- The server did not reject the mismatch. The spec leaves
  revision policy to the client — your host must enforce it.
- The mismatch is cheap to detect at init time and
  catastrophic to detect later ("the `list_changed`
  notification shape changed in rev N+1 and we silently
  dropped it"). The chapter-05 reading note in exercise 04
  section 2 is where this decision lives.

Restore the real revision and re-run before continuing.

### 6. Break it — flip the error round-trip to a successful result

In the *server*, change the "Unknown tool" branch to:

```python
return rpc_result(mid, {
    "content": [{"type": "text", "text": f"Unknown tool: {name!r}"}],
    "isError": True,       # the OTHER spec-allowed shape
})
```

Re-run. The `id: 4` response now has `result` (not `error`),
and your client's assertion
`assert "error" in err and "result" not in err` fires.

Two paths fork here. Both are spec-compliant; the host's
`MCPToolRegistry` has to handle both:

- **JSON-RPC error** (what the lab defaults to). Maps to
  `ToolResult.ok = false`, `error_class` derived from the
  JSON-RPC code (`-32602` → `validation_error`).
- **`isError: true` inside `result`.** Maps to
  `ToolResult.ok = false`, but the error class has to come
  out of the `content` string — which the host can't do
  reliably. Chapter-04's "Variable error shapes" pitfall
  applies; chapter 05's "Error shape translates" implies the
  host should map both forms through one function.

Pick one as the server-side contract and document it in
your exercise-04 security / reading notes.

Restore the `rpc_error(...)` form before continuing.

### 7. Prepare the exercise-04 fixture

Save the `recv`-ed messages from a clean run into a fresh
file `labs/mod-105/mcp_trace_fixture.jsonl` (one JSON
message per line). When you start exercise 04, use this
fixture as a replay source in
`tests/test_mcp_registry.py`:

- feed each `<-` message into your registry's JSON-RPC
  response parser;
- assert that the two `tools/call` responses — one `result`,
  one `error` — produce `ToolResult.ok = True` and
  `ToolResult.ok = False, error_class = "validation_error"`
  respectively;
- assert that the `tools/list` response, when fed into
  `MCPToolRegistry.refresh(...)`, yields one
  `ToolDefinition` whose name is prefixed by your server
  namespace (`lab-echo-server__echo` under the chapter-05
  convention).

You now have a deterministic regression test for the
JSON-RPC ↔ chapter-04 mapping without needing a running
server.

### 8. Checkpoint

In the scratch doc, answer three questions in two sentences
each:

1. Chapter 05 lists two transports — stdio and Streamable
   HTTP + SSE — and says "A single server implementation
   can support both. SDKs take the transport as a
   parameter; the protocol payloads are identical."
   Rewriting the lab for HTTP + SSE would change which part
   of your code, and which part would stay identical?
2. The server's `tools/list` response carries each tool's
   `description` as free text. Chapter 05 names this as an
   attacker-controllable surface. Which mod-109 control
   would you want in front of a `register(tool)` call from
   an untrusted MCP server, and which chapter-02 rule
   survives even on trusted servers?
3. Your platform peer asks why `notifications/initialized`
   is a notification and not a request-with-empty-result.
   Answer them in one sentence citing the JSON-RPC
   request / notification distinction and naming what would
   break if the client *waited* for a response to it.

Commit both scripts and the scratch doc.

## Expected final state

- `labs/mod-105/lab-03-mcp-echo-server.py` and
  `labs/mod-105/lab-03-mcp-trace-client.py` both exist and
  run as a pair: the client launches the server over stdio,
  runs the five-phase lifecycle, prints the ten-line trace,
  and exits cleanly with return code 0.
- `labs/mod-105/mcp_trace_fixture.jsonl` exists with one
  server-direction response per line, ready to be imported
  by exercise 04's registry tests.
- Step-5 (unpinned revision) and step-6 (flipped error
  shape) were tried, observed, and reverted.
- Your scratch doc has your step-3 prediction table, your
  actual run observations, and the three-answer checkpoint
  from step 8.
