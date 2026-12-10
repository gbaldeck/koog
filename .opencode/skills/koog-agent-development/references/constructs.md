> Part of the `koog-agent-development` skill. Source-verified against koog 1.4.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Koog Constructs: Complete Reference

Every building block available when creating AI agents with the Koog framework.

## Quick Reference

| Category | When You Need It |
|----------|-----------------|
| **Agent Types** | Choosing execution model (graph, functional, planner) |
| **Agent Services** | Managing pools of agents, or making one agent callable by another |
| **Strategies** | Defining execution flow (graph, functional, planner, single-run) |
| **Graph Nodes** | Building workflows with LLM calls, tool execution, custom logic |
| **Graph Edges** | Controlling flow between nodes with conditions and transformations |
| **Subgraphs** | Organizing complex graphs into modular, reusable sections |
| **Tools** | Giving agents capabilities (custom, built-in, MCP, annotations) |
| **Features** | Cross-cutting capabilities (memory, tracing, events, A2A) |
| **CLI Agents** | Running agents as CLI tools (Claude/Codex compatible) |
| **Planners** | Autonomous multi-step planning (LLM-based or GOAP) |
| **Testing** | Mock LLMs, mock tools, graph assertions |

---

## 1. Agent Types

### 1.1 AIAgent — The Core Interface

`AIAgent<Input, Output>` is the primary abstraction shared by all agent implementations:

```kotlin
public abstract class AIAgent<Input, Output> {
    val id: String
    val agentConfig: AIAgentConfig
    suspend fun run(agentInput: Input, sessionId: String? = null): Output
    fun createSession(sessionId: String? = null): AIAgentRunSession<Input, Output, *>
}
```

- `run()` — Executes the agent and returns output
- `createSession()` — Creates a session for independent execution with state tracking

### 1.2 GraphAIAgent

Executes workflows defined as state machines using `AIAgentGraphStrategy` and `AIAgentGraphContext`.

```kotlin
val agent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(apiKey),
    llmModel = OpenAIModels.Chat.GPT4o,
    strategy = strategy<String, String>("my-agent") {
        val nodeLLM by nodeLLMRequest()
        edge(nodeStart forwardTo nodeLLM)
        edge(nodeLLM forwardTo nodeFinish onTextMessage { true })
    },
    toolRegistry = toolRegistry
)
```

**Use when:** Full control over execution flow, visualizable workflows, state persistence, complex branching.

### 1.3 FunctionalAIAgent

Executes a Kotlin function as its strategy using `AIAgentFunctionalStrategy` and `AIAgentFunctionalContext`.

```kotlin
val strategy = functionalStrategy<String, String> { input ->
    val response = requestLLM(input)
    response.parts.filterIsInstance<MessagePart.Text>().joinToString("\n") { it.text }
}

val agent = AIAgent(
    promptExecutor = executor,
    llmModel = model,
    strategy = strategy
)
```

**Use when:** Custom logic, multi-step reasoning with sequential LLM calls, fast prototyping.

### 1.4 PlannerAIAgent

Breaks down goals into executable steps using `AIAgentPlannerStrategy` and `AIAgentPlannerContext`.

```kotlin
val planner = SimpleLLMPlanner()
val strategy = AIAgentPlannerStrategy(name = "planner", planner = planner)

val agent = PlannerAIAgent(
    promptExecutor = executor,
    strategy = strategy,
    agentConfig = AIAgentConfig(model = model, maxAgentIterations = 50)
)
```

**Use when:** Task decomposition, unknown optimal sequences, algorithmic planning (GOAP).

---

## 2. Agent Services

### 2.1 AIAgentService

Manages a pool of uniform agents serving the same purpose:

```kotlin
public abstract class AIAgentService<Input, Output, TAgent : AIAgent<Input, Output>> {
    val promptExecutor: PromptExecutor
    val agentConfig: AIAgentConfig
    val toolRegistry: ToolRegistry
    suspend fun createAgent(id: String? = null, ...): TAgent
    suspend fun createAgentAndRun(agentInput: Input, ...): Output
    suspend fun removeAgent(agent: TAgent): Boolean
    suspend fun removeAgentWithId(id: String): Boolean
    suspend fun agentById(id: String): TAgent?
}
```

**Factory methods:**
```kotlin
AIAgentService.fromAgent<*, *, GraphAIAgent<*, *>>(graphAgent)
AIAgentService.fromAgent<*, *>(functionalAgent)
AIAgentService.builder().promptExecutor(e).llmModel(m).systemPrompt(s).graphStrategy(st).build()
```

**Use when:** Manage multiple agent instances, track running agents, create agent pools.

### 2.2 GraphAIAgentService / FunctionalAIAgentService

Concrete implementations for graph and functional agents respectively. Create managed instances with shared configuration.

```kotlin
val service = GraphAIAgentService(executor, config, strategy, toolRegistry) {
    install(ChatMemory) { /* config */ }
}
val agent = service.createAgent(id = "agent-1")
val result = service.createAgentAndRun("Process this data")
```

### 2.3 createAgentTool() — Agents as Tools

Converts an `AIAgentService` into a `Tool` for hierarchical agent architectures:

```kotlin
val tool = agentService.createAgentTool(
    agentName = "analyzeTransactions",
    agentDescription = "Performs financial transaction analysis",
    inputDescription = "Transaction data to analyze",
    inputType = typeToken<String>(),
    parentAgentId = "parentAgent"
)
```

`AIAgentTool<Input, Output>` wraps the service:
- Input in `AgentToolInput<Input>` with single `input` field
- Result is `AgentToolResult<Output>` with `successful`, `errorMessage`, `result`
- Each call gets unique agent ID (`parentAgentId.<call_number>`)
- Exceptions caught and returned as failed results

**Use when:** Multi-agent systems where one agent delegates subtasks to specialized sub-agents.

---

## 3. Strategies

### 3.1 Graph Strategy — strategy()

Builds `AIAgentGraphStrategy<TInput, TOutput>` with `nodeStart` (entry) and `nodeFinish` (exit):

```kotlin
val strategy = strategy<String, String>("my-agent", toolSelectionStrategy = ALL) {
    val nodeLLM by nodeLLMRequest()
    edge(nodeStart forwardTo nodeLLM)
    edge(nodeLLM forwardTo nodeFinish onTextMessage { true })
}
```

### 3.2 Functional Strategy — functionalStrategy()

Creates `AIAgentFunctionalStrategy` from a suspend function:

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

### 3.3 singleRunStrategy()

Pre-built graph: LLM request → tool calls → send results → loop.

```kotlin
val strategy = singleRunStrategy(parallelTools = false)  // Sequential
val strategy = singleRunStrategy(parallelTools = true)    // Parallel
```

**Use when:** Simple agent with tool support, no manual graph needed.

### 3.4 Planner Strategy

```kotlin
val strategy = AIAgentPlannerStrategy(name = "my-planner", planner = SimpleLLMPlanner())
```

---

## 4. Graph Nodes

### 4.1 Custom Nodes — node()

```kotlin
val myNode by node<String, Int>(name = "count") { input -> input.length }
```

`by` delegate defaults node name to property name if not specified.

### 4.2 Pass-Through — nodeDoNothing()

```kotlin
val passthrough by nodeDoNothing<String>()
```

### 4.3 Prompt Manipulation — nodeAppendPrompt()

```kotlin
val addContext by nodeAppendPrompt<String> { system("Additional context") }
```

### 4.4 LLM Request Nodes (String Input)

| Node | Output | Purpose |
|------|--------|---------|
| `nodeLLMRequest()` | `Message.Assistant` | Standard LLM call with tools |
| `nodeLLMRequestOnlyCallingTools()` | `Message.Assistant` | Force tool call (no plain text) |
| `nodeLLMRequestWithoutTools()` | `Message.Assistant` | Pure text, no tools |
| `nodeLLMRequestForceOneTool(tool)` | `Message.Assistant` | Force specific tool |
| `nodeLLMRequestMultipleChoices()` | `LLMChoice` | Multiple completion choices |
| `nodeLLMRequestStreaming()` | `Flow<StreamFrame>` | Raw streaming |
| `nodeLLMRequestStreaming(transform)` | `Flow<T>` | Streaming with transform |
| `nodeLLMRequestStructured<T>()` | `Result<StructuredResponse<T>>` | Structured output (type inference) |
| `nodeLLMRequestStructured(config)` | `Result<StructuredResponse<T>>` | Structured output (explicit config) |

### 4.5 LLM Message Nodes (Message.User Input)

Same variants as 4.4, accepting `Message.User` instead of `String`: `nodeLLMSendMessage()`, `nodeLLMSendMessageOnlyCallingTools()`, `nodeLLMSendMessageWithoutTools()`, `nodeLLMSendMessageForceOneTool(tool)`, `nodeLLMSendMessageMultipleChoices()`, `nodeLLMSendMessageStreaming()`, `nodeLLMSendMessageStructured<T>()`.

### 4.6 Moderation Nodes

| Node | Input | Output | Purpose |
|------|-------|--------|---------|
| `nodeLLMModerateMessage()` | `Message` | `ModeratedMessage` | Moderate a message |
| `nodeLLMModerateText()` | `String` | `ModeratedMessage` | Moderate text |

Optional params: `moderatingModel`, `includeCurrentPrompt`.

### 4.7 History Compression — nodeLLMCompressHistory()

```kotlin
val compress by nodeLLMCompressHistory<String>(   // pass-through node: T -> T
    strategy = HistoryCompressionStrategy.WholeHistory,
    // valid members: NoCompression, WholeHistory, WholeHistoryMultipleSystemMessages,
    // FromLastNMessages(n), FromTimestamp(ts), Chunked(size), FactRetrieval(vararg Concept(...))
    // (there is no "LastN"/"FactsOnly")
    retrievalModel = cheaperModel,   // model used for the TLDR/fact-extraction calls only
    preserveMemory = true
)
```

See `references/history-and-compression.md` for all strategy semantics,
`replaceHistoryWithTLDR` from custom nodes, `singleRunStrategyWithHistoryCompression`,
manual history-edit APIs, and tool-call safety around compaction.

### 4.8 Tool Execution Nodes

| Node | Input | Output | Purpose |
|------|-------|--------|---------|
| `nodeExecuteTools(parallel=false)` | `ToolCalls` | `ReceivedToolResults` | Execute LLM tool calls |
| `nodeExecuteSingleTool()` | `MessagePart.Tool.Call` | `ReceivedToolResult` | Single tool call |
| `nodeExecuteSingleTool(tool)` | `ToolArgs` | `SafeTool.Result<TResult>` | Call specific tool directly |

### 4.9 Tool Result Nodes (→ LLM Follow-up)

| Node | Input | Output | Purpose |
|------|-------|--------|---------|
| `nodeLLMSendToolResults()` | `ReceivedToolResults` | `Message.Assistant` | Standard follow-up |
| `nodeLLMSendToolResultsOnlyCallingTools()` | `ReceivedToolResults` | `Message.Assistant` | Force tool call |
| `nodeLLMSendToolResultsWithoutTools()` | `ReceivedToolResults` | `Message.Assistant` | No tools |
| `nodeLLMSendToolResultsForceOneTool(tool)` | `ReceivedToolResults` | `Message.Assistant` | Force specific tool |
| `nodeLLMSendToolResultsMultipleChoices()` | `ReceivedToolResults` | `LLMChoice` | Multiple choices |
| `nodeLLMSendToolResultsStreaming()` | `ReceivedToolResults` | `Flow<StreamFrame>` | Streaming |

### 4.10 Parallel Execution — parallel()

```kotlin
val parallelNode = parallel(
    nodes = arrayOf(nodeA, nodeB, nodeC),
    dispatcher = Dispatchers.Default,
    name = "parallel-step"
) { merge(nodeA, nodeB) }  // Choose which context to preserve
```

Each node runs in a forked context; `merge` determines which context changes persist.

### 4.11 Structured Output Setup — nodeSetStructuredOutput()

```kotlin
val setup by nodeSetStructuredOutput<String>(config)
```

---

## 5. Graph Edges

Each edge has `forwardOutput`: transforms source output to destination input. Returns `Option`: non-empty = edge matches, empty = try next edge.

### 5.1 Basic Building

```kotlin
edge(nodeA forwardTo nodeB)                              // Direct
edge(nodeA forwardTo nodeB onCondition { it.isNotEmpty() })  // Conditional
edge(nodeA forwardTo nodeB transformed { it.uppercase() })   // Transform
edge(nodeA forwardTo nodeB always)                         // Unconditional
```

### 5.2 Edge Conditions

| Condition | Purpose |
|-----------|---------|
| `onCondition { predicate }` | Custom boolean predicate |
| `onIsInstance<T>(T::class)` | Type guard |
| `onMessageParts(T::class)` | Filter `Message` for `MessagePart` subtypes |
| `onTextMessage { predicate }` | Extract text, apply predicate |
| `onToolCalls { predicate }` | Filter tool calls, apply predicate |
| `onToolCall(tool)` | Match specific tool |
| `onToolCall(tool) { args -> predicate }` | Match tool + args condition |
| `onSuccessful { predicate }` | Filter successful tool results |
| `onFailure { error -> predicate }` | Filter failures |

### 5.3 Edge Transformations

| Transformation | Purpose |
|---------------|---------|
| `transformed { fn }` | Custom transformation |
| `asUserMessage { transform }` | Convert to `Message.User` |
| `asToolResultMessage { filter }` | Convert `ReceivedToolResults` to `Message.User` |

### 5.4 Edge Chaining

```kotlin
edge(nodeLLM forwardTo nodeFinish onTextMessage { true } transformed { "Final: $it" })
edge(nodeLLM forwardTo nodeExecuteTool onToolCalls { it.tool == "calculator" })
```

### 5.5 Sequential Connection — then

```kotlin
nodeA then nodeB then nodeC  // Chains: A→B→C
```

---

## 6. Subgraphs

Modular, reusable graph sections. Subgraphs are themselves nodes connectable with edges.

### 6.1 subgraph() DSL

```kotlin
val research by subgraph<String, String>(
    name = "research",
    toolSelectionStrategy = ToolSelectionStrategy.ALL,
    llmModel = null,           // Override model
    llmParams = null,         // Override params
    freshHistory = false,     // If true: system messages only, history discarded on exit
) {
    val searchNode by nodeLLMRequest()
    edge(nodeStart forwardTo searchNode)
    edge(searchNode forwardTo nodeFinish onTextMessage { true })
}
```

### 6.2 Tool Selection Strategies

| Strategy | Description |
|----------|-------------|
| `ToolSelectionStrategy.ALL` | All registered tools |
| `ToolSelectionStrategy.NONE` | No tools |
| `ToolSelectionStrategy.Tools(list)` | Specific list |
| `ToolSelectionStrategy.AutoSelectForTask(desc)` | LLM auto-selects relevant tools |

### 6.3 Configuration Options

- `llmModel` — Override LLM model for subgraph
- `llmParams` — Override LLM parameters (temperature, max tokens, etc.)
- `responseProcessor` — Override response post-processing
- `freshHistory` — Start with system messages only; discard history on completion

### 6.4 Usage in Strategy

```kotlin
val strategy = strategy<String, String>("complex-agent") {
    val research by subgraph<String, String>("research") { /* ... */ }
    val writing by subgraph<String, String>("writing", freshHistory = true) { /* ... */ }
    edge(nodeStart forwardTo research)
    edge(research forwardTo writing)
    edge(writing forwardTo nodeFinish)
}
```

---

## 7. Tools

### 7.1 Tool Hierarchy

```
ToolBase<TArgs, TResult>         — Full metadata access (ToolCallMetadata)
    ↑
Tool<TArgs, TResult>             — Standard tools with typed execute(args)
    ↑
SimpleTool<TArgs>                — Convenience: fixes TResult to String
```

Plus `AgentContextAwareTool<TArgs, TResult>` for tools needing full agent state.

| Class | Execute Signature | Best For |
|-------|------------------|----------|
| `ToolBase` | `execute(args, metadata: ToolCallMetadata)` | Raw metadata (tracing span IDs, feature-contributed context) |
| `Tool` | `execute(args)` | Standard tools with typed args/results |
| `SimpleTool` | `execute(args): String` | Text-returning tools |
| `AgentContextAwareTool` | `execute(args, context: AIAgentContext)` | Full agent state access (LLM context, run ID, storage) |

### 7.2 Class-Based Tools

```kotlin
object CalculatorTool : Tool<CalculatorTool.Args, Int>(
    argsType = typeToken<Args>(),
    resultType = typeToken<Int>(),
    name = "calculator",
    description = "Adds two digits (0-9)."
) {
    @Serializable
    data class Args(
        @property:LLMDescription("First digit (0-9)") val digit1: Int,
        @property:LLMDescription("Second digit (0-9)") val digit2: Int
    )
    
    override suspend fun execute(args: Args): Int = args.digit1 + args.digit2
}
```

### 7.3 Annotation-Based Tools (JVM Only)

```kotlin
class WeatherToolSet : ToolSet {
    @Tool
    @LLMDescription("Get the current weather for a location")
    fun getWeather(
        @LLMDescription("The city and state/country") location: String
    ): String = "Sunny, 72°F"
}

val registry = ToolRegistry { tools(WeatherToolSet()) }
```

### 7.4 Built-in Tools (agents-ext)

| Tool | Purpose |
|------|---------|
| `SayToUser` | Sends a message to the user |
| `AskUser` | Asks the user for input |
| `ExitTool` | Terminates the session |
| `ReadFileTool` | Reads text files with optional line range |
| `EditFileTool` | Makes targeted text replacements in files |
| `ListDirectoryTool` | Lists directory contents as a tree |
| `WriteFileTool` | Writes text content to files |
| `ExecuteShellCommandTool` | Executes shell commands with optional confirmation |
| `RegexSearchTool` | Searches file contents using regular expressions |

### 7.5 MCP Tool Integration

```kotlin
val mcpRegistry = McpToolRegistryProvider.streamableHttp { url = "http://localhost:3000/mcp" }
val sseRegistry = McpToolRegistryProvider.fromSseUrl(sseUrl = "http://localhost:8080/sse")
val combined = mcpRegistry + ToolRegistry { tool(CalculatorTool) }
```

### 7.6 Tool Registry

```kotlin
val registry = ToolRegistry {
    tool(CalculatorTool)           // Class-based tool
    tools(weatherToolSet)          // ToolSet instance
    tool(::myFunction)             // Function (JVM only)
}

val combined = registry1 + registry2  // Merging, deduplicates by name
val tool = registry.getTool("calculator")        // Throws if not found
val toolOrNull = registry.getToolOrNull("unknown") // Returns null
val typedTool = registry.getTool<CalculatorTool>()  // Type-safe lookup
```

---

## 8. Features

Features extend agent capabilities through the `AIAgentPipeline`. Install via `install()` in agent builders.

### 8.1 ChatMemory

Persists conversation history across agent runs:

```kotlin
val agent = AIAgent.builder()
    .promptExecutor(executor)
    .llmModel(model)
    .systemPrompt("You are a helpful assistant")
    .build() {
        install(ChatMemory) {
            maxMessages = 100
            historyProvider = InMemoryChatHistoryProvider()
            // Or SQLChatHistoryProvider for persistent storage
        }
    }
```

### 8.2 LongTermMemory

Vector-based memory for storing and retrieving documents/facts:

```kotlin
val agent = AIAgent.builder()
    .promptExecutor(executor)
    .llmModel(model)
    .build() {
        install(LongTermMemory) {
            storage = InMemoryRecordStorage()
            embeddingModel = embeddingModel
            ingestionSettings = IngestionSettings(chunkSize = 1000, chunkOverlap = 200)
            retrievalSettings = RetrievalSettings(maxResults = 5, searchStrategy = SearchStrategy.LastUserMessage)
            promptAugmenter = UserPromptAugmenter()  // or SystemPromptAugmenter
        }
    }
```

### 8.3 OpenTelemetry

Distributed tracing and observability:

```kotlin
val agent = AIAgent.builder()
    .promptExecutor(executor)
    .llmModel(model)
    .build() {
        install(OpenTelemetry) {
            setServiceInfo("my-agent-service", "1.0.0")
            addSpanExporter(mySpanExporter)          // or addLangfuseExporter(), see below
            setShutdownOnAgentClose(true)            // flush + shut down the SDK when the agent closes
        }
    }
```

Key configuration methods (on `OpenTelemetryConfig`): `setServiceInfo`, `addSpanExporter`,
`addSpanProcessor { }`, `addSpanAdapter`, `addResourceAttributes`, `setVerbose`, `setSdk`,
`setShutdownOnAgentClose`.

**Langfuse integration.** `addLangfuseExporter()` bundles an OTLP/JSON exporter plus the
Langfuse span adapter; keys default to the `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` env
vars and the URL to `LANGFUSE_HOST` (or `https://cloud.langfuse.com`). As of koog 1.4.0 every
request carries `x-langfuse-ingestion-version: 4`, so traces land on Langfuse's v4
observations-first path; `gen_ai.conversation.id` on `create_agent`/`execute_tool` spans enables
session filtering, and node payloads appear as `langfuse.observation.input` / `...output`.
Use `addLangfuseSpanAdapter()` alone when you only want the span reshaping (tests, non-cloud
exporters).

```kotlin
install(OpenTelemetry) {
    addLangfuseExporter()
    setShutdownOnAgentClose(true)  // since 1.4.0, shutdown flushes the batch processor,
                                   // so final create_agent / invoke_agent spans survive
}
```

With `setShutdownOnAgentClose(true)`, `closeSdks()` flushes the batch span processor before
shutdown (1.4.0 fix), so short-lived processes no longer lose their final spans. The
`invoke_agent` span reports the live conversation and real token usage.
See `api-drift.md` for the full 1.4.0 tracing changes.

### 8.4 EventHandler

Real-time event streaming for monitoring agent execution:

```kotlin
val agent = AIAgent.builder()
    .promptExecutor(executor)
    .llmModel(model)
    .build() {
        install(EventHandler) {
            eventHandler = MyEventHandler()  // Implements EventHandler interface
        }
    }
```

Receives events for node execution, tool calls, LLM requests, subgraph boundaries, and agent lifecycle.

### 8.5 A2A (Agent-to-Agent)

Protocol for inter-agent communication:

**Server feature** — Exposes the agent as an A2A endpoint:
```kotlin
install(A2AServer) { serverConfig = A2AServerConfig(/* ... */) }
```

**Client feature** — Enables the agent to call other A2A agents:
```kotlin
install(A2AClient) { clientConfig = A2AClientConfig(/* ... */) }
```

---

## 9. CLI Agents

CLI agents run as command-line tools compatible with external protocols.

### 9.1 CliAIAgent

Base class for CLI-based agents. Handles stdin/stdout transport, event formatting, and session management.

```kotlin
val agent = CliAIAgent(
    promptExecutor = executor,
    strategy = strategy,
    config = CliConfig(/* ... */)
)
```

### 9.2 ClaudeAgentBuilder

Pre-configured for Claude Code compatibility:

```kotlin
val agent = ClaudeAgentBuilder(
    promptExecutor = executor,
    llmModel = model,
    systemPrompt = "You are a coding assistant",
    toolRegistry = toolRegistry
).build()
```

### 9.3 CodexAgentBuilder

Pre-configured for OpenAI Codex CLI compatibility:

```kotlin
val agent = CodexAgentBuilder(
    promptExecutor = executor,
    llmModel = model,
    systemPrompt = "You are a coding assistant",
    toolRegistry = toolRegistry
).build()
```

### 9.4 CustomCliAgentBuilder

Create custom CLI agents with custom transport and configuration:

```kotlin
val agent = CustomCliAgentBuilder(
    promptExecutor = executor,
    strategy = strategy,
    transport = ProcessCliTransport(),  // or DockerCliTransport
    config = CliConfig(/* ... */)
).build()
```

---

## 10. Planners

### 10.1 SimpleLLMPlanner

Uses the LLM to generate a plan once, then executes steps sequentially:

```kotlin
val planner = SimpleLLMPlanner()
val strategy = AIAgentPlannerStrategy(name = "simple", planner = planner)

val agent = PlannerAIAgent(
    promptExecutor = executor,
    strategy = strategy,
    agentConfig = AIAgentConfig(model = model, maxAgentIterations = 50)
)
```

Extend and override `assessPlan` to add replanning capability.

### 10.2 SimpleLLMWithCriticPlanner

Uses an LLM "critic" to validate the plan at each step and replan if needed:

```kotlin
val planner = SimpleLLMWithCriticPlanner()
val strategy = AIAgentPlannerStrategy(name = "critic", planner = planner)
```

### 10.3 GOAP (Goal-Oriented Action Planning)

Algorithmic planning using A* search. Define actions with preconditions and beliefs, goals with completion conditions:

```kotlin
data class ContentState(
    val topic: String,
    val hasOutline: Boolean = false,
    val outline: String = "",
    val hasDraft: Boolean = false,
    val draft: String = ""
): GoapAgentState<String, String>() {
    override val agentInput = topic
    override fun provideOutput(): String = draft
}

val planner = goap("content-planner", ::ContentState) {
    action(
        name = "Create outline",
        precondition = { state -> !state.hasOutline },
        belief = { state -> state.copy(hasOutline = true) },
        cost = { 1.0 }
    ) { ctx, state ->
        val response = ctx.llm.writeSession {
            appendPrompt { user("Create outline for: ${state.topic}") }
            requestLLM()
        }
        state.copy(
            hasOutline = true,
            outline = response.parts.filterIsInstance<MessagePart.Text>()
                .joinToString("\n") { it.text }
        )
    }
    
    goal("published") { state -> state.hasDraft }
}

val strategy = AIAgentPlannerStrategy(name = "goap", planner = planner)
val agent = PlannerAIAgent(promptExecutor = executor, strategy = strategy)
```

---

## 11. Testing

### 11.1 withTesting()

Enable testing mode on any agent:

```kotlin
val agent = AIAgent.builder()
    .promptExecutor(executor)
    .llmModel(model)
    .build() {
        withTesting()
        // install features, etc.
    }
```

### 11.2 Mock LLM Responses

```kotlin
val mockExecutor = getMockExecutor(toolRegistry) {
    mockLLMAnswer("Hello!") onRequestContains "Hello"
    mockLLMToolCall(CalculatorTool, CalculatorTool.Args(3, 4)) onRequestEquals "Calculate"
    mockLLMAnswer("Default").asDefaultResponse
}
```

### 11.3 Mock Tools

```kotlin
mockTool(PositiveToneTool) alwaysReturns "Positive tone detected"
mockTool(NegativeToneTool) alwaysTells { "Negative" }
mockTool(SearchTool) returns SearchTool.Result("Found") onArgumentsMatching {
    it.query.contains("important")
}
```

### 11.4 Graph Structure Assertions

```kotlin
val agent = AIAgent.builder()
    .promptExecutor(mockExecutor)
    .build() {
        withTesting()
        
        testGraph("test") {
            val firstSubgraph = assertSubgraphByName<String, String>("first")
            val secondSubgraph = assertSubgraphByName<String, String>("second")
            
            assertEdges {
                startNode() alwaysGoesTo firstSubgraph
                firstSubgraph alwaysGoesTo secondSubgraph
            }
            
            verifySubgraph(firstSubgraph) {
                val askLLM = assertNodeByName<String, Message.Response>("callLLM")
                assertNodes {
                    askLLM withInput "Hello" outputs Message.Assistant("Hello!")
                }
            }
        }
    }
```

---

## 12. Decision Guide

### Choosing an Agent Type

| Need | Recommendation |
|------|---------------|
| Simple Q&A, quick start | `AIAgent` with default strategy |
| Custom logic, fast prototyping | `FunctionalAIAgent` with `functionalStrategy()` |
| Complex workflows, visualizable flow | `GraphAIAgent` with `strategy()` |
| Autonomous planning | `PlannerAIAgent` with `SimpleLLMPlanner` or `GOAPPlanner` |
| CLI interface | `CliAIAgent` / `ClaudeAgentBuilder` / `CodexAgentBuilder` |
| Agent pools | `AIAgentService` |

### Choosing Graph Nodes

| Need | Node |
|------|------|
| Standard LLM call | `nodeLLMRequest()` |
| Force tool use | `nodeLLMRequestOnlyCallingTools()` |
| No tools, pure text | `nodeLLMRequestWithoutTools()` |
| Force specific tool | `nodeLLMRequestForceOneTool(tool)` |
| Multiple choices | `nodeLLMRequestMultipleChoices()` |
| Streaming response | `nodeLLMRequestStreaming()` |
| Structured output | `nodeLLMRequestStructured<T>()` |
| Content moderation | `nodeLLMModerateMessage()` / `nodeLLMModerateText()` |
| History compression | `nodeLLMCompressHistory()` |
| Execute tool calls | `nodeExecuteTools()` |
| Call specific tool | `nodeExecuteSingleTool(tool)` |
| Send results to LLM | `nodeLLMSendToolResults()` |
| Custom logic | `node { ... }` |
| Parallel execution | `parallel(nodeA, nodeB, ...)` |
| Prompt manipulation | `nodeAppendPrompt { ... }` |

### Choosing Edge Conditions

| Need | Condition |
|------|-----------|
| Always follow | `forwardTo` (no condition) |
| Custom predicate | `onCondition { ... }` |
| Type check | `onIsInstance(T::class)` |
| Text response | `onTextMessage { ... }` |
| Tool call | `onToolCalls { ... }` |
| Specific tool | `onToolCall(tool)` |
| Tool success | `onSuccessful { ... }` |
| Tool failure | `onFailure { ... }` |
| Transform to user message | `asUserMessage { ... }` |
| Transform to tool result | `asToolResultMessage { ... }` |

### Choosing Tool Selection for Subgraphs

| Need | Strategy |
|------|----------|
| All tools | `ToolSelectionStrategy.ALL` |
| No tools | `ToolSelectionStrategy.NONE` |
| Specific tools | `ToolSelectionStrategy.Tools(list)` |
| LLM decides | `ToolSelectionStrategy.AutoSelectForTask("description")` |
