# Koog Graph Strategies: Tools, Streaming, Subgraphs & Features — Evidence-Based Reference

Compiled from the koog repository at `/Users/graham/workspace/koog`. All snippets below were
re-verified verbatim against the cited source files in the current working tree. Intended as the
evidence base for a tutorial document on `GraphStrategy` (the `strategy { }` DSL) and its
integration with tools, streaming, subgraphs, and features.

> **API-version warning:** Several old koog API names do **not** exist in this codebase
> (verified by grep): `streamTokens`, `StreamedContent`, `PersistentAIStreamAgent`,
> `onAlways`, `onConditional`, `withTools`, `asMarkedUser`, `asAssistant`, `startNode()`
> (the current property is `nodeStart`). Also note `docs/docs/custom-strategy-graphs.md:96`
> lists an edge condition `onToolNotCalled` in its table, but **no such function exists in the
> source** — use `onCondition { ... }` instead. Do not quote the old names in the tutorial.

---

## 1. Core Sources & API Signatures

### 1.1 The `strategy { }` entry point

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/builder/AIAgentGraphStrategyBuilder.kt`

```kotlin
public class AIAgentGraphStrategyBuilder<TInput, TOutput>(
    private val name: String,
    inputType: TypeToken,
    outputType: TypeToken,
    private val toolSelectionStrategy: ToolSelectionStrategy,
) : AIAgentSubgraphBuilderBase<TInput, TOutput>(), BaseBuilder<AIAgentGraphStrategy<TInput, TOutput>> {
    public override val nodeStart: StartNode<TInput> = StartNode(type = inputType)
    public override val nodeFinish: FinishNode<TOutput> = FinishNode(type = outputType)

    override fun build(): AIAgentGraphStrategy<TInput, TOutput> {
        val strategy = AIAgentGraphStrategy(
            name = name,
            nodeStart = nodeStart,
            nodeFinish = nodeFinish,
            toolSelectionStrategy = toolSelectionStrategy
        )
        strategy.metadata = buildSubgraphMetadata(nodeStart, name, strategy)
        return strategy
    }
}
```

```kotlin
public inline fun <reified Input, reified Output> strategy(
    name: String,
    toolSelectionStrategy: ToolSelectionStrategy = ToolSelectionStrategy.ALL,
    init: AIAgentGraphStrategyBuilder<Input, Output>.() -> Unit,
): AIAgentGraphStrategy<Input, Output> {
    return AIAgentGraphStrategyBuilder<Input, Output>(
        name = name,
        inputType = typeToken<Input>(),
        outputType = typeToken<Output>(),
        toolSelectionStrategy = toolSelectionStrategy
    ).apply(init).build()
}
```

A strategy *is* a root subgraph (`AIAgentSubgraphBuilderBase`) with typed `Input`/`Output`, a
`nodeStart` and a `nodeFinish`. At `build()` time `buildSubgraphMetadata` validates that the
finish node is reachable from start (throws `IllegalStateException` otherwise — see §1.3).

`AIAgentGraphStrategy` itself is an expect/actual class:
`agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentGraphStrategy.kt`
(expect), plus `jvmCommonMain` and `nonJvmCommonMain` actuals. The JVM actual exposes
`@JvmStatic fun <TInput, TOutput> builder(strategyName: String): GraphStrategyBuilder<TInput, TOutput>`.

### 1.2 Node & subgraph DSL

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/builder/AIAgentSubgraphBuilder.kt`

Node factory (top-level, not a member — note the execution lambda has
`AIAgentGraphContextBase` as receiver, which is how nodes reach `llm.writeSession { }` and
`environment`):

```kotlin
public inline fun <reified Input, reified Output> node(
    name: String? = null,
    noinline execute: suspend AIAgentGraphContextBase.(input: Input) -> Output
): AIAgentNodeDelegate<Input, Output> =
    node(name, inputType = typeToken<Input>(), outputType = typeToken<Output>(), execute = execute)
```

Subgraph factories (three public overloads):

```kotlin
public inline fun <reified Input, reified Output> subgraph(
    name: String? = null,
    toolSelectionStrategy: ToolSelectionStrategy = ToolSelectionStrategy.ALL,
    llmModel: LLModel? = null,
    llmParams: LLMParams? = null,
    responseProcessor: ResponseProcessor? = null,
    freshHistory: Boolean = false,
    define: AIAgentSubgraphBuilderBase<Input, Output>.() -> Unit
): AIAgentSubgraphDelegate<Input, Output>
```

```kotlin
public inline fun <reified Input, reified Output> subgraph(
    name: String? = null,
    tools: List<ToolBase<*, *>>,
    llmModel: LLModel? = null,
    llmParams: LLMParams? = null,
    responseProcessor: ResponseProcessor? = null,
    freshHistory: Boolean = false,
    define: AIAgentSubgraphBuilderBase<Input, Output>.() -> Unit
): AIAgentSubgraphDelegate<Input, Output> {
    return subgraph(
        name = name,
        toolSelectionStrategy = ToolSelectionStrategy.Tools(tools.map { it.descriptor }),
        ...
    )
}
```

Sequential chaining (member of `AIAgentSubgraphBuilderBase`):

```kotlin
public infix fun <IncomingOutput, OutgoingInput, OutgoingOutput> AIAgentNodeBase<IncomingOutput, OutgoingInput>.then(
    nextNode: AIAgentNodeBase<OutgoingInput, OutgoingOutput>
): AIAgentNodeBase<OutgoingInput, OutgoingOutput> {
    edge(this forwardTo nextNode)
    return nextNode
}
```

Finish-node reachability check (runs at build time):

```kotlin
if (!isFinishReachable(start)) {
    throw IllegalStateException(
        "Finish node is not reachable from the start node in the subgraph '$parentName'."
    )
}
```

Parallel execution primitive (each branch runs in a forked context; checkpoints are not
supported inside parallel branches; merge picks/combines one resulting context via
`this.replace(result.context)`):

```kotlin
public fun <Input, Output> parallel(
    vararg nodes: AIAgentNodeBase<Input, Output>,
    dispatcher: CoroutineDispatcher = Dispatchers.Default,
    name: String? = null,
    merge: suspend AIAgentParallelNodesMergeContext<Input, Output>.() -> ParallelNodeExecutionResult<Output>,
): AIAgentNodeDelegate<Input, Output>
```

**Property delegation idiom:** both `AIAgentNodeDelegate` and `AIAgentSubgraphDelegate` are
used with `by`, and the *property name becomes the node/subgraph name* when no explicit name is
given (`AIAgentNodeDelegate.getValue`: `name = name ?: property.name`). This is why every real
example writes `val callLLM by nodeLLMRequest()`.

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/builder/AIAgentNodeDelegate.kt`

```kotlin
public inline fun <reified T> transform(noinline transformation: suspend (Output) -> T): AIAgentNodeDelegate<Input, T>
```

(`transform` is heavily used to collapse streaming `Flow<StreamFrame>` outputs — see §5.)

### 1.3 Node execution model & edge resolution

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentNode.kt`

```kotlin
public var edges: List<AIAgentEdge<TOutput, *>> = emptyList()
    private set
```
KDoc (verbatim): *"The list starts empty and can only be extended via [addEdge]. Edges are
evaluated in order during [resolveEdge]: the first edge that successfully processes the node
output is selected."*

```kotlin
public suspend fun resolveEdge(
    context: AIAgentGraphContextBase,
    nodeOutput: TOutput
): ResolvedEdge? {
    for (currentEdge in edges) {
        val output = currentEdge.forwardOutputUnsafe(nodeOutput, context)

        if (!output.isEmpty) {
            return ResolvedEdge(currentEdge, output.value)
        }
    }

    return null
}
```

Edge construction (`forwardTo`), also in `AIAgentNode.kt`:

```kotlin
@EdgeTransformationDslMarker
public infix fun <OutgoingInput> forwardTo(
    otherNode: AIAgentNodeBase<OutgoingInput, *>
): AIAgentEdgeBuilderIntermediate<TOutput, TOutput, OutgoingInput>
```

Key semantics for the tutorial:
- **First matching edge wins**; an edge "matches" when its composed
  `forwardOutputComposition` yields a non-empty `Option`. If no edge matches, execution of that
  branch stops (a node without a matching successor is a silent dead end — order your edges
  deliberately).
- Multiple matching *outgoing* edges are **not** fanned out — only one successor runs per node
  execution (fan-out requires the explicit `parallel { }` primitive).

### 1.4 Edge DSL: conditions & transformations

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/builder/AIAgentEdgeBuilder.kt`

```kotlin
@EdgeTransformationDslMarker
public infix fun onCondition(
    block: suspend AIAgentGraphContextBase.(output: IntermediateOutput) -> Boolean
): AIAgentEdgeBuilderIntermediate<IncomingOutput, IntermediateOutput, OutgoingInput>

@EdgeTransformationDslMarker
public infix fun <NewIntermediateOutput> transformed(
    block: suspend AIAgentGraphContextBase.(IntermediateOutput) -> NewIntermediateOutput
): AIAgentEdgeBuilderIntermediate<IncomingOutput, NewIntermediateOutput, OutgoingInput>
```

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/extension/AIAgentEdges.kt`
(all are infix extensions on `AIAgentEdgeBuilderIntermediate`; all take a trailing lambda):

```kotlin
public inline infix fun <..., reified T : Any> ....onIsInstance(klass: KClass<T>): ...
public inline infix fun <..., reified T : MessagePart> ....onMessageParts(klass: KClass<T>): ... // → List<T>
public infix fun ....onTextMessage(block: suspend (MessagePart.Text) -> Boolean): ...            // → String
public infix fun ....onToolCalls(block: suspend (MessagePart.Tool.Call) -> Boolean): ...         // → ToolCalls
public inline infix fun <..., reified TResult> ....onSuccessful(crossinline condition: suspend (TResult) -> Boolean): ...
public inline infix fun <..., reified TResult> ....onFailure(crossinline condition: suspend (error: String) -> Boolean): ...
public inline fun <..., reified Args> ....onToolCall(tool: Tool<Args, *>, crossinline block: suspend (Args) -> Boolean): ... // → MessagePart.Tool.Call
public infix fun ....onToolCall(tool: Tool<*, *>): ...                                            // → MessagePart.Tool.Call
public infix fun ....asUserMessage(transform: suspend (IntermediateOutput) -> String): ...       // → Message.User
public infix fun ....asToolResultMessage(filter: suspend (ReceivedToolResult) -> Boolean): ...    // → Message.User
```

Representative implementation (verbatim) showing how `onToolCalls` composes and why the
predicate is mandatory:

```kotlin
@EdgeTransformationDslMarker
public infix fun <IncomingOutput, IntermediateOutput, OutgoingInput> AIAgentEdgeBuilderIntermediate<IncomingOutput, IntermediateOutput, OutgoingInput>.onToolCalls(
    block: suspend (MessagePart.Tool.Call) -> Boolean
): AIAgentEdgeBuilderIntermediate<IncomingOutput, ToolCalls, OutgoingInput> {
    return onMessageParts(MessagePart.Tool.Call::class)
        .onCondition { toolCalls ->
            toolCalls.any { block(it) }
        }.transformed { toolCalls ->
            ToolCalls(toolCalls.filter { block(it) })
        }
}
```

The idiomatic usages you'll see everywhere are `onToolCalls { true }` and
`onTextMessage { true }` (the KDoc calls this out: *"The default condition onToolCalls { true }
will create a conditional edge checking that there at list one tool call"*).

### 1.5 Java interop

**File:** `agents/agents-core/src/jvmCommonMain/kotlin/ai/koog/agents/core/agent/entity/GraphStrategyBuilder.kt`

```kotlin
public class GraphStrategyBuilder(private val strategyName: String) {
    public fun <Input : Any> withInput(clazz: Class<Input>): GraphStrategyBuilderWithInput<Input>
}
public class GraphStrategyBuilderWithInput<Input : Any>(...) {
    public fun <Output : Any> withOutput(clazz: Class<Output>): TypedGraphStrategyBuilder<Input, Output>
}
public class TypedGraphStrategyBuilder<Input : Any, Output : Any>(...) {
    public fun withToolSelectionStrategy(strategy: ToolSelectionStrategy): TypedGraphStrategyBuilder<Input, Output>
    public val nodeStart: StartNode<Input>
    public val nodeFinish: FinishNode<Output>
    public fun <IncomingOutput, OutgoingInput> edge(...)
    public fun build(): AIAgentGraphStrategy<Input, Output>
}
```

Live Java usage: `examples/javaone-2026/src/main/java/ai/koog/examples/javone2026/KoogAgentService.java`.

---

## 2. Predefined Nodes (verified signatures)

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/extension/AIAgentNodes.kt`

All take `name: String? = null` first (property-delegate name is the fallback). Input/output
types are exact:

| Factory | I/O types |
|---|---|
| `nodeLLMRequest()` | `String → Message.Assistant` |
| `nodeLLMRequestOnlyCallingTools()` | `String → Message.Assistant` (no plain-text replies) |
| `nodeLLMRequestWithoutTools()` | `String → Message.Assistant` (tools hidden) |
| `nodeLLMRequestForceOneTool(tool: ToolDescriptor)` | `String → Message.Assistant` |
| `nodeLLMRequestMultipleChoices()` | `String → LLMChoice` |
| `nodeLLMRequestStreaming(structureDefinition: StructureDefinition? = null)` | `String → Flow<StreamFrame>` |
| `nodeLLMRequestStreaming(structureDefinition, transformStreamData: suspend (Flow<StreamFrame>) -> Flow<T>)` | `String → Flow<T>` |
| `nodeLLMRequestStructured(config: StructuredRequestConfig<T>, fixingParser)` / reified `nodeLLMRequestStructured<T>(examples, fixingParser)` | `String → Result<StructuredResponse<T>>` |
| `nodeLLMCompressHistory(strategy = HistoryCompressionStrategy.WholeHistory, retrievalModel, preserveMemory = true)` | `T → T` (pass-through) |
| `nodeExecuteTools(parallel: Boolean = false)` | `ToolCalls → ReceivedToolResults` |
| `nodeLLMSendToolResults()` | `ReceivedToolResults → Message.Assistant` |
| `nodeLLMSendToolResultsOnlyCallingTools()` / `…WithoutTools()` / `…ForceOneTool(tool)` / `…MultipleChoices()` | `ReceivedToolResults → …` |
| `nodeLLMSendToolResultsStreaming(structureDefinition = null)` | `ReceivedToolResults → Flow<StreamFrame>` |
| `nodeExecuteSingleTool()` | `MessagePart.Tool.Call → ReceivedToolResult` |
| `nodeExecuteSingleTool(tool: Tool<ToolArg, TResult>, doAppendPrompt = true)` | `ToolArg → SafeTool.Result<TResult>` |
| `nodeSetStructuredOutput(config: StructuredRequestConfig<T>)` | `TInput → TInput` (pass-through; mutates prompt) |
| `nodeLLMModerateText(moderatingModel, includeCurrentPrompt)` | `String → ModeratedMessage` |
| `nodeLLMModerateMessage(moderatingModel, includeCurrentPrompt)` | `Message → ModeratedMessage` |

`nodeLLMSendMessage*` variants (`nodeLLMSendMessage`, `…Streaming`, `…Structured`, …) mirror the
String-input family but accept a `Message.User` instead of appending `user(text)`.

Tool-loop wrapper types (same file, verbatim):

```kotlin
@Serializable
public data class ToolCalls(val toolCalls: List<MessagePart.Tool.Call>)

@Serializable
public data class ReceivedToolResults(val toolResults: List<ReceivedToolResult>)
```

Canonical implementations (verbatim):

```kotlin
public fun nodeLLMRequest(
    name: String? = null,
): AIAgentNodeDelegate<String, Message.Assistant> =
    node(name) { message ->
        llm.writeSession {
            appendPrompt {
                user(message)
            }
            requestLLM()
        }
    }
```

```kotlin
public fun nodeExecuteTools(
    name: String? = null,
    parallel: Boolean = false,
): AIAgentNodeDelegate<ToolCalls, ReceivedToolResults> =
    node(name) {
        ReceivedToolResults(executeTools(environment, it.toolCalls, parallel))
    }
```

```kotlin
public fun nodeLLMSendToolResults(
    name: String? = null
): AIAgentNodeDelegate<ReceivedToolResults, Message.Assistant> =
    node(name) {
        llm.writeSession {
            appendPrompt {
                user {
                    it.toolResults.forEach { toolResult -> toolResult(toolResult.toMessagePart()) }
                }
            }

            requestLLM()
        }
    }
```

Note the teaching point: `nodeExecuteTools` runs tools through the **`environment`** (safe,
sandboxed execution) and does *not* touch the prompt; `nodeLLMSendToolResults` writes the
results into the prompt as a user message and calls the LLM again.

---

## 3. The Canonical Tool Loop

### 3.1 `singleRunStrategy` (framework source, verbatim)

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentSimpleStrategies.kt`

```kotlin
@JvmOverloads
public fun singleRunStrategy(parallelTools: Boolean = false): AIAgentGraphStrategy<String, String> = strategy<String, String>("single_run") {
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

The loop `nodeCallLLM → nodeExecuteTool → nodeSendToolResult → nodeCallLLM` continues while the
assistant message contains tool calls, and terminates on the plain-text edge. Ordered,
first-match edge resolution (§1.3) is exactly what makes this work — and why the unconditional
edge `nodeStart forwardTo nodeCallLLM` comes first everywhere.

### 3.2 Calculator tutorial graph (docs, verbatim)

**File:** `docs/docs/agents/graph-based-agents.md` (lines 87–98; identical shape in the
Kotlin/Java/MCP tabs):

```kotlin
val calculatorAgentStrategy = strategy<String, String>("Simple calculator") {
    val nodeSendInput by nodeLLMRequest()
    val nodeExecuteTool by nodeExecuteTools()
    val nodeSendToolResult by nodeLLMSendToolResults()

    edge(nodeStart forwardTo nodeSendInput)
    edge(nodeSendInput forwardTo nodeFinish onTextMessage { true })
    edge(nodeSendInput forwardTo nodeExecuteTool onToolCalls { true })
    edge(nodeExecuteTool forwardTo nodeSendToolResult)
    edge(nodeSendToolResult forwardTo nodeFinish onTextMessage { true })
    edge(nodeSendToolResult forwardTo nodeExecuteTool onToolCalls { true })
}
```

---

## 4. How Tools Reach LLM Nodes

### 4.1 Tool declaration

**File:** `agents/agents-tools/src/commonMain/kotlin/ai/koog/agents/core/tools/ToolBase.kt`

```kotlin
public abstract class ToolBase<TArgs, TResult>(
    public val argsType: TypeToken,
    public val resultType: TypeToken,
    public val descriptor: ToolDescriptor,
    ...
    public val metadata: Map<String, String> = emptyMap(),
) {
    public val name: String get() = descriptor.name
    ...
    public abstract suspend fun execute(args: TArgs, metadata: ToolCallMetadata): TResult
```

**File:** `agents/agents-tools/src/commonMain/kotlin/ai/koog/agents/core/tools/Tool.kt`

```kotlin
public abstract class Tool<TArgs, TResult>(...) {
    ...
    public abstract suspend fun execute(args: TArgs): TResult
}
```

(These are **abstract classes**, not interfaces; args/result are serialized via `descriptor` +
`encodeArgs`/`decodeArgs` helpers. Annotation-based and class-based declaration styles are
documented in `docs/docs/tools/annotation-based-tools.md` and `docs/docs/tools/class-based-tools.md`;
`ToolSet` (JVM, reflective) groups tools — e.g. `MathTools()`.)

### 4.2 ToolRegistry (agent level)

**File:** `agents/agents-tools/src/commonMain/kotlin/ai/koog/agents/core/tools/ToolRegistry.kt`

```kotlin
public class ToolRegistry internal constructor(tools: List<ToolBase<*, *>> = emptyList()) {
    public constructor(init: ToolRegistryBuilder.() -> Unit) : this(ToolRegistryBuilder().apply(init).build().tools)
    public val tools: List<ToolBase<*, *>>
    public fun getToolOrNull(toolName: String): ToolBase<*, *>?
    public fun getTool(toolName: String): ToolBase<*, *>
    public inline fun <reified T : ToolBase<*, *>> getTool(): T
    public operator fun plus(toolRegistry: ToolRegistry): ToolRegistry
    public fun add(tool: ToolBase<*, *>)
    public fun addAll(vararg tools: ToolBase<*, *>)
    public companion object {
        public fun builder(): ToolRegistryBuilder = ToolRegistryBuilder()
        public val EMPTY: ToolRegistry = ToolRegistry(emptyList())
    }
}
```

Usage (docs `graph-based-agents.md` line 391, verbatim): `ToolRegistry { tools(MathTools()) }`.
Usage (examples): `ToolRegistry { tool(AskUser); tools(MoneyTransferTools().asTools()) }`
(`RoutingViaGraph.kt`). Registered into the agent via
`AIAgent(toolRegistry = ...)` or `AIAgent.builder().toolRegistry(toolRegistry)` (both patterns
appear in `StreamingAgentWithTools.kt`).

### 4.3 Per-subgraph tool scoping — the actual mechanism

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt`

`ToolSelectionStrategy` is defined here (line 432):

```kotlin
public sealed interface ToolSelectionStrategy {
    public data object ALL : ToolSelectionStrategy
    ...
    public data class AutoSelectForTask(...) : ToolSelectionStrategy
    public data class Tools(val tools: List<ToolDescriptor>) : ToolSelectionStrategy
}
```

(plus `NONE`). Every subgraph execution resolves its effective toolset once, up front
(verbatim, `AIAgentSubgraphBase.execute` → `selectTools`):

```kotlin
private suspend fun selectTools(context: AIAgentContext) = when (toolSelectionStrategy) {
    is ToolSelectionStrategy.ALL -> context.llm.tools
    is ToolSelectionStrategy.NONE -> emptyList()
    is ToolSelectionStrategy.Tools -> toolSelectionStrategy.tools
    is ToolSelectionStrategy.AutoSelectForTask -> context.llm.writeSession {
        val initialPrompt = prompt
        replaceHistoryWithTLDR()
        appendPrompt {
            user {
                selectRelevantTools(tools, toolSelectionStrategy.subtaskDescription)
            }
        }
        val selectedTools = this.requestLLMStructured(
            config = StructuredRequestConfig(
                default = StructuredRequest.Manual(
                    JsonStructure.create<SelectedTools>(
                        schemaGenerator = StandardJsonSchemaGenerator,
                        examples = listOf(SelectedTools(listOf()), SelectedTools(tools.map { it.name }.take(3))),
                    ),
                ),
            ),
            fixingParser = toolSelectionStrategy.fixingParser,
        ).getOrThrow()
        prompt = initialPrompt
        tools.filter { it.name in selectedTools.data.tools.toSet() }
    }
}
```

And the subgraph KDoc describes the full override protocol (verbatim excerpt):

> *"Resolves the effective toolset according to the configured [ToolSelectionStrategy] and
> replaces [context]'s LLM context with an updated one, overriding `tools`, and optionally
> `model`, `prompt.params` and `responseProcessor` for the duration of the subgraph execution.
> ... Restores the original LLM context afterwards, preserving the updated message history."*

So the chain is: **agent `ToolRegistry` → `context.llm.tools` → per-subgraph
`ToolSelectionStrategy` filter → `llm.writeSession { requestLLM() }` embeds the current
descriptor list into the prompt**. LLM nodes never reference tools directly. `AutoSelectForTask`
is the LLM-driven "pick relevant tools" strategy, implemented with a structured-output call
inside the same file.

### 4.4 Dynamic per-request tool filtering

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/session/AIAgentLLMWriteSessionCommon.kt`

```kotlin
public var tools: List<ToolDescriptor> by ActiveProperty(tools) { isActive }
public var model: LLModel by ActiveProperty(model) { isActive }
public var prompt: Prompt by ActiveProperty(prompt) { isActive }
```

Inside any node body you can therefore write `llm.writeSession { tools = tools.filter { ... } }`
before `requestLLM()` (pattern documented in `docs/docs/custom-subgraphs.md`). The session also
exposes tool-choice controls (verbatim names): `setToolChoice`, `setToolChoiceAuto`,
`setToolChoiceRequired`, `setToolChoiceNone`, `setToolChoiceNamed(toolName)`, `unsetToolChoice`,
`dropTrailingToolCalls`, `findTool(tool)`.

---

## 5. Streaming Mechanics

### 5.1 `StreamFrame`

**File:** `prompt/prompt-model/src/commonMain/kotlin/ai/koog/prompt/streaming/StreamFrame.kt`

```kotlin
public sealed interface StreamFrame {
    public sealed interface CompleteFrame : StreamFrame { public val index: Int? }
    public sealed interface DeltaFrame : StreamFrame { public val index: Int? }
    public data class TextDelta(...) : ...
    public data class TextComplete(...) : ...
    public data class ReasoningDelta(...) : ...
    public data class ReasoningComplete(...) : ...   // includes encrypted: String?
    public data class ToolCallDelta(...) : ...
    public data class ToolCallComplete(...) : ...    // lazily parses content as JSON
    public data class End(...) : ...
}
```

Collapse helper — **File:**
`prompt/prompt-model/src/commonMain/kotlin/ai/koog/prompt/streaming/StreamFrameExt.kt:89`:

```kotlin
public fun Iterable<StreamFrame>.toMessageResponse(): Message.Assistant
```

### 5.2 Write-session streaming API

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/session/AIAgentLLMWriteSessionCommon.kt`

```kotlin
public suspend fun requestLLMStreaming(): Flow<StreamFrame>
public suspend fun requestLLMStreaming(definition: StructureDefinition? = null): Flow<StreamFrame>
public suspend fun <T> requestStreaming(
    ...,
    transformStreamData: suspend (Flow<StreamFrame>) -> Flow<T>
): Flow<T>
```

### 5.3 Streaming graph nodes

From `AIAgentNodes.kt` (verbatim, §2 tables): `nodeLLMRequestStreaming()` produces
`String → Flow<StreamFrame>`; `nodeLLMSendToolResultsStreaming()` produces
`ReceivedToolResults → Flow<StreamFrame>`. Both accept an optional `structureDefinition`.

### 5.4 The complete, canonical streaming-with-tools graph (verbatim)

**File:** `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/streaming/StreamingAgentWithTools.kt`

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

This is the single best tutorial snippet: it shows the `transform { it.toList().toMessageResponse() }`
collapse pattern that lets streaming nodes plug into the ordinary `onToolCalls`/`onTextMessage`
dispatch, and notes that the streaming call itself fires the frame-by-frame events.

Observing frames via events, same file (verbatim):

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

The same file also demonstrates the builder API:
`AIAgent.builder().graphStrategy { streamingWithToolsStrategy() }.promptExecutor(executor).prompt(...).llmModel(...).toolRegistry(toolRegistry).install(installFeatures).build()`.

### 5.5 Streaming to transport

- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/streaming/StreamingKtorServer.kt`
  — collects a `Flow<StreamFrame>` and forwards frames to a Ktor SSE response.
- Incremental markdown rendering over streams:
  `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/structuredoutput/markdown/MarkdownStreamingWithToolsExample.kt`
  and `MarkdownStreamingDataExample.kt`; docs coverage in `docs/docs/streaming-api.md`
  (StreamFrame type tour, event-handler recipes, `StreamingMarkdownParser` section).
- Event-handler source of truth:
  `agents/agents-features/agents-features-event-handler/src/commonMain/kotlin/ai/koog/agents/features/eventHandler/feature/`
  (`EventHandler.kt`, `EventHandlerConfigCommon.kt`).

---

## 6. Subgraphs

### 6.1 Composition & typing — real routing example (verbatim excerpts)

**File:** `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/banking/routing/RoutingViaGraph.kt`

```kotlin
val strategy = strategy<String, String>("banking assistant") {
    val classifyRequest by subgraph<String, ClassifiedBankRequest>(
        tools = listOf(AskUser)
    ) {
        val requestClassification by nodeLLMRequestStructured<ClassifiedBankRequest>(
            examples = listOf(
                ClassifiedBankRequest(
                    requestType = RequestType.Transfer,
                    userRequest = "Send 25 euros to Daniel for dinner at the restaurant."
                ),
                ...
            ),
            fixingParser = StructureFixingParser(
                model = OpenAIModels.Chat.GPT4oMini,
                retries = 2,
            )
        )

        val callLLM by nodeLLMRequest()
        val callAskUserTool by nodeExecuteTools()

        edge(nodeStart forwardTo requestClassification)
        edge(
            requestClassification forwardTo nodeFinish
                onCondition { it.isSuccess }
                transformed { it.getOrThrow().data }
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
        edge(callAskUserTool forwardTo requestClassification transformed { it.toolResults.first().output })
    }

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
    ) { request -> ... }

    edge(nodeStart forwardTo classifyRequest)

    edge(classifyRequest forwardTo transferMoney onCondition { it.requestType == RequestType.Transfer })
    edge(classifyRequest forwardTo transactionAnalysis onCondition { it.requestType == RequestType.Analytics })

    // assume that subgraph always returns successfull results
    edge(transferMoney forwardTo nodeFinish)
    edge(transactionAnalysis forwardTo nodeFinish)
}
```

Teaching points visible here: subgraphs are typed nodes in the parent graph; edges into/out of
them use `transformed` to adapt types (including `it.getOrThrow().data` on
`Result<StructuredResponse<T>>`); self-loop edges with `transformed` can nudge a chatty model
back onto tools; `subgraphWithTask(tools = ..., llmModel = ...) { input -> taskString }` is the
one-shot "do this task, return typed output" macro.

### 6.2 `subgraphWithTask`

**File:** `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/ext/agent/AIAgentSubgraphExt.kt`
(package `ai.koog.agents.ext.agent`)

```kotlin
public inline fun <reified Input, reified Output> subgraphWithTask(
    name: String? = null,
    toolSelectionStrategy: ToolSelectionStrategy = ToolSelectionStrategy.ALL,
    llmModel: LLModel? = null,
    llmParams: LLMParams? = null,
    parallelTools: Boolean = false,
    assistantResponseRepeatMax: Int? = null,
    responseProcessor: ResponseProcessor? = null,
    freshHistory: Boolean = false,
    noinline defineTask: suspend AIAgentGraphContextBase.(input: Input) -> String
): AIAgentSubgraphDelegate<Input, Output>
```

Internally it injects a `FinishTool<Output>` (tool name constant:
`FINALIZE_SUBGRAPH_TOOL_NAME = "finalize_task_result"`) and wires a standard tool loop via
`setupSubgraphWithTask` — i.e., it is itself built from the same primitives. There is also
`subgraphWithVerification(...)` in the same file. (A `tools = listOf(...)` convenience overload
family exists, as used by RoutingViaGraph.)

### 6.3 `freshHistory` semantics (verbatim from `AIAgentSubgraph.kt` constructor KDoc)

> *"freshHistory: When true, the subgraph starts with only the parent's system messages;
> user/assistant conversation turns are not inherited. The subgraph's history is discarded upon
> completion."*

Implementation (verbatim, inside `AIAgentSubgraphBase.execute`):

```kotlin
val innerPrompt = context.llm.prompt.copy(
    messages = if (freshHistory) {
        context.llm.prompt.messages.filterIsInstance<Message.System>()
    } else {
        context.llm.prompt.messages
    },
    params = effectiveParams,
)
```

### 6.4 Parallel execution

`parallel(vararg nodes, dispatcher, name, merge)` — see §1.2. Each branch gets
`initialContext.fork()`; results arrive as `ParallelResult(nodeName, nodeInput,
ParallelNodeExecutionResult(output, nodeContext))`; the merge lambda returns one
`ParallelNodeExecutionResult` whose context is adopted via `this.replace(result.context)`.
Checkpoints/persistence are explicitly unsupported inside parallel branches (throws
`IllegalStateException("Checkpoints are not supported in parallel execution...")`).
Docs: `docs/docs/parallel-node-execution.md`. For parallel *tool* execution simply use
`nodeExecuteTools(parallel = true)`.

---

## 7. Documentation Map

| Topic | Path |
|---|---|
| Graph strategies main doc (edge condition table*, Mermaid viz, tone strategy with compression node, Java tabs) | `docs/docs/custom-strategy-graphs.md` |
| Full graph + tools tutorial (calculator, `MathTools` ToolSet, `ToolRegistry { tools(MathTools()) }`) | `docs/docs/agents/graph-based-agents.md` |
| Streaming (StreamFrame tour, event handlers, markdown streaming, streaming+tools) | `docs/docs/streaming-api.md` |
| Subgraphs (tool scoping, dynamic tools via `llm.writeSession { tools = ... }`) | `docs/docs/custom-subgraphs.md` |
| Nodes & predefined components | `docs/docs/nodes-and-components.md` |
| Custom nodes | `docs/docs/custom-nodes.md` |
| Data transfer between nodes | `docs/docs/data-transfer-between-nodes.md` |
| Predefined strategies | `docs/docs/predefined-agent-strategies.md` |
| Subgraph overview | `docs/docs/subgraphs-overview.md` |
| Parallel execution | `docs/docs/parallel-node-execution.md` |
| Tools overview / class-based / annotation-based | `docs/docs/tools/index.md`, `docs/docs/tools/class-based-tools.md`, `docs/docs/tools/annotation-based-tools.md` |
| Structured output | `docs/docs/structured-output.md` |
| History compression | `docs/docs/history-compression.md` |
| Event handlers | `docs/docs/features/agent-event-handlers.md` |
| Chat memory | `docs/docs/features/chat-memory/` |
| Tracing | `docs/docs/features/tracing.md` |
| Basic agents | `docs/docs/agents/basic-agents.md` |

*Caveat: the edge-condition table at `custom-strategy-graphs.md:96` lists `onToolNotCalled`,
which does not exist in source (use `onCondition`).

## 8. Example Files Using Graph Strategies

- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/streaming/StreamingAgentWithTools.kt` — streaming graph + tool loop + `handleEvents` (best overall; §5.4)
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/streaming/StreamingKtorServer.kt` — `Flow<StreamFrame>` → SSE
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/banking/routing/RoutingViaGraph.kt` — subgraph routing + structured classification + `subgraphWithTask` (§6.1)
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/calculator/CalculatorTools.kt` — ToolSet + ToolRegistry tutorial graph
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/tone/ToneStrategy.kt` — multi-subgraph strategy
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/chess/Chess.kt` — graph with multiple subgraphs
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/structuredoutput/markdown/MarkdownStreamingWithToolsExample.kt`, `MarkdownStreamingDataExample.kt` — structured output + streaming
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/planner/PlannerAgentExample.kt` — planner strategy
- `examples/trip-planning-example/src/main/kotlin/ai/koog/examples/tripplanning/Agent.kt` — real-world graph (strategy ~line 137)
- `examples/simple-examples/src/main/kotlin/ai/koog/agents/example/mcp/UnityMcpAgent.kt` — MCP tools in graph agents
- `examples/acp-agent/src/main/kotlin/ai/koog/examples/acp/KoogAgentSupport.kt` — graph strategy in an ACP server
- `examples/spring-ai-kotlin/src/main/kotlin/` … `CustomerSupportGraphService.kt` — koog graph in Spring
- `examples/devoxx-belgium-2025/src/main/kotlin/` … `sandwich/agents/AgentStrategy.kt`
- `examples/javaone-2026/src/main/java/ai/koog/examples/javone2026/KoogAgentService.java` — Java interop via `AIAgentGraphStrategy.builder(...)` (§1.5)

## 9. Combining Graphs with Features

- **Tracing is graph-aware.** `agents/agents-features/agents-features-trace/src/commonMain/kotlin/ai/koog/agents/features/tracing/feature/Tracing.kt`
  casts the running strategy (line 179): `val strategy = eventContext.strategy as AIAgentGraphStrategy`
  and serializes the topology with `graph = strategy.startNodeToGraph()` (line 187); it also
  intercepts subgraph lifecycle events (`pipeline.interceptSubgraphExecutionStarting`, ~line 267,
  emitting `SubgraphExecutionStartingEvent` with `subgraphName = eventContext.subgraph.name`).
- **Persistence / resumability.** `agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/Persistence.kt`
  snapshots execution at node boundaries. The graph engine cooperates via
  `ExecutionPointNode`/`ExecutionPoint` in `AIAgentSubgraph.kt` (`enforceExecutionPoint`,
  `getExecutionPoint`, `resetExecutionPoint`) — a resumed execution re-enters the subgraph at the
  forced node. Note: node `execute` may return `null` "when the execution was interrupted and is
  expected to be resumed later" (`AIAgentNode.kt` KDoc), and `null` + pending checkpoint also
  signals subgraph interruption. Not supported inside `parallel { }` branches (§6.4).
- **History compression** rides along as a plain node:
  `nodeLLMCompressHistory(...)` (§2) is a pass-through `T → T` calling
  `replaceHistoryWithTLDR(strategy, preserveMemory)` on the write session; the tone-strategy
  example in `docs/docs/custom-strategy-graphs.md` inserts it into a tool loop. Docs:
  `docs/docs/history-compression.md`.
- **Structured output**: `nodeLLMRequestStructured` / `nodeLLMSendMessageStructured`
  (`→ Result<StructuredResponse<T>>`), `nodeSetStructuredOutput(config)` to adjust the prompt
  schema for later calls, `StructureFixingParser` for malformed-LLM-output recovery (see
  RoutingViaGraph §6.1), and the `subgraphWithTask<Input, Output>` macro returning typed data.
  Docs: `docs/docs/structured-output.md`.
- **Event handlers** (`handleEvents { }` from
  `agents/agents-features/agents-features-event-handler/`) observe node/tool/streaming events
  independently of graph shape — including `onToolCallStarting`, `onLLMStreamingFrameReceived`,
  `onLLMStreamingFailed`, `onLLMStreamingCompleted` (§5.4). Subgraph lifecycle events
  (`SubgraphExecutionStartingEvent` etc.) live in
  `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/model/events/`.
- **Chat/long-term memory** features (`agents-features-chat-memory-sql`,
  `agents-features-memory`, `agents-features-longterm-memory`) operate at session/prompt level
  and are graph-agnostic. Docs: `docs/docs/features/chat-memory/`.
- Cross-references already in `reference/`: `functional-vs-graph-strategies.md`,
  `agent-strategies-deep-dive.md`, `koog-constructs.md`, `tools-deep-dive.md`. Note that
  `reference/agent-streaming.md` predates the current API (mentions `streamTokens` /
  `StreamedContent` which no longer exist) — do not cite those names from it.

## 10. Suggested Tutorial Flow (derived from evidence)

1. Concepts: a strategy is a typed graph; nodes are property-delegated (`by`), names come from
   property names; edges resolve first-match (§1.1–1.3).
2. Hello tool-loop: dissect `singleRunStrategy` / calculator graph edge-by-edge (§3).
3. Tools: `Tool`/`ToolBase` → `ToolRegistry` → agent; scoping via `ToolSelectionStrategy`
   (`ALL`/`NONE`/`Tools`/`AutoSelectForTask`) and dynamic `llm.writeSession { tools = ... }` (§4).
4. Streaming: `nodeLLMRequestStreaming()` + `transform { toList().toMessageResponse() }` +
   `handleEvents` frames; SSE transport example (§5).
5. Subgraphs: typed composition (`RoutingViaGraph`), `subgraphWithTask`, `freshHistory`,
   `parallel` (§6).
6. Features: tracing topology capture, persistence/ExecutionPoint, compression node, structured
   output (§9).
