> Part of the `koog-agent-development` skill. Source-verified against koog 1.3.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Koog Graph Strategy Tutorial — From a Single Node to Streaming, Tools, Subgraphs & Features

This is a progressive, hands-on tutorial for koog's **graph strategy** (`strategy { }` DSL).
It starts with the smallest possible graph and adds one construct per level:

| Level | What you add |
|---|---|
| [0](#level-0--the-smallest-possible-graph) | A graph with only custom `node { }`s — no LLM at all |
| [1](#level-1--your-first-llm-node) | LLM call nodes and the prompt write-session |
| [2](#level-2--the-tool-loop) | Tools + the canonical `request → execute → send-results` loop |
| [3](#level-3--controlling-which-tools-the-llm-sees) | Tool scoping: `ToolSelectionStrategy`, per-subgraph tools, dynamic filtering |
| [4](#level-4--streaming) | Streaming nodes, `StreamFrame` events, collapsing streams, SSE |
| [5](#level-5--subgraphs-composing-graphs-from-graphs) | Typed subgraph composition, `subgraphWithTask`, `freshHistory`, `parallel` |
| [6](#level-6--combining-graphs-with-features) | Tracing, persistence/resumability, history compression, structured output, event handlers, memory |
| [Appendix](#appendix--gotchas--api-drift) | Common mistakes and renamed/removed API names |

Every code block is taken (with minor pruning) from the current koog source tree or from the
`examples/` and `docs/` folders in this repository, so it matches the actual API. A companion
evidence-based reference with full API signatures lives in
[`references/graph-strategy-reference.md`](./graph-strategy-complete-guide.md).

---

## The mental model

A graph strategy is an explicit **state machine**:

- **Nodes** are actions — an LLM call, tool execution, plain Kotlin code. Every node has a
  strictly typed **input** and **output** type.
- **Edges** move data between nodes. An edge is a *condition + transformation* pipeline: it
  inspects the producing node's output, optionally filters it, and either passes a transformed
  value forward or rejects the edge.
- **First matching edge wins.** Edges are evaluated *in the order you declare them*; the first
  one whose condition produces a non-empty result transfers control. Multiple matching edges do
  **not** fan out — only one successor runs (use `parallel { }` for fan-out).
- A strategy is itself a root subgraph with typed `<Input, Output>` plus implicit `nodeStart`
  and `nodeFinish` nodes. At build time koog verifies that `nodeFinish` is reachable from
  `nodeStart` — otherwise you get `IllegalStateException: Finish node is not reachable...`.

Two DSL idioms you'll see everywhere:

```kotlin
// 1. Property delegation: `by` instantiates the node, and the *property name becomes the node name*.
val nodeCallLLM by nodeLLMRequest()

// 2. Edges are built with the infix `forwardTo` + condition/transformation chain.
edge(nodeCallLLM forwardTo nodeFinish onTextMessage { true })
```

---

## Level 0 — The smallest possible graph

You don't need an LLM to understand graphs. This graph takes a `String`, upper-cases it in a
custom node, and finishes:

```kotlin
import ai.koog.agents.core.agent.AIAgent
import ai.koog.agents.core.dsl.builder.node
import ai.koog.agents.core.dsl.builder.strategy
import ai.koog.prompt.executor.llms.all.simpleOllamaAIExecutor
import ai.koog.prompt.executor.clients.ollama.OllamaModels
import kotlinx.coroutines.runBlocking

val shoutStrategy = strategy<String, String>("shout") {
    // A custom node: `node<I, O>` with a suspend lambda.
    // The lambda's receiver is AIAgentGraphContextBase — that's how nodes later reach
    // `llm.writeSession { }` and `environment`.
    val shout by node<String, String> { input ->
        println("executing node 'shout' with: $input")
        input.uppercase()
    }

    edge(nodeStart forwardTo shout)   // unconditional edge: always taken
    edge(shout forwardTo nodeFinish)  // unconditional edge: always taken
}

fun main() = runBlocking {
    val agent = AIAgent(
        promptExecutor = simpleOllamaAIExecutor(),
        llmModel = OllamaModels.Meta.LLAMA_3_2,
        strategy = shoutStrategy
    )
    println(agent.run("hello graph")) // prints "HELLO GRAPH" without ever calling the LLM
}
```

Things to notice:

- `strategy<String, String>` fixes the agent-level `run(input): output` types.
- `nodeStart` and `nodeFinish` are provided by the builder; you never create them.
- The `by` delegate names the node `"shout"` (property name). Passing an explicit first
  argument — `node<String, String>("custom-name") { ... }` — overrides that.
- An unconditional edge (`a forwardTo b`) always matches. If a node finishes and *no* outgoing
  edge matches, the branch silently stops — a classic bug source. Order edges deliberately:
  specific conditions first, catch-alls last.

You can chain sequential nodes with the `then` infix instead of writing `edge(...)` yourself:

```kotlin
val loud by node<String, String> { it.uppercase() }
val decorated by node<String, String> { "! $it !" }

edge(nodeStart forwardTo loud)
loud then decorated          // sugar for: edge(loud forwardTo decorated)
decorated then nodeFinish
```

---

## Level 1 — Your first LLM node

Koog ships a library of **predefined nodes** (file:
`agents/agents-core/.../dsl/extension/AIAgentNodes.kt`). The most common:

| Factory | Input → Output | What it does |
|---|---|---|
| `nodeLLMRequest()` | `String → Message.Assistant` | Appends the input as a user message, calls the LLM |
| `nodeLLMRequestWithoutTools()` | `String → Message.Assistant` | Same, but hides all tools |
| `nodeLLMRequestOnlyCallingTools()` | `String → Message.Assistant` | No plain-text replies allowed |
| `nodeLLMRequestStreaming()` | `String → Flow<StreamFrame>` | Streaming variant (Level 4) |
| `nodeLLMRequestStructured<T>()` | `String → Result<StructuredResponse<T>>` | Structured output (Level 6) |

A "hello LLM" graph:

```kotlin
val helloStrategy = strategy<String, String>("hello") {
    val askLLM by nodeLLMRequest()

    // A node that converts the assistant message parts to plain text.
    val toText by node<Message.Assistant, String> { message ->
        message.parts.filterIsInstance<MessagePart.Text>().joinToString("") { it.text }
    }

    edge(nodeStart forwardTo askLLM)
    askLLM then toText
    toText then nodeFinish
}
```

The verbatim implementation of `nodeLLMRequest()` teaches you how LLM nodes actually work
(`AIAgentNodes.kt`):

```kotlin
public fun nodeLLMRequest(
    name: String? = null,
): AIAgentNodeDelegate<String, Message.Assistant> =
    node(name) { message ->
        llm.writeSession {
            appendPrompt {
                user(message)      // the node's String input becomes the user message
            }
            requestLLM()           // returns Message.Assistant
        }
    }
```

Key concepts:

- **The conversation history lives in the agent context (`llm`), not in node outputs.** Nodes
  exchange small typed payloads; the growing prompt is shared state.
- `llm.writeSession { }` gives you a session with mutable, *active* properties
  (`prompt`, `tools`, `model`) and request methods (`requestLLM`, `requestLLMStreaming`,
  `appendPrompt`, `replaceHistoryWithTLDR`, tool-choice controls...). Changes made inside the
  session persist to the agent context. Use `llm.readSession { }` to inspect without writing.
- Because history is shared, a graph's *edges* decide the conversation shape while *nodes*
  only contribute one turn each.

---

## Level 2 — The tool loop

This is the heart of koog graph agents, and it's the exact source of the framework's
`singleRunStrategy`
(`agents/agents-core/.../agent/AIAgentSimpleStrategies.kt`):

```kotlin
public fun singleRunStrategy(parallelTools: Boolean = false): AIAgentGraphStrategy<String, String> =
    strategy<String, String>("single_run") {
        val nodeCallLLM by nodeLLMRequest()
        val nodeExecuteTool by nodeExecuteTools()
        val nodeSendToolResult by nodeLLMSendToolResults()

        edge(nodeStart forwardTo nodeCallLLM)
        edge(nodeCallLLM forwardTo nodeExecuteTool onToolCalls { true })
        edge(nodeCallLLM forwardTo nodeFinish onTextMessage { true })
        edge(nodeExecuteTool forwardTo nodeSendToolResult)
        edge(nodeSendToolResult forwardTo nodeFinish onTextMessage { true })
        edge(nodeSendToolResult forwardTo nodeExecuteTool onToolCalls { true })
    }
```

### Reading it edge by edge

```
                 ┌───────────────────────────────┐
                 ▼                               │ (more tool calls)
nodeStart ──► nodeCallLLM ──(text reply)──► nodeFinish
                 │  ▲                         
   (tool calls)  │  │ (tool results, no tool calls → text)
                 ▼  │
           nodeExecuteTool ──► nodeSendToolResult ──(tool calls again)──► loop
```

1. `nodeStart forwardTo nodeCallLLM` — unconditional, always first.
2. `onToolCalls { true }` — matches when the `Message.Assistant` contains **at least one tool
   call**; the edge's forwarded value is a `ToolCalls` wrapper (`List<MessagePart.Tool.Call>`).
3. `onTextMessage { true }` — matches when the message contains a **text part**; forwards the
   `String` to `nodeFinish`.
4. `nodeExecuteTools()` (`ToolCalls → ReceivedToolResults`) runs each tool through the
   **`environment`** — koog's sandboxed execution context — and does *not* touch the prompt.
5. `nodeLLMSendToolResults()` (`ReceivedToolResults → Message.Assistant`) appends the results
   to the prompt as tool-result message parts and calls the LLM again.
6. The loop keeps cycling while the LLM keeps asking for tools; first-match ordering means the
   text edge terminates it.

The two wrapper types (in `AIAgentNodes.kt`) that make the typed edges fit:

```kotlin
@Serializable
public data class ToolCalls(val toolCalls: List<MessagePart.Tool.Call>)

@Serializable
public data class ReceivedToolResults(val toolResults: List<ReceivedToolResult>)
```

### Adding real tools

Tools are **abstract classes**, not interfaces. Two declaration styles:

**Annotation-based `ToolSet`** (JVM; the shortest path — from
`examples/simple-examples/.../calculator/CalculatorTools.kt`):

```kotlin
import ai.koog.agents.core.tools.annotations.LLMDescription
import ai.koog.agents.core.tools.annotations.Tool
import ai.koog.agents.core.tools.reflect.ToolSet

@LLMDescription("Tools for basic calculator operations")
class CalculatorTools : ToolSet {

    @Tool
    @LLMDescription("Adds two numbers")
    fun plus(
        @LLMDescription("First number") a: Float,
        @LLMDescription("Second number") b: Float
    ): String = (a + b).toString()

    @Tool
    @LLMDescription("Multiplies two numbers")
    fun multiply(
        @LLMDescription("First number") a: Float,
        @LLMDescription("Second number") b: Float
    ): String = (a * b).toString()
}
```

**Class-based `SimpleTool`** (multiplatform, full control — from
`examples/simple-examples/.../tone/ToneTools.kt`):

```kotlin
import ai.koog.agents.core.tools.SimpleTool
import ai.koog.serialization.typeToken
import kotlinx.serialization.Serializable

object PositiveToneTool : SimpleTool<PositiveToneTool.Args>(
    argsType = typeToken<Args>(),
    name = "positive_tone_analyzer",
    description = "Analyzes if the given text has a positive tone."
) {
    @Serializable
    data class Args(
        @property:LLMDescription("The text to analyze for tone.")
        val text: String
    )

    override suspend fun execute(args: Args): String {
        // ... call an API, run code, etc.
        return "The text has a positive tone."
    }
}
```

Register tools in a `ToolRegistry` and hand it to the agent:

```kotlin
val toolRegistry = ToolRegistry {
    tools(CalculatorTools())        // ToolSet -> expands annotated methods into tools
    tool(PositiveToneTool)          // single tool
    // registries merge with `+`: ToolRegistry { ... } + ToolRegistry { ... }
}

val calculatorAgent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(apiKey),
    llmModel = OpenAIModels.Chat.GPT4o,
    strategy = singleRunStrategy(parallelTools = true),
    toolRegistry = toolRegistry,
    systemPrompt = "You are a helpful assistant.",
)

// agent.run("Multiply 3 by 4, then add 10.")
```

**How tools reach the LLM** — the full chain:

```
ToolRegistry (agent)  →  context.llm.tools (descriptors on the LLM context)
                      →  per-subgraph ToolSelectionStrategy filter (Level 3)
                      →  llm.writeSession { requestLLM() } embeds descriptors in the prompt
```

LLM nodes never reference tools directly — they just call `requestLLM()`, and the currently
scoped descriptor list is embedded in the request.

### Conditional edges on richer payloads

The full edge-condition toolbox (`dsl/extension/AIAgentEdges.kt`):

```kotlin
onCondition { ... }                 // arbitrary predicate; forwarded value unchanged
onIsInstance<T>()                   // pass only outputs of runtime type T
onMessageParts(T::class)            // extract parts of a type → List<T>
onTextMessage { text -> ... }       // → String
onToolCalls { call -> ... }         // → ToolCalls (filtered)
onToolCall(MyTool)                  // → exactly one MessagePart.Tool.Call for that tool
onSuccessful<TResult> { ... }       // for Result<...> outputs
onFailure { error -> ... }          // for Result<...> outputs
asUserMessage { ... }               // transform output into a Message.User
asToolResultMessage { filter }      // transform tool results into a Message.User
transformed { ... }                 // unconditional transformation of the forwarded value
```

Example combining a custom condition with a transformation (from the calculator example,
`examples/simple-examples/.../calculator/CalculatorTools.kt`) — compress history only when it
grows too large (the compression node is explained in Level 6):

```kotlin
edge(
    (nodeExecuteToolMultiple forwardTo nodeCompressHistory)
        onCondition { llm.readSession { prompt.latestTokenUsage > MAX_TOKENS_THRESHOLD } }
)
edge(
    (nodeExecuteToolMultiple forwardTo nodeSendToolResultMultiple)
        onCondition { llm.readSession { prompt.latestTokenUsage <= MAX_TOKENS_THRESHOLD } }
)
```

Self-loops with `transformed` are also useful — this one from `RoutingViaGraph.kt` nudges a
chatty model back onto tools:

```kotlin
edge(
    callLLM forwardTo callLLM onTextMessage { true }
        transformed { "Please call `${AskUser.name}` tool instead of chatting" }
)
```

---

## Level 3 — Controlling which tools the LLM sees

The agent-level `ToolRegistry` is the *universe* of tools. What a given subgraph actually
exposes is decided by its `ToolSelectionStrategy`, resolved **once per subgraph execution**
(`AIAgentSubgraphBase.execute → selectTools`):

| Strategy | Effective toolset |
|---|---|
| `ToolSelectionStrategy.ALL` (default) | Everything in `context.llm.tools` |
| `ToolSelectionStrategy.NONE` | Nothing — pure reasoning |
| `ToolSelectionStrategy.Tools(descriptors)` | Exactly this list |
| `ToolSelectionStrategy.AutoSelectForTask(...)` | An LLM structured-output call picks the relevant subset for a described subtask |

Set it at strategy or subgraph scope:

```kotlin
// Strategy-wide:
val s = strategy<String, String>("my-strategy", toolSelectionStrategy = ToolSelectionStrategy.NONE) { ... }

// Per-subgraph, with the convenience `tools =` overload (sets Tools(...)):
val classify by subgraph<String, Classification>(tools = listOf(AskUser)) {
    ...
}
```

How `selectTools` maps the strategy to an effective list (verbatim, `AIAgentSubgraph.kt`):

```kotlin
private suspend fun selectTools(context: AIAgentContext) = when (toolSelectionStrategy) {
    is ToolSelectionStrategy.ALL -> context.llm.tools
    is ToolSelectionStrategy.NONE -> emptyList()
    is ToolSelectionStrategy.Tools -> toolSelectionStrategy.tools
    is ToolSelectionStrategy.AutoSelectForTask -> context.llm.writeSession {
        // ... asks the LLM, structured, which of `tools` are relevant to the subtask,
        // then: tools.filter { it.name in selectedTools.data.tools.toSet() }
    }
}
```

The subgraph KDoc notes the override protocol: the effective tools (and optionally `model`,
`prompt.params`, `responseProcessor`) are swapped in **for the duration of the subgraph** and
restored afterwards, preserving message history.

**Per-request (per-node) dynamic filtering** happens inside the write session
(`AIAgentLLMWriteSessionCommon.kt` — `tools`, `model`, `prompt` are `ActiveProperty`s):

```kotlin
val ask by node<String, Message.Assistant> { input ->
    llm.writeSession {
        appendPrompt { user(input) }
        tools = tools.filter { it.name.startsWith("finance_") }  // narrow this one call
        setToolChoiceRequired()                                    // or force tool usage
        requestLLM()
    }
}
```

Tool-choice controls available on the session: `setToolChoice`, `setToolChoiceAuto`,
`setToolChoiceRequired`, `setToolChoiceNone`, `setToolChoiceNamed(toolName)`, `unsetToolChoice`.

There are also purpose-built predefined nodes: `nodeLLMRequestWithoutTools()` (hide tools),
`nodeLLMRequestOnlyCallingTools()` (no plain-text replies), and
`nodeLLMRequestForceOneTool(descriptor)`.

---

## Level 4 — Streaming

### How streaming fits the graph

Streaming in current koog is built on `kotlinx.coroutines.flow.Flow<StreamFrame>`. The
`StreamFrame` sealed hierarchy (`prompt/prompt-model/.../streaming/StreamFrame.kt`):

```kotlin
public sealed interface StreamFrame {
    public data class TextDelta(...) : ...          // incremental answer text
    public data class TextComplete(...) : ...
    public data class ReasoningDelta(...) : ...     // reasoning/thinking tokens
    public data class ReasoningComplete(...) : ...  // includes `encrypted: String?`
    public data class ToolCallDelta(...) : ...      // incremental tool-arg JSON
    public data class ToolCallComplete(...) : ...
    public data class End(...) : ...
}
```

Streaming graph nodes exist for both halves of the tool loop:

| Node | Types |
|---|---|
| `nodeLLMRequestStreaming(structureDefinition = null)` | `String → Flow<StreamFrame>` |
| `nodeLLMSendToolResultsStreaming(structureDefinition = null)` | `ReceivedToolResults → Flow<StreamFrame>` |

While the stream flows, koog fires `onLLMStreamingFrameReceived` / `onLLMStreamingFailed` /
`onLLMStreamingCompleted` events frame by frame — that's your primary consumption channel
inside an agent (see below).

The edge conditions (`onToolCalls`/`onTextMessage`) need a `Message.Assistant`, not a `Flow`,
so the standard idiom is to **collapse the stream back into a message** with `transform` and
the helper `Iterable<StreamFrame>.toMessageResponse()`:

```kotlin
val nodeCallLLM by nodeLLMRequestStreaming().transform { frames ->
    frames.toList().toMessageResponse()   // Flow<StreamFrame> → Message.Assistant
}
```

### The canonical streaming-with-tools graph

Verbatim from `examples/simple-examples/.../streaming/StreamingAgentWithTools.kt` — a streaming
version of the Level 2 tool loop:

```kotlin
fun streamingWithToolsStrategy() = strategy("streaming_loop") {
    // Streaming node: appends the user message to the prompt, issues a streaming LLM call (so the
    // onLLMStreamingFrameReceived / onLLMStreamingFailed / onLLMStreamingCompleted event handlers
    // fire frame-by-frame), then collapses the stream into a Message.Assistant for downstream
    // tool-call / text-part dispatch.
    val nodeCallLLM by nodeLLMRequestStreaming().transform {
        it.toList().toMessageResponse()
    }

    val nodeSendToolResults by nodeLLMSendToolResultsStreaming().transform {
        it.toList().toMessageResponse()
    }

    val executeTools by nodeExecuteTools(parallel = true)

    edge(nodeStart forwardTo nodeCallLLM)
    edge(nodeCallLLM forwardTo executeTools onToolCalls { true })
    edge(executeTools forwardTo nodeSendToolResults)
    edge(nodeSendToolResults forwardTo executeTools onToolCalls { true })
    edge(nodeSendToolResults forwardTo nodeFinish onTextMessage { true })
    edge(nodeCallLLM forwardTo nodeFinish onTextMessage { true })
}
```

Note how structurally identical this is to `singleRunStrategy` — only the two LLM nodes
changed. Same loop, same edges; streaming is orthogonal to graph shape.

### Consuming frames with event handlers

From the same example — the `handleEvents` feature observes streaming regardless of graph shape
(a graph-agnostic feature; see Level 6):

```kotlin
handleEvents {
    onToolCallStarting { context ->
        println("\n🔧 Using ${context.toolName} with ${context.toolArgs}... ")
    }
    onLLMStreamingFrameReceived { context ->
        when (val frame = context.streamFrame) {
            is StreamFrame.ReasoningComplete -> println("Reasoning complete:id=${frame.id}\ntext=${frame.content}\nsummary=${frame.summary}")
            is StreamFrame.TextComplete -> println("Text complete")
            is StreamFrame.ToolCallComplete -> println("Tool call complete")
            is StreamFrame.ReasoningDelta -> println("Reasoning delta:id=${frame.id}\ntext=${frame.text}\nsummary=${frame.summary}")
            is StreamFrame.TextDelta -> println("Text delta:\n${frame.text}")
            is StreamFrame.ToolCallDelta -> println("Tool call delta:\n${frame.content}")
            is StreamFrame.End -> println("End")
        }
    }
    onLLMStreamingFailed {
        println("❌ Error: ${it.error}")
    }
    onLLMStreamingCompleted {
        println("")
    }
}
```

Wired into the agent via the builder API (also from that file):

```kotlin
AIAgent.builder()
    .graphStrategy { streamingWithToolsStrategy() }
    .promptExecutor(executor)
    .prompt(prompt("agent") { system("You're responsible for running a Switch...") })
    .llmModel(OpenAIModels.Chat.GPT5_1)
    .toolRegistry(toolRegistry)
    .install(installFeatures)   // <- where the handleEvents { } block above goes in
    .build()
```

### Alternative: keep the Flow as a node output

If a node needs the raw stream (e.g., to forward it to a client), don't collapse it — the
write-session API is available inside custom nodes:

```kotlin
public suspend fun requestLLMStreaming(): Flow<StreamFrame>
public suspend fun requestLLMStreaming(definition: StructureDefinition? = null): Flow<StreamFrame>
public suspend fun <T> requestStreaming(..., transformStreamData: suspend (Flow<StreamFrame>) -> Flow<T>): Flow<T>
```

A `Flow<StreamFrame>`-typed node output flows across edges like any other type — e.g.
`node("forward") { stream: Flow<StreamFrame> -> ... }`.

### Streaming to a transport

For servers, collect the frames and re-emit them —
`examples/simple-examples/.../streaming/StreamingKtorServer.kt` collects a `Flow<StreamFrame>`
and forwards frames into a Ktor **SSE** response. For incremental markdown rendering over a
stream see `examples/.../structuredoutput/markdown/MarkdownStreamingWithToolsExample.kt` and
`docs/docs/streaming-api.md` (which also covers `StreamingMarkdownParser`).

---

## Level 5 — Subgraphs: composing graphs from graphs

`subgraph<I, O>("name") { ... }` is a node in the parent graph but a full graph in itself, with
its own `nodeStart`/`nodeFinish`. This is how you build large agents without one giant edge
list — and each subgraph independently scopes its tools, model, and history (Levels 3 and
`freshHistory` below).

### Typed routing between subgraphs

A trimmed, real-world example — the banking assistant
(`examples/simple-examples/.../banking/routing/RoutingViaGraph.kt`):

```kotlin
val strategy = strategy<String, String>("banking assistant") {
    // Subgraph #1: classify the user request. Internally a full tool loop;
    // note the per-subgraph `tools =` scoping and structured output.
    val classifyRequest by subgraph<String, ClassifiedBankRequest>(tools = listOf(AskUser)) {
        val requestClassification by nodeLLMRequestStructured<ClassifiedBankRequest>(
            examples = listOf(
                ClassifiedBankRequest(RequestType.Transfer, "Send 25 euros to Daniel for dinner..."),
            ),
            fixingParser = StructureFixingParser(model = OpenAIModels.Chat.GPT4oMini, retries = 2)
        )
        val callLLM by nodeLLMRequest()
        val callAskUserTool by nodeExecuteTools()

        edge(nodeStart forwardTo requestClassification)
        edge(
            requestClassification forwardTo nodeFinish
                onCondition { it.isSuccess }
                transformed { it.getOrThrow().data }        // Result<StructuredResponse<T>> → T
        )
        edge(
            requestClassification forwardTo callLLM
                onCondition { it.isFailure }
                transformed { "Failed to understand the user's intent" }
        )
        edge(callLLM forwardTo callAskUserTool onToolCalls { true })
        edge(
            callLLM forwardTo callLLM onTextMessage { true }
                transformed { "Please call `${AskUser.name}` tool instead of chatting" }
        )
        edge(callAskUserTool forwardTo requestClassification
            transformed { it.toolResults.first().output })
    }

    // Subgraphs #2 and #3: the actual tasks, each with its own tool universe and model.
    val transferMoney by subgraphWithTask<ClassifiedBankRequest, String>(
        tools = MoneyTransferTools().asTools() + AskUser,
        llmModel = OpenAIModels.Chat.GPT4o
    ) { request ->
        """
            $bankingAssistantSystemPrompt
            Specifically, you need to help with the following request:
            ${request.userRequest}
        """.trimIndent()
    }

    val transactionAnalysis by subgraphWithTask<ClassifiedBankRequest, String>(
        tools = TransactionAnalysisTools().asTools() + AskUser,
    ) { request -> /* same shape */ "..." }

    // Parent-level edges: typed routing on the classifier's output.
    edge(nodeStart forwardTo classifyRequest)
    edge(classifyRequest forwardTo transferMoney
        onCondition { it.requestType == RequestType.Transfer })
    edge(classifyRequest forwardTo transactionAnalysis
        onCondition { it.requestType == RequestType.Analytics })
    edge(transferMoney forwardTo nodeFinish)
    edge(transactionAnalysis forwardTo nodeFinish)
}
```

Teaching points:

- Subgraphs are **typed nodes** — parent edges into/out of them use `transformed` to adapt
  types (`it.getOrThrow().data`, string literals, tool-result unwrapping).
- Each task subgraph carries its **own tool list and model**; the classifier only sees
  `AskUser`, the transfer agent only sees money tools. That's Level 3's scoping at work.
- `subgraphWithTask<Input, Output>` (package `ai.koog.agents.ext.agent`) is a macro: you give it
  a task-description lambda `Input → String`, and it wires a standard tool loop for you,
  injecting a `FinishTool<Output>` named `finalize_task_result` that the LLM calls to return
  typed output. It's built from exactly the primitives you learned in Level 2 — a good study
  file. `subgraphWithVerification(...)` in the same file adds a verification pass.

### `freshHistory`

Every `subgraph(...)` / `subgraphWithTask(...)` takes `freshHistory: Boolean = false`. From the
constructor KDoc:

> *"When true, the subgraph starts with only the parent's system messages; user/assistant
> conversation turns are not inherited. The subgraph's history is discarded upon completion."*

Use it for isolated workers (e.g., the classifier above doesn't need the full chat history).
Implementation: `messages.filterIsInstance<Message.System>()` when `true`.

### Parallel fan-out with `parallel { }`

Remember: edges never fan out. For real concurrency use the `parallel` primitive
(`AIAgentSubgraphBuilder.kt`):

```kotlin
public fun <Input, Output> parallel(
    vararg nodes: AIAgentNodeBase<Input, Output>,
    dispatcher: CoroutineDispatcher = Dispatchers.Default,
    name: String? = null,
    merge: suspend AIAgentParallelNodesMergeContext<Input, Output>.() -> ParallelNodeExecutionResult<Output>,
): AIAgentNodeDelegate<Input, Output>
```

Each branch runs in a **forked context**; the `merge` lambda receives every
`ParallelResult(nodeName, nodeInput, ParallelNodeExecutionResult(output, nodeContext))` and
returns the one result whose context is adopted (`this.replace(result.context)`). Example: run
three analyser subgraphs concurrently and pick the best answer:

```kotlin
val analyzers by parallel(subA, subB, subC) {
    results.maxByOrNull { it.output.confidence }
        ?.let { ParallelNodeExecutionResult(it.output, it.context) }!!
}
edge(nodeStart forwardTo analyzers)
```

⚠️ Checkpoints/persistence are **not supported inside parallel branches** (throws
`IllegalStateException("Checkpoints are not supported in parallel execution...")`).
If you only want tools to run concurrently, prefer `nodeExecuteTools(parallel = true)`
instead. Docs: `docs/docs/parallel-node-execution.md`.

---

## Level 6 — Combining graphs with features

Features are installed on the agent (`install { ... }` / `.install(...)`), and because they hook
the agent **pipeline**, they work regardless of graph shape. What graph strategies get *specially*
treated by:

### Tracing (graph-aware)

The tracing feature casts the running strategy (`Tracing.kt:179`):

```kotlin
val strategy = eventContext.strategy as AIAgentGraphStrategy
// ... and serializes the topology:
graph = strategy.startNodeToGraph()
```

So traces include the actual node/edge topology, and subgraph lifecycle events
(`SubgraphExecutionStartingEvent`, with `subgraphName`) are captured at subgraph boundaries.
No graph-side code needed — just install tracing (`docs/docs/features/tracing.md`).

### Persistence / resumability

`agents-features-snapshot`'s `Persistence.kt` snapshots at **node boundaries**. The graph engine
cooperates via `ExecutionPointNode`/`ExecutionPoint` in `AIAgentSubgraph.kt`
(`enforceExecutionPoint`, `getExecutionPoint`, `resetExecutionPoint`): a resumed execution
re-enters the subgraph at the forced node. Corollaries from the node KDoc: a node's `execute`
may return `null` "when the execution was interrupted and is expected to be resumed later".
This is precisely why graphs (vs. purely functional strategies) support durable, resumable
agents — with the `parallel { }` exception from Level 5.

### History compression as a node

`nodeLLMCompressHistory<T>()` is a **pass-through** node (`T → T`) that calls
`replaceHistoryWithTLDR(strategy, preserveMemory)` on the write session. Slotted into the tool
loop conditionally (verbatim, from `examples/.../tone/ToneStrategy.kt`):

```kotlin
val nodeCompressHistory by nodeLLMCompressHistory<ReceivedToolResults>()

edge(
    (nodeExecuteTool forwardTo nodeCompressHistory)
        onCondition { _ -> llm.readSession { prompt.messages.size > 100 } }
)
edge(nodeCompressHistory forwardTo nodeSendToolResult)
edge(
    (nodeExecuteTool forwardTo nodeSendToolResult)
        onCondition { _ -> llm.readSession { prompt.messages.size <= 100 } }
)
```

Defaults: `strategy = HistoryCompressionStrategy.WholeHistory`, `preserveMemory = true` — so
long-term memory features survive compression. Docs: `docs/docs/history-compression.md`.

### Structured output nodes

- `nodeLLMRequestStructured<T>(examples, fixingParser)` → `Result<StructuredResponse<T>>`;
  dispatch with `onCondition { it.isSuccess }` + `transformed { it.getOrThrow().data }`
  (see the classifier in Level 5), and `StructureFixingParser` to auto-repair malformed JSON.
- `nodeSetStructuredOutput(config)` — pass-through node that attaches a schema to the prompt so
  *subsequent* LLM calls are structured.
- `subgraphWithTask<I, O>` — subgraph-level typed return via `finalize_task_result`.

### Event handlers

`handleEvents { }` (Level 4) also covers non-streaming events: `onToolCallStarting`, node and
subgraph lifecycle events, prompt events, etc. Subgraph lifecycle event models live in
`agents-core/.../core/feature/model/events/`. Docs: `docs/docs/features/agent-event-handlers.md`.

### Memory

Chat memory / long-term memory features (`agents-features-chat-memory-sql`,
`agents-features-memory`, `agents-features-longterm-memory`) operate at the session/prompt
level and are **graph-agnostic** — nothing graph-specific to wire up; they observe the same
prompt your nodes write to via `llm.writeSession`. Docs: `docs/docs/features/chat-memory/`.

---

## Appendix — Gotchas & API drift

1. **Edge order matters.** First match wins; a missed ordering means a silent dead branch or
   an unconditional edge swallowing your conditional ones. Put `onToolCalls` before
   `onTextMessage` when both could match.
2. **No implicit fan-out.** One successor per node execution; use `parallel { }` explicitly.
3. **Finish node must be reachable** from start at `build()` time, or the strategy throws
   `IllegalStateException`.
4. **Node outputs ≠ conversation.** Nodes pass small typed payloads; the prompt/history lives
   in the shared `llm` context. Don't try to carry the whole conversation in edge payloads.
5. **`Tool`/`ToolBase` are abstract classes** with `suspend fun execute(args)` — not interfaces
   with an `onCall` method.
6. **Stale API names you may find in older blog posts (and in this repo's older
   `the `koog-agent-development` skill's `references/streaming.md``) do NOT exist in current koog:** `streamTokens`,
   `StreamedContent`, `PersistentAIStreamAgent`, `onAlways`, `onConditional`, `withTools`,
   `asMarkedUser`, `asAssistant`, `startNode()`. Current equivalents: streaming nodes +
   `StreamFrame` events, `onCondition`/`onToolCalls`/`onTextMessage`, `ToolSelectionStrategy` /
   per-subgraph `tools =`, `nodeStart`/`nodeFinish`.
7. **`onToolNotCalled` is documented but not implemented** — it appears in the edge-condition
   table in `docs/docs/custom-strategy-graphs.md` but does not exist in source. Express it as
   `onCondition { ... }` yourself.
8. **Checkpoints don't work inside `parallel { }` branches** — design resumable workflows to
   fork at the *edge* level or accept non-durable parallel segments.
9. **Parallel tool calls** are just `nodeExecuteTools(parallel = true)` — you don't need the
   `parallel { }` node primitive for that.

## Where to go next (in-repo)

- Evidence/reference: `the `koog-agent-development` skill's `references/graph-strategy-reference.md``
- Docs: `docs/docs/agents/graph-based-agents.md`, `docs/docs/custom-strategy-graphs.md`,
  `docs/docs/custom-subgraphs.md`, `docs/docs/nodes-and-components.md`,
  `docs/docs/data-transfer-between-nodes.md`, `docs/docs/streaming-api.md`,
  `docs/docs/parallel-node-execution.md`, `docs/docs/structured-output.md`
- Examples: `examples/simple-examples/.../streaming/StreamingAgentWithTools.kt`,
  `examples/simple-examples/.../banking/routing/RoutingViaGraph.kt`,
  `examples/simple-examples/.../calculator/CalculatorTools.kt`,
  `examples/trip-planning-example/src/main/kotlin/ai/koog/examples/tripplanning/Agent.kt`
- Related reference docs: `references/strategies.md`, `references/strategies.md`,
  `references/tools.md`, `references/subagents.md`
