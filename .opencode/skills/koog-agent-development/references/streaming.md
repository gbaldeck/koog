> Part of the `koog-agent-development` skill. Source-verified against koog 1.4.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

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

> **Delta vs. Complete — don't double count.** For each response part you will typically
> receive *both* kinds of frames: deltas as chunks arrive, then one complete frame per
> finished part. When a provider doesn't emit completion events itself, Koog's
> `StreamFrameFlowBuilder` (`prompt/prompt-model/.../streaming/StreamFrameFlowBuilder.kt`)
> synthesizes the `*Complete` frames from the pending deltas. `TextComplete.text` therefore
> equals the whole text already streamed via `TextDelta` frames. If you append to your
> display buffer on both, every word prints twice. Use deltas for the live view and treat
> complete frames as the authoritative per-part value (replace, never append).
> See §4.1 for a ready-made accumulator that handles this correctly.

### 2.1 Consuming Frames Directly

The most general approach — react to each frame kind. Snippets like this run inside a node
of an agent strategy, where `llm` refers to the agent context:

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
    llmModel = OpenAIModels.Chat.GPT4o,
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

Each context also provides `eventId`, `runId`, `prompt`, `model`, `context` (full `AIAgentContext`), and `executionInfo`. `LLMStreamingStartingContext` and `LLMStreamingCompletedContext` additionally provide `tools: List<ToolDescriptor>`; `LLMStreamingFailedContext` provides `error: Throwable`; and `LLMStreamingFrameReceivedContext` provides `streamFrame: StreamFrame` — the actual frame data.

The feature also emits serializable event objects (`LLMStreamingStartingEvent`, `LLMStreamingFrameReceivedEvent`, etc.) for logging and tracing.

### 4.1 Turning `StreamFrame` Events into Chat Messages

This is the heart of a streaming chat UI: converting what you observe in
`onLLMStreamingFrameReceived` into messages the chat can render. Four rules, all derived
from the actual implementations (`StreamFrame.kt`, `ContextualPromptExecutor.kt`):

1. **Deltas are additive; complete frames are whole parts.** Append only `TextDelta.text`
   to a live buffer. `TextComplete.text` is the *entire* text of that part — if you use it
   at all, use it to *replace* the buffer, never to append. Same for
   `ReasoningComplete.content` (a `List<String>` — join it with `joinToString("")`).
2. **The `End` frame carries no text.** It only has `finishReason` and `metaInfo`
   (`ResponseMetaInfo`: `timestamp`, `totalTokensCount`, `inputTokensCount`,
   `outputTokensCount`, `modelId`, plus an optional `metadata` JSON object). Since 1.4.0,
   Gemini fills `metadata` with `thoughtsTokenCount` (and `cachedContentTokenCount`, added in
   1.3.0) on both streaming and non-streaming paths — read them there if you price reasoning
   or cache-hit tokens separately in your UI. The final assistant message must be built from
   the frames you buffered — e.g. `bufferedFrames.toMessageResponse()` — or taken from the
   return value of `agent.run()`.
3. **The hooks fire once per streaming LLM *request*, not once per `agent.run()`.** In a
   tool loop (`nodeLLMRequestStreaming` → `executeTools` → `nodeLLMSendToolResultsStreaming`)
   a single `run()` produces several streams, each with its own
   Starting/FrameReceived/Completed cycle. Scope your accumulator per stream and reset it
   in `onLLMStreamingStarting`, otherwise text from successive loop iterations merges into
   one chat bubble.
4. **Parse tool arguments only on `ToolCallComplete`.** On `ToolCallDelta` the `id`,
   `name`, and `content` fields are all nullable continuation fragments. `ToolCallComplete`
   offers `contentJson` (throws on invalid JSON) and `contentJsonResult: Result<JsonObject>`.

Frame-by-frame consumption recipe:

| Frame | What to read | Chat action |
|---|---|---|
| `TextDelta` | `text` (non-null, incremental) | Append to live buffer → update the streaming bubble |
| `ReasoningDelta` | `text`, `summary` — each nullable, often on separate frames | Append to a *separate* reasoning buffer → collapsible "thinking" section |
| `ToolCallDelta` | `id`/`name`/`content` — all nullable | Optional "composing tool call…" hint; do not parse |
| `TextComplete` | `text` = full part text | Replace/ignore — never append on top of deltas |
| `ReasoningComplete` | `content: List<String>`, `summary: List<String>?` | Final reasoning trace (`joinToString("")`) |
| `ToolCallComplete` | `id`, `name`, `content` (JSON string), `contentJson` | Add a tool-call chip — the only safe parse point |
| `End` | `finishReason`, `metaInfo` (tokens, model id, timestamp) | Mark the message complete — no content here |

A reusable accumulator implementing all four rules:

```kotlin
import ai.koog.prompt.message.Message
import ai.koog.prompt.streaming.StreamFrame
import ai.koog.prompt.streaming.toMessageResponse

/** UI updates derived from one LLM streaming response. */
sealed interface ChatUpdate {
    data class TextChunk(val fullText: String) : ChatUpdate
    data class ReasoningChunk(val fullReasoning: String, val fullSummary: String?) : ChatUpdate
    data class ToolCallAdded(val id: String?, val name: String, val args: String) : ChatUpdate
}

/**
 * Converts StreamFrame events observed in onLLMStreamingFrameReceived into
 * chat-ready state. Use one instance per streaming session and reset it in
 * onLLMStreamingStarting — a tool loop produces one stream per LLM request.
 */
class StreamingMessageAccumulator {
    private val text = StringBuilder()
    private val reasoning = StringBuilder()
    private val summary = StringBuilder()
    private val bufferedFrames = mutableListOf<StreamFrame>()

    var finishReason: String? = null
        private set

    val currentText: String get() = text.toString()

    fun reset() {
        text.setLength(0); reasoning.setLength(0); summary.setLength(0)
        bufferedFrames.clear()
        finishReason = null
    }

    fun onFrame(frame: StreamFrame): ChatUpdate? {
        bufferedFrames += frame
        return when (frame) {
            // Deltas are the live-display source of truth.
            is StreamFrame.TextDelta -> {
                text.append(frame.text)
                ChatUpdate.TextChunk(text.toString())
            }

            is StreamFrame.ReasoningDelta -> {
                frame.text?.let(reasoning::append)
                frame.summary?.let(summary::append)
                ChatUpdate.ReasoningChunk(
                    fullReasoning = reasoning.toString(),
                    fullSummary = summary.toString().ifEmpty { null },
                )
            }

            // Partial tool args are display-only fragments; nothing reliable to emit.
            is StreamFrame.ToolCallDelta -> null

            // Complete frames carry the whole part: a safety net for providers that
            // send no deltas. Replace — never append — and only if deltas didn't fill it.
            is StreamFrame.TextComplete ->
                if (text.isEmpty() && frame.text.isNotEmpty()) {
                    text.append(frame.text)
                    ChatUpdate.TextChunk(frame.text)
                } else null

            is StreamFrame.ReasoningComplete ->
                if (reasoning.isEmpty()) {
                    reasoning.append(frame.content.joinToString(""))
                    frame.summary?.let { s -> summary.append(s.joinToString("")) }
                    ChatUpdate.ReasoningChunk(
                        fullReasoning = reasoning.toString(),
                        fullSummary = summary.toString().ifEmpty { null },
                    )
                } else null

            // The only safe point to parse tool arguments (frame.contentJson).
            is StreamFrame.ToolCallComplete ->
                ChatUpdate.ToolCallAdded(frame.id, frame.name, frame.content)

            // No content — just record metadata for the final message.
            is StreamFrame.End -> {
                finishReason = frame.finishReason
                // frame.metaInfo: totalTokensCount / inputTokensCount /
                // outputTokensCount / modelId / timestamp
                null
            }
        }
    }

    /**
     * The complete assistant message for the finished stream, built from the
     * buffered complete frames. (Or simply use agent.run()'s return value.)
     */
    fun toAssistantMessage(): Message.Assistant = bufferedFrames.toMessageResponse()
}
```

Wiring it into the event handler (state holders are `MutableStateFlow`s owned by your
ViewModel — the handlers are `suspend` functions running on the agent's coroutine context,
so updating a `StateFlow` directly is fine; just don't block):

```kotlin
handleEvents {
    val live = StreamingMessageAccumulator()

    onLLMStreamingStarting {
        live.reset() // new LLM request within the same run() — start a fresh bubble
    }

    onLLMStreamingFrameReceived { ctx ->
        when (val update = live.onFrame(ctx.streamFrame)) {
            is ChatUpdate.TextChunk -> streamingText.value = update.fullText
            is ChatUpdate.ReasoningChunk -> reasoningText.value = update.fullReasoning
            is ChatUpdate.ToolCallAdded -> toolCalls.update { it + "${update.name}(${update.args})" }
            null -> {}
        }
    }

    onLLMStreamingFailed { ctx ->
        error.value = ctx.error.message ?: "Streaming failed"
    }

    onLLMStreamingCompleted {
        // This stream is done. Either commit live.currentText as a finished bubble,
        // or commit live.toAssistantMessage() if you want structured parts
        // (text + reasoning + tool calls). If your strategy already returns a
        // Message.Assistant, prefer committing agent.run()'s return value instead —
        // pick one place to commit, not both.
    }
}
```

Timing note: `onLLMStreamingCompleted` fires when the frame flow finishes, slightly before
`agent.run()` returns. If you finalize from both, deduplicate; the cleanest split is
event handlers for the *live preview* and the `agent.run()` return value for the
*committed* message (see §12.5).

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
                println("Agent result: $result")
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
            maxAgentIterations = 10, // required — AIAgentConfig has no default for it
        ),
        strategy = strategy,
    )
}
```

Clients consume this via `fetch` with `response.body.getReader()` or an SSE library.

> **SSE framing note (1.4.0, #2292):** the SSE spec requires every line of an event to carry
> its own `data:` prefix — a chunk containing `\n` must be written as one `data: <line>` field
> per line, terminated by a blank line, or spec-compliant clients drop text after the embedded
> newline. This was fixed in koog's Bedrock AgentCore runtime helpers (`respondTextStream` /
> `respondInvocationText` in `koog-bedrock-agentcore-runtime`); the raw `respondOutputStream`
> endpoint shown above was never affected, but if you hand-roll SSE framing, split chunks on
> `\r\n` / `\r` / `\n` yourself.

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

sealed interface ChatUiEvents {
    data class UpdateInput(val text: String) : ChatUiEvents
    data object SendMessage : ChatUiEvents
}
```

The key addition for streaming is `StreamingMessage` — a mutable message type that updates as text arrives.

### 6.3 ViewModel with Streaming Support

Build the agent **once**. `installFeatures` runs a single time in the agent's constructor,
so streaming handlers must be wired at construction — not per message — and can close over
the ViewModel's `StateFlow` directly. (Note also that the `AIAgent` interface only exposes
`id`, `agentConfig`, `run()`, and `createSession()`; `GraphAIAgent` adds `promptExecutor`,
`strategy`, and `toolRegistry`. There is no `config.systemPrompt` — the system prompt lives
inside `agentConfig.prompt`. Copying an existing agent's wiring into a freshly built agent
per message, as earlier drafts of this guide did, is both non-compiling and wasteful.)

```kotlin
class ChatViewModel(
    promptExecutor: PromptExecutor,
    toolRegistry: ToolRegistry,
) : ViewModel() {

    private val _uiState = MutableStateFlow(ChatUiState())
    val uiState: StateFlow<ChatUiState> = _uiState.asStateFlow()

    // Index of the StreamingMessage placeholder currently being filled.
    private var streamingIndex = -1

    // Built once; the streaming handlers below stay installed for the agent's
    // whole lifetime and update this ViewModel's StateFlow directly.
    private val agent = AIAgent(
        promptExecutor = promptExecutor,
        llmModel = OpenAIModels.Chat.GPT4o,
        strategy = streamingWithToolsStrategy(), // §12.7; output type Message.Assistant
        toolRegistry = toolRegistry,
        systemPrompt = "You are a helpful assistant.",
        installFeatures = {
            handleEvents {
                val live = StreamingMessageAccumulator() // from §4.1

                onLLMStreamingStarting {
                    // A tool loop opens one stream per LLM request — reset the
                    // live buffer, but keep the placeholder bubble for the whole run.
                    live.reset()
                }
                onLLMStreamingFrameReceived { ctx ->
                    when (val update = live.onFrame(ctx.streamFrame)) {
                        is ChatUpdate.TextChunk -> _uiState.update { state ->
                            val msgs = state.messages.toMutableList()
                            if (streamingIndex in msgs.indices)
                                msgs[streamingIndex] = Message.StreamingMessage(update.fullText, false)
                            state.copy(messages = msgs, currentStreamingText = update.fullText)
                        }
                        is ChatUpdate.ToolCallAdded -> _uiState.update {
                            it.copy(messages = it.messages +
                                Message.ToolCallMessage("${update.name}(${update.args})"))
                        }
                        is ChatUpdate.ReasoningChunk -> {
                            // Render in a separate collapsible "thinking" section.
                        }
                        null -> {}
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

    fun onEvent(event: ChatUiEvents) {
        when (event) {
            is ChatUiEvents.UpdateInput -> _uiState.update { it.copy(inputText = event.text) }
            is ChatUiEvents.SendMessage -> sendMessage()
        }
    }

    private fun sendMessage() {
        val input = _uiState.value.inputText.trim()
        if (input.isEmpty()) return

        // Add user message and a streaming placeholder
        _uiState.update {
            streamingIndex = it.messages.size + 1
            it.copy(
                messages = it.messages + Message.UserMessage(input) +
                    Message.StreamingMessage("", isComplete = false),
                inputText = "",
                isInputEnabled = false,
                isLoading = true,
                currentStreamingText = ""
            )
        }

        viewModelScope.launch { runAgent(input) }
    }

    private suspend fun runAgent(input: String) {
        try {
            // agent.run() returns the collapsed, complete Message.Assistant —
            // the authoritative content for the committed bubble.
            val assistant = agent.run(input)
            _uiState.update { state ->
                val msgs = state.messages.toMutableList()
                if (streamingIndex in msgs.indices)
                    msgs[streamingIndex] = Message.AgentMessage(assistant.textContent())
                state.copy(
                    messages = msgs,
                    isLoading = false,
                    isInputEnabled = true,
                    currentStreamingText = ""
                )
            }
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

**Multi-turn caveat:** each `agent.run()` starts from `agentConfig.prompt` with fresh
state — conversation history does *not* persist across runs unless you install Koog's
memory/persistence features or append prior messages to the prompt yourself.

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

> Note: `docs/docs/streaming-api.md` still lists `toAssistantMessageOrNull()`,
> `toReasoningMessageOrNull()`, `toToolCallMessages()`, and `toMessageResponses()` —
> those helpers do **not** exist in the current codebase. `toMessageResponse()` and
> `toStreamFrames()` (defined in `StreamFrameExt.kt`) are the real APIs.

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

For simple text-only streams there is a shortcut that produces a `Flow<StreamFrame.TextDelta>`:

```kotlin
import ai.koog.prompt.streaming.streamFrameFlowOf

val deltaStream = streamFrameFlowOf("Hello ", "world")
```

`streamFrameFlowOf` plugs directly into the testing DSL's `mockLLMStream`, which is how
streaming event handlers are unit-tested (see
`agents/agents-features/agents-features-event-handler/src/jvmTest/.../StreamingEventHandlerTest.kt`):

```kotlin
val mockLLMApi = getMockExecutor(serializer, clock = testClock) {
    mockLLMStream(streamFrameFlowOf("Streaming response")) onRequestContains "Test streaming"
}
```

There is also `buildStreamFrameFlow { ... }`, a `StreamFrameFlowBuilder` that automatically
combines chunked tool calls and emits synthesized `*Complete` frames — the same machinery
providers use internally, useful when hand-crafting protocol-accurate test streams.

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
    // Keep the raw Flow<StreamFrame>: collectText() is defined on Flow<StreamFrame>,
    // not on Flow<String>, so don't pre-filter with filterTextOnly() here.
    val stream by nodeLLMRequestStreaming()
    val collect by node<Flow<StreamFrame>, String> { it.collectText() }
    edge(nodeStart forwardTo stream)
    edge(stream forwardTo collect)
    edge(collect forwardTo nodeFinish)
}
```

(Equivalently, skip the middle node with an edge transformation, as the framework's own
tests do: `edge(stream forwardTo nodeFinish transformed { it.collectText() })`.)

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
| Client drops text after a newline in an SSE chunk | Chunk written as one `data:` field despite embedded `\n` (SSE spec violation) | Emit one `data: <line>` field per line (fixed in koog's AgentCore runtime helpers since 1.4.0; see §5) |
| Gemini cost looks wrong (thinking tokens billed as output) | Ignoring `ResponseMetaInfo.metadata` | Read `thoughtsTokenCount` / `cachedContentTokenCount` from `metadata` (see §4, rule 2) |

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
| Compose chat UI patterns (note: the demo app itself does **not** stream — no `StreamFrame` usage; it demonstrates the chat UI/ViewModel structure that §6 extends) | `examples/demo-compose-app/commonApp/.../screens/agentdemo/` |
| Streaming API docs | `docs/docs/streaming-api.md` (its message-conversion helper list is stale — see §7.2 note) |

---

## 12. Designing a Sealed Interface of Messages for Streaming

When building a chat application with streaming support, you need a message type system that captures:

1. **User input** — what the user typed
2. **All streaming message types from the LLM** — text deltas, reasoning, tool calls, and the final complete message
3. **The final/terminal message** — the collapsed, complete assistant response

This section explores how to design this sealed interface, how it integrates with the streaming event handler and `agent.run()`, and compares the two main approaches: **graph nodes** versus **streaming event handling**.

### 12.1 The Two Type Hierarchies in Koog

Koog already provides two sealed hierarchies that are relevant to streaming:

**`StreamFrame`** (from `prompt-model`) represents the raw streaming protocol — the frame-by-frame output from the LLM:

```
StreamFrame
├── DeltaFrame (incremental/partial)
│   ├── TextDelta(text, index)
│   ├── ReasoningDelta(id, text, summary, index)
│   └── ToolCallDelta(id, name, content, index)
├── CompleteFrame (full content)
│   ├── TextComplete(text, index)
│   ├── ReasoningComplete(id, content, summary, encrypted, index)
│   └── ToolCallComplete(id, name, content, index)
└── End(finishReason, metaInfo)
```

**`Message`** (from `prompt-model`) represents the conversational protocol — the typed messages exchanged between user and assistant:

```
Message
├── System(parts: List<MessagePart.Text>, metaInfo: RequestMetaInfo)
├── User(parts: List<MessagePart.RequestPart>, metaInfo: RequestMetaInfo)
└── Assistant(parts: List<MessagePart.ResponsePart>, metaInfo: ResponseMetaInfo, finishReason)
```

The bridge between them is `Iterable<StreamFrame>.toMessageResponse()` which collapses complete frames into a `Message.Assistant`, and `Message.Assistant.toStreamFrames()` which does the reverse.

### 12.2 Designing a UI Message Sealed Interface

For a chat UI, you typically want a sealed interface that unifies user input with all the LLM message types. Here's the recommended design:

```kotlin
sealed class ChatMessage {
    /** User input — what the user typed */
    data class UserInput(val text: String, val timestamp: Instant = Clock.System.now()) : ChatMessage()

    /** Incremental text arriving from the LLM stream */
    data class TextDelta(val text: String) : ChatMessage()

    /** Incremental reasoning (Chain-of-Thought) arriving from the LLM stream */
    data class ReasoningDelta(val text: String?, val summary: String?) : ChatMessage()

    /** Partial tool call being constructed by the LLM */
    data class ToolCallDelta(val name: String?, val content: String?) : ChatMessage()

    /** The final, complete assistant message — captures the full response */
    data class AssistantComplete(
        val parts: List<MessagePart.ResponsePart>,
        val finishReason: String?,
        val metaInfo: ResponseMetaInfo
    ) : ChatMessage()

    /** Error during streaming */
    data class Error(val message: String) : ChatMessage()
}
```

This design has a key property: **`AssistantComplete` serves as the final message**. It wraps the `Message.Assistant` parts directly, giving you access to text, reasoning, and tool calls in a single terminal type.

### 12.3 Approach A: Using the Streaming Event Handler

The event handler approach intercepts frames as they flow through the agent's `ContextualPromptExecutor`. It's declarative and doesn't require modifying the strategy graph.

#### How It Works

When you use `nodeLLMRequestStreaming()` in your strategy, the node internally calls `requestStreaming()` on the `ContextualPromptExecutor`. This method wraps the raw `Flow<StreamFrame>` with `.onEach { frame -> pipeline.onLLMStreamingFrameReceived(...) }`, which fires the event handler callbacks.

The flow is:
1. `agent.run(input)` starts the strategy graph
2. The `nodeLLMRequestStreaming` node executes, calling `llm.writeSession { requestLLMStreaming() }`
3. Each `StreamFrame` emitted triggers `onLLMStreamingFrameReceived`
4. When the flow completes, `onLLMStreamingCompleted` fires
5. If an error occurs, `onLLMStreamingFailed` fires

#### Implementation Pattern

```kotlin
val agent = AIAgent(
    promptExecutor = executor,
    strategy = streamingWithToolsStrategy(),
    llmModel = OpenAIModels.Chat.GPT4o, // required — every AIAgent overload needs a model or agentConfig
    installFeatures = {
        handleEvents {
            onLLMStreamingFrameReceived { ctx ->
                val frame = ctx.streamFrame
                val chatMsg: ChatMessage? = when (frame) {
                    is StreamFrame.TextDelta -> ChatMessage.TextDelta(frame.text)
                    is StreamFrame.ReasoningDelta -> ChatMessage.ReasoningDelta(frame.text, frame.summary)
                    is StreamFrame.ToolCallDelta -> ChatMessage.ToolCallDelta(frame.name, frame.content)
                    is StreamFrame.End -> {
                        // Convert the accumulated frames to the final message
                        ChatMessage.AssistantComplete(/* from accumulated state */)
                    }
                    else -> null
                }
                chatMsg?.let { updateUI(it) }
            }
            onLLMStreamingFailed { ctx ->
                updateUI(ChatMessage.Error(ctx.error.message ?: "Streaming failed"))
            }
        }
    }
)

// In your ViewModel:
val result = agent.run(userInput)
// result is the strategy output (e.g., a String or Message.Assistant)
// Use it to create the final ChatMessage.AssistantComplete
```

#### Mapping StreamFrame to ChatMessage

| StreamFrame | ChatMessage | When |
|---|---|---|
| `TextDelta` | `TextDelta` | As text streams in |
| `ReasoningDelta` | `ReasoningDelta` | As reasoning streams in |
| `ToolCallDelta` | `ToolCallDelta` | As tool args build |
| `TextComplete` | (skip, use for accumulation) | After all text deltas |
| `ToolCallComplete` | (skip, use for accumulation) | After all tool deltas |
| `ReasoningComplete` | (skip, use for accumulation) | After all reasoning deltas |
| `End` | `AssistantComplete` | Stream finished |

**Important**: The event handler sees individual frames, not the accumulated result. To get the final `AssistantComplete`, you need to either:
- Accumulate state across frames and build the final message on `End` — §4.1's `StreamingMessageAccumulator` implements exactly this, including the delta/complete double-counting trap and the per-LLM-request reset that tool loops require
- Use the `agent.run()` return value, which is the collapsed `Message.Assistant`

#### Pros of Event Handler Approach

- **Non-invasive**: No changes to the strategy graph needed
- **Declarative**: Clean DSL syntax with `handleEvents { onLLMStreamingFrameReceived { ... } }`
- **Works with any strategy**: Compatible with both streaming and non-streaming strategies
- **Lifecycle hooks**: Four distinct events (Starting, FrameReceived, Failed, Completed) give full lifecycle coverage
- **Decoupled from graph logic**: UI updates don't affect the execution flow
- **Multiple listeners**: You can stack handlers; each new handler chains after the previous one

#### Cons of Event Handler Approach

- **No access to accumulated state**: Each frame event is independent; you must maintain your own accumulator
- **Final message requires extra work**: The `End` frame doesn't contain the accumulated text; you need to build it yourself or rely on `agent.run()`'s return value
- **Timing gap**: There's a gap between `onLLMStreamingCompleted` and when `agent.run()` returns. The final `AssistantComplete` is best created from the `run()` return value, not from the event handler
- **No user input in events**: User input is the strategy input, not part of the streaming events; you must add it separately

### 12.4 Approach B: Using Graph Nodes with Custom Message Types

The graph node approach transforms the `Flow<StreamFrame>` directly into your `ChatMessage` type within the strategy graph.

#### How It Works

You create a custom node that takes the streaming `Flow<StreamFrame>` and maps each frame to a `ChatMessage`, then collects them into a `Flow<ChatMessage>` or a `List<ChatMessage>`.

```kotlin
val strategy = strategy<String, Flow<ChatMessage>>("chat-streaming") {
    val streamByFrames by nodeLLMRequestStreaming<String, Flow<ChatMessage>> { frameFlow ->
        frameFlow.map { frame ->
            when (frame) {
                is StreamFrame.TextDelta -> ChatMessage.TextDelta(frame.text)
                is StreamFrame.ReasoningDelta -> ChatMessage.ReasoningDelta(frame.text, frame.summary)
                is StreamFrame.ToolCallDelta -> ChatMessage.ToolCallDelta(frame.name, frame.content)
                is StreamFrame.TextComplete -> ChatMessage.TextDelta(frame.text) // or skip
                is StreamFrame.ToolCallComplete -> ChatMessage.ToolCallDelta(frame.name, frame.content) // or skip
                is StreamFrame.ReasoningComplete -> ChatMessage.ReasoningDelta(null, null) // or skip
                is StreamFrame.End -> {
                    // Build final message from accumulated complete frames
                    // This is tricky because we don't have accumulation here
                    ChatMessage.TextDelta("") // placeholder
                }
            }
        }
    }

    edge(nodeStart forwardTo streamByFrames)
    edge(streamByFrames forwardTo nodeFinish)
}
```

#### Advanced: Accumulating State in a Custom Node

For a more complete approach that captures the final message:

```kotlin
val strategy = strategy<String, List<ChatMessage>>("chat-with-final") {
    val streamAndCollect by node<String, List<ChatMessage>> { userInput ->
        val messages = mutableListOf<ChatMessage>()
        // Add user input first
        messages.add(ChatMessage.UserInput(userInput))

        val textBuilder = StringBuilder()
        val reasoningBuilder = StringBuilder()

        llm.writeSession {
            appendPrompt { user(userInput) }
            val frameFlow = requestLLMStreaming()

            frameFlow.collect { frame ->
                when (frame) {
                    is StreamFrame.TextDelta -> {
                        textBuilder.append(frame.text)
                        messages.add(ChatMessage.TextDelta(frame.text))
                    }
                    is StreamFrame.ReasoningDelta -> {
                        frame.text?.let { reasoningBuilder.append(it) }
                        messages.add(ChatMessage.ReasoningDelta(frame.text, frame.summary))
                    }
                    is StreamFrame.ToolCallDelta -> {
                        messages.add(ChatMessage.ToolCallDelta(frame.name, frame.content))
                    }
                    is StreamFrame.End -> {
                        // Build the final complete message
                        val parts = mutableListOf<MessagePart.ResponsePart>()
                        if (textBuilder.isNotEmpty())
                            parts.add(MessagePart.Text(textBuilder.toString()))
                        if (reasoningBuilder.isNotEmpty())
                            parts.add(MessagePart.Reasoning(reasoningBuilder.toString()))

                        messages.add(ChatMessage.AssistantComplete(
                            parts = parts,
                            finishReason = frame.finishReason,
                            metaInfo = frame.metaInfo
                        ))
                    }
                    else -> {} // Skip complete frames; we build our own
                }
            }
        }

        messages
    }

    edge(nodeStart forwardTo streamAndCollect)
    edge(streamAndCollect forwardTo nodeFinish)
}
```

#### Pros of Graph Node Approach

- **Full control over accumulation**: You maintain state across frames within the node
- **Final message built naturally**: The `End` frame handler can create `AssistantComplete` with all accumulated data
- **User input included**: The node receives the user input as its input, so `ChatMessage.UserInput` is naturally part of the flow
- **Type-safe output**: The strategy output type is `Flow<ChatMessage>` or `List<ChatMessage>`, making downstream consumption clean
- **Self-contained**: The streaming logic and message conversion are encapsulated in one node

#### Cons of Graph Node Approach

- **More verbose**: You need to write the frame-to-message mapping and accumulation logic manually
- **Loses event handler lifecycle**: No automatic `onLLMStreamingStarting` / `onLLMStreamingCompleted` events
- **Tied to strategy**: Changes to message types require modifying the strategy graph
- **No automatic tool loop**: If you need tools, you must handle the tool-call loop yourself (detect `ToolCallComplete`, execute tools, send results back)
- **Harder to combine with existing streaming nodes**: You can't easily use `nodeLLMRequestStreaming()` and also get the event handler benefits

### 12.5 Approach C: Hybrid — Event Handler + Strategy Return Value (Recommended)

The recommended approach combines both: use the event handler for real-time UI updates and the strategy's return value for the final message.

```kotlin
class ChatViewModel(private val agent: AIAgent<String, Message.Assistant>) : ViewModel() {

    private val _messages = MutableStateFlow<List<ChatMessage>>(emptyList())
    val messages: StateFlow<List<ChatMessage>> = _messages.asStateFlow()

    private val textAccumulator = StringBuilder()
    private val reasoningAccumulator = StringBuilder()

    fun sendMessage(userInput: String) {
        // Add user message immediately
        _messages.update { it + ChatMessage.UserInput(userInput) }

        viewModelScope.launch {
            try {
                val assistantMessage = agent.run(userInput)

                // agent.run() returns the collapsed Message.Assistant
                // This is the definitive final message
                _messages.update {
                    it + ChatMessage.AssistantComplete(
                        parts = assistantMessage.parts,
                        finishReason = assistantMessage.finishReason,
                        metaInfo = assistantMessage.metaInfo
                    )
                }
            } catch (e: Exception) {
                _messages.update { it + ChatMessage.Error(e.message ?: "Unknown error") }
            } finally {
                // Reset accumulators for next turn
                textAccumulator.clear()
                reasoningAccumulator.clear()
            }
        }
    }
}

// Agent setup with event handler for real-time streaming:
val agent = AIAgent(
    promptExecutor = executor,
    strategy = streamingWithToolsStrategy(),
    llmModel = OpenAIModels.Chat.GPT4o,
    installFeatures = {
        handleEvents {
            // Reset the accumulators at the start of each streaming LLM request —
            // a tool loop opens one stream per LLM request (see §4.1).
            onLLMStreamingStarting {
                textAccumulator.setLength(0)
                reasoningAccumulator.setLength(0)
            }
            onLLMStreamingFrameReceived { ctx ->
                when (val frame = ctx.streamFrame) {
                    is StreamFrame.TextDelta -> {
                        textAccumulator.append(frame.text)
                        // Update a separate "current streaming text" state for live display
                        updateStreamingPreview(textAccumulator.toString())
                    }
                    is StreamFrame.ReasoningDelta -> {
                        frame.text?.let { reasoningAccumulator.append(it) }
                        updateReasoningPreview(reasoningAccumulator.toString())
                    }
                    else -> {}
                }
            }
        }
    }
)
```

This hybrid approach gives you:
- **Real-time streaming** via event handlers (TextDelta → live UI updates)
- **Accurate final message** via `agent.run()` return value (Message.Assistant → AssistantComplete)
- **Clean separation**: Streaming UI updates are independent from the final message
- **Tool loop support**: The strategy handles tool calls automatically; the event handler just observes

### 12.6 How This Works with `agent.run()`

`agent.run(input)` is the main entry point. It:
1. Takes the input (e.g., `String` user message)
2. Executes the strategy graph starting from `nodeStart`
3. If the strategy uses `nodeLLMRequestStreaming()`, streaming frames flow through the `ContextualPromptExecutor`
4. The event handler hooks fire for each frame
5. The node transforms the stream (e.g., `toMessageResponse()`) into the output type
6. `agent.run()` returns the final output (e.g., `Message.Assistant`)

**Key insight**: The return value of `agent.run()` is the collapsed, complete result. The event handler provides incremental updates. They serve different purposes:

| Aspect | `agent.run()` return value | Event handler |
|---|---|---|
| **Content** | Complete `Message.Assistant` with all parts | Individual `StreamFrame` objects |
| **Timing** | After all streaming completes | Frame-by-frame, in real-time |
| **Best for** | Final message storage, history, state | Live UI updates, progress indicators |
| **Includes user input?** | No, only the LLM response | No, only the LLM response |
| **Includes tool calls?** | Yes, as `MessagePart.Tool.Call` | Yes, as `ToolCallDelta`/`ToolCallComplete` |

### 12.7 Complete Example: Sealed Interface with Both Approaches

Here's a complete example showing the recommended hybrid pattern:

```kotlin
// 1. Define the sealed interface
sealed class ChatMessage {
    data class UserInput(val text: String) : ChatMessage()
    data class StreamingPreview(val text: String, val isComplete: Boolean = false) : ChatMessage()
    data class AssistantComplete(
        val text: String,
        val reasoning: String? = null,
        val toolCalls: List<String> = emptyList(),
        val finishReason: String? = null
    ) : ChatMessage()
    data class Error(val message: String) : ChatMessage()
}

// 2. Define the strategy with streaming nodes
fun streamingWithToolsStrategy() = strategy<String, Message.Assistant>("chat") {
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

// 3. Set up the agent with event handler
val agent = AIAgent(
    promptExecutor = executor,
    strategy = streamingWithToolsStrategy(),
    toolRegistry = toolRegistry,
    llmModel = OpenAIModels.Chat.GPT4o,
    installFeatures = {
        handleEvents {
            onLLMStreamingFrameReceived { ctx ->
                when (val frame = ctx.streamFrame) {
                    is StreamFrame.TextDelta -> updateStreamingPreview(frame.text)
                    is StreamFrame.ReasoningDelta -> updateReasoningPreview(frame.text)
                    else -> {}
                }
            }
        }
    }
)

// 4. Use in ViewModel
class ChatViewModel(private val agent: AIAgent<String, Message.Assistant>) : ViewModel() {
    private val _uiState = MutableStateFlow(ChatUiState())
    val uiState: StateFlow<ChatUiState> = _uiState.asStateFlow()

    private val streamingText = StringBuilder()
    private var streamingMessageIndex = -1

    fun sendMessage(input: String) {
        _uiState.update {
            it.copy(
                messages = it.messages + ChatMessage.UserInput(input),
                isLoading = true
            )
        }
        streamingMessageIndex = _uiState.value.messages.size
        viewModelScope.launch { runAgent(input) }
    }

    private suspend fun runAgent(input: String) {
        try {
            val assistant = agent.run(input)
            // Replace streaming preview with final complete message
            _uiState.update { state ->
                val msgs = state.messages.toMutableList()
                if (streamingMessageIndex < msgs.size)
                    msgs[streamingMessageIndex] = ChatMessage.AssistantComplete(
                        text = assistant.textContent(),
                        reasoning = assistant.parts.filterIsInstance<MessagePart.Reasoning>()
                            .firstOrNull()?.content?.joinToString(""),
                        toolCalls = assistant.parts.filterIsInstance<MessagePart.Tool.Call>()
                            .map { "${it.tool}(${it.args})" },
                        finishReason = assistant.finishReason
                    )
                state.copy(messages = msgs, isLoading = false)
            }
        } catch (e: Exception) {
            _uiState.update {
                it.copy(
                    messages = it.messages + ChatMessage.Error(e.message ?: "Error"),
                    isLoading = false
                )
            }
        }
        streamingText.clear()
    }

    private fun updateStreamingPreview(text: String) {
        streamingText.append(text)
        _uiState.update { state ->
            val msgs = state.messages.toMutableList()
            if (streamingMessageIndex < msgs.size)
                msgs[streamingMessageIndex] = ChatMessage.StreamingPreview(streamingText.toString(), false)
            state.copy(messages = msgs)
        }
    }
}
```

### 12.8 Approach Comparison Summary

| Criteria | Event Handler Only | Graph Nodes Only | Hybrid (Recommended) |
|---|---|---|---|
| **Real-time streaming** | ✓ Frame-by-frame events | ✓ Custom node mapping | ✓ Event handler for deltas |
| **Final message accuracy** | ✗ Must accumulate manually | ✓ Built in node | ✓ From `agent.run()` return |
| **User input capture** | ✗ Add separately | ✓ Node input | ✓ ViewModel adds it |
| **Tool loop support** | ✓ Automatic via strategy | ✗ Manual implementation | ✓ Automatic via strategy |
| **Lifecycle hooks** | ✓ 4 distinct events | ✗ None | ✓ Full lifecycle |
| **Complexity** | Low | High | Medium |
| **Best for** | Simple streaming display | Full control, custom types | Production chat apps |

### 12.9 Key Design Decisions

**When to use each approach:**

- **Event Handler Only**: Quick prototypes, simple text streaming, when you don't need the final message as a structured type
- **Graph Nodes Only**: When you need full control over the message pipeline, custom accumulation logic, or when the message type is deeply integrated into the strategy
- **Hybrid**: Production chat applications that need both real-time streaming UI and accurate final message state

**For the sealed interface design:**

- Include `UserInput` for user messages — they come from the UI, not the LLM
- Include `StreamingPreview` (or delta types) for real-time display
- Include `AssistantComplete` as the terminal type — it should wrap or mirror `Message.Assistant`'s parts
- Include `Error` for streaming failures
- Consider including `ReasoningDelta` separately if you want to show reasoning incrementally
- The `AssistantComplete` type should capture `finishReason` and `metaInfo` for token counts and timestamps
