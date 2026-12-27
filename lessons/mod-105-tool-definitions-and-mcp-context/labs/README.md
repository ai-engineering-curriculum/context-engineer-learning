# Labs for mod-105-tool-definitions-and-mcp-context (Tool Definitions and Model Context Protocol (MCP) Context)

Guided, hands-on practice. Labs are shorter than exercises
and do not deliver module artefacts; they are drills that
burn one specific invariant from the chapters into muscle
memory before you tackle the longer exercises.

- [`lab-01-render-one-tool-to-three-providers.md`](lab-01-render-one-tool-to-three-providers.md)
  — 40 minutes. Author one chapter-01 `ToolDefinition` by
  hand and render it to Anthropic `tool_use`, OpenAI
  function-calling, and Gemini `function_declarations` with a
  ~40-line renderer; diff the three wrappers side-by-side.
  Drills the chapter-01 "author once, render per provider"
  seam and the three provider shapes exercise 01 is most
  likely to get subtly wrong (hard-coding one provider in the
  authoring layer, mis-nesting `function` /
  `function_declarations`, forgetting
  `additionalProperties: false` under OpenAI strict mode).
  No API keys, no model. Exits with a `renderer.py` helper
  you can lift into exercise 01's `tools/renderer.py`.
- [`lab-02-under-selection-accounting-by-hand.md`](lab-02-under-selection-accounting-by-hand.md)
  — 45 minutes. Run three selection policies (full catalog,
  scope filter, semantic top-k + core) over a hand-crafted
  ten-tool catalog and six labelled cases with a scripted
  "model," no API keys. Fill in the chapter-03 ablation
  table with an explicit under-selection row; watch the row
  move independently of the selection row. Drills the single
  chapter-03 invariant exercise 02 is most likely to collapse
  ("the model succeeded given the tools it was shown" vs.
  "the right tool was in the slot at all") and the
  visible-exit guarantee. Exits with a `selection_fixture.py`
  importable by exercise 02's selection tests.
- [`lab-03-mcp-lifecycle-hand-trace.md`](lab-03-mcp-lifecycle-hand-trace.md)
  — 50 minutes. Hand-author one `initialize → initialized →
  tools/list → tools/call → shutdown` cycle against a
  ~60-line stdio echo server — no MCP SDK, no network. Print
  every JSON-RPC message in both directions; feel where
  requests (`id` present) and notifications (no `id`) differ,
  where errors (`error` key) and successes (`result` key)
  differ, and where the protocol-revision pin lives. Drills
  the chapter-05 lifecycle pieces exercise 04 is most likely
  to get subtly wrong (confusing requests with notifications,
  silently accepting a mismatched revision, picking the
  wrong one of two spec-allowed error shapes). Exits with a
  `mcp_trace_fixture.jsonl` replay source for exercise 04's
  `MCPToolRegistry` tests.
