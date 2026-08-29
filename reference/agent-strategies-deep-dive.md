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

### Setup (Java)

```java
AIAgent<String, String> agent = AIAgent.builder()
    .promptExecutor(simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")))
    .llmModel(OpenAIModels.Chat.GPT4o)
    .systemPrompt("You are a helpful assistant.")
    .build();

String result = agent.run("Hello! How can you help me?");
System.out.println(result);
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

### Java Equivalent

```java
AIAgent<String, String> agent = AIAgent.builder()
    .promptExecutor(simpleOllamaAIExecutor("http://localhost:11434"))
    .llmModel(OllamaModels.Meta.LLAMA_3_2)
    .functionalStrategy("myStrategy", (context, input) -> {
        Message.Response response = context.requestLLM(input);
        if (response instanceof Message.Assistant) {
            return ((Message.Assistant) response).getContent();
        }
        return "";
    })
    .build();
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

### Java Equivalent

```java
var graphStrategy = AIAgentGraphStrategy.builder("calculator")
    .withInput(String.class)
    .withOutput(String.class);

var nodeSendInput = AIAgentNode.llmRequest("nodeSendInput");
var nodeExecuteTool = AIAgentNode.executeTools("nodeExecuteTool");
var nodeSendToolResult = AIAgentNode.llmSendToolResults("nodeSendToolResult");

graphStrategy.edge(AIAgentEdge.builder()
    .from(graphStrategy.nodeStart)
    .to(nodeSendInput)
    .build());
graphStrategy.edge(AIAgentEdge.builder()
    .from(nodeSendInput)
    .to(graphStrategy.nodeFinish)
    .onTextMessage()
    .build());
graphStrategy.edge(AIAgentEdge.builder()
    .from(nodeSendInput)
    .to(nodeExecuteTool)
    .onToolCalls()
    .build());
graphStrategy.edge(nodeExecuteTool, nodeSendToolResult);
graphStrategy.edge(AIAgentEdge.builder()
    .from(nodeSendToolResult)
    .to(graphStrategy.nodeFinish)
    .onTextMessage()
    .build());
graphStrategy.edge(AIAgentEdge.builder()
    .from(nodeSendToolResult)
    .to(nodeExecuteTool)
    .onToolCalls()
    .build());

AIAgent<String, String> agent = AIAgent.builder()
    .promptExecutor(promptExecutor)
    .graphStrategy(graphStrategy.build())
    .build();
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

#### Java Equivalent

```java
AIAgentPlannerStrategy<String, String> strategy =
    Planners.llmBased("simple-planner").build();

AIAgent<String, String> agent = AIAgent.builder()
    .plannerStrategy(strategy)
    .promptExecutor(promptExecutor)
    .llmModel(OpenAIModels.Chat.GPT4o)
    .systemPrompt("You are a helpful planning assistant.")
    .maxIterations(50)
    .build();

String result = agent.run("Create a plan to organize a team meeting");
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