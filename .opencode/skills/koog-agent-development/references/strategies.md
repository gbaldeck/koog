> Part of the `koog-agent-development` skill. Source-verified against koog 1.3.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Koog Agent Strategies: A Deep Dive

Koog provides four distinct agent strategy types, each suited to different levels of complexity and control. This guide explains what each strategy is, how it works, when to use it, and how to set it up with complete code examples.

## Overview: The Four Strategy Types

| Strategy | Control Level | Visualization | State | Best For |
|----------|--------------|---------------|-------|----------|
| **Basic** | None (predefined) | N/A | Yes | Quick start, simple Q&A |
| **Functional** | Medium (function body) | No | No | Fast prototyping, custom logic |
| **Graph-based** | Full (nodes + edges) | Yes | Yes | Complex workflows, pipelines |
| **Planner** | Dynamic (actions only) | Partial | Yes | Multi-step autonomous tasks |

All strategies share the same `AIAgent` interface and use the same tooling infrastructure (`ToolRegistry`, features, prompt executors). The difference lies in how you define the agent's execution flow.

---

## 1. Basic Agents — The Predefined Strategy

Basic agents use a built-in strategy that handles the most common pattern: send user input to the LLM, loop through tool calls if the LLM requests them, and return the final text response. You define zero logic — just configure the agent.

### How It Works

The predefined strategy follows this flow:

```mermaid
flowchart TD
    A[User Input] --> B[Request LLM]
    B --> C{LLM Response}
    C -->|Text message| D[Return Output]
    C -->|Tool call| E[Execute Tool]
    E --> F[Send Result to LLM]
    F --> C
```

1. User input goes to the LLM
2. If the LLM returns text → agent outputs the response
3. If the LLM requests tool calls → agent executes them, sends results back, and loops

### Setup (Kotlin)

```kotlin
import ai.koog.agents.core.agent.AIAgent
import ai.koog.prompt.executor.clients.openai.OpenAIModels
import ai.koog.prompt.executor.llms.all.simpleOpenAIExecutor
import kotlinx.coroutines.runBlocking

val agent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You are a helpful assistant."
)

fun main() = runBlocking {
    val result = agent.run("Hello! How can you help me?")
    println(result)
}
```

### Adding Tools to Basic Agents

```kotlin
val toolRegistry = ToolRegistry {
    tool(MyTool()::execute)
}

val agent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    llmModel = OpenAIModels.Chat.GPT4o,
    toolRegistry = toolRegistry
)
```

### When to Use

- Simple Q&A agents
- Single-turn or straightforward multi-turn conversations
- When you don't need custom workflow logic
- Quick prototyping before deciding on a more complex strategy

---

## 2. Functional Agents — Custom Logic as a Function

Functional agents let you implement the agent's logic as a regular Kotlin function or Java lambda. You have full control over the execution flow within that function, with access to LLM calls, tool execution, and prompt manipulation.

### How It Works

The `functionalStrategy` DSL gives you an `AIAgentFunctionalContext` that provides methods for interacting with the LLM and tools. You define the sequence of operations directly in code.

```mermaid
flowchart LR
    A[Your Function] --> B[requestLLM]
    A --> C[executeTools]
    A --> D[sendToolResults]
    A --> E[appendPrompt]
```

### Key Context Methods

| Method | Purpose |
|--------|---------|
| `requestLLM(message)` | Sends a message to the LLM and returns the response |
| `executeTools(toolCalls)` | Executes requested tools and returns results |
| `sendToolResults(results)` | Sends tool results back to the LLM |
| `appendPrompt { ... }` | Modifies the prompt without making an LLM request |

### Setup — Minimal Functional Agent

```kotlin
import ai.koog.agents.core.agent.AIAgent
import ai.koog.agents.core.agent.functionalStrategy
import ai.koog.prompt.message.MessagePart
import ai.koog.prompt.executor.llms.all.simpleOllamaAIExecutor
import ai.koog.prompt.executor.ollama.client.OllamaModels
import kotlinx.coroutines.runBlocking

val strategy = functionalStrategy<String, String> { input ->
    val response = requestLLM(input)
    response.parts.filterIsInstance<MessagePart.Text>().joinToString("\n") { it.text }
}

val agent = AIAgent(
    promptExecutor = simpleOllamaAIExecutor(),
    llmModel = OllamaModels.Meta.LLAMA_3_2,
    strategy = strategy
)

fun main() = runBlocking {
    val result = agent.run("What is 12 × 9?")
    println(result)
}
```

### Setup — Sequential LLM Calls

One of the most powerful patterns in functional agents is chaining multiple LLM calls:

```kotlin
val strategy = functionalStrategy<String, String> { input ->
    // First call: produce an initial draft
    val draft = requestLLM("Draft: $input")

    // Second call: improve the draft
    val improved = requestLLM("Improve and clarify.")

    // Third call: format the final result
    requestLLM("Format the result as bold.")
}
```

Each `requestLLM` call appends to the conversation history, so the LLM has context from previous calls.

### Setup — Functional Agent with Tools

```kotlin
val strategy = functionalStrategy<String, String> { input ->
    // Send the user input to the LLM
    var response = requestLLM(input)

    // Loop while the LLM requests tools
    var toolCalls = response.parts.filterIsInstance<MessagePart.Tool.Call>()
    while (toolCalls.isNotEmpty()) {
        val results = executeTools(toolCalls)
        response = sendToolResults(results)
        toolCalls = response.parts.filterIsInstance<MessagePart.Tool.Call>()
    }

    // Extract and return the text content
    response.parts.filterIsInstance<MessagePart.Text>().joinToString("\n") { it.text }
}

val agent = AIAgent(
    promptExecutor = simpleOllamaAIExecutor(),
    llmModel = OllamaModels.Meta.LLAMA_3_2,
    toolRegistry = toolRegistry,
    strategy = strategy
)
```

### When to Use

- Custom logic that doesn't fit the basic agent's predefined flow
- Multi-step reasoning with sequential LLM calls
- Conditional tool execution based on intermediate results
- Fast prototyping when you need more control than basic agents provide
- **Trade-offs**: Not easy to visualize; no state persistence between runs

---

## 3. Graph-Based Agents — Full Control with State Machines

Graph-based agents model the agent's behavior as an explicit state machine. Nodes represent actions (LLM calls, tool execution, custom operations) and edges define the flow between them with conditions and transformations.

### How It Works

A graph strategy is built using the `strategy()` DSL function. Every strategy has:
- **`nodeStart`** — the entry point (receives user input)
- **`nodeFinish`** — the exit point (produces the final output)
- **Nodes** — operations in between (LLM calls, tool execution, custom logic)
- **Edges** — connections with conditions that determine flow

```mermaid
flowchart TD
    A[nodeStart] --> B[nodeLLMRequest]
    B -->|onTextMessage| C[nodeFinish]
    B -->|onToolCalls| D[nodeExecuteTools]
    D --> E[nodeLLMSendToolResults]
    E -->|onTextMessage| C
    E -->|onToolCalls| D
```

### Setup — Building a Strategy Graph

```kotlin
import ai.koog.agents.core.dsl.builder.strategy
import ai.koog.agents.core.dsl.extension.*

val strategy = strategy<String, String>("calculator") {
    // Define nodes
    val nodeSendInput by nodeLLMRequest()
    val nodeExecuteTool by nodeExecuteTools()
    val nodeSendToolResult by nodeLLMSendToolResults()

    // Define edges with conditions
    edge(nodeStart forwardTo nodeSendInput)
    edge(nodeSendInput forwardTo nodeFinish onTextMessage { true })
    edge(nodeSendInput forwardTo nodeExecuteTool onToolCalls { true })
    edge(nodeExecuteTool forwardTo nodeSendToolResult)
    edge(nodeSendToolResult forwardTo nodeFinish onTextMessage { true })
    edge(nodeSendToolResult forwardTo nodeExecuteTool onToolCalls { true })
}

val agent = AIAgent(
    promptExecutor = simpleOllamaAIExecutor(),
    llmModel = OllamaModels.Meta.LLAMA_3_2,
    strategy = strategy,
    toolRegistry = toolRegistry
)
```

### Predefined Nodes

| Node | Purpose |
|------|---------|
| `nodeLLMRequest()` | Sends a message to the LLM |
| `nodeLLMRequestWithTools()` | Sends a message with tool definitions |
| `nodeExecuteTools()` | Executes tool calls from the LLM response |
| `nodeLLMSendToolResults()` | Sends tool results back to the LLM |
| `nodeAppendPrompt()` | Adds messages to the prompt without calling the LLM |
| `node { ... }` | Custom node with your own logic |

### Edge Conditions

| Condition | Description |
|-----------|-------------|
| `onTextMessage { true }` | Follows when LLM returns text |
| `onToolCalls { true }` | Follows when LLM requests tool calls |
| `onCondition { ... }` | Custom boolean condition |
| `onMessageParts(MessagePart.Text::class)` | Matches specific message part types |

### Edges with Transformations

When connecting nodes with different input/output types, use `transformed`:

```kotlin
edge(nodeSendInput forwardTo nodeFinish onTextMessage { true }
    transformed { (it as Message.Assistant).parts.filterIsInstance<MessagePart.Text>()
        .joinToString("\n") { part -> part.text }
    }
)
```

### Subgraphs for Modularity

For complex workflows, organize nodes into subgraphs:

```kotlin
val strategy = strategy<String, String>("complex-agent") {
    val researchPhase by subgraph<String, String>("research") {
        val searchNode by nodeLLMRequest()
        edge(nodeStart forwardTo searchNode)
        edge(searchNode forwardTo nodeFinish onTextMessage { true })
    }

    val writingPhase by subgraph<String, String>("writing") {
        val writeNode by nodeLLMRequest()
        edge(nodeStart forwardTo writeNode)
        edge(writeNode forwardTo nodeFinish onTextMessage { true })
    }

    edge(nodeStart forwardTo researchPhase)
    edge(researchPhase forwardTo writingPhase)
    edge(writingPhase forwardTo nodeFinish)
}
```

### When to Use

- Complex multi-step workflows with branching logic
- When you need to visualize the agent's flow
- When state persistence between runs matters
- Pipeline-style processing with distinct phases
- When you need fine-grained control over execution order
- **Best choice** for production agents that need reliability and debuggability

---

## 4. Planner Agents — Autonomous Multi-Step Planning

Planner agents break down high-level goals into executable steps. Instead of defining all the flow yourself, you define the available actions, and the planner determines the optimal sequence.

### How It Works

The planner operates through an iterative cycle:

```mermaid
flowchart TD
    A[Create or update plan] --> B[Execute one step]
    B --> C{Goal reached?}
    C -->|No| A
    C -->|Yes| D[Done]
```

### 4a. LLM-Based Planners

LLM-based planners use the LLM itself to generate and evaluate plans. Koog provides two built-in planners:

- **`SimpleLLMPlanner`** — Generates a plan once at the start, then follows it. Extend and override `assessPlan` to add replanning.
- **`SimpleLLMWithCriticPlanner`** — Uses an LLM "critic" to check plan validity at each step and replan if needed.

#### Setup

```kotlin
import ai.koog.agents.core.planner.AIAgentPlannerStrategy
import ai.koog.agents.planner.llm.SimpleLLMPlanner
import ai.koog.agents.planner.PlannerAIAgent

val planner = SimpleLLMPlanner()

val strategy = AIAgentPlannerStrategy(
    name = "simple-planner",
    planner = planner
)

val agent = PlannerAIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    strategy = strategy,
    agentConfig = AIAgentConfig(
        prompt = prompt("planner") {
            system("You are a helpful planning assistant.")
        },
        model = OpenAIModels.Chat.GPT4o,
        maxAgentIterations = 50
    )
)

val result = agent.run("Create a plan to organize a team meeting")
```

### 4b. GOAP Agents (Goal-Oriented Action Planning)

GOAP uses A* search to algorithmically find optimal action sequences. You define actions with preconditions and beliefs (predicted outcomes), and goals with completion conditions. The planner discovers the best path.

#### Setup

```kotlin
import ai.koog.agents.planner.goap
import ai.koog.agents.planner.goap.GoapAgentState

// 1. Define state
data class ContentState(
    val topic: String,
    val hasOutline: Boolean = false,
    val outline: String = "",
    val hasDraft: Boolean = false,
    val draft: String = "",
    val isPublished: Boolean = false
): GoapAgentState<String, String>() {
    override val agentInput = topic
    override fun provideOutput(): String = draft
}

// 2. Create the planner
val planner = goap("content-planner", ::ContentState) {
    // Define actions with preconditions and beliefs
    action(
        name = "Create outline",
        precondition = { state -> !state.hasOutline },
        belief = { state -> state.copy(hasOutline = true, outline = "Outline") },
        cost = { 1.0 }
    ) { ctx, state ->
        val response = ctx.llm.writeSession {
            appendPrompt {
                user("Create a detailed outline for: ${state.topic}")
            }
            requestLLM()
        }
        state.copy(
            hasOutline = true,
            outline = response.parts.filterIsInstance<MessagePart.Text>()
                .joinToString("\n") { it.text }
        )
    }

    action(
        name = "Write draft",
        precondition = { state -> state.hasOutline && !state.hasDraft },
        belief = { state -> state.copy(hasDraft = true, draft = "Draft") },
        cost = { 2.0 }
    ) { ctx, state ->
        val response = ctx.llm.writeSession {
            appendPrompt {
                user("Write an article based on this outline:\n${state.outline}")
            }
            requestLLM()
        }
        state.copy(
            hasDraft = true,
            draft = response.parts.filterIsInstance<MessagePart.Text>()
                .joinToString("\n") { it.text }
        )
    }

    // Define the goal
    goal("publish") { state -> state.isPublished }
}

// 3. Wrap in a strategy and create the agent
val strategy = AIAgentPlannerStrategy(
    name = "goap-planner",
    planner = planner
)

val agent = PlannerAIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    strategy = strategy,
    agentConfig = AIAgentConfig(
        model = OpenAIModels.Chat.GPT4o,
        maxAgentIterations = 50
    )
)
```

#### GOAP Concepts

| Concept | Description |
|---------|-------------|
| **State** | Data class representing the world state (e.g., `hasOutline`, `hasDraft`) |
| **Action** | A step with a precondition (when it can run), a belief (what it changes), and execution logic |
| **Goal** | Target conditions the planner tries to satisfy |
| **Cost** | Numeric value the A* algorithm uses to find the optimal path |

### When to Use Planner Agents

- Complex tasks requiring decomposition into steps
- Tasks where the optimal sequence isn't known in advance
- Tasks that need replanning based on intermediate results
- GOAP is especially useful when you want deterministic, algorithmic planning
- **Trade-off**: Less direct control than graph-based agents; more dynamic but harder to predict

---

## Comparison and Decision Guide

### Quick Decision Matrix

| Your Need | Recommended Strategy |
|-----------|---------------------|
| "I just need a chatbot" | **Basic agent** |
| "I need custom logic but want to move fast" | **Functional agent** |
| "I need a reliable, visualizable workflow" | **Graph-based agent** |
| "The agent should plan its own steps" | **Planner agent** |
| "I need state persistence between runs" | **Graph-based** or **Planner** |
| "I need to debug the execution flow" | **Graph-based** (visualizable) |

### Key Differences

| Feature | Basic | Functional | Graph | Planner |
|---------|-------|------------|-------|---------|
| Custom flow | ❌ | ✅ | ✅ | Partial |
| Visualization | ❌ | ❌ | ✅ | Partial |
| State persistence | ✅ | ❌ | ✅ | ✅ |
| Tool support | ✅ | ✅ | ✅ | ✅ |
| Subgraphs | ❌ | ❌ | ✅ | ❌ |
| Parallel execution | ❌ | ❌ | ✅ | ❌ |
| Learning curve | Low | Medium | High | High |

### Combining Strategies

You can mix strategies using subgraphs. For example, a graph-based agent can contain a functional strategy within a custom node, or a planner agent can use graph-based subgraphs for specific phases.

---

## Common Patterns Across All Strategies

### Adding a System Prompt

```kotlin
val agent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You are a helpful assistant.",
    strategy = strategy
)
```

### Adding Tools

```kotlin
val toolRegistry = ToolRegistry {
    tool(WeatherTools()::getForecast)
    tool(MathTools()::add)
    tool(MathTools()::multiply)
}

val agent = AIAgent(
    promptExecutor = ...,
    toolRegistry = toolRegistry,
    strategy = strategy
)
```

### Using Different LLM Providers

```kotlin
// OpenAI
simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY"))

// Anthropic
simpleAnthropicExecutor(System.getenv("ANTHROPIC_API_KEY"))

// Google Gemini
simpleGeminiExecutor(System.getenv("GEMINI_API_KEY"))

// Ollama (local)
simpleOllamaAIExecutor()
```

### Running the Agent

```kotlin
fun main() = runBlocking {
    val result = agent.run("What's the weather in Paris?")
    println(result)
}
```

---

## Next Steps

- Learn about [custom nodes](https://koog.ai/docs/custom-nodes) for graph-based agents
- Explore [features](https://koog.ai/docs/features/index) like chat memory, tracing, and event handling
- Check out the [examples](https://github.com/koog-ai/koog/tree/develop/examples) for complete implementations
- Read about [structured output](https://koog.ai/docs/structured-output) for type-safe responses

---

# Koog: Functional Strategy vs. Graph-Based Strategies — Source-Verified Comparison

> Compiled from the working tree at `/Users/graham/workspace/koog` (October 2026 checkout).
> Every claim is marked **[verified]** (read directly from source/tests in this repo),
> **[docs]** (found in `docs/`), or **[inference]** (my reasoning from the above).

---

## 0. Important: the API in this checkout

This codebase uses the **current** Koog API. Several older/external API names do **not** exist
here — grep finds zero hits for any of them:

| Name you may have seen elsewhere | Status in this repo | What exists instead |
|---|---|---|
| `withAIAgent { }` | **[verified] absent** | `AIAgent(promptExecutor = ..., strategy = functionalStrategy { ... })` or `AIAgentFunctional { }` builder |
| `ClassicStrategy` / `"classic"` strategy | **[verified] absent** | `functionalStrategy { }` / `AIAgentFunctionalStrategy` |
| `toolMemory`, `askUserQuestion`, `LLMOutputHandler` | **[verified] absent** | Context methods on the functional context (see §2); no built-in ask-the-user API in either family |

Both strategy families live in **`agents/agents-core`** (there is no separate strategies module):

- Functional: `AIAgentFunctionalStrategy`, `FunctionalAIAgent`, `FunctionalStrategyContext`
  — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentFunctionalStrategy.kt`,
  `.../agent/FunctionalAIAgent.kt`,
  `.../agent/context/AIAgentFunctionalContextBaseCommon.kt`
- Graph: `AIAgentGraphStrategy`, `AIAgentSubgraph`, `strategy("name") { ... }` DSL
  — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt`,
  `.../dsl/extension/AIAgentNodes.kt`, `.../dsl/builder/AIAgentGraphStrategyBuilder.kt`

Also note **[verified]**: the "basic" agents (`AIAgent { prompt(...) }`, `singleRunStrategy()`) are themselves
**graph strategies** under the hood — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentSimpleStrategies.kt`.

---

## 1. Q1 — Feature parity: is the functional strategy "fully supported"?

**Short answer: No — it is first-class but not total. Most features declare support for both
pipelines; two significant ones (Tracing, Persistence/checkpointing) declare graph-only support.**

### The mechanism **[verified]**

`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/AIAgentFeature.kt`
defines three per-pipeline install contracts (lines 40, 54, 68):

```kotlin
public interface AIAgentGraphFeature<TConfig, TFeatureImpl> : AIAgentFeature<...>      // line 40
public interface AIAgentFunctionalFeature<TConfig, TFeatureImpl> : AIAgentFeature<...> // line 54
public interface AIAgentPlannerFeature<TConfig, TFeatureImpl> : AIAgentFeature<...>    // line 68
```

A feature can be installed on a pipeline **only if it implements the matching interface** —
the compiler enforces parity per feature. Confirmed parity map:

| Feature | Functional | Graph | Evidence (all verified) |
|---|---|---|---|
| Chat memory | ✅ | ✅ | `ChatMemoryCommonFeature` implements both Graph & Functional interfaces |
| Long-term memory / RAG | ✅ | ✅ | `LongTermMemoryCommonFeature` implements both |
| Event handling | ✅ | ✅ | `EventHandlerFeature` implements both; used in a functional agent at `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/funApi/FunAgentWithTools.kt` |
| OpenTelemetry | ✅ | ✅ | `OpenTelemetryCommonFeature` implements both |
| Message tokenizer | ✅ | ✅ | implements both |
| A2A (client & server) | ✅ | ✅ | `agents-features-a2a-*` modules implement functional-compatible interfaces |
| ACP | ✅ | ✅ | implements functional-compatible interface |
| **Tracing (`TraceFeature`)** | ❌ | ✅ | `/Users/graham/workspace/koog/agents/agents-features/agents-features-tracing/.../TraceFeature.kt` implements **only** the Graph variant |
| **Persistence / checkpoints** | ❌ | ✅ (+ planner) | `/Users/graham/workspace/koog/agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/Persistence.kt` lines **111–112**: implements `AIAgentGraphFeature` + `AIAgentPlannerFeature` only |

`agents-features-persistence-jdbc` supplies storage backends **for that graph-only feature** — it does not add functional support.

### Why persistence can't (currently) apply to functional **[verified facts + inference]**

Verified facts:
1. **[docs]** `functional-agents.md` lists "No state persistence" as a downside; `graph-based-agents.md` lists "State persistence" as an advantage.
2. **[verified]** The Persistence feature is implemented for graph/planner pipelines only (above).
3. **[verified]** Checkpoints key on the **last executed node** — `/Users/graham/workspace/koog/docs/docs/features/agent-persistence.md`. A functional strategy has no nodes to checkpoint to; only serializable storage values are persisted.
4. **[verified]** The functional run session (`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentRunSessionImpl.kt`) contains **no** resume/checkpoint logic.

**[inference]** The commonly repeated "closures aren't serializable" explanation is directionally right — a functional strategy's local Kotlin variables (loop counters, partial results, in-flight tool state) live on the coroutine stack and have no serializable representation — but no file in this repo states that reason explicitly. The *observable* truth: if a functional run fails mid-loop, you restart from the beginning (or re-seed chat memory); a graph run with persistence can resume from the last completed node.

---

## 2. Q2 — What can you actually do inside a functional strategy?

Everything an agent-loop needs, via `FunctionalStrategyContext` — the API surface is
`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/context/AIAgentFunctionalContextBaseCommon.kt` (843 lines, all verified):

### LLM interaction
```kotlin
functionalStrategy {
    val a = requestLLM("Hello")                       // LLM + tools may be called by executor
    val b = requestLLMWithoutTools("Hello")           // tools suppressed
    val c = requestLLMOnlyCallingTools("Use tools")   // force tool usage
    val d = requestLLMForceOneTool("Call exactly one tool")
    requestLLMStreaming("...").collect { frame: StreamFrame -> /* tokens */ }   // Flow<StreamFrame>
    val e = requestLLMStructured<MySchema>("...")     // structured output
    val f = requestLLMMultipleChoices("...")          // choice selection
}
```

### Tools — including selection and parallelism **[verified]**
```kotlin
// scope the toolset for the next LLM calls (this is how the built-in subtask() does it):
llm.writeSession { tools = listOf(SearchTool) }        // also: model = ..., defaultParams = ...

val results = executeTools(listOf(call1, call2), parallelTools = true)
sendToolResults()                                      // or sendToolResultsParallel(...)
executeSingleTool(call); getToolCalls(); latestTokenUsage()
```

### Built-in loops and sub-decomposition **[verified]**
- `subtask(description) { ... }` and `subtaskWithVerification(...)` — run an inner
  LLM↔tools loop terminated by a `FinishTool`, with `assistantResponseRepeatMax` anti-loop guard.
- `compressHistory()` (LLM-based history compression) — used in `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/funApi/FunAgentWithTools.kt`.
- `moderateMessage(...)` for safety checks; `appendPrompt(...)` for prompt augmentation.

### Typical full loop **[verified, from functional-agents.md + FunAgentWithTools.kt]**
```kotlin
val agent = FunctionalAIAgent(promptExecutor = executor) {
    tools = ToolRegistry { tool(SearchTool) }
    install(ChatMemoryFeature.withLongTermChatMemory(memory))
    install(EventHandlerFeature) { onEvent { event -> /* ... */ } }
    strategy = functionalStrategy {
        var iterations = 0                                    // you own the loop guard
        while (true) {
            val reply = requestLLM(userPrompt)
            val calls = getToolCalls()
            if (calls.isEmpty()) return@functionalStrategy reply.text ?: ""
            if (++iterations > 20) return@functionalStrategy "Iteration limit reached"
            sendToolResults(parallelTools = true)
            compressHistory()
        }
    }
}
```

**Capability summary:** tool calling/selection/parallel tools ✅, memory & RAG ✅, streaming ✅,
structured output ✅, event handling & OpenTelemetry ✅, moderation ✅, subtasks ✅, safety
processors (`ResponseProcessor` from `AIAgentConfig`) ✅. Missing: node-level tracing, checkpoint/resume.
Graph agents get equivalent LLM capability too — graph streaming nodes `nodeLLMRequestStreaming`
(`.../dsl/extension/AIAgentNodes.kt:219`) and `nodeLLMSendToolResultsStreaming` (`:587`) exist, and
`nodeLLMRequestStructured` is defined in the same file (used by `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/structuredoutput/markdown/MarkdownStreamingWithToolsExample.kt`).

---

## 3. Q3 — Termination and limits

| Guard | Graph | Functional | Evidence |
|---|---|---|---|
| `maxAgentIterations` enforcement | ✅ enforced — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt:297` throws `AIAgentMaxNumberOfIterationsReachedException(context.config.maxAgentIterations)` (also in `AIAgentPlanner.kt` ~L191) | ❌ **not enforced** — the counter exists in config (default 50) but the functional LLM loop has no equivalent throw **[verified: absent in `AIAgentRunSessionImpl.kt` and the functional context]** | verified |
| Repeat-response guard | n/a (subgraphs rely on iterations) | ✅ only inside `subtask()` via `assistantResponseRepeatMax` | verified |
| Token budget | executor/config-level | `latestTokenUsage()` + `compressHistory()` — you implement the policy | verified |
| Checkpoint/resume after crash | ✅ Persistence feature | ❌ restart from scratch (seed chat memory if needed) | verified + docs |

**[inference]** This is the sharpest practical difference: a buggy functional loop can burn tokens
indefinitely unless you write your own counter — as the official `FunAgentWithTools` example itself does.

---

## 4. Q4 — What do the official docs recommend?

All **[docs]**:

- `/Users/graham/workspace/koog/docs/docs/agents/functional-agents.md` — functional = "programmatic control flow ... using standard Kotlin control flow"; listed downsides: **"Not easy to visualize"**, **"No state persistence"**.
- `/Users/graham/workspace/koog/docs/docs/agents/graph-based-agents.md` — graph advantages: **visualization**, **state persistence**, composability of nodes/subgraphs.
- `/Users/graham/workspace/koog/docs/docs/why-koog.md` (line 26): *"Graph workflows with domain modeling ... you gain precise control over agent behavior and significantly improve reliability and predictability"*; (line 29) all patterns — graphs, GOAP/planner, multi-agent — "fully supported and fully composable".
- `/Users/graham/workspace/koog/docs/docs/testing.md` covers only the graph testing DSL — **[verified]** `testGraph`/`graph()`/`withTesting` in `/Users/graham/workspace/koog/agents/agents-test/src/commonMain/kotlin/ai/koog/agents/testing/feature/Api.kt` are bound to `GraphAIAgent.FeatureContext`, i.e. **graph-only structural testing**.
- No doc contains an explicit "prefer functional for X / graph for Y" decision matrix; the guidance is emergent from the feature lists above. **[docs + inference]**

### Testing with functional agents **[verified — works, just different]**
- Mock executor is agent-agnostic: `getMockExecutor`, `mockLLMAnswer`, `mockLLMToolCall` all work with functional agents. Proof: `testPreSeededHistoryIsLoadedInFunctionalStrategy` at `/Users/graham/workspace/koog/agents/agents-features/agents-features-memory/src/jvmTest/kotlin/ai/koog/agents/feature/memory/ChatMemoryTest.kt:407` (uses `getMockExecutor` + functional agent through the standard `testAIAgent` runner).
- What you *lose*: graph structure assertions (`assertSubgraphByName`, `assertEdges`, `verifySubgraph`) — there is no graph to assert on. You test functional agents behaviorally (mocked LLM sequences → final output/tool calls).

---

## 5. Q5 — Hybrid and multi-agent orchestration

**Hybrid is explicitly supported, and in both directions [verified]:**

1. **Agents-as-tools (any outer strategy, functional or graph inner agent, or vice versa):**
   `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentService.kt:370`:
   ```kotlin
   public inline fun <reified Input, reified Output> AIAgentService<Input, Output, *>.createAgentTool(
       name: String, description: String, ...
   )
   ```
   A `FunctionalAIAgent` service variant exists, so a **graph** agent can delegate to a **functional** sub-agent as a tool (and the reverse). Side-by-side examples: `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/banking/routing/RoutingViaGraph.kt` vs `RoutingViaAgentsAsTools.kt`.
2. **Functional sub-decomposition inside one agent:** `subtask()` / `subtaskWithVerification()` (FinishTool-bounded inner loops) — verified in the functional context.
3. **Graph-native decomposition:** subgraphs (`subgraph { }`), `subgraphWithTask`, and the Planner/GOAP strategies (iteration-guarded like subgraphs). Decision matrix in existing doc `/Users/graham/workspace/koog/the `koog-agent-development` skill's `references/subagents.md``.
4. **Cross-process multi-agent:** A2A features (`agents-features-a2a-*`) and ACP implement the functional-compatible feature interfaces **[verified]**; examples at `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/a2a/` — note the README describes the **advanced, task-based, streaming** example as a *"Graph-based agent strategy with documented nodes/edges"* while the simple client/server messaging works with basic/functional agents.
5. **There is no built-in human-in-the-loop/tool-approval API in either family [verified: absent].** Closest: hand-rolled confirmation nodes, e.g. `askUserConfirmation` at `/Users/graham/workspace/koog/examples/spring-io-2026/src/main/kotlin/.../BankingAgentService.kt:144` (a graph node — notably easier to pause on a confirmation node in a graph than to interrupt a functional loop **[inference]**). The `agents-cli` `CodexApprovalPolicy` is external-CLI config, not a framework feature.

---

## 6. Bottom line for an architecture decision

| Criterion | Pick |
|---|---|
| Dynamic, code-driven loops; LLM decides everything; few fixed stages | **Functional** — you own control flow, streaming, structured output, tools, memory, events |
| Auditable, resumable, visualizable pipelines; per-node retries/tracing; checkpointing | **Graph** — `maxAgentIterations` enforced, `TraceFeature`, Persistence/jdbc checkpoints |
| Crash-resilient long-running agents | **Graph** (only pipeline with persistence) **[verified]** |
| Hard iteration limits out of the box | **Graph** (functional needs your own counter) **[verified]** |
| Structural unit tests (`testGraph`, `assertEdges`) | **Graph** **[verified]**; behavioral mocking works for both |
| Mixed architectures | Fully supported: `createAgentTool`, subtasks, subgraphs, A2A **[verified]** |

**[inference] Recommendation:** default to functional for compact, autonomous tool-loop agents;
use graph strategies when you need persistence, tracing, iteration enforcement, human gates, or
graph-level test assertions; combine freely via agents-as-tools when one product needs both profiles.

---

## Appendix — Key files
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/context/AIAgentFunctionalContextBaseCommon.kt`
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt` (iteration guard :297; `ToolSelectionStrategy` :432–481)
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/AIAgentFeature.kt` (:40/:54/:68)
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentService.kt` (:370)
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentRunSessionImpl.kt`
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentSimpleStrategies.kt`
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/extension/AIAgentNodes.kt` (:219, :587)
- `/Users/graham/workspace/koog/agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/Persistence.kt` (:111–112)
- `/Users/graham/workspace/koog/agents/agents-test/src/commonMain/kotlin/ai/koog/agents/testing/feature/Api.kt`
- `/Users/graham/workspace/koog/docs/docs/agents/functional-agents.md`, `.../graph-based-agents.md`, `.../features/agent-persistence.md`, `.../why-koog.md`, `.../testing.md`
- `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/funApi/FunAgentWithTools.kt`, `.../banking/routing/`, `.../a2a/`
- Related prior notes: `/Users/graham/workspace/koog/the `koog-agent-development` skill's `references/strategies.md``, `/Users/graham/workspace/koog/the `koog-agent-development` skill's `references/subagents.md``

---

# Porting Persistence, Max-Iterations, and Tracing to Koog Functional Strategies

> Source-verified analysis of the working tree at `/Users/graham/workspace/koog` (October 2026).
> **[verified]** = read from source/tests in this repo; **[inference]** = reasoned from the above; **[docs]** = from `docs/`.
> Companion doc: `the `koog-agent-development` skill's `references/strategies.md``.

## TL;DR verdicts

| Capability | (a) User-side today | (b) Framework port difficulty |
|---|---|---|
| Max-iterations enforcement | **Approximatable — clean** (feature counting `LLMCallStarting` + throwing; interceptors have no catch, throws abort) | **Trivial** — counter + throw in the functional LLM path; config field (`maxAgentIterations`) already exists |
| Tracing (`Tracing` feature) | **Approximatable — near-complete** (all event hooks except node/subgraph exist on the functional pipeline; OTel already covers functional) | **Near-mechanical** — add an `AIAgentFunctionalFeature.install` overload; generic `StrategyStartingEvent` already exists |
| Checkpointing / resume | **Approximatable at safe points only** — public `AdditionalInputs.Storage` round-trip + public storage serialization APIs enable restart-from-checkpoint; mid-loop continuation resume is **impossible in principle** | **Partial port possible** — message/model/tools/storage restore is strategy-agnostic; the missing primitive is a "resume point" inside an opaque lambda; requires structured-loop framework support or user-declared safe points |

---

## 0. Ground truth: what the functional pipeline actually exposes

### 0.1 One shared pipeline API; graph only adds node/subgraph

`AIAgentFunctionalPipeline` (`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/pipeline/AIAgentFunctionalPipeline.kt`) extends `AIAgentPipeline`, whose API is `AIAgentPipelineAPI`:
`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/pipeline/AIAgentPipelineAPI.kt`.

**Available on the functional pipeline (all `[verified]`, line refs in AIAgentPipelineAPI.kt):**

| Group | Triggers (fired) | Interceptors (public, registerable by any feature) |
|---|---|---|
| Agent | `onAgentStarting` :70, `onAgentCompleted` :79, `onAgentExecutionFailed` :89, `onAgentClosing` :99 | `interceptAgentStarting/Completed/ExecutionFailed/Closing` :311–329 |
| Strategy | `onStrategyStarting` :118, `onStrategyCompleted` :127 | `interceptStrategyStarting/Completed` :332–341 |
| LLM call | `onLLMCallStarting/Completed/Failed` :141–173 | `interceptLLMCallStarting/Completed/Failed` :344–359 |
| Tools | `onToolCallStarting/Completed/Failed`, `onToolValidationFailed`, `collectToolCallMetadata` :180–250 | `interceptToolCallStarting/Completed/Failed`, `interceptToolValidationFailed`, `provideToolCallMetadata` :386–426 |
| Streaming | `onLLMStreamingStarting/FrameReceived/Failed/Completed` :257–298 | matching `interceptLLMStreaming*` :362–383 |
| Environment | `onAgentEnvironmentTransforming` :106 | `interceptEnvironmentCreated` :305 |

**Graph-only additions** (`AIAgentGraphPipelineAPI.kt` lines 24–137): `onNodeExecutionStarting/Completed/Failed`, `onSubgraphExecutionStarting/Completed/Failed` + interceptors. **That is the entire gap.**

### 0.2 The functional path fires all shared hooks

`FunctionalAIAgent.prepareContext` (`.../agent/FunctionalAIAgent.kt` lines 81–136) wraps:
- the user's executor in `ContextualPromptExecutor` (line 119) → fires `onLLMCallStarting/Completed/Failed` + all streaming hooks for **every** `requestLLM*`/`requestLLMStreaming`/`requestLLMStructured` call (`.../feature/ContextualPromptExecutor.kt` lines 43–99; note lines 47–67: an `onLLMCallStarting` interceptor may **mutate `context.llm.prompt` and the modified prompt is used**);
- the environment in `ContextualAgentEnvironment` (line 114) → fires `onToolCallStarting/Completed/Failed/ValidationFailed` + `collectToolCallMetadata` for every `executeTool(s)`/`sendToolResults` (`.../environment/ContextualAgentEnvironment.kt` lines 101–145; functional context tool calls route here: `.../context/AIAgentFunctionalContextBaseCommon.kt` lines 305–325, 773–775).
- Strategy events fire around `strategy.execute` for *all* pipelines in `AIAgentRunSessionImpl.run` (lines 86–95).

**One real gap [verified]:** `onAgentEnvironmentTransforming` is fired **only** by `GraphAIAgent.kt:187`. `FunctionalAIAgent.prepareContext` never calls it, so `interceptEnvironmentCreated` (environment decoration) **does not work for functional agents** even though the API is shared. Any tool-veto/approval on functional must use `interceptToolCallStarting` + throw (§2).

### 0.3 Abort semantics — throws propagate

`AIAgentPipelineImpl.invokeRegisteredHandlersForEvent` (`.../feature/pipeline/AIAgentPipelineImpl.kt` lines 830–850) iterates handlers and calls `handler.handle(context)` with **no try/catch**. Combined with the call sites:
- throw in `interceptLLMCallStarting` → aborts before the executor call (`ContextualPromptExecutor.execute` line 51 is outside the try),
- throw in `interceptToolCallStarting` → tool never runs (`ContextualAgentEnvironment.executeTool` line 101 precedes `environment.executeTool` line 129),
the exception propagates into the functional strategy body (where the user can catch it) or fails the run. `EventHandlerConfig` does not catch user-handler exceptions either (no catch/throw anywhere in `agents-features-event-handler/.../EventHandlerConfigCommon.kt`). **Verified.**
**[inference] Caveat:** during `parallelTools` execution a throw cancels sibling tool calls via the enclosing coroutine scope; guard-aborts are cleaner at `LLMCallStarting` (sequential point).

### 0.4 What installing an `AIAgentFunctionalFeature` gives you

Interface (`.../feature/AIAgentFeature.kt` line 54): `install(config: TConfig, pipeline: AIAgentFunctionalPipeline): TFeatureImpl` + a storage `key` + `createInitialConfig(agentConfig)`. You get: the pipeline (all §0.1 interceptors), `pipeline.config` (AIAgentConfig incl. `maxAgentIterations`, serializer), and every event context carries `context: AIAgentContext` → `context.runId`, `context.storage` (public, `.../context/AIAgentContext.kt:97`), `context.llm` (prompt/model/tools via read sessions), `context.executionInfo`. Feature instance is reachable via public `session.feature(...)` extensions (`.../agent/session/AIAgentRunSession.kt` lines 89–114).

**Template — `ChatMemory.Feature.install(config, pipeline: AIAgentFunctionalPipeline)`** (`.../agents-features-memory/.../feature/ChatMemory.kt` lines 66–111): hooks `interceptStrategyStarting` → load history keyed by `runId`, re-seed via `ctx.context.llm.writeSession { prompt = prompt.withMessages(...) }`; `interceptStrategyCompleted` → store `context.llm.prompt.messages`. Same `installInternal` for all pipelines. Full list of functional-capable features **[verified]**: ChatMemory, LongTermMemory, EventHandler, MessageTokenizer, OpenTelemetry, A2A client/server, ACP.

**EventHandler template** (`.../agents-features-event-handler/.../EventHandler.kt`): functional install = `registerCommonPipelineHandlers` (lines 86–206) — the exact recipe for any user feature.

### 0.5 The session's public state round-trip (critical for persistence)

`AIAgentRunSessionImpl.run` (`.../agent/AIAgentRunSessionImpl.kt` lines 53–135), **strategy-agnostic**:
- before `strategy.execute`: `AdditionalInputs.Storage` → `context.storage.putAll(sessionInputs.storage)` (line 63);
- in `finally` (**executes even when the run throws**, lines 118–124): `sessionInputs.storage.clear(); sessionInputs.storage.putAll(context.storage)` — the caller's `AIAgentStorage` is written back with the context storage, **including on failure**.
`AdditionalInputs`/`AdditionalInputs.Storage` and `AIAgent.createSession` are public (`.../agent/session/AIAgentRunSession.kt` lines 15–24; `.../agent/AIAgent.kt:45`). `AIAgentStorage` public API incl. `toSerializedMap()` / `putAllSerialized()` (`.../agent/entity/AIAgentStorageAPI.kt` lines 17–96; non-serializable values are silently omitted).

---

## 1. Max-iterations

### Verdict
**(a) User-side: yes, cleanly.** The interceptor path exists and aborts. No new framework API needed.

### User-side sketch (feature, ~40 lines)
```kotlin
class IterationLimitExceeded(val limit: Int) : Exception("Agent iteration limit ($limit) reached")

object MaxIterationsGuard {
    val key: AIAgentStorageKey<MaxIterationsGuard> = createStorageKey("max-iter-guard")

    fun feature(limit: Int) = object : AIAgentFunctionalFeature<FeatureConfig, MaxIterationsGuard> {
        override val key = MaxIterationsGuard.key
        override fun createInitialConfig(agentConfig: AIAgentConfig) = object : FeatureConfig() {}
        override fun install(config: FeatureConfig, pipeline: AIAgentFunctionalPipeline): MaxIterationsGuard {
            val counts = ConcurrentHashMap<String, Int>()
            pipeline.interceptLLMCallStarting(this) { ctx ->
                val n = counts.merge(ctx.context.runId, 1) { a, b -> a + b }!!
                if (n > limit) throw IterationLimitExceeded(limit)   // no catch in pipeline -> aborts
            }
            pipeline.interceptAgentCompleted(this) { counts.remove(it.runId) }
            pipeline.interceptAgentExecutionFailed(this) { counts.remove(it.runId) }
            return MaxIterationsGuard()
        }
    }
}
// install: FunctionalAIAgent(...) { install(MaxIterationsGuard.feature(20)) { } }
```
Simpler alternatives **[verified options]**:
1. **Plain loop counter in the strategy** — the officially modeled pattern (`FunAgentWithTools.kt` does exactly this).
2. **EventHandler one-liner** — `install(EventHandler) { onLLMCallStarting { /* count + throw */ } }` (throws propagate, §0.3).
3. Token budget: `latestTokenUsage()` + `compressHistory()` on the functional context (context API lines in `AIAgentFunctionalContextBaseCommon.kt`).
4. Loop-specific anti-stall: `subtask()` already has `assistantResponseRepeatMax`.

If you throw, catch `IterationLimitExceeded` inside the strategy to return a graceful `Output` instead of failing the run.

### Framework-side port (b)
Trivial. Facts: `config.maxAgentIterations` already exists (default 50) and is consumed **only** at `AIAgentSubgraph.kt:297` (`AIAgentMaxNumberOfIterationsReachedException`) and `AIAgentPlanner.kt` (~:191). The functional context already receives an `AIAgentStateManager` (`FunctionalAIAgent.kt:105`) but nothing increments `iterations` on this path. A port = increment/compare in `ContextualPromptExecutor.execute` (or in the functional context's `requestLLM*` funnel) and throw the same exception. One design question the graph punts on: whether nested `subtask()` LLM calls share the counter (they share the same context/session, so a naive counter counts them too — arguably correct for cost capping, not for "outer iterations").

---

## 2. Persistence / checkpointing

### What a graph checkpoint actually is **[verified]**
`AgentCheckpointData` (`/Users/graham/workspace/koog/agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/AgentCheckpointData.kt`, lines 51–64): `checkpointId`, `createdAt`, `messageHistory: List<Message>`, `llmParams`, `llmModel`, `tools`, `storage: JSONObject` (serialized `AIAgentStorage`), `agentIterations`, `version`, plus **pipeline-specific properties**: `GraphCheckpointProperties(nodePath, lastOutput)` (:204–207) or `PlannerCheckpointProperties(executionPoint, state, plan)` (:217–221). Note: the class constructor is **`internal`** (:51) — users cannot build checkpoints with the snapshot module's own model.

Runtime behavior (`Persistence.kt` lines 110–250): graph install hooks `interceptStrategyStarting` (restore latest checkpoint), `interceptNodeExecutionCompleted` (checkpoint after **every business node**, :146–161), `interceptStrategyCompleted` (tombstone, :163–172). Restore mechanics (`AIAgentGraphStrategy.restoreDefault`, lines 105–141): re-seed messages/model/params/tools, `storage.putAllSerialized(data.storage)`, restore `iterations`, and **`setExecutionPointAfterNode(nodePath, lastOutput)`** — the one thing with no functional analogue. `runFromCheckpoint` (:267–302) just injects `GraphAgentContextData` into session storage via `AdditionalInputs.Storage` and lets the strategy consume it at start.

### Why exact resume is impossible for functional **[inference from verified facts]**
A functional strategy is an opaque `suspend AIAgentFunctionalContext.(Input) -> Output` lambda (`AIAgentFunctionalStrategy.kt` lines 42–50 — `execute` just calls the user function). Its position = coroutine stack + local Kotlin variables; nothing enumerates "current node", nothing can reconstruct arbitrary continuations, and no serializable representation exists. `toAgentContextData` (AgentCheckpointData.kt :230–260) returns `null` for anything that isn't graph/planner. The graph's `nodePath + lastOutput` is exactly the encoding of "where the interpreter was" — functional has no such enumerable position. **Mid-loop continuation resume: impossible in principle without restructuring the loop into a checkpointable form.**

### What IS user-side approximatable today (all public API) **[verified components]**

**Pattern A — restart + re-seed (ChatMemory does 80% of it):**
`ChatMemory` already persists conversation on strategy completion and reloads on strategy start. Weakness **[verified]**: on a failed run `interceptStrategyCompleted` never fires (exception skips it, `AIAgentRunSessionImpl.kt` lines 88–115), so nothing is stored on crash. Fix: incrementally store in `interceptLLMCallCompleted` / `interceptToolCallCompleted` (both carry everything needed: prompt, response / tool args, result). On restart, seed happens via `llm.writeSession { prompt = prompt.withMessages(saved) }` (ChatMemory.kt :95–103) or restore tools/model in the same session block.

**Pattern B — checkpoint round-trip through public storage (recommended):**
```kotlin
@Serializable data class FunCheckpoint(val iteration: Int, val partial: String, val done: Boolean)

object FunCheckpointFeature {
    val ckptKey: AIAgentStorageKey<FunCheckpoint> = createStorageKey("fun-checkpoint")
    val feature = AIAgentFunctionalFeature<UnitConfig, FunCheckpointFeature> { /* install: */
        // pipeline.interceptToolCallCompleted(this) { ctx ->
        //     ctx.context.storage.set(ckptKey, myEncode(ctx.context))   // durable per iteration
        // }
    }
}

// Caller side (public API only):
val carry = AIAgentStorage(agent.agentConfig.serializer)          // survives the run, even on failure
val session = agent.createSession(sessionId)
try {
    session.run(input, AdditionalInputs.Storage(carry))           // injected before strategy.execute
} catch (e: Exception) {
    val last: FunCheckpoint? = carry.get(ckptKey)                 // written back in `finally`
    // restart: session.run(input, AdditionalInputs.Storage(carry)) — strategy reads ckptKey
}
```
and **cooperate inside the strategy** (the unavoidable part):
```kotlin
strategy = functionalStrategy { input ->
    val start = (storage.get(FunCheckpointFeature.ckptKey))?.iteration ?: 0
    var i = 0
    while (true) {
        if (i >= start) { /* do the work */ }                     // fast-forward skipped iterations
        storage.set(FunCheckpointFeature.ckptKey, FunCheckpoint(i, partial, done = false))
        val calls = getToolCalls(); if (calls.isEmpty()) break
        sendToolResults()
        i++
    }
}
```
Design constraints for Pattern B: each iteration must be a **restartable idempotent unit** (or accept re-running it); side-effecting tools need rollback actions (the graph's `RollbackToolRegistry` concept is replicable by the strategy itself, or the checkpoint is taken *after* tool completion so completed tools are not re-run); storage values must be serializable (`toSerializedMap` omits non-serializable values — `AIAgentStorageAPI.kt` :82–85).

**Pattern C — push the durable loop down:** wrap the resumable loop as a graph subgraph (or a sub-agent run through `AIAgentService.createAgentTool`, `AIAgentService.kt:370`) and let the real Persistence feature checkpoint it, keeping the functional agent as the outer brain.

### Framework-side port (b)
A `Persistence.install(config, pipeline: AIAgentFunctionalPipeline)` could restore everything except the execution point (restore of messages/model/tools/storage is pipeline-agnostic, and `AdditionalInputs.Storage` injection already works for functional sessions). The missing primitive is a **functional resume point**. Realistic framework designs:
1. **Safe-point checkpoints**: new shared hooks like `onIterationStarting/Completed` fired by the functional context's LLM-loop helpers (`subtask`, `sendToolResults*`) + `FunctionalCheckpointProperties(iteration, lastToolResults, extraJson)`; the strategy opts in and reads its state at start. This formalizes Pattern B.
2. **Structured loops**: expose the tool-loop as a framework-driven generator (like planner's `PlannerAgentExecutionPoint`) so position becomes enumerable — a significant redesign of the functional executor path.
Neither exists; see §4 for roadmap evidence (none).

---

## 3. Tracing

### What `Tracing` (TraceFeature) actually hooks **[verified]**
`/Users/graham/workspace/koog/agents/agents-features/agents-features-trace/src/commonMain/kotlin/ai/koog/agents/features/tracing/feature/Tracing.kt` (line 102: implements **only** `AIAgentGraphFeature`). Its install registers interceptors for: agent (4), strategy (2 — but line 179 casts `strategy as AIAgentGraphStrategy` and line 187 serializes the graph via `startNodeToGraph()`), node (3), subgraph (3), LLM call (3), LLM streaming (4), tool call (4). **Everything except node/subgraph/strategy-graph-serialization is on the shared base pipeline.** It is a pure observer: converts contexts into `FeatureMessage` events streamed to `messageProcessors` (file/log/remote writers).

### OpenTelemetry already covers functional **[verified]**
`OpenTelemetry.kt` functional install (lines 263–270) runs `installCommon` (lines 289+): agent create/invoke spans, **LLM-call spans (:519)**, **tool-call spans (:664)**, streaming hooks, metrics (`createMetricCollector` :298). Graph install merely *adds* node spans (:96–174) and subgraph spans (:180+).

**Diff, functional today:** OTel spans = agent, strategy?, LLM calls, tool calls, streaming, metrics. Missing vs graph: per-node/per-subgraph spans — **which have no functional analogue** (a functional strategy has one anonymous "node": the lambda; your own phases could be modeled as nested LLM calls or as agent-tools which each get their own spans).

### Verdicts
**(a) User-side: near-complete today.**
- Install `OpenTelemetry` on the functional agent → production-grade tracing of LLM/tool/agent activity.
- Debugger already supports functional strategies (emits `FunctionalStrategyStartingEvent`; test `/Users/graham/workspace/koog/agents/agents-core/src/jvmTest/kotlin/ai/koog/agents/core/system/feature/DebuggerStrategyEventsTest.kt:111`, noting "does not have a graph field").
- To replicate `Tracing`'s event stream: `EventHandler` covers every non-node event with zero code; a tiny custom feature can emit the same `LLMCallStartingEvent`/`ToolCallCompletedEvent` objects — the event classes live in core (`.../feature/model/events/`), independent of the trace module.

**(b) Framework port: ~30 lines.** Add `AIAgentFunctionalFeature` to `Tracing.Feature`, factor `install` into `installCommon` (everything except node/subgraph regions) + graph extras. The generic `StrategyStartingEvent` **already exists** (`.../feature/model/events/strategyEvents.kt:58`) alongside `GraphStrategyStartingEvent` (:39) — designed exactly for non-graph strategies. Output would equal graph tracing minus node/subgraph events, with `StrategyStartingEvent` instead of the graph-structure dump.

---

## 4. Roadmap evidence

**[verified] None found in-repo.** No TODO/FIXME in `agents-features-snapshot`, `agents-features-trace`, `AIAgentFunctionalContextBaseCommon.kt`, or `AIAgentFunctionalStrategy.kt` about functional support. No grep hits for roadmap/planned statements about these ports in `docs/` (only functional-agents.md's static "No state persistence" downside, and why-koog.md's graph advocacy at line 26). The existence of the generic `StrategyStartingEvent`, the shared `AIAgentPipelineAPI` refactor, and the shared planner checkpoint path read as architecture that *permits* the ports; nothing signals scheduling.

---

## 5. Key files index

- Shared pipeline API: `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/pipeline/AIAgentPipelineAPI.kt`
- Graph-only additions: `.../feature/pipeline/AIAgentGraphPipelineAPI.kt`; `.../feature/pipeline/AIAgentGraphPipeline.kt`
- Handler loop (no catch): `.../feature/pipeline/AIAgentPipelineImpl.kt` :830–889
- LLM hooks firing: `.../feature/ContextualPromptExecutor.kt` :43–99 (prompt mutation :47–67)
- Tool hooks firing: `.../environment/ContextualAgentEnvironment.kt` :101–145
- Functional agent wiring: `.../agent/FunctionalAIAgent.kt` :81–136 (env-transform gap vs `GraphAIAgent.kt:187`)
- Strategy-agnostic storage round-trip: `.../agent/AIAgentRunSessionImpl.kt` :61–64, :117–125
- Public session/storage APIs: `.../agent/session/AIAgentRunSession.kt` :15–114; `.../agent/entity/AIAgentStorageAPI.kt` :17–96
- Feature interfaces: `.../feature/AIAgentFeature.kt` :40/:54/:68
- Functional templates: `agents-features-memory/.../ChatMemory.kt` :66–111; `agents-features-event-handler/.../EventHandler.kt` :86–206
- Max-iterations: `.../agent/entity/AIAgentSubgraph.kt` :297; planner `.../planner/AIAgentPlanner.kt` ~:191; unused-on-functional `AIAgentStateManager` (`FunctionalAIAgent.kt:105`)
- Checkpoint model: `agents-features-snapshot/.../feature/AgentCheckpointData.kt` :51–64, :204–221, :230–260; `.../feature/Persistence.kt` :110–250, :267–302; restore mechanics `.../agent/entity/AIAgentGraphStrategy.kt` :105–141
- Tracing: `agents-features-trace/.../feature/Tracing.kt` :102–488; events `.../feature/model/events/strategyEvents.kt` :39/:58
- OTel functional coverage: `agents-features-opentelemetry/.../feature/OpenTelemetry.kt` :263–270 (functional install), :289+ (common spans), :519/:664 (LLM/tool spans)
- Debugger functional support: `agents-core/src/jvmTest/.../DebuggerStrategyEventsTest.kt` :111
