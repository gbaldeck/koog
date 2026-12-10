---
name: koog-agent-development
description: >
  Deep, source-verified reference for building AI agents with the Koog Kotlin
  framework (ai.koog, ~1.4.x) — strategies (graph, functional, planner, basic),
  tools and ToolRegistry, streaming (StreamFrame), subgraphs and sub-agents,
  agents-as-tools, features (memory, tracing, persistence/checkpoints),
  conversation history and compression/compaction (TLDR, token limits,
  `replaceHistoryWithTLDR`, `nodeLLMCompressHistory`, `HistoryCompressionStrategy`),
  structured output, MCP, and the testing/mocking DSLs. Use this skill whenever
  the user mentions koog, Koog, `AIAgent`, `AIAgentService`, `strategy { }`,
  `functionalStrategy`, `ToolRegistry`, `StreamFrame`, koog providers/executors,
  context overflow or token budgets in koog, or asks to write, review, explain,
  or debug any Kotlin code that uses koog — even simple questions, because
  koog's API changed recently and training data very likely contains stale or
  invented koog APIs. Also use when choosing a Kotlin agent framework
  (koog vs alternatives).
---

# Koog Agent Development (koog ~1.4.x)

Koog is JetBrains' Kotlin multiplatform framework for AI agents: type-safe
tools, graph-based workflows, streaming, and provider-agnostic LLM access
(OpenAI, Anthropic, Google, Mistral, Ollama, Bedrock, OpenRouter).

## Why this skill exists

Koog's public API changed substantially through the 1.x line, and many blog
posts (and model training data) contain API names that **no longer exist or
never existed**. The references in this skill were verified against koog
1.3.0 source and re-checked against 1.4.0 (see `references/api-drift.md`).
Treat them as ground truth over memory:

- If your recollection of a koog API differs from a reference file, the
  reference file wins.
- If you need a signature no reference covers, and the koog checkout or the
  `ai.koog` artifacts are available locally, grep the source rather than
  guessing. Never emit an invented identifier that "sounds right".

## Setup

```kotlin
// build.gradle.kts — umbrella artifact pulls in core + tools + features
implementation("ai.koog:koog-agents:1.4.0")
```

Requires JDK 17+, Kotlin 2.2.0+. JVM and JS targets (some modules multiplatform).
Executors come from provider modules, e.g. `simpleOpenAIExecutor(apiKey)`,
`simpleAnthropicExecutor(apiKey)`, `simpleGeminiExecutor(apiKey)`,
`simpleOllamaAIExecutor()` (note the capital `AI` in the Ollama one).

## Choosing a strategy

| Need | Use | Why |
|---|---|---|
| Single LLM call, or call + tools, no custom flow | **Basic agent** — `singleRunStrategy()` / `tools(strategy)` | Predefined tool loop, least code |
| Custom imperative flow: sequential LLM calls, retries, custom loops | **Functional strategy** — `functionalStrategy { }` | Plain Kotlin control flow via `AIAgentFunctionalContext` |
| Explicit, visualizable flow; branching; **persistence/checkpointing**; per-stage tool scoping | **Graph strategy** — `strategy { }` | State-machine graph; only strategy with checkpoint/resume |
| Autonomous multi-step task decomposition | **Planner strategy** — `SimpleLLMPlanner` / GOAP | Plans then executes; optional critic loop |

Key hard constraint when advising architecture: **persistence/checkpoint
resume is graph-only** today. The functional pipeline shares most feature
hooks (events, tracing via OpenTelemetry, memory) and user-side workarounds
exist for max-iterations and tracing, but exact resume-from-checkpoint cannot
be approximated for functional strategies. The feature installs as
`install(Persistence) { storage = ... }` (graph/planner pipelines only). See
`references/strategies.md`; verified install shape in
`references/graph-strategy-reference.md` §9.

## Multi-agent: pick the right composition pattern

| Pattern | When |
|---|---|
| **Subgraph** (`subgraph { }` / `subgraphWithTask`) | Routing/decomposition inside one agent's graph; shares agent-level config; typed edge routing between stages |
| **Agent as tool** (`createAgentTool()`) | A specialist agent callable by another agent like a tool; separate lifecycles, per-agent prompt/tools |
| **`AIAgentService`** | Pool of uniform agents (create/remove/lookup by id), one-off runs |
| `subgraphWithTask<Output>(...)` | A subgraph stage that must produce structured output |

Full comparison with a worked workout-app example: `references/subagents.md`.

## Conversation history & compression

History = `session.prompt.messages`; compaction = rewriting it. The framework's
built-in TLDR compaction preserves system messages, the first user message, and
memory messages, and re-appends trailing tool calls — but only via the
strategy-based APIs. Verify the exact invariants and all API shapes in
`references/history-and-compression.md` before writing compaction code.

| Need | Use |
|---|---|
| Auto-compact long tool loops | `singleRunStrategyWithHistoryCompression(HistoryCompressionConfig(isHistoryTooBig, strategy, retrievalModel))` (package `ai.koog.agents.ext.agent`, in agents-core) |
| Compact between subgraph phases / after tool execution | `nodeLLMCompressHistory<T>(strategy, retrievalModel, preserveMemory)` — pass-through node `T -> T` |
| Compact inside a custom node / functional strategy | `llm.writeSession { replaceHistoryWithTLDR(strategy, preserveMemory) }` |
| Summarize everything (default) | `HistoryCompressionStrategy.WholeHistory`; use `WholeHistoryMultipleSystemMessages` when many system messages accumulate |
| Keep only recent context | `HistoryCompressionStrategy.FromLastNMessages(n)` / `FromTimestamp(ts)`; per-phase progress: `Chunked(size)` |
| Preserve specific facts, not prose | `FactRetrievalHistoryCompressionStrategy(vararg Concept(...), fallback = WholeHistory)` — 1 structured LLM call per concept; default fallback `NoCompression` means history may NOT shrink |
| Trim without an LLM call | `llm.writeSession { leaveLastNMessages(n) }` / `dropLastNMessages(n)` / `leaveMessagesFromTimestamp(ts)` / `clearHistory()` — no tool-call sanity checks; manual cuts can orphan a pending tool call |

## Top gotchas (these cause most broken koog code)

1. **Edge order matters — first match wins.** Register conditional edges
   before catch-all ones; put `onToolCalls` before `onTextMessage` when both
   could match, or tool-call branches silently die.
2. **No implicit fan-out.** A node has one successor per execution; parallel
   branches require the explicit `parallel { }` node. For parallel *tool
   calls*, use `nodeExecuteTools(parallel = true)` instead.
3. **`nodeFinish` must be reachable** from start at build time, or building
   the strategy throws `IllegalStateException`.
4. **Node payloads ≠ conversation.** Edges carry small typed values; prompt
   history lives in the shared LLM context. Don't route whole histories
   through edge payloads.
5. **`Tool` / `ToolBase` are abstract classes** with `suspend fun
   execute(args): TResult` — not interfaces with `onCall`.
6. **`onToolNotCalled` doesn't exist** despite appearing in some docs;
   express it as `onCondition { }`.
7. **Checkpoints don't work inside `parallel { }` branches** — fork at the
   edge level for resumable workflows.
8. **Streaming uses `nodeLLMRequestStreaming()` and `StreamFrame`.** Frames
   arrive as a `Flow<StreamFrame>` node output and as `StreamFrame.*` events
   through event handlers; collect them into a message with
   `transform { toList().toMessageResponse() }` when a node must emit a full
   response.
9. **Never send a user message after an unresolved assistant tool call** —
   providers reject it. This bites hand-rolled history trimming
   (`leaveLastNMessages`/`clearHistory` don't check) and custom compression;
   built-in TLDR strategies handle it via `dropTrailingToolCalls()` and by
   re-appending trailing tool calls. Correct placement for compaction in a tool
   loop is **between `nodeExecuteTools` and `nodeLLMSendToolResults`**.
10. **Compression costs extra LLM calls and breaks prompt caches** — 1 call for
    `WholeHistory`, ceil(n/chunk) for `Chunked`, 1 per concept for
    `FactRetrieval` (whose default fallback `NoCompression` silently doesn't
    shrink history — pass `fallback = WholeHistory` when size matters).

### Stale/never-existed names → current equivalents

Names you may remember from older material that are **not in current koog**.
Emitting any of these is a compile error:

| Don't write | Write instead |
|---|---|
| `streamTokens`, `StreamedContent` | `nodeLLMRequestStreaming()` + `StreamFrame` |
| `PersistentAIStreamAgent` | sessions (`run(input, sessionId)`) + persistence feature |
| `onAlways`, `onConditional` | `onCondition { }`, `onToolCalls`, `onTextMessage`, `always()` |
| `withTools` (edge/DSL) | `tools(strategy)` for basic agents; per-subgraph `tools =` or `ToolSelectionStrategy` |
| `asMarkedUser`, `asAssistant` | `Message.User(...)`, `Message.Assistant(...)` |
| `startNode()` (in strategy graphs; it *does* exist in the test-graph DSL) | `nodeStart` / `nodeFinish` |
| `Tool` with `onCall` | `Tool<TArgs, TResult>` overriding `suspend fun execute(args)` |
| `nodeExecuteMultipleTools`, `nodeExecuteTool`, `onMultipleToolCalls`, `nodeLLMSendToolResult(s)` plural-0.x variants | `nodeExecuteTools(parallel = true)` + `onToolCalls`; `nodeLLMSendToolResults()` |
| `nodeLLMRequestStreamingAndSendResults`, `mapStringToRequests`/`applyRequestToSession` helper graphs (0.x streaming pattern) | `nodeLLMRequestStreaming()` / `nodeLLMSendToolResultsStreaming()` + `transform { toList().toMessageResponse() }` |

## Canonical minimal shapes

Functional agent with the canonical tool loop (from verified source docs):

```kotlin
val strategy = functionalStrategy<String, String> { input ->
    var response = requestLLM(input)

    var toolCalls = response.parts.filterIsInstance<MessagePart.Tool.Call>()
    while (toolCalls.isNotEmpty()) {
        val results = executeTools(toolCalls)
        response = sendToolResults(results)
        toolCalls = response.parts.filterIsInstance<MessagePart.Tool.Call>()
    }

    response.parts.filterIsInstance<MessagePart.Text>().joinToString("\n") { it.text }
}
```

Graph agent with the canonical tool loop — this is `singleRunStrategy` verbatim;
edge order is load-bearing (first match wins):

```kotlin
val strategy = strategy<String, String>("my-agent") {
    val nodeCallLLM by nodeLLMRequest()
    val nodeExecuteTool by nodeExecuteTools()
    val nodeSendToolResult by nodeLLMSendToolResults()

    edge(nodeStart forwardTo nodeCallLLM)
    edge(nodeCallLLM forwardTo nodeExecuteTool onToolCalls { true })   // before the text edge
    edge(nodeCallLLM forwardTo nodeFinish onTextMessage { true })
    edge(nodeExecuteTool forwardTo nodeSendToolResult)
    edge(nodeSendToolResult forwardTo nodeFinish onTextMessage { true })
    edge(nodeSendToolResult forwardTo nodeExecuteTool onToolCalls { true })
}
```

## Reference map

Each file is self-contained and source-verified. Read the one that matches the task;
combine several for design questions. All paths like `docs/docs/...` inside them
refer to the koog repo checkout, not this project.

| File | Read it for |
|---|---|
| `references/quickstart.md` | End-to-end first agent: deps, tool, functional strategy, executor wiring, Ollama |
| `references/strategies.md` | All four strategy types; functional vs graph feature parity (source-verified); workarounds for persistence/max-iterations/tracing gaps on functional |
| `references/graph-strategy-tutorial.md` | Learning path, levels 0–6: first node → tool loop → tool scoping → streaming → subgraphs → features; gotchas appendix |
| `references/graph-strategy-reference.md` | Verified node/edge/subgraph signatures, canonical verbatim graphs, per-subgraph tool scoping mechanism, parallel semantics |
| `references/constructs.md` | Complete API catalog: agent types, services, every node/edge builder, features, CLI agents, planners, decision guides |
| `references/tools.md` | `Tool`/`SimpleTool`/`AgentContextAwareTool`/`ToolBase`, `@Tool`/`@LLMDescription` annotations (JVM), built-in tools, MCP, registry, schema generation |
| `references/streaming.md` | `StreamFrame` anatomy, streaming nodes, event lifecycle, SSE via Ktor, Compose frontend, reasoning-model streaming |
| `references/subagents.md` | Subgraphs vs agents-as-tools vs `subgraphWithTask` with a full worked example, streaming through the hierarchy, decision matrix |
| `references/testing.md` | `getMockExecutor` LLM mocks, tool mocks (`alwaysReturns`, argument matching), graph/edge/node structure-testing DSLs, streaming tests |
| `references/history-and-compression.md` | Conversation history model, read/write LLM sessions and manual history APIs (`appendPrompt`/`rewritePrompt`/`leaveLastNMessages`/…), `replaceHistoryWithTLDR`, `nodeLLMCompressHistory`, every `HistoryCompressionStrategy` incl. `FactRetrieval`/`Concept`/`FactType`, `singleRunStrategyWithHistoryCompression`, token-trigger patterns, persistence/memory/cache interactions, compaction testing |
| `references/api-drift.md` | What changed in 1.3.0 and 1.4.0 (ready-made model definitions, cache/thinking token counts, Langfuse v4 tracing attributes, missing-tools part ordering, Exposed 1.6.0 breaking upgrade, Bedrock Converse fixes, AgentCore SSE) |

## Answering-code questions: workflow

1. Pick the strategy/composition pattern using the tables above (justify the
   choice if the user hasn't picked one).
2. Open the matching reference file and **copy the canonical shape from it**
   rather than writing the API from memory — imports, parameter names, and
   edge DSL in particular.
3. If the question involves testing, mirroring the reference's testing DSL is
   mandatory: `getMockExecutor`, `mockLLMAnswer`/`mockLLMToolCall`,
   `mockTool`, `withTesting()`, `assertSubgraphByName`, `testXxx` naming.
4. When advising on persistence, checkpoints, or tracing, state the
   graph-vs-functional constraint explicitly — it's the most common
   architecture trap.
