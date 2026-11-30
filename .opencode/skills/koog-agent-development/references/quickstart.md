> Part of the `koog-agent-development` skill. Source-verified against koog 1.4.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Creating a Weather Search Agent with Functional Strategy in Koog

This guide walks you through creating a Koog agent that searches for weather information, using a **functional strategy** — the quickest way to prototype custom agent logic.

## What is a Functional Strategy?

A functional strategy lets you implement your agent's logic as a regular function. Inside this function, you handle user input, interact with LLMs, call tools if needed, and produce the final output. Compared to graph-based agents, functional strategies offer faster prototyping with the following trade-offs:

- Not easy to visualize
- No state persistence

For a weather search agent, a functional strategy is perfect: the user asks about weather, the agent calls a weather tool, and returns the result.

## Prerequisites

- JDK 17+
- Kotlin 2.2.0+
- Gradle 8.0+ or Maven 3.8+
- An API key from an LLM provider (OpenAI, Anthropic, Google, etc.) or a locally running LLM via Ollama

## Step 1: Add Dependencies

Add the Koog agents package to your project:

=== "Gradle (Kotlin)"

    ```kotlin title="build.gradle.kts"
    dependencies {
        implementation("ai.koog:koog-agents:1.4.0")
    }
    ```

=== "Gradle (Groovy)"

    ```groovy title="build.gradle"
    dependencies {
        implementation 'ai.koog:koog-agents:1.4.0'
    }
    ```

=== "Maven"

    ```xml title="pom.xml"
    <dependency>
        <groupId>ai.koog</groupId>
        <artifactId>koog-agents-jvm</artifactId>
        <version>1.4.0</version>
    </dependency>
    ```

## Step 2: Create a Weather Tool

Tools are how your agent interacts with the outside world — calling APIs, reading data, performing calculations. For weather search, we'll create a tool that fetches weather data.

The simplest approach for JVM projects is to use **annotation-based tools**:

```kotlin
import ai.koog.agents.core.tools.annotations.LLMDescription
import ai.koog.agents.core.tools.annotations.Tool
import ai.koog.agents.core.tools.reflect.ToolSet

class WeatherTools : ToolSet {
    @Tool
    @LLMDescription("Get the weather forecast for the specified city")
    fun getWeatherForecast(
        @LLMDescription("The city name to get the weather forecast for, e.g., 'London', 'New York', 'Tokyo'")
        city: String,
    ): String {
        // Replace this with an actual weather API call (OpenWeatherMap, Open-Meteo, etc.)
        return """
            Weather forecast for $city:
            - Current temperature: 18°C
            - Conditions: Cloudy with possible rain
            - Humidity: 75%
            - Wind speed: 15 km/h
            - Forecast: Rain expected in the evening
        """.trimIndent()
    }
}
```

The `@Tool` annotation marks the function as a tool, and `@LLMDescription` provides descriptions that help the LLM understand when and how to use the tool.

For **multiplatform projects** (non-JVM), use the **class-based tool API** instead, which implements the `Tool<TArgs, TResult>` interface directly. See the [class-based tools documentation](https://koog.ai/docs/tools/class-based-tools) for details.

## Step 3: Create the Functional Strategy

The functional strategy defines the agent's logic as a function. For a weather agent with tools, we need to:

1. Send the user's question to the LLM
2. Loop while the LLM requests tool calls
3. Execute the requested tools and send results back to the LLM
4. Return the final text response

```kotlin
import ai.koog.agents.core.agent.functionalStrategy
import ai.koog.prompt.message.MessagePart

val strategy = functionalStrategy<String, String> { input ->
    // Send the user input to the LLM
    var response = requestLLM(input)

    // Loop while the LLM requests tools
    var toolCalls = response.parts.filterIsInstance<MessagePart.Tool.Call>()
    while (toolCalls.isNotEmpty()) {
        // Execute the tools and return the results
        val results = executeTools(toolCalls)
        // Send the tool results back to the LLM
        response = sendToolResults(results)
        toolCalls = response.parts.filterIsInstance<MessagePart.Tool.Call>()
    }

    // Extract and return the assistant's text content
    response.parts.filterIsInstance<MessagePart.Text>().joinToString("\n") { it.text }
}
```

Key methods available inside the functional strategy:
- `requestLLM(input)` — Sends a message to the LLM and returns the response
- `executeTools(toolCalls)` — Executes the requested tools and returns results
- `sendToolResults(results)` — Sends tool results back to the LLM for further processing

## Step 4: Wire Everything Together

Now create the agent, configure the prompt executor with your LLM provider, register the weather tool, and attach the strategy:

```kotlin
import ai.koog.agents.core.agent.AIAgent
import ai.koog.agents.core.agent.functionalStrategy
import ai.koog.agents.core.tools.ToolRegistry
import ai.koog.agents.core.tools.annotations.LLMDescription
import ai.koog.agents.core.tools.annotations.Tool
import ai.koog.agents.core.tools.reflect.ToolSet
import ai.koog.prompt.message.MessagePart
import ai.koog.prompt.executor.clients.openai.OpenAIModels
import ai.koog.prompt.executor.llms.all.simpleOpenAIExecutor
import kotlinx.coroutines.runBlocking

// 1. Define the weather tool
class WeatherTools : ToolSet {
    @Tool
    @LLMDescription("Get the weather forecast for the specified city")
    fun getWeatherForecast(
        @LLMDescription("The city name, e.g., 'London', 'New York'")
        city: String,
    ): String {
        return "Weather for $city: 18°C, Cloudy, Rain expected in the evening"
    }
}

// 2. Register the tool
val toolRegistry = ToolRegistry {
    tool(WeatherTools()::getWeatherForecast)
}

// 3. Define the functional strategy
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

// 4. Create the agent
val weatherAgent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    llmModel = OpenAIModels.Chat.GPT4o,
    toolRegistry = toolRegistry,
    strategy = strategy
)

// 5. Run the agent
fun main() = runBlocking {
    val result = weatherAgent.run("What's the weather in Paris today?")
    println(result)
}
```

## How It Works

The agent follows this flow:

1. **User input** → The user asks "What's the weather in Paris today?"
2. **LLM call** → The LLM receives the question and decides to call `getWeatherForecast` with `city = "Paris"`
3. **Tool execution** → The agent executes the tool, which returns the weather data for Paris
4. **Results back to LLM** → The tool results are sent back to the LLM
5. **Final response** → The LLM formats the weather data into a natural language answer

## Using Ollama (Local LLM)

If you prefer to run a local LLM via Ollama instead of an API key:

```kotlin
import ai.koog.prompt.executor.llms.all.simpleOllamaAIExecutor
import ai.koog.prompt.executor.ollama.client.OllamaModels

val weatherAgent = AIAgent(
    promptExecutor = simpleOllamaAIExecutor(),
    llmModel = OllamaModels.Meta.LLAMA_3_2,
    toolRegistry = toolRegistry,
    strategy = strategy
)
```

## Adding a System Prompt

Give the agent a system prompt to define its role and behavior:

```kotlin
val weatherAgent = AIAgent(
    promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY")),
    llmModel = OpenAIModels.Chat.GPT4o,
    systemPrompt = "You are a helpful weather assistant. Always use the weather tool to get accurate forecasts.",
    toolRegistry = toolRegistry,
    strategy = strategy
)
```

## Next Steps

- Learn about [graph-based agents](https://koog.ai/docs/agents/graph-based-agents) for more complex workflows with state persistence
- Explore [annotation-based tools](https://koog.ai/docs/tools/annotation-based-tools) for JVM or [class-based tools](https://koog.ai/docs/tools/class-based-tools) for multiplatform projects
- Check out the [weather agent example](https://github.com/koog-ai/koog/tree/develop/examples/demo-compose-app/commonApp/src/commonMain/kotlin/com/jetbrains/example/koog/compose/agents/weather/) in the Koog repository for a complete implementation using the Open-Meteo API
- Add [chat memory](https://koog.ai/docs/features/chat-memory) for conversational agents that remember context across turns
