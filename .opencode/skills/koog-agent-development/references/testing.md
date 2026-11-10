> Part of the `koog-agent-development` skill. Source-verified against koog 1.3.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Agent Testing in Koog — Deep Dive

A comprehensive guide to testing AI agents built with the Koog framework, covering unit testing, graph structure testing, streaming, integration testing, and external evaluation libraries.

---

## Table of Contents

1. [Overview](#overview)
2. [Testing Infrastructure](#testing-infrastructure)
3. [Mocking LLM Responses](#mocking-llm-responses)
4. [Mocking Tool Calls](#mocking-tool-calls)
5. [Testing Graph Structure](#testing-graph-structure)
6. [Testing Node Behavior](#testing-node-behavior)
7. [Testing Edge Connections](#testing-edge-connections)
8. [Streaming Tests](#streaming-tests)
9. [CapturingLLMClient — Test Double](#capturingllmclient---test-double)
10. [Integration Testing](#integration-testing)
11. [Event Handler Testing](#event-handler-testing)
12. [External Evaluation Libraries](#external-evaluation-libraries)
13. [Best Practices](#best-practices)

---

## Overview

Koog provides a comprehensive testing framework through the `agents-test` module. The testing infrastructure supports:

- **Deterministic LLM mocking** — No real API calls needed for unit tests
- **Tool mocking** — Simulate tool behavior with configurable responses
- **Graph structure testing** — Verify agent pipeline topology and node connectivity
- **Node behavior testing** — Assert input/output behavior of individual nodes
- **Edge connection testing** — Verify conditional routing between nodes
- **Streaming support** — Test streaming responses via mock executors
- **Integration testing** — Full agent runs against real LLM providers

### Setting Up Test Dependencies

```kotlin
// build.gradle.kts
dependencies {
    testImplementation("ai.koog:agents-test:LATEST_VERSION")
    testImplementation(kotlin("test"))
}
```

---

## Testing Infrastructure

The `agents-test` module provides several key testing utilities:

| Component | Purpose |
|-----------|---------|
| `MockPromptExecutor` | Mock LLM implementation supporting exact, partial, conditional, and default matching |
| `MockExecutorBuilder` | Fluent Java/Kotlin builder for creating mock executors |
| `getMockExecutor` | Top-level Kotlin function for creating mock executors |
| `TestingFeature` | Graph testing feature enabling `testGraph`, `assertNodes`, `assertEdges` |
| `CapturingLLMClient` | Test double that captures inputs and returns predefined responses |
| `MockEnvironment` | Mock `AIAgentEnvironment` for standalone tool testing |
| `DummyAIAgentContext` | Dummy context for testing tools outside an agent |

---

## Mocking LLM Responses

The `getMockExecutor` function creates a mock prompt executor that returns predefined responses based on input patterns.

### Basic Mock Setup

```kotlin
val mockLLMApi = getMockExecutor {
    // Mock a simple text response
    mockLLMAnswer("Hello!") onRequestContains "Hello"

    // Mock a default response for unmatched inputs
    mockLLMAnswer("I don't know how to answer that.").asDefaultResponse
}
```

### Response Matching Strategies

| Matcher | Description |
|---------|-------------|
| `onRequestContains(pattern)` | Matches when the request contains the pattern (substring match) |
| `onRequestEquals(pattern)` | Matches when the request exactly equals the pattern |
| `onCondition { predicate }` | Matches when the predicate function returns `true` |
| `asDefaultResponse` | Sets as the fallback response when no other match is found |

### Mocking Tool Call Responses

```kotlin
val mockLLMApi = getMockExecutor {
    // Mock the LLM to call a specific tool
    mockLLMToolCall(CreateTool, CreateTool.Args("solve")) onRequestEquals "Solve task"

    // Mock a text response
    mockLLMAnswer("Done!") onRequestContains "Done"
}
```

## Mocking Tool Calls

You can configure tool behavior within the mock executor to simulate different tool responses.

### Simple Return Value

```kotlin
// Simplest form — returns a value directly
mockTool(PositiveToneTool) alwaysReturns "The text has a positive tone."
```

### With Side Effects

```kotlin
// Use alwaysTells when you need to perform additional actions
mockTool(NegativeToneTool) alwaysTells {
    println("Negative tone tool called")
    "The text has a negative tone."
}
```

### Exact Argument Matching

```kotlin
// Returns a specific result for exact argument match
mockTool(AnalyzeTool) returns "Detailed analysis" onArguments AnalyzeTool.Args("analyze deeply")
```

### Conditional Argument Matching

```kotlin
// Returns results based on custom argument conditions
mockTool(SearchTool) returns "Found results" onArgumentsMatching { args ->
    args.query.contains("important")
}
```

### Tool Mock DSL Reference

| DSL Method | Description |
|------------|-------------|
| `alwaysReturns(value)` | Always returns the specified value |
| `alwaysTells { block }` | Always returns the string result of the block (useful for side effects) |
| `returns(value) onArguments(args)` | Returns value when arguments match exactly |
| `returns(value) onArgumentsMatching { predicate }` | Returns value when predicate matches |

---

## Testing Graph Structure

The `TestingFeature` enables structural testing of agent graphs. Enable it with `withTesting()` in the agent builder.

### Basic Structure Testing

```kotlin
AIAgent(
    promptExecutor = mockLLMApi,
    toolRegistry = toolRegistry,
    llmModel = llmModel,
) {
    testGraph<String, String>("test") {
        val firstSubgraph = assertSubgraphByName<String, String>("first")
        val secondSubgraph = assertSubgraphByName<String, String>("second")

        // Assert subgraph connections
        assertEdges {
            startNode() alwaysGoesTo firstSubgraph
            firstSubgraph alwaysGoesTo secondSubgraph
            secondSubgraph alwaysGoesTo finishNode()
        }

        // Verify a specific subgraph
        verifySubgraph(firstSubgraph) {
            val start = startNode()
            val finish = finishNode()

            // Assert nodes by name
            val askLLM = assertNodeByName<String, Message.Assistant>("callLLM")
            val callTool = assertNodeByName<ToolCalls, ReceivedToolResults>("executeTool")

            // Assert node reachability
            assertReachable(start, askLLM)
            assertReachable(askLLM, callTool)
        }
    }
}
```

### Graph Testing DSL Reference

| DSL Method | Description |
|------------|-------------|
| `testGraph<I, O>(name) { }` | Tests the graph structure of an agent |
| `assertSubgraphByName<I, O>(name)` | Asserts a subgraph exists with the given name |
| `verifySubgraph(subgraph) { }` | Tests a specific subgraph's internals |
| `startNode()` | Gets the start node reference |
| `finishNode()` | Gets the finish node reference |
| `assertNodeByName<I, O>(name)` | Asserts a node exists with the given name |
| `assertReachable(from, to)` | Asserts a path exists from one node to another |

---

## Testing Node Behavior

Verify that nodes produce expected outputs for given inputs.

### Basic Node Testing

```kotlin
assertNodes {
    // Test basic text responses
    askLLM withInput "Hello" outputs assistantMessage("Hello!")

    // Test tool call responses
    askLLM withInput "Solve task" outputs assistantMessage(CreateTool, CreateTool.Args("solve"))
}
```

### Testing Tool Execution Nodes

```kotlin
assertNodes {
    callTool withInput ToolCalls(listOf(toolCallMessagePart(
        SolveTool,
        SolveTool.Args("solve")
    ))) outputs ReceivedToolResults(listOf(toolResult(
        SolveTool, SolveTool.Args("solve"), "solved"
    )))
}
```

### Advanced Node Testing with Structured Data

```kotlin
assertNodes {
    // Test with different inputs to the same node
    askLLM withInput "Simple query" outputs assistantMessage("Simple response")

    // Test with complex parameters
    askLLM withInput "Complex query with parameters" outputs assistantMessage(
        AnalyzeTool,
        AnalyzeTool.Args(query = "parameters", depth = 3)
    )

    // Test complex tool call with structured result
    callTool withInput ToolCalls(listOf(toolCallMessagePart(
        AnalyzeTool,
        AnalyzeTool.Args(query = "complex", depth = 5)
    ))) outputs ReceivedToolResults(listOf(toolResult(
        AnalyzeTool,
        AnalyzeTool.Args(query = "complex", depth = 5),
        AnalyzeTool.Result(
            analysis = "Detailed analysis",
            confidence = 0.95,
            metadata = mapOf("source" to "database", "timestamp" to "2023-06-15")
        )
    )))
}
```

---

## Testing Edge Connections

Verify that the agent's graph correctly routes outputs from one node to the appropriate next node.

### Basic Edge Testing

```kotlin
assertEdges {
    // Test text message routing
    askLLM withOutput assistantMessage("Hello!") goesTo giveFeedback

    // Test tool call routing
    askLLM withOutput assistantMessage(CreateTool, CreateTool.Args("solve")) goesTo callTool
}
```

### Conditional Routing

```kotlin
assertEdges {
    // Different text responses route to different nodes
    askLLM withOutput assistantMessage("Need more information") goesTo askForInfo
    askLLM withOutput assistantMessage("Ready to proceed") goesTo processRequest
}
```

### Advanced Edge Testing with Structured Data

```kotlin
assertEdges {
    // Route based on confidence level
    callTool withOutput ReceivedToolResults(listOf(toolResult(
        AnalyzeTool,
        AnalyzeTool.Args(query = "parameters", depth = 3),
        AnalyzeTool.Result(analysis = "Complete", confidence = 0.9)
    ))) goesTo finish

    callTool withOutput ReceivedToolResults(listOf(toolResult(
        AnalyzeTool,
        AnalyzeTool.Args(query = "parameters", depth = 3),
        AnalyzeTool.Result(analysis = "Uncertain", confidence = 0.3)
    ))) goesTo verifyResult
}
```

### Edge Testing DSL Reference

| DSL Method | Description |
|------------|-------------|
| `node withOutput output goesTo targetNode` | Asserts conditional edge for specific output |
| `node alwaysGoesTo targetNode` | Asserts unconditional edge |

---

## Streaming Tests

Koog supports testing streaming responses through both `MockPromptExecutor` and `CapturingLLMClient`.

### Mock Streaming with MockPromptExecutor

The `MockPromptExecutor` supports streaming responses that match the same pattern-matching strategies as non-streaming responses:

```kotlin
val mockLLMApi = getMockExecutor {
    // Mock a streaming response
    val frames = listOf(
        StreamFrame.ContentChunk("Hello"),
        StreamFrame.ContentChunk(" "),
        StreamFrame.ContentChunk("world"),
        StreamFrame.ContentChunk("!"),
        StreamFrame.Done
    )

    // Match streaming responses the same way as non-streaming
    mockLLMAnswer("Hello world!").asDefaultResponse
}
```

The `executeStreaming` method in `MockPromptExecutor` converts the matched `Message.Assistant` response into `StreamFrame` objects automatically using the `toStreamFrames()` extension.

### Streaming with CapturingLLMClient

`CapturingLLMClient` provides fine-grained control over streaming chunks:

```kotlin
val frames = listOf(
    StreamFrame.ContentChunk("Hello"),
    StreamFrame.ContentChunk(" world"),
    StreamFrame.ContentChunk("!"),
    StreamFrame.Done
)

val client = CapturingLLMClient(
    executeResponse = Message.Assistant("Hello world!"),
    streamingChunks = frames
)

// Use in a test
val executor = SingleLLMPromptExecutor(client)
val agent = AIAgent(
    promptExecutor = executor,
    toolRegistry = toolRegistry,
    llmModel = OpenAIModels.Chat.GPT4o,
) {
    withTesting()
}

// After running, verify the captured inputs
assertEquals(expectedPrompt, client.lastStreamingPrompt)
assertEquals(expectedModel, client.lastStreamingModel)
```

### Testing Streaming Agent Runs

```kotlin
@Test
fun testStreamingAgent() = runTest {
    val frames = listOf(
        StreamFrame.ContentChunk("Processing..."),
        StreamFrame.ContentChunk(" Done!"),
        StreamFrame.Done
    )

    val client = CapturingLLMClient(
        executeResponse = Message.Assistant("Processing... Done!"),
        streamingChunks = frames
    )

    val executor = SingleLLMPromptExecutor(client)
    val agent = AIAgent(
        promptExecutor = executor,
        toolRegistry = toolRegistry,
        llmModel = OpenAIModels.Chat.GPT4o,
    ) {
        withTesting()
    }

    agent.run("Process this")

    // Verify the streaming prompt was captured
    client.lastStreamingPrompt?.let { prompt ->
        assertTrue(prompt.toString().contains("Process this"))
    }
}
```

---

## CapturingLLMClient — Test Double

`CapturingLLMClient` is a comprehensive test double implementation of `LLMClient` that captures all inputs and returns predefined responses.

### Constructor Parameters

| Parameter | Description |
|-----------|-------------|
| `executeResponse` | `Message.Assistant` returned from `execute()` |
| `streamingChunks` | `List<StreamFrame>` emitted from `executeStreaming()` |
| `choices` | `LLMChoice` returned from `executeMultipleChoices()` |
| `moderationResult` | `ModerationResult` returned from `moderate()` |
| `embedResult` | `List<Double>` returned from `embed()` for single input |
| `batchEmbedResult` | `List<List<Double>>` returned from `embed()` for batch input |
| `llmProvider` | `LLMProvider` associated with the client (default: `OpenAI`) |

### Captured Properties

| Property | Captured From |
|----------|--------------|
| `lastExecutedPrompt` | Last `Prompt` passed to `execute()` |
| `lastExecutedModel` | Last `LLModel` passed to `execute()` |
| `lastExecutedTools` | Last `List<ToolDescriptor>` passed to `execute()` |
| `lastStreamingPrompt` | Last `Prompt` passed to `executeStreaming()` |
| `lastStreamingModel` | Last `LLModel` passed to `executeStreaming()` |
| `lastChoicesPrompt` | Last `Prompt` passed to `executeMultipleChoices()` |
| `lastModerationPrompt` | Last `Prompt` passed to `moderate()` |
| `lastEmbeddingText` | Last text passed to `embed()` |
| `lastBatchEmbeddingInput` | Last batch input passed to `embed()` |

### Usage Example

```kotlin
val client = CapturingLLMClient(
    executeResponse = Message.Assistant("Test response"),
    streamingChunks = listOf(StreamFrame.ContentChunk("Stream"), StreamFrame.Done),
    moderationResult = ModerationResult(isHarmful = false, categories = emptyMap()),
    embedResult = listOf(0.1, 0.2, 0.3),
    batchEmbedResult = listOf(listOf(0.1, 0.2), listOf(0.3, 0.4))
)

// After agent execution, assert captured inputs
assertEquals(expectedPrompt, client.lastExecutedPrompt)
assertEquals(expectedModel, client.lastExecutedModel)
```

---

## Integration Testing

Integration tests run agents against real LLM providers. Koog's `integration-tests` module demonstrates the patterns.

### Running Integration Tests

```bash
# Run all integration tests
./gradlew jvmIntegrationTest

# Run integration tests from a specific module
./gradlew :integration-tests:jvmIntegrationTest

# Run a specific test class
./gradlew :integration-tests:jvmIntegrationTest --tests "ai.koog.integration.tests.AIAgentIntegrationTest"
```

### Required API Tokens

Integration tests require API keys set as environment variables:

| Variable | Provider |
|----------|----------|
| `ANTHROPIC_API_TEST_KEY` | Anthropic Claude |
| `DEEPSEEK_API_TEST_KEY` | DeepSeek |
| `GEMINI_API_TEST_KEY` | Google Gemini |
| `MISTRAL_AI_API_TEST_KEY` | MistralAI |
| `OPEN_AI_API_TEST_KEY` | OpenAI |
| `OPEN_ROUTER_API_TEST_KEY` | OpenRouter |

You can create an `env.properties` file (gitignored) using `integration-tests/env.template.properties` as a template.

### Skipping Specific Providers

```bash
# Skip tests for specific providers
./gradlew :integration-tests:jvmIntegrationTest -Dskip.llm.providers=openai,anthropic
```

### Ollama Tests

```bash
# Run Ollama tests (uses Docker container)
./gradlew jvmOllamaTest

# Run specific Ollama test
./gradlew :integration-tests:jvmOllamaTest --tests "ai.koog.integration.tests.OllamaClientIntegrationTest.ollama_test execute simple prompt"
```

Requires `OLLAMA_IMAGE_URL` environment variable (e.g., `ollama/ollama:latest`).

### Integration Test Patterns

The integration tests in the `integration-tests` module cover:

- **AIAgentIntegrationTest** — Full agent runs with real LLMs, including tool use, history compression, reasoning, and parameterized tests across multiple models
- **AIAgentMultipleLLMIntegrationTest** — Agents using multiple LLM providers
- **AIAgentBuilderIntegrationTest** — Testing the agent builder API
- **OllamaAgentIntegrationTest** — Local LLM testing with Ollama
- **ExecutorIntegrationTests** — Testing individual LLM clients (Anthropic, Bedrock, DeepSeek, Google, Mistral, Ollama, OpenAI)
- **FeatureIntegrationTests** — Testing agent features (LTM, STM, OpenTelemetry, MCP)
- **ACPProtocolTest** — Agent Client Protocol testing

### Test Base Pattern

Integration tests use a base class (`AIAgentTestBase`) that provides:
- Model parameterization across providers
- Event capture and tracing
- Retry utilities for flaky tests
- Shared test fixtures

---

## Event Handler Testing

Use `EventHandler` to capture and verify agent lifecycle events during tests:

```kotlin
val toolCalls = mutableListOf<String>()
var result: String? = null

val eventHandler = EventHandler {
    onToolCallStarting { eventContext ->
        println("[DEBUG] Tool called: ${eventContext.toolName}")
        toolCalls.add(eventContext.toolName)
    }

    onAgentCompleted { eventContext ->
        result = eventContext.result
    }

    onAgentExecutionFailed { eventContext ->
        println("[ERROR] ${eventContext.error.message}")
    }
}

val agent = AIAgent(
    promptExecutor = mockLLMApi,
    toolRegistry = toolRegistry,
    strategy = strategy,
    eventHandler = eventHandler,
    agentConfig = agentConfig,
) {
    withTesting()
}

agent.run("input")
assertEquals("expected", result)
assertEquals(listOf("toolName"), toolCalls)
```

### Available Event Hooks

| Hook | Fires When |
|------|-----------|
| `onToolCallStarting` | Before a tool is executed |
| `onToolCallFinished` | After a tool completes |
| `onAgentCompleted` | Agent execution completes successfully |
| `onAgentExecutionFailed` | Agent execution fails with an error |
| `onLLMRequest` | Before an LLM request is made |
| `onLLMResponse` | After receiving an LLM response |

---

## External Evaluation Libraries

Beyond Koog's built-in testing framework, several external libraries help evaluate AI agent quality.

### Dokimos — Kotlin/Java LLM Evaluation Framework

**Dokimos** is the primary evaluation framework for Kotlin and Java, with native support for Koog.

- **Repository**: `dokimos-dev/dokimos` on GitHub
- **Purpose**: LLM evaluation framework for Java & Kotlin
- **Integration**: Works with Koog, LangChain4j, Spring AI, and any LLM client
- **JUnit Integration**: Run evaluations as parameterized tests
- **Built-in Evaluators**: Hallucination detection, faithfulness, contextual relevance, LLM-as-judge
- **Agent Evaluation**: Tool call validation, task completion, argument hallucination detection, tool reliability
- **Cost & Latency Tracking**: Per-call tokens, cost, and latency with pluggable `PriceTable`
- **Custom Evaluators**: Build custom metrics by extending `BaseEvaluator` or using `LLMJudgeEvaluator`
- **Experiment Tracking**: Aggregate results, calculate pass rates, export to JSON/HTML/Markdown/CSV

```kotlin
// Example Dokimos usage with Koog
val evaluator = HallucinationEvaluator(llmClient = openAiClient)
val result = evaluator.evaluate(
    input = "What is the capital of France?",
    output = agent.run("What is the capital of France?"),
    reference = "Paris"
)
```

### DeepEval — Python-Based Evaluation Framework

**DeepEval** is a popular Python evaluation framework with 50+ metrics.

- **Repository**: `confident-ai/deepeval` on GitHub
- **Purpose**: pytest-native testing for LLM apps, agents, RAG, and chatbots
- **Metrics**: G-Eval, task completion, answer relevancy, hallucination, bias, toxicity
- **Agent Evaluation**: Full trajectory evaluation across every decision and action
- **CI/CD Integration**: Native pytest integration for CI pipelines
- **Note**: Python-based; would require a bridge layer or separate test harness for Koog agents

### Ragas — RAG Evaluation Library

**Ragas** focuses on RAG (Retrieval-Augmented Generation) quality evaluation.

- **Metrics**: Faithfulness, answer relevancy, context precision, context recall
- **Best for**: Evaluating retrieval quality and grounding
- **Note**: Python-based, reference-free metrics

### TruLens — OpenTelemetry-Based Tracing

**TruLens** combines RAG metrics with OpenTelemetry-based tracing.

- **Features**: Span-level pipeline diagnostics, Agent GPA-style metrics
- **Best for**: Snowflake teams and deep pipeline tracing

### Anthropic Evals

Anthropic publishes evaluation best practices and benchmarks for agentic systems, including "Demystifying evals for AI agents" (2026).

---

## Best Practices

### Test Pyramid for Koog Agents

```
        /\
       /  \      Integration Tests (real LLMs)
      /----\
     /      \    Mock-Based Unit Tests (getMockExecutor, CapturingLLMClient)
    /--------\
   /          \  Graph Structure Tests (testGraph, assertNodes, assertEdges)
  /------------\
 /              \ Tool Unit Tests (MockEnvironment, DummyAIAgentContext)
/________________\
```

1. **Tool Unit Tests**: Test individual tools with `MockEnvironment` and `DummyAIAgentContext`
2. **Graph Structure Tests**: Verify agent pipeline topology without running the agent
3. **Mock-Based Unit Tests**: Test agent behavior with deterministic mock LLM responses
4. **Integration Tests**: Run against real LLMs for end-to-end verification

### Key Guidelines

- **Always mock LLMs in unit tests** — Use `getMockExecutor` for deterministic, fast tests
- **Use `withTesting()` for graph assertions** — Enable the `TestingFeature` for structural tests
- **Capture events with `EventHandler`** — Track tool calls, results, and errors during tests
- **Use `CapturingLLMClient` for input verification** — Assert that correct prompts and models are sent
- **Run integration tests selectively** — Use `-Dskip.llm.providers` to skip providers you don't have keys for
- **Use Dokimos for quality evaluation** — Add hallucination, faithfulness, and relevance checks
- **Follow quality gates** — Ensure `./gradlew build` passes before submitting changes
- **Name test functions as `testXxx`** — Follow Koog's naming convention
- **Use `runTest` for coroutine tests** — Wrap agent execution in `runTest { }`

### Complete Testing Example

```kotlin
@Test
fun testToneAgent() = runTest {
    // 1. Set up tracking
    val toolCalls = mutableListOf<String>()
    var result: String? = null

    // 2. Create tool registry
    val toolRegistry = ToolRegistry {
        tool(SayToUser)
        with(ToneTools) { tools() }
    }

    // 3. Create event handler for tracking
    val eventHandler = EventHandler {
        onToolCallStarting { toolCalls.add(it.toolName) }
        onAgentCompleted { result = it.result }
    }

    // 4. Create mock LLM executor
    val mockLLMApi = getMockExecutor(toolRegistry, eventHandler) {
        mockLLMToolCall(PositiveToneTool, ToneTool.Args("I love this!"))
            onRequestEquals "I love this!"
        mockLLMAnswer("The text has a positive tone.")
            onRequestContains "positive tone"
        mockLLMAnswer("I don't know.").asDefaultResponse

        mockTool(PositiveToneTool) alwaysTells { "The text has a positive tone." }
    }

    // 5. Create agent with testing enabled
    val agent = AIAgent(
        promptExecutor = mockLLMApi,
        toolRegistry = toolRegistry,
        strategy = toneStrategy("tone_analysis"),
        eventHandler = eventHandler,
        agentConfig = AIAgentConfig(
            prompt = prompt("test-agent") { system("Analyze tone") },
            model = mockk<LLModel>(relaxed = true),
        ),
    ) {
        withTesting()
    }

    // 6. Run and assert
    agent.run("I love this!")
    assertEquals("The text has a positive tone.", result)
    assertEquals(1, toolCalls.size)
}
```

---

## Troubleshooting

### Mock executor always returns the default response
Check that your pattern matching is correct. Patterns are case-sensitive and must match exactly as specified.

### Tool calls are not being intercepted
Ensure:
1. The tool registry is properly set up
2. The tool names match exactly
3. The tool actions are configured correctly

### Graph assertions are failing
1. Verify that node names are correct
2. Check that the graph structure matches your expectations
3. Use `startNode()` and `finishNode()` for correct entry and exit points

### Tests fail in CI but pass locally
Check that environment variables for API keys are set correctly in CI. Use `-Dskip.llm.providers` to skip unavailable providers.
