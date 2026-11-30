# Koog Tools: A Comprehensive Deep Dive

This guide covers every way to set up, register, call, test, and extend tools in the Koog framework.

## 1. Tool Hierarchy Overview

Koog provides a three-level inheritance hierarchy for tools, each with different capabilities:

```
ToolBase<TArgs, TResult>         — Base class with full metadata access (ToolCallMetadata)
    ↑
Tool<TArgs, TResult>             — Standard tools with typed execute(args)
    ↑
SimpleTool<TArgs>                — Convenience subclass fixing TResult to String
```

| Class | Execute Signature | Best For |
|-------|------------------|----------|
| `ToolBase` | `execute(args, metadata: ToolCallMetadata)` | Raw metadata access (tracing span IDs, feature-contributed context) |
| `Tool` | `execute(args)` | Standard tools with typed args/results |
| `SimpleTool` | `execute(args): String` | Text-returning tools |
| `AgentContextAwareTool` | `execute(args, context: AIAgentContext)` | Tools needing full agent state (LLM context, run ID, storage) |

---

## 2. Class-Based Tools (Kotlin Multiplatform)

### 2.1 Tool\<Args, TResult\> — Full Control

The `Tool` class is the primary base for tools that need typed arguments and custom result types. It works across all Koog targets (JVM, JS, WASM).

```kotlin
import ai.koog.agents.core.tools.Tool
import ai.koog.serialization.typeToken
import kotlinx.serialization.Serializable
import ai.koog.agents.core.tools.annotations.LLMDescription

object CalculatorTool : Tool<CalculatorTool.Args, Int>(
    argsType = typeToken<Args>(),
    resultType = typeToken<Int>(),
    name = "calculator",
    description = "A simple calculator that can add two digits (0-9)."
) {
    @Serializable
    data class Args(
        @property:LLMDescription("The first digit to add (0-9)")
        val digit1: Int,
        @property:LLMDescription("The second digit to add (0-9)")
        val digit2: Int
    )

    override suspend fun execute(args: Args): Int = args.digit1 + args.digit2
}
```

**Key components:**
- `Args` — A `@Serializable` data class defining the tool's parameters
- `Result` — Any serializable type (not just `String`)
- `@property:LLMDescription` — Describes parameters for the LLM
- `execute(args)` — The tool's logic; receives deserialized args, returns typed result

### 2.2 SimpleTool\<Args\> — Text Results

`SimpleTool` extends `Tool` and fixes `TResult` to `String`. Use when the tool returns text.

```kotlin
import ai.koog.agents.core.tools.SimpleTool
import ai.koog.serialization.typeToken
import kotlinx.serialization.Serializable

object CastToDoubleTool : SimpleTool<CastToDoubleTool.Args>(
    argsType = typeToken<Args>(),
    name = "cast_to_double",
    description = "casts the passed expression to double or returns 0.0 if not castable"
) {
    @Serializable
    data class Args(
        @property:LLMDescription("An expression to cast to double")
        val expression: String,
        @property:LLMDescription("A comment on how to process the expression")
        val comment: String
    )

    override suspend fun execute(args: Args): String {
        val value = args.expression.toDoubleOrNull() ?: 0.0
        return "Result: $value, the comment was: ${args.comment}"
    }
}
```

### 2.3 AgentContextAwareTool — Accessing Agent State

When a tool needs the agent's full state (LLM context, run ID, configuration, storage), extend `AgentContextAwareTool` instead of `Tool`:

```kotlin
import ai.koog.agents.core.agent.context.AIAgentContext
import ai.koog.agents.core.agent.tools.AgentContextAwareTool
import ai.koog.serialization.typeToken

object TracingCalculatorTool : AgentContextAwareTool<TracingCalculatorTool.Args, Int>(
    argsType = typeToken<Args>(),
    resultType = typeToken<Int>(),
    name = "tracing_calculator",
    description = "Adds two digits and emits a log line tagged with the agent run id."
) {
    @Serializable
    data class Args(
        @property:LLMDescription("The first digit to add (0-9)")
        val digit1: Int,
        @property:LLMDescription("The second digit to add (0-9)")
        val digit2: Int
    )

    override suspend fun execute(args: Args, context: AIAgentContext): Int {
        val runId = context.runId
        println("Run $runId: ${args.digit1} + ${args.digit2}")
        return args.digit1 + args.digit2
    }
}
```

**Important:** Invoking `AgentContextAwareTool` outside an agent run throws `IllegalStateException`. Tests can supply context via `ToolCallMetadata.of(AgentContextAwareTool.AgentContextKey to context)`.

### 2.4 ToolBase — Raw Metadata Access

For tools that need raw `ToolCallMetadata` (e.g., distributed-tracing span IDs from observability features):

```kotlin
import ai.koog.agents.core.tools.ToolBase
import ai.koog.agents.core.tools.ToolCallMetadata

object SpanAwareCalculatorTool : ToolBase<SpanAwareCalculatorTool.Args, Int>(
    argsType = typeToken<Args>(),
    resultType = typeToken<Int>(),
    name = "span_aware_calculator",
    description = "Adds two digits, propagating a tracing span id."
) {
    override suspend fun execute(args: Args, metadata: ToolCallMetadata): Int {
        val traceSpanId = metadata["trace.span.id"] as? String
        return args.digit1 + args.digit2
    }
}
```

### 2.5 Custom Result Formatting

For tools that want to control how results are presented to the LLM (e.g., Markdown-formatted output), implement `ToolResult.TextSerializable` and override `textForLLM()`. Use `ToolResultUtils.toTextSerializer<T>()` for the result serializer.

---

## 3. Annotation-Based Tools (JVM Only)

Annotation-based tools provide a declarative way to expose functions as tools. **This is JVM-only** — not available for JS/WASM targets.

### 3.1 The @Tool Annotation

Marks functions that should be exposed as tools. Optional `customName` overrides the function name.

```kotlin
@Target(AnnotationTarget.FUNCTION)
public annotation class Tool(val customName: String = "")
```

### 3.2 The @LLMDescription Annotation

Provides descriptions for functions, parameters, classes, and properties.

```kotlin
@Target(
    AnnotationTarget.PROPERTY,
    AnnotationTarget.CLASS,
    AnnotationTarget.TYPE,
    AnnotationTarget.VALUE_PARAMETER,
    AnnotationTarget.FUNCTION
)
public annotation class LLMDescription(val value: String)
```

### 3.3 ToolSet Interface

Create a class implementing `ToolSet` and annotate methods with `@Tool`:

```kotlin
import ai.koog.agents.core.tools.reflect.ToolSet
import ai.koog.agents.core.tools.annotations.Tool
import ai.koog.agents.core.tools.annotations.LLMDescription

@LLMDescription("Tools for getting weather information")
class WeatherToolSet : ToolSet {
    @Tool
    @LLMDescription("Get the current weather for a location")
    fun getWeather(
        @LLMDescription("The city and state/country")
        location: String
    ): String {
        return "The weather in $location is sunny and 72°F"
    }

    @Tool(customName = "forecast_weather")
    @LLMDescription("Get a weather forecast for a location")
    fun getForecast(
        @LLMDescription("The city and state/country")
        location: String,
        @LLMDescription("Number of days to forecast")
        days: Int = 3
    ): String {
        return "Forecast for $location: sunny for $days days"
    }
}
```

### 3.4 Registration Methods

**From a ToolSet instance:**
```kotlin
val weatherTools = WeatherToolSet()
val registry = ToolRegistry { tools(weatherTools) }
```

**From a KFunction:**
```kotlin
fun myFunction(query: String): String { return "Result for: $query" }
val registry = ToolRegistry { tool(::myFunction) }
```

**From a Java Method:**
```java
ToolRegistry toolRegistry = ToolRegistry.builder()
    .tool(MyClass.class.getMethod("myMethod", String.class))
    .build();
```

### 3.5 Java Interop

Java cannot subclass Kotlin's `Tool` due to suspend function limitations. Use annotation-based methods:

```java
public final class CalculatorTool {
    @Tool(customName = "calculator")
    @LLMDescription(description = "A simple calculator that can add two digits (0-9).")
    public static int calculator(
            @LLMDescription(description = "The first digit to add (0-9)") int digit1,
            @LLMDescription(description = "The second digit to add (0-9)") int digit2
    ) {
        return digit1 + digit2;
    }

    public static ToolRegistry registry() throws NoSuchMethodException {
        return ToolRegistry.builder()
            .tool(CalculatorTool.class.getMethod("calculator", int.class, int.class))
            .build();
    }
}
```

### 3.6 Advanced Annotation Features

- **Default parameters** are supported — the LLM can omit them
- **Inherited annotations** — if a method overrides an interface method with `@Tool`, the annotation is inherited from the base
- **asToolsByClass()** — converts all `@Tool` methods on an instance, optionally filtered by interface

---

## 4. Built-in Tools

Koog provides built-in tools in the `agents-ext` module for rapid prototyping. Add `ai.koog:agents-ext` to your dependencies.

| Tool | Name | Description |
|------|------|-------------|
| `SayToUser` | `__say_to_user__` | Sends a message to the user (console output) |
| `AskUser` | `__ask_user__` | Asks the user for input |
| `ExitTool` | `__exit__` | Terminates the session |
| `ReadFileTool` | `__read_file__` | Reads text files with optional line range |
| `EditFileTool` | `__edit_file__` | Makes targeted text replacements in files |
| `ListDirectoryTool` | `__list_directory__` | Lists directory contents as a tree |
| `WriteFileTool` | `__write_file__` | Writes text content to files |

```kotlin
val toolRegistry = ToolRegistry {
    tool(SayToUser)
    tool(AskUser)
    tool(ExitTool)
    tool(ReadFileTool(JVMFileSystemProvider.ReadOnly))
    tool(ListDirectoryTool(JVMFileSystemProvider.ReadOnly))
    tool(WriteFileTool(JVMFileSystemProvider.ReadWrite))
}
```

---

## 5. MCP Tool Integration

Koog can integrate with Model Context Protocol (MCP) servers, automatically converting MCP tools into agent tools.

### 5.1 McpToolRegistryProvider

Connects to MCP servers and auto-discovers available tools:

```kotlin
import ai.koog.agents.mcp.McpToolRegistryProvider

// Streamable HTTP (recommended for remote servers)
val registry = McpToolRegistryProvider.streamableHttp {
    url = "http://localhost:3000/mcp"
}

// SSE transport
val sseRegistry = McpToolRegistryProvider.fromSseUrl(
    sseUrl = "http://localhost:8080/sse"
)
```

### 5.2 How MCP Tools Work

Each MCP tool is wrapped as `McpTool`:
- Takes `JSONObject` arguments (MCP protocol uses raw JSON)
- Returns `CallToolResult` from the MCP SDK
- Error results are formatted as `"Error: <message>"` for LLM visibility
- Metadata includes server URL, transport type, and protocol version

### 5.3 Combining MCP with Custom Tools

```kotlin
val mcpRegistry = McpToolRegistryProvider.streamableHttp { url = "http://localhost:3000/mcp" }
val customRegistry = ToolRegistry { tool(CalculatorTool); tools(weatherTools) }
val combined = mcpRegistry + customRegistry
```

---

## 6. Agents as Tools

Koog allows converting any AI agent into a tool, enabling hierarchical agent architectures.

### 6.1 Creating Agent Tools

```kotlin
val analysisAgentService = AIAgentService(
    promptExecutor = simpleOpenAIExecutor(apiKey),
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You are a financial analysis specialist.",
    toolRegistry = analysisToolRegistry
)

val analysisAgentTool = analysisAgentService.createAgentTool(
    agentName = "analyzeTransactions",
    agentDescription = "Performs financial transaction analysis",
    inputDescription = "Transaction analysis request",
    inputType = typeToken<String>(),
)
```

### 6.2 AIAgentTool Internals

`AIAgentTool<Input, Output>` wraps an `AIAgentService`:
- Input is wrapped in `AgentToolInput<Input>` with a single `input` field
- Result is `AgentToolResult<Output>` with `successful`, `errorMessage`, and `result` fields
- Each call gets a unique agent ID (`parentAgentId.<call_number>`)
- Exceptions are caught and returned as failed results, not thrown

---

## 7. Tool Registry

### 7.1 Creating a Registry

```kotlin
val registry = ToolRegistry {
    tool(CalculatorTool)            // Class-based tool
    tool(CastToDoubleTool)          // SimpleTool
    tools(weatherTools)             // ToolSet instance
    tool(::myFunction)              // Function (JVM only)
}
```

### 7.2 Merging Registries

```kotlin
val registry1 = ToolRegistry { tool(ToolA) }
val registry2 = ToolRegistry { tool(ToolB) }
val combined = registry1 + registry2  // Merges tools, deduplicates by name
```

### 7.3 Looking Up Tools

```kotlin
val toolByName = registry.getTool("calculator")          // Throws if not found
val toolOrNull = registry.getToolOrNull("unknown")       // Returns null
val typedTool = registry.getTool<CalculatorTool>()       // Type-safe lookup
```

### 7.4 Java API

```java
ToolRegistry registry = ToolRegistry.builder()
    .tool(calculatorTool)
    .tools(weatherTools)
    .tool(MyClass.class.getMethod("myMethod", String.class))
    .build();

ToolRegistry merged = registry1.plus(registry2);
```

---

## 8. Schema Generation and Provider Compatibility

### 8.1 Automatic Schema Generation

Tools auto-generate `ToolDescriptor` from their types via JSON Schema introspection. The `@LLMDescription` annotation provides descriptions for the schema.

### 8.2 Supported Parameter Types

| Type | Description |
|------|-------------|
| `String` | Text parameters |
| `Integer` | Integer values |
| `Float` | Floating-point values |
| `Boolean` | True/false values |
| `Enum` | Enumerated values with allowed entries |
| `List` | Arrays with typed items |
| `Object` | Nested objects with properties |
| `AnyOf` | Type unions (nullable types, polymorphic) |
| `Null` | Explicit null type |

### 8.3 ToolDescriptorSchemer

Converts `ToolDescriptor` to provider-specific JSON Schema:
- `OpenAICompatibleToolDescriptorSchemer` — OpenAI-style function definitions
- `OllamaToolDescriptorSchemer` — Ollama-specific format

Clients apply the correct schemer automatically. You can provide custom implementations for non-standard providers.

> **1.4.0 provider-serialization fix (#2316):** on the Bedrock Converse path, nested object parameters now keep their `required` and `additionalProperties` constraints (they were silently dropped before), and string tool-call arguments such as `"1917"` are no longer converted to numbers when history is replayed. Schemas generated by Koog itself are otherwise unchanged.

---

## 9. Calling Tools in Agent Contexts

### 9.1 AIAgentLLMWriteSession Methods

Within a functional agent or graph node, use `AIAgentLLMWriteSession` to call tools:

```kotlin
llm.writeSession {
    // Call by tool class
    val result = callTool(CalculatorTool::class, CalculatorTool.Args(3, 4))

    // Call by name and JSON args
    val result2 = callToolByName("calculator", JSONObject(mapOf("digit1" to 3, "digit2" to 4)))

    // Parallel tool calls
    flow {
        emit(CalculatorTool.Args(1, 2))
        emit(CalculatorTool.Args(3, 4))
    }.toParallelToolCallsRaw(CalculatorTool::class).collect()
}
```

### 9.2 Graph Nodes for Tool Execution

| Node | Purpose |
|------|---------|
| `nodeExecuteTools(parallel = false)` | Executes all tool calls from a `ToolCalls` payload (the standard loop node; `parallel = true` for parallel tool calls) |
| `nodeExecuteSingleTool(...)` | Calls a specific tool with provided arguments |
| `nodeLLMSendToolResults()` | Appends tool results to the prompt and calls the LLM (`ReceivedToolResults → Message.Assistant`) |
| `nodeLLMSendToolResultsStreaming()` | Same, streaming variant (`ReceivedToolResults → Flow<StreamFrame>`) |

> Verified against koog 1.4.0 source (`agents-core` dsl extension; node DSL unchanged
> since 1.3.0). Older names
> like `nodeExecuteTool`, `nodeLLMSendToolResult`, `nodeExecuteMultipleTools`, and
> `nodeLLMSendMultipleToolResults` do **not** exist in current koog.

### 9.3 Functional Agent Tool Loop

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

---

## 10. Tool Execution Environment

### 10.1 ContextualAgentEnvironment

The framework dispatches tools through `ContextualAgentEnvironment` which:
- Merges caller-supplied and feature-contributed `ToolCallMetadata`
- Injects `AIAgentContext` for `AgentContextAwareTool`
- Ensures tools execute within the agent pipeline

### 10.2 SafeTool

Tools are wrapped as `SafeTool` for safe execution. Never call tools directly — always use `findTool()` or `executeTool()` through the environment.

### 10.3 Feature-Contributed Metadata

Features can contribute metadata for every tool call:

```kotlin
pipeline.provideToolCallMetadata(this) { eventContext ->
    mapOf("trace.span.id" to spanId)
}
```

Caller-supplied metadata always wins over feature contributions on key collision.

---

## 11. Testing and Mocking Tools

### 11.1 Mock Tool DSL

```kotlin
val mockLLMApi = getMockExecutor(toolRegistry) {
    // Simple return value
    mockTool(PositiveToneTool) alwaysReturns "The text has a positive tone."

    // With additional actions
    mockTool(NegativeToneTool) alwaysTells {
        println("Tool called")
        "The text has a negative tone."
    }

    // Conditional responses
    mockTool(SearchTool) returns SearchTool.Result("Found") onArgumentsMatching {
        it.query.contains("important")
    }
}
```

### 11.2 JVM-Specific Mocking

```kotlin
// Mock by Java method
mockTool(MyClass::myMethod) alwaysReturns "Result"
```

### 11.3 AgentContextAwareTool Testing

```kotlin
// Supply context explicitly in tests
val metadata = ToolCallMetadata.of(AgentContextAwareTool.AgentContextKey to testContext)
tool.execute(args, metadata)
```

---

## 12. Advanced Patterns

### 12.1 Tool Result Encoding

`ToolBase` provides hooks for custom encoding:
- `encodeResultToString()` — Default JSON encoding; override for custom text
- `encodeResultToParts()` — Returns `List<MessagePart.ContentPart>` for multi-content results (images, files)
- `encodeArgs()` / `decodeArgs()` — Custom argument serialization

### 12.2 Nullable Type Handling

Nullable parameters are represented as `AnyOf` with `Null` type. The schema generator includes a hack to represent nullable types as type unions (`"type": ["string", "null"]`) for providers that don't support `anyOf`.

### 12.3 Cache Control

Tools can specify cache control hints:
```kotlin
val descriptor = toolDescriptor.withCacheControl(CacheControl.Ephemeral)
```

### 12.4 Missing Tools Strategy

`AIAgentConfig.missingToolsConversionStrategy` defines how to handle tool calls for tools not in the registry.

**Part ordering (changed in 1.4.0, #2318):** the default `MissingToolsConversionStrategy.Missing` converts each missing tool's result into a text part. Since 1.4.0, *present* tool results are kept **ahead of** the converted text parts:

```
Message.User(parts = [ Tool.Result(present), Text(converted-missing) ])
```

Previously the text part came first, which made Anthropic models (direct or via Bedrock Converse) reject the whole request with a 400 whenever the model issued parallel calls and only some tools were registered — tool results must open the message answering the assistant turn. The fix lives in the strategy, so it applies to every client; OpenAI-compatible clients already ordered parts this way. If you implement a custom `MissingToolsConversionStrategy`, you own your own ordering.

### 12.5 Best Practices

- **Clear descriptions**: Write clear, concise descriptions for tools and parameters
- **Describe all parameters**: Add `@LLMDescription` to all parameters
- **Use consistent naming**: Use consistent naming conventions for tools and parameters
- **Group related tools**: Group related tools in the same `ToolSet`
- **Return informative results**: Make sure tool return values provide clear information
- **Handle errors gracefully**: Include error handling and return informative error messages
- **Keep tools focused**: Each tool should perform a specific, well-defined task
- **Document defaults**: When parameters have default values, document this in the description
