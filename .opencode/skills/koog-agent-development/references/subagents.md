> Part of the `koog-agent-development` skill. Source-verified against koog 1.3.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Sub-Agents, Subgraphs, and Agents-as-Tools in Koog

This guide covers how to build a streaming agent that delegates work to sub-agents and internal flows, using Koog's three main patterns for modular agent design:

1. **Subgraphs** — Inline workflow segments within a graph-based strategy
2. **Agents as Tools** — Full `AIAgent` instances wrapped as callable tools via `AIAgentService.createAgentTool()`
3. **`subgraphWithTask`** — A built-in subgraph pattern for single-task execution with structured output

We'll use a **workout app** as the running example, demonstrating how a main agent recognizes user intent and routes to the appropriate flow (e.g., "start workout" or "create workout").

---

## 1. The Workout App Scenario

Imagine a workout assistant agent with these capabilities:

- **Create Workout**: The user describes a workout goal (e.g., "30-minute upper body"), and the agent designs a structured workout plan with exercises, sets, and reps.
- **Start Workout**: The user says "start my workout", and the agent enters a guided session that moves through exercises one at a time, tracking progress, and providing encouragement.
- **General Chat**: The user asks questions about fitness, nutrition, etc.

The main agent needs to:
1. Recognize which flow the user wants
2. Route to the correct sub-flow
3. Stream responses back to the UI in real-time
4. Return control when the sub-flow completes

---

## 2. Streaming Foundation

All three patterns work with Koog's streaming setup. The canonical streaming strategy uses three nodes in a loop:

```kotlin
fun streamingWithToolsStrategy() = strategy<String, String>("streaming_loop") {
    val callLLM by nodeLLMRequestStreaming().transform {
        it.toList().toMessageResponse()
    }
    val sendToolResults by nodeLLMSendToolResultsStreaming().transform {
        it.toList().toMessageResponse()
    }
    val executeTools by nodeExecuteTools(parallel = true)

    edge(nodeStart forwardTo callLLM)
    edge(callLLM forwardTo executeTools onToolCalls { true })
    edge(executeTools forwardTo sendToolResults)
    edge(sendToolResults forwardTo executeTools onToolCalls { true })
    edge(sendToolResults forwardTo nodeFinish onTextMessage { true })
    edge(callLLM forwardTo nodeFinish onTextMessage { true })
}
```

For production apps, combine this with the event handler feature for real-time UI updates. The recommended pattern is the **hybrid approach**: use `handleEvents { onLLMStreamingFrameReceived { ... } }` for live streaming and `agent.run()`'s return value for the final complete message. See [agent-streaming.md](./agent-streaming.md) section 12 for full details.

---

## 3. Pattern A: Subgraphs for Inline Workflows

Subgraphs are the most natural way to break a complex strategy into modular, reusable segments. Each subgraph is a self-contained mini-graph with its own `nodeStart`, `nodeFinish`, nodes, and edges.

### How Subgraphs Work

```kotlin
val strategy = strategy<String, String>("workout-agent") {
    val createWorkout by subgraph<String, WorkoutPlan>("create_workout") {
        // Nodes and edges for creating a workout
    }

    val startWorkout by subgraph<WorkoutPlan, WorkoutSession>("start_workout") {
        // Nodes and edges for running a workout session
    }

    edge(nodeStart forwardTo createWorkout)
    edge(createWorkout forwardTo startWorkout)
    edge(startWorkout forwardTo nodeFinish)
}
```

### Subgraph Configuration Options

Each subgraph can be configured independently:

```kotlin
val startWorkout by subgraph<WorkoutPlan, WorkoutSession>(
    name = "start_workout",
    tools = listOf(NextExerciseTool(), LogRepTool(), FinishWorkoutTool()),
    llmModel = OpenAIModels.Chat.GPT4o,
    llmParams = LLMParams(temperature = 0.3),
    toolSelectionStrategy = ToolSelectionStrategy.ALL
) {
    // Subgraph nodes and edges
}
```

| Parameter | Purpose |
|-----------|---------|
| `name` | Identifier for the subgraph |
| `tools` | Subset of tools available in this subgraph |
| `toolSelectionStrategy` | Which tools the LLM can select from |
| `llmModel` | Override the model for this subgraph |
| `llmParams` | Override LLM parameters (temperature, etc.) |
| `freshHistory` | Start with a fresh conversation history |

### Complete Workout App: Subgraph-Based Routing

```kotlin
@Serializable
sealed class WorkoutIntent {
    @Serializable data class CreateWorkout(val description: String) : WorkoutIntent()
    @Serializable data class StartWorkout(val workoutId: String) : WorkoutIntent()
    @Serializable data class GeneralChat(val message: String) : WorkoutIntent()
}

val strategy = strategy<String, String>("workout-agent") {

    // Step 1: Classify user intent
    val classifyIntent by subgraph<String, WorkoutIntent>(
        name = "classify_intent",
        tools = emptyList()
    ) {
        val classify by nodeLLMRequestStructured<WorkoutIntent>(
            examples = listOf(
                WorkoutIntent.CreateWorkout("I want a 30-minute upper body workout"),
                WorkoutIntent.StartWorkout("workout-123"),
                WorkoutIntent.GeneralChat("What are good warm-up exercises?")
            ),
            fixingParser = StructureFixingParser(
                model = OpenAIModels.Chat.GPT4oMini,
                retries = 2
            )
        )
        val callLLM by nodeLLMRequest()

        edge(nodeStart forwardTo classify)
        edge(classify forwardTo nodeFinish onCondition { it.isSuccess } transformed { it.getOrThrow().data })
        edge(classify forwardTo callLLM onCondition { it.isFailure } transformed { "Could not understand intent" })
    }

    // Step 2a: Create workout subgraph
    val createWorkout by subgraph<WorkoutIntent.CreateWorkout, String>(
        name = "create_workout",
        tools = emptyList()
    ) {
        val callLLM by nodeLLMRequest()
        edge(nodeStart forwardTo callLLM)
        edge(callLLM forwardTo nodeFinish onTextMessage { true })
    }

    // Step 2b: Start workout subgraph (the guided session)
    val startWorkout by subgraph<WorkoutIntent.StartWorkout, String>(
        name = "start_workout",
        tools = listOf(NextExerciseTool, LogRepTool)
    ) {
        val callLLM by nodeLLMRequest()
        val executeTools by nodeExecuteTools()
        val sendToolResults by nodeLLMSendToolResults()

        edge(nodeStart forwardTo callLLM)
        edge(callLLM forwardTo executeTools onToolCalls { true })
        edge(executeTools forwardTo sendToolResults)
        edge(sendToolResults forwardTo executeTools onToolCalls { true })
        edge(sendToolResults forwardTo nodeFinish onTextMessage { true })
        edge(callLLM forwardTo nodeFinish onTextMessage { true })
    }

    // Step 2c: General chat subgraph
    val generalChat by subgraph<WorkoutIntent.GeneralChat, String>(
        name = "general_chat"
    ) {
        val callLLM by nodeLLMRequest()
        edge(nodeStart forwardTo callLLM)
        edge(callLLM forwardTo nodeFinish onTextMessage { true })
    }

    // Connect everything with conditional routing
    edge(nodeStart forwardTo classifyIntent)
    edge(classifyIntent forwardTo createWorkout onCondition { it is WorkoutIntent.CreateWorkout })
    edge(classifyIntent forwardTo startWorkout onCondition { it is WorkoutIntent.StartWorkout })
    edge(classifyIntent forwardTo generalChat onCondition { it is WorkoutIntent.GeneralChat })
    edge(createWorkout forwardTo nodeFinish)
    edge(startWorkout forwardTo nodeFinish)
    edge(generalChat forwardTo nodeFinish)
}
```

### How the Routing Works

```mermaid
flowchart TD
    A[nodeStart] --> B[classifyIntent subgraph]
    B -->|CreateWorkout| C[createWorkout subgraph]
    B -->|StartWorkout| D[startWorkout subgraph]
    B -->|GeneralChat| E[generalChat subgraph]
    C --> F[nodeFinish]
    D --> F
    E --> F
```

The `classifyIntent` subgraph uses `nodeLLMRequestStructured` to produce a typed `WorkoutIntent` sealed class. The main strategy then uses `onCondition` edges to route to the appropriate subgraph.

---

## 4. Pattern B: Agents as Tools

When you need full agent independence (separate system prompts, separate tool registries, separate LLM configurations), use `AIAgentService` + `createAgentTool()`.

### How Agent Tools Work

An `AIAgentService` wraps an agent configuration. Calling `createAgentTool()` converts it into a `Tool` that the parent agent can invoke:

```kotlin
val startWorkoutService = AIAgentService(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = """
        You are a workout session guide. Guide the user through each exercise, one at a time.
        Use the next_exercise tool to advance, and log_rep to track progress.
        When all exercises are done, tell them the workout is complete.
    """.trimIndent(),
    toolRegistry = ToolRegistry {
        tool(NextExerciseTool)
        tool(LogRepTool)
    }
)

val startWorkoutTool = startWorkoutService.createAgentTool(
    agentName = "start_workout",
    agentDescription = "Starts a guided workout session. Use when the user wants to begin exercising.",
    inputDescription = "The workout to start and any instructions"
)
```

When the parent agent calls `startWorkoutTool`, it:
1. Creates a new agent instance from the service
2. Runs `agent.run(input)` with the provided input
3. Wraps the result in `AgentToolResult<Output>` with `successful`, `errorMessage`, and `result` fields
4. Returns the result to the parent agent

### Complete Workout App: Agent-as-Tool Routing

```kotlin
val createWorkoutService = AIAgentService(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You design workout plans. Create structured workouts based on user goals.",
    toolRegistry = ToolRegistry.EMPTY
)

val startWorkoutService = AIAgentService(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You guide users through workout sessions exercise by exercise.",
    toolRegistry = ToolRegistry {
        tool(NextExerciseTool)
        tool(LogRepTool)
    }
)

val createWorkoutTool = createWorkoutService.createAgentTool(
    agentName = "create_workout",
    agentDescription = "Creates a new workout plan based on the user's goals and preferences.",
    inputDescription = "Workout description, duration, focus areas"
)

val startWorkoutTool = startWorkoutService.createAgentTool(
    agentName = "start_workout",
    agentDescription = "Starts a guided workout session. Use when the user wants to begin exercising.",
    inputDescription = "The workout plan to execute"
)

val mainAgent = AIAgent(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = """
        You are a fitness assistant. When the user wants to create a workout, call create_workout.
        When the user wants to start exercising, call start_workout.
        For general fitness questions, answer directly.
    """.trimIndent(),
    toolRegistry = ToolRegistry {
        tool(createWorkoutTool)
        tool(startWorkoutTool)
    },
    strategy = streamingWithToolsStrategy()
)
```

### Key Differences: Agent Tools vs Subgraphs

| Aspect | Subgraphs | Agent Tools |
|--------|-----------|-------------|
| **LLM Context** | Shares the parent's conversation history | Fresh conversation history per call |
| **System Prompt** | Inherits parent's system prompt | Independent system prompt |
| **Tool Registry** | Configurable subset of parent's tools | Completely independent tool registry |
| **LLM Model** | Can override per subgraph | Fully independent |
| **Streaming** | Frames flow through parent's event handler | Each agent has its own event handler |
| **State** | Shares parent's state storage | Independent state |
| **Overhead** | Low — inline execution | Higher — full agent instantiation per call |
| **Best For** | Pipeline phases, sequential steps | Delegated tasks, specialized agents |

---

## 5. Pattern C: `subgraphWithTask` for Structured Outputs

`subgraphWithTask` is a built-in subgraph pattern that performs a single task and produces a structured result. It's ideal for the classification step in routing, or for any sub-flow that needs to produce a typed output.

### How It Works

```kotlin
val classifyIntent by subgraphWithTask<String, WorkoutIntent>(
    name = "classify_intent",
    tools = emptyList(),
    llmModel = OpenAIModels.Chat.GPT4oMini,
    llmParams = LLMParams(temperature = 0.0),
    freshHistory = true,
    defineTask = { input ->
        """
            Classify the following user message into one of these intents:
            - CreateWorkout(description): User wants to create a new workout
            - StartWorkout(workoutId): User wants to start an existing workout
            - GeneralChat(message): User is asking a general fitness question
            User message: $input
        """.trimIndent()
    }
)
```

The `subgraphWithTask` internally:
1. Sets up a tool loop with a `finalize_task_result` tool
2. Forces the LLM to call tools (via `setToolChoiceRequired()`)
3. The LLM performs its reasoning and tool calls
4. When the LLM calls `finalize_task_result` with the structured output, the subgraph completes
5. Returns the typed `WorkoutIntent` result

### Configuration Options

```kotlin
val classifyIntent by subgraphWithTask<String, WorkoutIntent>(
    name = "classify_intent",
    tools = listOf(AskUser),  // Can include tools for clarification
    llmModel = OpenAIModels.Chat.GPT4oMini,  // Cheaper model for classification
    llmParams = LLMParams(temperature = 0.0),  // Deterministic output
    parallelTools = false,
    assistantResponseRepeatMax = 5,  // Max LLM turns before giving up
    freshHistory = true,  // Fresh history, doesn't carry parent context
    defineTask = { input -> "Classify: $input" }
)
```

The `subgraphWithTask` is essentially a pre-built subgraph that handles the common pattern of "give the LLM a task description, let it do some work, and expect a structured result." It's what the banking example uses for its `transferMoney` and `transactionAnalysis` subgraphs. See `examples/simple-examples/.../banking/routing/RoutingViaGraph.kt` for a real-world example.

---

## 6. Combining All Three Patterns: The Full Workout Agent

Here's the complete implementation combining subgraphs, agent tools, and streaming:

```kotlin
// --- Data Types ---
@Serializable
sealed class WorkoutIntent {
    @Serializable data class CreateWorkout(val description: String) : WorkoutIntent()
    @Serializable data class StartWorkout(val workoutId: String) : WorkoutIntent()
    @Serializable data class GeneralChat(val message: String) : WorkoutIntent()
}

// --- Sub-Agent Services (Agents as Tools) ---
val createWorkoutService = AIAgentService(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You design workout plans. Create structured workouts.",
    toolRegistry = ToolRegistry.EMPTY
)

val startWorkoutService = AIAgentService(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You guide users through workout sessions exercise by exercise.",
    toolRegistry = ToolRegistry {
        tool(NextExerciseTool)
        tool(LogRepTool)
    }
)

// --- Main Strategy ---
val strategy = strategy<String, String>("workout-agent") {

    // Classification subgraph using subgraphWithTask
    val classifyIntent by subgraphWithTask<String, WorkoutIntent>(
        name = "classify_intent",
        tools = emptyList(),
        llmModel = OpenAIModels.Chat.GPT4oMini,
        llmParams = LLMParams(temperature = 0.0),
        freshHistory = true,
        defineTask = { input ->
            """
                Classify the following user message into one of these intents:
                - CreateWorkout(description): User wants to create a new workout
                - StartWorkout(workoutId): User wants to start an existing workout
                - GeneralChat(message): User is asking a general fitness question
                User message: $input
            """.trimIndent()
        }
    )

    // Agent-as-tool: Create workout flow
    val runCreateWorkout by subgraph<WorkoutIntent.CreateWorkout, String>(
        name = "run_create_workout",
        tools = listOf(createWorkoutService.createAgentTool(
            agentName = "create_workout",
            agentDescription = "Creates a workout plan",
            inputDescription = "Workout description"
        ))
    ) {
        val callLLM by nodeLLMRequest()
        val executeTools by nodeExecuteTools()
        val sendToolResults by nodeLLMSendToolResults()

        edge(nodeStart forwardTo callLLM)
        edge(callLLM forwardTo executeTools onToolCalls { true })
        edge(executeTools forwardTo sendToolResults)
        edge(sendToolResults forwardTo executeTools onToolCalls { true })
        edge(sendToolResults forwardTo nodeFinish onTextMessage { true })
        edge(callLLM forwardTo nodeFinish onTextMessage { true })
    }

    // Agent-as-tool: Start workout flow
    val runStartWorkout by subgraph<WorkoutIntent.StartWorkout, String>(
        name = "run_start_workout",
        tools = listOf(startWorkoutService.createAgentTool(
            agentName = "start_workout",
            agentDescription = "Starts a guided workout session",
            inputDescription = "Workout to start"
        ))
    ) {
        val callLLM by nodeLLMRequest()
        val executeTools by nodeExecuteTools()
        val sendToolResults by nodeLLMSendToolResults()

        edge(nodeStart forwardTo callLLM)
        edge(callLLM forwardTo executeTools onToolCalls { true })
        edge(executeTools forwardTo sendToolResults)
        edge(sendToolResults forwardTo executeTools onToolCalls { true })
        edge(sendToolResults forwardTo nodeFinish onTextMessage { true })
        edge(callLLM forwardTo nodeFinish onTextMessage { true })
    }

    // General chat subgraph (inline, no sub-agent)
    val handleGeneralChat by subgraph<WorkoutIntent.GeneralChat, String>(
        name = "handle_general_chat"
    ) {
        val callLLM by nodeLLMRequest()
        edge(nodeStart forwardTo callLLM)
        edge(callLLM forwardTo nodeFinish onTextMessage { true })
    }

    // Routing edges
    edge(nodeStart forwardTo classifyIntent)
    edge(classifyIntent forwardTo runCreateWorkout onCondition { it is WorkoutIntent.CreateWorkout })
    edge(classifyIntent forwardTo runStartWorkout onCondition { it is WorkoutIntent.StartWorkout })
    edge(classifyIntent forwardTo handleGeneralChat onCondition { it is WorkoutIntent.GeneralChat })
    edge(runCreateWorkout forwardTo nodeFinish)
    edge(runStartWorkout forwardTo nodeFinish)
    edge(handleGeneralChat forwardTo nodeFinish)
}

// --- Agent with Streaming Events ---
val agent = AIAgent(
    promptExecutor = executor,
    strategy = strategy,
    systemPrompt = "You are a fitness assistant that helps users create and perform workouts.",
    llmModel = OpenAIModels.Chat.GPT4o,
    toolRegistry = ToolRegistry.EMPTY,
    installFeatures = {
        handleEvents {
            onLLMStreamingFrameReceived { ctx ->
                when (val frame = ctx.streamFrame) {
                    is StreamFrame.TextDelta -> print(frame.text)
                    is StreamFrame.ToolCallComplete -> println("Tool: ${frame.name}")
                    is StreamFrame.End -> println("\nDone")
                    else -> {}
                }
            }
        }
    }
)
```

### Architecture Overview

```mermaid
flowchart TD
    A[User Input] --> B[classifyIntent subgraphWithTask]
    B -->|CreateWorkout| C[runCreateWorkout subgraph]
    B -->|StartWorkout| D[runStartWorkout subgraph]
    B -->|GeneralChat| E[handleGeneralChat subgraph]
    C --> F[createWorkout agent tool]
    D --> G[startWorkout agent tool]
    F --> H[createWorkoutService AIAgent]
    G --> I[startWorkoutService AIAgent]
    H --> J[nodeFinish]
    I --> J
    E --> J
```

---

## 7. Streaming with Sub-Agents

### How Streaming Flows Through the Hierarchy

When the main agent uses streaming nodes (`nodeLLMRequestStreaming`), streaming frames flow through the event handler at every level:

1. **Main agent's LLM calls** — Frames from the main agent's `nodeLLMRequestStreaming` fire `onLLMStreamingFrameReceived` on the main agent's event handler
2. **Sub-agent's LLM calls** — Frames from the sub-agent's internal LLM calls fire on the sub-agent's own event handler
3. **Agent tool calls** — The agent tool waits for the sub-agent to complete, then returns the result

### Propagating Streaming to the Parent

To relay sub-agent streaming frames to the parent's UI, configure the sub-agent's event handler and forward frames:

```kotlin
val startWorkoutService = AIAgentService(
    promptExecutor = executor,
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "Workout session guide",
    toolRegistry = ToolRegistry { tool(NextExerciseTool); tool(LogRepTool) },
    strategy = streamingWithToolsStrategy(),
    installFeatures = {
        handleEvents {
            onLLMStreamingFrameReceived { ctx ->
                // Forward sub-agent frames to the parent's UI
                forwardToParentUI(ctx.streamFrame)
            }
        }
    }
)
```

### Important Considerations

- **Agent tools block**: When the parent calls an agent tool, it waits for the sub-agent to complete. Streaming frames from the sub-agent arrive during this wait.
- **Subgraph nodes stream inline**: When a subgraph uses `nodeLLMRequestStreaming`, frames flow through the parent's event handler naturally.
- **`subgraphWithTask` uses non-streaming by default**: It uses `nodeLLMRequest` internally. For streaming, wrap it in a parent subgraph that uses streaming nodes.

---

## 8. Decision Matrix: Which Pattern to Choose?

| Scenario | Recommended Pattern | Why |
|----------|---------------------|-----|
| Sequential pipeline steps | **Subgraphs** | Low overhead, shared context, clear flow |
| Intent classification | **`subgraphWithTask`** | Built-in structured output, minimal boilerplate |
| Specialized sub-agents with independent prompts | **Agent Tools** | Full independence, separate tool registries |
| "The LLM decides which flow to call" | **Agent Tools** | LLM can choose tools dynamically |
| "The graph decides which flow to call" | **Subgraphs with `onCondition`** | Deterministic routing via edge conditions |
| Single task with structured result | **`subgraphWithTask`** | Pre-built pattern, handles finish-tool loop |
| Need streaming in sub-flows | **Subgraphs** with `nodeLLMRequestStreaming` | Frames propagate to parent's event handler |
| Sub-agents with their own streaming UI | **Agent Tools** with separate event handlers | Each agent manages its own streaming |

---

## 9. Best Practices

### Intent Classification

- Use `subgraphWithTask` or `nodeLLMRequestStructured` for intent classification — both produce typed, structured outputs
- Use a cheaper, faster model (e.g., GPT-4o-mini) for classification to reduce costs
- Set `temperature = 0.0` for deterministic classification
- Use `freshHistory = true` to avoid carrying irrelevant context into the classifier

### Tool Scoping

- Give each subgraph only the tools it needs via the `tools` parameter
- Agent tools get their own independent `ToolRegistry` — don't share tools between agents unless necessary
- Use `ToolSelectionStrategy.Tools(listOf(...))` for fine-grained control

### Streaming

- Use `nodeLLMRequestStreaming` in the main strategy for live UI updates
- For sub-agents, configure their own event handlers and forward frames to the parent
- Consider the trade-off: subgraph streaming is simpler (frames flow naturally), agent tool streaming requires explicit forwarding

### State Management

- Subgraphs share the parent's state storage — use `storage.set()` and `storage.get()` to pass data between subgraphs
- Agent tools have independent state — pass data explicitly through input/output types
- Use `freshHistory = true` when a subgraph should start with a clean conversation

### Error Handling

- `AIAgentTool` catches exceptions and returns them as `AgentToolResult` with `successful = false` — the parent agent can handle failures gracefully
- Subgraphs propagate exceptions to the parent — handle them at the strategy level
- Use `subgraphWithVerification` when you need the LLM to self-correct before returning

---

## 10. Real-World References

- **Banking routing example**: `examples/simple-examples/.../banking/routing/RoutingViaGraph.kt` — Uses `subgraphWithTask` for classification and routing between transfer and analysis flows
- **Banking agents-as-tools**: `examples/simple-examples/.../banking/routing/RoutingViaAgentsAsTools.kt` — Uses `AIAgentService.createAgentTool()` for the same routing problem
- **Streaming with tools**: `examples/simple-examples/.../streaming/StreamingAgentWithTools.kt` — Canonical streaming strategy with event handlers
- **Streaming API docs**: `docs/docs/streaming-api.md`
- **Custom subgraphs docs**: `docs/docs/custom-subgraphs.md`
