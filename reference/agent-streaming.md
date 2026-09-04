# Agent Streaming: A Deep Dive

This guide covers everything about setting up LLM streaming in the Koog framework — from the core `StreamFrame` types through agent strategies, event handlers, and Ktor servers — and how to display streamed data in a Compose Multiplatform frontend.

## 1. Why Stream?

Streaming gives you:

- **Real-time UI updates** — render assistant text as it arrives instead of waiting for a full response
- **Tool call detection** — see tool invocations live as the LLM builds them
- **Reasoning visibility** — access model reasoning (e.g., Chain-of-Thought) incrementally
- **Better perceived performance** — users see output immediately, reducing wait anxiety
- **Structured output on the fly** — parse Markdown, JSON, or custom formats as chunks arrive

---

## 2. StreamFrame — The Core Type

Every streaming response is a `Flow<StreamFrame>`. `StreamFrame` is a sealed interface with two categories of frames plus an end marker:

```
StreamFrame
├── DeltaFrame (incremental/partial content)
│   ├── TextDelta(text, index)              — incremental assistant text
│   ├── ReasoningDelta(id, text, summary)   — incremental reasoning
│   └── ToolCallDelta(id, name, content)    — partial tool invocation
├── CompleteFrame (full content)
│   ├── TextComplete(text, index)            — complete assistant text
│   ├── ReasoningComplete(id, content, ...)  — full reasoning with summary
│   └── ToolCallComplete(id, name, content) — complete tool call
└── End(finishReason, metaInfo)              — end-of-stream marker
```

| Frame Type | When it arrives | Best used for |
|---|---|---|
| `TextDelta` | As text streams in | Real-time UI display |
| `ReasoningDelta` | As reasoning streams in | Showing model's thinking process |
| `ToolCallDelta` | As tool args build up | Watching tool construction live |
| `TextComplete` | After all text deltas | Final processing, message history |
| `ReasoningComplete` | After all reasoning deltas | Storing full reasoning trace |
| `ToolCallComplete` | After all tool deltas | Executing tools, parsing JSON args |
| `End` | Last frame in the stream | Cleanup, metadata, finish reason |

### 2.1 Consuming Frames Directly

The most general approach — react to each frame kind:

```kotlin
import ai.koog.prompt.streaming.StreamFrame

llm.writeSession {
    appendPrompt { user("Tell me a joke.") }

    val stream = requestLLMStreaming() // Flow<StreamFrame>

    stream.collect { frame ->
        when (frame) {
            is StreamFrame.TextDelta -> print(frame.text)
            is StreamFrame.ReasoningDelta -> {
                frame.text?.let { print("[Thinking] $it") }
                frame.summary?.let { print("[Summary] $it") }
            }
            is StreamFrame.ToolCallComplete -> {
                println("\n🔧 Tool: ${frame.name} args=${frame.content}")
                // Lazily parse JSON: val json = frame.contentJson
            }
            is StreamFrame.End -> println("\n[END] reason=${frame.finishReason}")
            else -> {} // TextComplete, ToolCallDelta, ReasoningComplete
        }
    }
}
```

### 2.2 Extracting Plain Text Only

If you only care about the final text, use helper extensions:

```kotlin
import ai.koog.prompt.streaming.filterTextOnly
import ai.koog.prompt.streaming.collectText

// Get a Flow<String> of text deltas only
val textFlow = stream.filterTextOnly()

// Collect all text into a single string
val fullText = stream.collectText()
```

### 2.3 Converting Frames to Message.Assistant

Collapse a stream into a `Message.Assistant` for downstream use:

```kotlin
import ai.koog.prompt.streaming.toMessageResponse
import kotlinx.coroutines.flow.toList

val stream = requestLLMStreaming()
val assistantMessage = stream.toList().toMessageResponse()
```

This collects all complete frames into one `Message.Assistant` with `MessagePart.Text`, `MessagePart.Reasoning`, and `MessagePart.Tool.Call` parts.

### 2.4 Raw String Streaming with Structure Definitions

For structured output (Markdown, JSON schemas), pass a `StructureDefinition`:

```kotlin
import ai.koog.prompt.structure.markdown.MarkdownStructureDefinition

val mdDefinition = MarkdownStructureDefinition("book_list", schema = { /*...*/ })

llm.writeSession {
    appendPrompt { user("List the top 10 books.") }
    val markdownStream = requestLLMStreaming(mdDefinition).filterTextOnly()
    markdownStream.collect { chunk ->
        println("Chunk: $chunk")
    }
}
```

---

## 3. Streaming in Agent Strategies

### 3.1 The Streaming Node DSL

`nodeLLMRequestStreaming()` creates a graph node that requests streaming from the LLM and outputs a `Flow<StreamFrame>`:

```kotlin
import ai.koog.agents.core.dsl.builder.strategy
import ai.koog.agents.core.dsl.builder.node
import ai.koog.agents.core.dsl.extension.nodeLLMRequestStreaming
import ai.koog.agents.core.dsl.extension.nodeLLMSendToolResultsStreaming
import ai.koog.agents.core.dsl.extension.nodeExecuteTools
import ai.koog.agents.core.dsl.extension.onToolCalls
import ai.koog.agents.core.dsl.extension.onTextMessage
import ai.koog.prompt.streaming.StreamFrame
import ai.koog.prompt.streaming.toMessageResponse
import kotlinx.coroutines.flow.toList

val strategy = strategy<String, String>("streaming_with_tools") {
    val callLLM by nodeLLMRequestStreaming().transform { stream ->
        stream.toList().toMessageResponse()
    }

    val sendToolResults by nodeLLMSendToolResultsStreaming().transform { stream ->
        stream.toList().toMessageResponse()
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

This pattern — `nodeLLMRequestStreaming` → `executeTools` → `nodeLLMSendToolResultsStreaming` — forms the core streaming loop with tool support.

### 3.2 Custom Transform on Streaming Node

Transform the `Flow<StreamFrame>` into any type:

```kotlin
val strategy = strategy<String, String>("streaming_transform") {
    val streamNode by nodeLLMRequestStreaming<String> { stream ->
        stream.filterTextOnly() // Transform to Flow<String>
    }

    val processText by node<Flow<String>, String> { textFlow ->
        textFlow.collect { chunk -> print(chunk) }
        "done"
    }

    edge(nodeStart forwardTo streamNode)
    edge(streamNode forwardTo processText)
    edge(processText forwardTo nodeFinish)
}
```

### 3.3 Full Streaming Agent with Tools and Event Handlers

The canonical pattern for a streaming agent with live updates:

```kotlin
import ai.koog.agents.core.agent.AIAgent
import ai.koog.agents.features.eventHandler.feature.handleEvents

val agent = AIAgent(
    promptExecutor = executor,
    strategy = strategy<String, String>("streaming_loop") {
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
    },
    installFeatures = {
        handleEvents {
            onLLMStreamingStarting { ctx ->
                println("📡 Streaming started with model ${ctx.model}")
            }
            onLLMStreamingFrameReceived { ctx ->
                when (val frame = ctx.streamFrame) {
                    is StreamFrame.TextDelta -> print(frame.text)
                    is StreamFrame.ReasoningDelta -> {
                        frame.text?.let { println("[Reasoning] $it") }
                    }
                    is StreamFrame.ToolCallComplete -> {
                        println("🔧 Tool call: ${frame.name}(${frame.content})")
                    }
                    is StreamFrame.End -> println("\n✅ Stream ended: ${frame.finishReason}")
                    else -> {}
                }
            }
            onLLMStreamingFailed { ctx ->
                println("❌ Streaming error: ${ctx.error.message}")
            }
            onLLMStreamingCompleted { ctx ->
                println("🏁 Streaming completed")
            }
        }
    }
)
```

---

## 4. Streaming Event Lifecycle

The `handleEvents` feature provides four streaming-specific hooks:

| Hook | Context Class | When it fires |
|------|--------------|---------------|
| `onLLMStreamingStarting` | `LLMStreamingStartingContext` | Before the streaming request begins |
| `onLLMStreamingFrameReceived` | `LLMStreamingFrameReceivedContext` | For each `StreamFrame` emitted |
| `onLLMStreamingFailed` | `LLMStreamingFailedContext` | If an error occurs during streaming |
| `onLLMStreamingCompleted` | `LLMStreamingCompletedContext` | After streaming finishes normally |

Each context provides `runId`, `prompt`, `model`, `context` (full `AIAgentContext`), and `executionInfo`.
`LLMStreamingFrameReceivedContext` additionally provides `streamFrame: StreamFrame` — the actual frame data.

The feature also emits serializable event objects (`LLMStreamingStartingEvent`, `LLMStreamingFrameReceivedEvent`, etc.) for logging and tracing.

---

## 5. Streaming via Ktor Server (SSE)

For web applications, stream LLM responses through a Ktor endpoint:

```kotlin
fun Application.module() {
    install(SSE)
    val promptExecutor = simpleOpenAIExecutor(System.getenv("OPENAI_API_KEY"))

    routing {
        post("/stream") {
            val request = call.receiveText()
            call.response.header("Content-Type", "text/plain; charset=UTF-8")

            call.respondOutputStream {
                val agent = createStreamingAgent(promptExecutor) { text ->
                    write(text.toByteArray(Charsets.UTF_8))
                    flush()
                }
                val result = agent.run(request)
            }
        }
    }
}

fun createStreamingAgent(
    executor: PromptExecutor,
    sendChunk: suspend (String) -> Unit,
): AIAgent<String, String> {
    val strategy = strategy<String, String>("stream-strategy") {
        val processStream by node<Flow<StreamFrame>, String> { input ->
            val totalText = StringBuilder()
            input.filterIsInstance<StreamFrame.TextDelta>().collect { frame ->
                sendChunk(frame.text)       // Send chunk immediately
                totalText.append(frame.text) // Accumulate for final result
            }
            totalText.toString()
        }
        val requestLLM by nodeLLMRequestStreaming()

        edge(nodeStart forwardTo requestLLM)
        edge(requestLLM forwardTo processStream)
        edge(processStream forwardTo nodeFinish)
    }

    return GraphAIAgent(
        promptExecutor = executor,
        agentConfig = AIAgentConfig(
            prompt = prompt("assistant") { system { +"You are a helpful assistant." } },
            model = OpenAIModels.Chat.GPT4o,
        ),
        strategy = strategy,
    )
}
```

Clients consume this via `fetch` with `response.body.getReader()` or an SSE library.

---

## 6. Compose Multiplatform Frontend — Displaying Streamed Data

### 6.1 Architecture Overview

The recommended pattern for a Compose Multiplatform chat UI with streaming:

```mermaid
flowchart TD
    A[ChatScreen] -->|collectAsState| B[ViewModel]
    B -->|StateFlow<UiState>| C[MutableStateFlow]
    B -->|launch coroutine| D[runAgent()]
    D -->|agent.run(input)| E[AIAgent]
    E -->|handleEvents| F[onLLMStreamingFrameReceived]
    F -->|update StateFlow| C
    C -->|recompose| A
```

### 6.2 UI State and Message Types

```kotlin
data class ChatUiState(
    val title: String = "Chat",
    val messages: List<Message> = emptyList(),
    val inputText: String = "",
    val isInputEnabled: Boolean = true,
    val isLoading: Boolean = false,
    val currentStreamingText: String = "",
)

sealed class Message {
    data class UserMessage(val text: String) : Message()
    data class AgentMessage(val text: String) : Message()
    data class SystemMessage(val text: String) : Message()
    data class ErrorMessage(val text: String) : Message()
    data class ToolCallMessage(val text: String) : Message()
    data class StreamingMessage(val text: String, val isComplete: Boolean) : Message()
}
```

The key addition for streaming is `StreamingMessage` — a mutable message type that updates as text arrives.

### 6.3 ViewModel with Streaming Support

```kotlin
class ChatViewModel(private val agent: AIAgent<String, String>) : ViewModel() {

    private val _uiState = MutableStateFlow(ChatUiState())
    val uiState: StateFlow<ChatUiState> = _uiState.asStateFlow()

    fun onEvent(event: ChatUiEvents) {
        viewModelScope.launch {
            when (event) {
                is ChatUiEvents.UpdateInput -> _uiState.update { it.copy(inputText = event.text) }
                is ChatUiEvents.SendMessage -> sendMessage()
            }
        }
    }

    private fun sendMessage() {
        val input = _uiState.value.inputText.trim()
        if (input.isEmpty()) return

        // Add user message and a streaming placeholder
        val streamingIndex = _uiState.value.messages.size
        _uiState.update {
            it.copy(
                messages = it.messages + Message.UserMessage(input) +
                    Message.StreamingMessage("", isComplete = false),
                inputText = "",
                isInputEnabled = false,
                isLoading = true,
                currentStreamingText = ""
            )
        }

        viewModelScope.launch { runAgentWithStreaming(input, streamingIndex) }
    }

    private suspend fun runAgentWithStreaming(input: String, messageIndex: Int) {
        try {
            val streamingAgent = AIAgent(
                promptExecutor = agent.promptExecutor,
                strategy = agent.strategy,
                llmModel = agent.config.model,
                systemPrompt = agent.config.systemPrompt,
                toolRegistry = agent.toolRegistry,
                installFeatures = {
                    handleEvents {
                        onLLMStreamingFrameReceived { ctx ->
                            when (val frame = ctx.streamFrame) {
                                is StreamFrame.TextDelta -> {
                                    val newText = _uiState.value.currentStreamingText + frame.text
                                    _uiState.update { state ->
                                        val msgs = state.messages.toMutableList()
                                        if (messageIndex < msgs.size)
                                            msgs[messageIndex] = Message.StreamingMessage(newText, false)
                                        state.copy(messages = msgs, currentStreamingText = newText)
                                    }
                                }
                                is StreamFrame.ToolCallComplete -> {
                                    _uiState.update {
                                        it.copy(messages = it.messages +
                                            Message.ToolCallMessage("${frame.name}(${frame.content})"))
                                    }
                                }
                                is StreamFrame.End -> {
                                    val finalText = _uiState.value.currentStreamingText
                                    _uiState.update { state ->
                                        val msgs = state.messages.toMutableList()
                                        if (messageIndex < msgs.size)
                                            msgs[messageIndex] = Message.StreamingMessage(finalText, true)
                                        state.copy(messages = msgs, isLoading = false, isInputEnabled = true)
                                    }
                                }
                                else -> {}
                            }
                        }
                        onLLMStreamingFailed { ctx ->
                            _uiState.update {
                                it.copy(
                                    messages = it.messages + Message.ErrorMessage(ctx.error.message ?: "Error"),
                                    isLoading = false, isInputEnabled = true)
                            }
                        }
                    }
                }
            )
            streamingAgent.run(input)
        } catch (e: Exception) {
            _uiState.update {
                it.copy(
                    messages = it.messages + Message.ErrorMessage(e.message ?: "Unknown error"),
                    isLoading = false, isInputEnabled = true)
            }
        }
    }
}
```

### 6.4 Compose Screen with Streaming Display

```kotlin
@Composable
fun ChatScreen(viewModel: ChatViewModel) {
    val uiState by viewModel.uiState.collectAsState()
    ChatContent(
        messages = uiState.messages,
        inputText = uiState.inputText,
        isInputEnabled = uiState.isInputEnabled,
        isLoading = uiState.isLoading,
        onEvent = viewModel::onEvent,
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
private fun ChatContent(
    messages: List<Message>,
    inputText: String,
    isInputEnabled: Boolean,
    isLoading: Boolean,
    onEvent: (ChatUiEvents) -> Unit,
) {
    val listState = rememberLazyListState()

    LaunchedEffect(messages.size) {
        if (messages.isNotEmpty())
            listState.animateScrollToItem(messages.size - 1)
    }

    Scaffold(topBar = { TopAppBar(title = { Text("Chat") }) }) { paddingValues ->
        Column(modifier = Modifier.fillMaxSize().padding(paddingValues).imePadding()) {
            LazyColumn(
                modifier = Modifier.weight(1f).fillMaxWidth().padding(horizontal = 16.dp),
                state = listState,
                verticalArrangement = Arrangement.spacedBy(8.dp)
            ) {
                items(messages, key = { msg -> System.identityHashCode(msg) }) { message ->
                    when (message) {
                        is Message.UserMessage -> UserBubble(message.text)
                        is Message.AgentMessage -> AgentBubble(message.text)
                        is Message.StreamingMessage -> StreamingBubble(message.text, message.isComplete)
                        is Message.ToolCallMessage -> ToolCallBubble(message.text)
                        is Message.ErrorMessage -> ErrorBubble(message.text)
                        is Message.SystemMessage -> SystemMessageItem(message.text)
                    }
                }
            }
            ChatInput(
                text = inputText,
                onTextChanged = { onEvent(ChatUiEvents.UpdateInput(it)) },
                onSend = { onEvent(ChatUiEvents.SendMessage) },
                isEnabled = isInputEnabled,
                isLoading = isLoading,
            )
        }
    }
}
```

### 6.5 Streaming Bubble with Typing Indicator

The key UI component — shows text as it arrives with a pulsing cursor:

```kotlin
@Composable
fun StreamingBubble(text: String, isComplete: Boolean) {
    Row(
        modifier = Modifier.fillMaxWidth(),
        horizontalArrangement = Arrangement.Start
    ) {
        Box(
            modifier = Modifier
                .widthIn(max = 280.dp)
                .clip(RoundedCornerShape(16.dp))
                .background(MaterialTheme.colorScheme.primaryContainer)
                .padding(12.dp)
        ) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                // Render markdown content as it streams in
                Markdown(
                    content = text,
                    colors = markdownColor(text = MaterialTheme.colorScheme.onPrimaryContainer),
                    typography = markdownTypography(text = MaterialTheme.typography.bodyLarge),
                    modifier = Modifier.weight(1f)
                )
                // Pulsing cursor while streaming
                if (!isComplete) StreamingCursor()
            }
        }
    }
}

@Composable
fun StreamingCursor() {
    var alpha by remember { mutableFloatStateOf(1f) }
    LaunchedEffect(Unit) {
        while (alpha > 0f) {
            delay(30)
            alpha -= 0.05f
            if (alpha <= 0f) alpha = 1f
        }
    }
    Box(
        modifier = Modifier
            .size(8.dp)
            .padding(start = 4.dp)
            .background(MaterialTheme.colorScheme.onPrimaryContainer.copy(alpha = alpha), CircleShape)
    )
}
```

### 6.6 Key Compose Patterns for Streaming

1. **Use `StateFlow` / `MutableStateFlow`** — The ViewModel exposes UI state as a `StateFlow`, collected via `collectAsState()` in the Composable. This triggers recomposition on each update.

2. **Accumulate text in the ViewModel** — Keep `currentStreamingText` in the state, appending each `TextDelta`. Update the `StreamingMessage` in the messages list on each delta.

3. **Use `LaunchedEffect` for auto-scroll** — Trigger `animateScrollToItem` when the message list changes to keep the latest content visible.

4. **Markdown rendering** — Use a library like `mikepenz/compose-markdown` to render streaming markdown content. The `Markdown` composable handles incremental content well.

5. **Pulsing cursor** — A simple animated `Box` with fading alpha gives a "typing" indicator that disappears when streaming completes.

6. **Message identity** — Use `System.identityHashCode(msg)` or a unique ID for the `key` parameter in `items()` to prevent unnecessary recompositions of unchanged messages.

---

## 7. StreamFrame Helper Utilities

### 7.1 Flow Extensions

| Function | Purpose |
|----------|---------|
| `filterTextOnly()` | Returns `Flow<String>` of text deltas only |
| `collectText()` | Collects all text deltas into a single `String` |
| `requireEndFrame()` | Throws `IncompleteStreamException` if stream ends without `End` frame |

### 7.2 Message Conversion

| Function | Purpose |
|----------|---------|
| `Iterable<StreamFrame>.toMessageResponse()` | Converts complete frames to `Message.Assistant` |
| `Message.Assistant.toStreamFrames()` | Converts a message back to a list of `StreamFrame` objects |

### 7.3 Flow Builder (for testing)

```kotlin
import ai.koog.prompt.streaming.streamFrameFlow
import ai.koog.prompt.streaming.emitTextDelta
import ai.koog.prompt.streaming.emitTextComplete
import ai.koog.prompt.streaming.emitEnd

val testStream = streamFrameFlow {
    emitTextDelta("Hello ")
    emitTextDelta("world")
    emitTextComplete("Hello world")
    emitEnd(finishReason = "stop")
}
```

### 7.4 Incomplete Stream Detection

Use `requireEndFrame()` to detect dropped connections:

```kotlin
stream.requireEndFrame().collect { frame ->
    // If the connection drops without an End frame,
    // IncompleteStreamException is thrown on completion
}
```

---

## 8. Reasoning Models — Streaming Chain-of-Thought

For models that support reasoning (Claude Sonnet, GPT-o series):

```kotlin
llm.writeSession {
    appendPrompt { user("Solve this complex problem step by step.") }
    val stream = requestLLMStreaming()
    stream.collect { frame ->
        when (frame) {
            is StreamFrame.ReasoningDelta -> {
                frame.text?.let { print("[Thinking] $it") }
                frame.summary?.let { print("[Summary] $it") }
            }
            is StreamFrame.ReasoningComplete -> {
                println("\nFull reasoning: ${frame.content.joinToString("")}")
                println("Summary: ${frame.summary?.joinToString("") ?: "N/A"}")
            }
            is StreamFrame.TextDelta -> print(frame.text)
            is StreamFrame.End -> println("\n[END]")
            else -> {}
        }
    }
}
```

In Compose, display reasoning in a collapsible section with an expand/collapse toggle, using a distinct color (e.g., `secondaryContainer`) to differentiate it from the final answer.

---

## 9. Complete Reference: Strategy Patterns

### Pattern A: Simple Text Streaming (No Tools)

```kotlin
val strategy = strategy<String, String>("simple-stream") {
    val stream by nodeLLMRequestStreaming<String> { it.filterTextOnly() }
    val collect by node<Flow<String>, String> { it.collectText() }
    edge(nodeStart forwardTo stream)
    edge(stream forwardTo collect)
    edge(collect forwardTo nodeFinish)
}
```

### Pattern B: Streaming with Tool Loop

```kotlin
val strategy = strategy<String, String>("stream-tools") {
    val callLLM by nodeLLMRequestStreaming().transform { it.toList().toMessageResponse() }
    val sendToolResults by nodeLLMSendToolResultsStreaming().transform { it.toList().toMessageResponse() }
    val executeTools by nodeExecuteTools(parallel = true)

    edge(nodeStart forwardTo callLLM)
    edge(callLLM forwardTo executeTools onToolCalls { true })
    edge(executeTools forwardTo sendToolResults)
    edge(sendToolResults forwardTo executeTools onToolCalls { true })
    edge(sendToolResults forwardTo nodeFinish onTextMessage { true })
    edge(callLLM forwardTo nodeFinish onTextMessage { true })
}
```

### Pattern C: Ktor Server Streaming

See Section 5 above.

### Pattern D: Compose Frontend with ViewModel

See Section 6 above.

---

## 10. Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Stream never ends | Dropped network connection | Use `requireEndFrame()` to detect incomplete streams |
| Text deltas out of order | Some providers don't guarantee order | Use `index` field on frames to reorder if needed |
| Tool args incomplete | Reading `ToolCallDelta` instead of `ToolCallComplete` | Wait for `ToolCallComplete` before parsing JSON |
| UI doesn't update | Not using `StateFlow` / `collectAsState` | Ensure ViewModel state is a `MutableStateFlow` collected in Compose |
| Markdown rendering flickers | Re-rendering entire document on each delta | Use incremental rendering or debounce updates |
| `IncompleteStreamException` | Connection dropped mid-stream | Catch the exception and show a partial response with a warning |

---

## 11. Key Files Reference

| Component | Path |
|-----------|------|
| `StreamFrame` sealed interface | `prompt/prompt-model/src/commonMain/.../streaming/StreamFrame.kt` |
| Frame extensions | `prompt/prompt-model/src/commonMain/.../streaming/StreamFrameExt.kt` |
| Flow extensions | `prompt/prompt-model/src/commonMain/.../streaming/StreamFrameFlowExt.kt` |
| Flow builder | `prompt/prompt-model/src/commonMain/.../streaming/StreamFrameFlowBuilder.kt` |
| Streaming DSL nodes | `agents/agents-core/.../dsl/extension/AIAgentNodes.kt` |
| Event handler feature | `agents/agents-features/agents-features-event-handler/.../EventHandler.kt` |
| Streaming event contexts | `agents/agents-core/.../feature/handler/streaming/LLMStreamingEventContext.kt` |
| Streaming events | `agents/agents-core/.../feature/model/events/llmStreamingEvents.kt` |
| Ktor streaming example | `examples/simple-examples/.../streaming/StreamingKtorServer.kt` |
| Streaming agent example | `examples/simple-examples/.../streaming/StreamingAgentWithTools.kt` |
| Compose demo app | `examples/demo-compose-app/commonApp/.../screens/agentdemo/` |
| Streaming API docs | `docs/docs/streaming-api.md` |