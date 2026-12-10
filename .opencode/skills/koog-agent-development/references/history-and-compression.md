# Conversation history, sessions, and history compression (source-verified, koog 1.4.x)

Everything here was verified against the koog checkout (agents-core, prompt-model,
agents-features-tokenizer, docs/docs/history-compression.md, docs/docs/sessions.md).
When memory and this file disagree, this file wins.

Key packages (import paths are load-bearing — people invent wrong ones):

- `ai.koog.agents.core.dsl.extension` — `HistoryCompressionStrategy`, `nodeLLMCompressHistory`,
  `FactRetrievalHistoryCompressionStrategy`, `Concept`, `FactType`
- `ai.koog.agents.core.agent.session` — `AIAgentLLMWriteSession`, `AIAgentLLMReadSession`
- `ai.koog.agents.ext.agent` (in the **agents-core** module, despite the `ext` package) —
  `singleRunStrategyWithHistoryCompression`, `HistoryCompressionConfig`
- `ai.koog.prompt` — `Prompt` (data class: `messages`, `id`, `params`, …)
- `ai.koog.prompt.tokenizer` — `Tokenizer`, `NoTokenizer`, `SimpleRegexBasedTokenizer`, `PromptTokenizer`

## 1. What "history" actually is in koog

The conversation history **is** `session.prompt.messages: List<Message>` on the agent's
LLM session. There is no separate history object. Every `requestLLM*()` call in a *write*
session sends the whole current prompt and appends the assistant response to it.

Consequences to internalize before advising:

- Node/edge payloads are **not** history. Keep them small; history lives in the prompt.
- "Compaction" in koog = rewriting `prompt.messages` (destructively). The framework ships
  TLDR-based compaction plus lower-level manual editing APIs.
- Providers' implicit prompt caching breaks after any compaction (the prefix changed).
  That's an accepted cost; see §7 tradeoffs.

### Read vs write sessions

From a node body or functional-strategy context (`ctx.llm` / context receivers):

```kotlin
llm.readSession { prompt.messages.size }        // read-only view; many can run concurrently
llm.writeSession { appendPrompt { user("hi") } } // exclusive; blocks all other sessions
```

- Backed by a read-write lock: many readers OR one writer.
- Sessions are `AutoCloseable` and close when the lambda returns. Using a captured session
  reference afterwards throws `IllegalStateException: Session already closed` — never leak
  the session out of the lambda; re-enter `llm.writeSession { }` instead.
- Inside a write session, `prompt`, `tools`, `model`, and `responseProcessor` are mutable
  properties, but only while the session is active (guarded by an internal `ActiveProperty`).

### Full write-session API (verified members)

Prompt/history mutation:

| Member | Effect |
|---|---|
| `appendPrompt { user(...) / assistant(...) / message(msg) }` | append messages via `PromptBuilder` |
| `rewritePrompt { prompt -> prompt.withMessages { ... } }` | replace the whole prompt |
| `clearHistory()` | messages := empty (system messages too!) |
| `leaveLastNMessages(n, preserveSystemMessages = true)` | keep last n (+ all System if flag) |
| `dropLastNMessages(n, preserveSystemMessages = true)` | remove last n (System survives if flag) |
| `leaveMessagesFromTimestamp(ts, preserveSystemMessages = true)` | keep messages with `metaInfo.timestamp >= ts` |
| `dropTrailingToolCalls()` | if the last message is an assistant message containing tool calls, drop it (providers reject a user message after unresolved tool calls) |
| `replaceHistoryWithTLDR(strategy, preserveMemory)` | LLM compaction, §3 |

Other session capabilities: `requestLLM()`, `requestLLMWithoutTools()`,
`requestLLMOnlyCallingTools()`, `requestLLMForceOneTool(tool|descriptor)`,
`requestLLMStructured(...)`, `requestLLMStreaming(...)`, `requestModeration(...)`,
`requestLLMMultipleChoices()`, `changeModel(newModel)`, `changeLLMParams(newParams)`,
`setToolChoice/Auto/Required/None/Named/unsetToolChoice()`, `findTool(...)` → `SafeTool`,
`userMessage(text)`, and flow helpers `Flow<T>.toParallelToolCalls(safeTool, concurrency = 16)`.

`Prompt` itself (prompt-model): `Prompt.build(id) { ... }`,
`Prompt.build(existingPrompt, clock) { ... }` (keeps id/messages, appends),
`prompt.withMessages { list -> list }`, `withParams(newParams)`,
`withUpdatedParams { temperature = ...; toolChoice = ... }`, `latestTokenUsage`
(total tokens of the **last assistant message's** `metaInfo` — a per-response usage
number, *not* current context size), `totalTimeSpent`.

## 2. When to compress

Canonical guidance (docs + framework's own strategies):

- Between logical phases (subgraphs) of a strategy.
- When the context gets too long — measured by message count or tokens.

Trigger checks in edge conditions (first-match edge order still applies — put the
compress edge before the pass-through edge):

```kotlin
private suspend fun AIAgentContext.historyIsTooLong(): Boolean =
    llm.readSession { prompt.messages.size > 100 }

edge(executeTool forwardTo compressHistory onCondition { historyIsTooLong() })
edge(executeTool forwardTo sendToolResult)   // fallback, must come second
```

Token-based triggers, in increasing accuracy:

1. `prompt.messages.size` — cheap proxy, what the docs use.
2. `prompt.latestTokenUsage` — exact but only reflects the last response's total usage.
3. `MessageTokenizer` feature (`agents-features-tokenizer`; works on graph, functional,
   and planner pipelines) for local estimated counts:

```kotlin
install(MessageTokenizer) {
    tokenizer = SimpleRegexBasedTokenizer()   // default is NoTokenizer (counts as 0!)
    enableCaching = true                      // wraps in CachingTokenizer
}
// in a node: val tok = featureOrThrow(MessageTokenizer)   (context extension,
// ai.koog.agents.core.agent.context.featureOrThrow)
// tok.promptTokenizer.tokenCountFor(prompt) / tokenCountFor(message)
```

Local tokenizers are estimates of the provider's real tokenizer; treat thresholds as fuzzy.

## 3. TLDR compaction: `replaceHistoryWithTLDR`

```kotlin
llm.writeSession {
    replaceHistoryWithTLDR(
        strategy = HistoryCompressionStrategy.WholeHistory,  // default
        preserveMemory = true                                 // default
    )
}
```

What it does, step by step (verified in `AIAgentLLMWriteSessionCommon`):

1. If `preserveMemory`, scans the current messages for *memory messages* and carries them
   through the compression. Detection is **string-marker based**: a text part containing
   `"Here are the relevant facts from memory"` or `"Memory feature is not enabled"` (the
   LongTermMemory feature's injected wording). If you customize memory prompt templates,
   memory messages may not survive compression.
2. Delegates to `strategy.compress(llmSession, memoryMessages)`.

Built-in strategies all funnel through these protected helpers of
`HistoryCompressionStrategy` (use them in custom strategies):

- `compressPromptIntoTLDR(llmSession)` — `dropTrailingToolCalls()`, appends a user
  message from `ai.koog.agents.core.prompt.Prompts.summarizeInTLDR()`, and calls
  `requestLLMWithoutTools()` (one extra LLM call).
- `composeMessageHistory(originalMessages, tldrMessages, memoryMessages)` builds the new
  history as: all `Message.System` → first `Message.User` **that has a text part**
  (pure-tool-result user messages are skipped) → memory messages → (sorted by timestamp)
  → TLDR messages → trailing tool-call assistant message **re-appended** if the original
  history ended with unresolved tool calls (so `nodeLLMSendToolResults` still works after
  compression).
- `splitHistoryBySystemMessages(messages)` — blocks delimited by system messages.

### Built-in strategies (companion members on `HistoryCompressionStrategy`)

| Member | Shape | Notes |
|---|---|---|
| `NoCompression` | no-op | used as default `fallback` of FactRetrieval |
| `WholeHistory` (default) | `[System, User, Memory, TLDR(everything-but-trailing-tool-calls)]` | 1 LLM call |
| `WholeHistoryMultipleSystemMessages` | per-system-message block, each gets its own TLDR; memory kept only in the first block | for prompts with several injected system messages |
| `FromLastNMessages(n)` | keep+compress only last n; older messages discarded entirely | may cut mid-tool-sequence; compose still re-appends trailing tool calls |
| `FromTimestamp(timestamp)` | like WholeHistory but TLDR covers only messages `>= ts` | `kotlin.time.Instant` |
| `Chunked(chunkSize)` | TLDR per chunk → several TLDR messages | **ceil(n/chunkSize) LLM calls** |
| `FactRetrieval(vararg concepts)` / `FactRetrieval(List<Concept>)` | structured fact extraction, §4 | 1 structured call per concept |

These are factory functions/objects, not data classes — `FromLastNMessages(5)` is a
function call (`@JvmStatic`), which is why Java can call them too. There is **no**
`LastN` or `FactsOnly` member; don't emit those.

### `nodeLLMCompressHistory` — the graph node

```kotlin
val compressHistory by nodeLLMCompressHistory<ReceivedToolResults>(
    strategy = HistoryCompressionStrategy.WholeHistory,
    retrievalModel = null,       // optional cheaper model for the TLDR/fact calls
    preserveMemory = true
)
```

- **Pass-through node**: `T -> T`; the input value is returned unchanged so downstream
  edges/conditionals behave as if the node weren't there. Type `T` is whatever the incoming
  edge carries (e.g. `ReceivedToolResults` in a tool loop, `String` between subgraphs).
- With `retrievalModel` set, it temporarily swaps `session.model`, compresses, and
  restores the model — the pattern to copy for custom "use a cheap model for compaction".
- Between-subgraphs placement:
  `nodeStart then collectInformation then compressHistory then makeTheDecision`.

## 4. FactRetrieval: fact-extraction compaction

```kotlin
FactRetrievalHistoryCompressionStrategy(
    Concept(
        keyword = "user_preferences",
        description = "User's preferences ..., etc.",   // instruction to the extracting LLM
        factType = FactType.MULTIPLE                    // or FactType.SINGLE
    ),
    fallback = HistoryCompressionStrategy.WholeHistory  // default: NoCompression
)
```

Verified behavior (`FactRetrievalHistoryCompressionStrategy.compress`):

- For **each concept**, snapshots the prompt + model, rewrites the session prompt to a
  system instruction + one user message with the whole history (minus trailing unresolved
  tool calls) wrapped in XML tags, and issues a **structured** request
  (`requestLLMStructured`, few-shot examples, `StructureFixingParser` with 3 retries),
  then restores prompt and model. Per-concept failures are isolated (one bad extraction
  doesn't abort; cancellation is re-thrown).
- Result is a **single assistant message** `[CONTEXT RESTORATION]` containing a
  `<compressed_facts>` block with one `<concept>` block per matched concept and a note of
  approximately how many tool results occurred before compression. Fact text and concept
  metadata are XML-escaped to prevent persistent prompt injection across compressions.
- If **no** concept yields facts, it delegates to `fallback` — default `NoCompression`,
  i.e. history does **not** shrink. When the goal is guaranteed size reduction under a
  token limit, pass `fallback = HistoryCompressionStrategy.WholeHistory`.
- The `[CONTEXT RESTORATION]` text explicitly warns the model that active task state and
  recent flow may be lost — choose this strategy when you know which facts matter
  (preferences, product details, "was the issue resolved"), not for general summarization.

Cheaper-model note: extraction optionally accepts a model (`retrieveFactsFromHistory`
is internal; from a graph use `nodeLLMCompressHistory(retrievalModel = ...)`).

## 5. Turnkey: single-run strategy with automatic compaction

```kotlin
val strategy = singleRunStrategyWithHistoryCompression(
    HistoryCompressionConfig(
        isHistoryTooBig = { prompt -> prompt.messages.size > 50 },
        compressionStrategy = HistoryCompressionStrategy.WholeHistory,
        retrievalModel = null
    ),
    parallelTools = false
)
```

- `ai.koog.agents.ext.agent` package, **agents-core** module.
- Graph: `singleRunStrategy` + a `nodeLLMCompressHistory` step that fires **after
  `nodeExecuteTools`, before sending results**, selected by
  `llm.readSession { config.isHistoryTooBig(prompt) }` edges; after compression a custom
  `node<ReceivedToolResults, Message.Assistant>` calls `requestLLM()` again so the loop
  continues on the compressed context.
- `isHistoryTooBig` receives the `Prompt`, so token-estimate triggers can close over an
  external tokenizer even without the feature installed.

## 6. History vs persistence vs memory (the three-way confusion)

| Concern | Mechanism | Cross-run? |
|---|---|---|
| History inside one run | `prompt.messages` on the session | no |
| Resume a crashed run mid-graph | `Persistence` feature checkpoints — **graph-only** (see strategies.md) | restores exact graph state incl. compressed/uncompressed prompt |
| Multi-turn chat across runs | sessions keyed by `sessionId` + `ChatMemory` feature: loads stored messages at strategy start, re-seeds via `llm.writeSession { prompt = prompt.withMessages(...) }`, stores `prompt.messages` at completion (nothing stored if the run throws — see strategies.md §workarounds) | yes |
| Semantic long-term memory | `LongTermMemory` feature (RAG over facts; injects the "Here are the relevant facts from memory" message) | yes |
| Context size control | this file: compression/truncation APIs | per-run decisions |

Interactions that bite:

- Compaction + checkpoints: a checkpoint taken after compression resumes from the
  compressed state; original messages are gone unless you stored them yourself.
- Compaction + ChatMemory: `ChatMemory` stores what's in the prompt at completion — if you
  compacted, the *compressed* history is what persists across runs.
- Compaction + LongTermMemory: `preserveMemory = true` only rescues messages matching the
  framework's marker strings (§3).
- Manual truncation (`leaveLastNMessages`, `clearHistory`) has **no** tool-call sanity
  checks — cutting between an assistant tool call and its result produces a provider
  error on the next request. `dropTrailingToolCalls()` fixes only the trailing case;
  prefer the TLDR strategies, which handle this via `composeMessageHistory`.

## 7. Cost & quality tradeoffs (frame these when advising)

- Every compaction costs extra LLM call(s): WholeHistory 1, Chunked ceil(n/c),
  FactRetrieval one structured call per concept. Don't compact every turn.
- Compaction rewrites the prompt prefix → provider-side prompt-cache misses on the next
  request (Anthropic/OpenAI/Gemini implicit caching; cache-hit tokens are reported in
  `ResponseMetaInfo.metadata`, e.g. `cachedContentTokenCount` — see api-drift.md).
- Summaries lose detail (explicitly including task state for FactRetrieval). Keep the
  first user message + system messages (built-in strategies do this) so the agent
  doesn't forget the original goal.
- Compact in the tool loop **between** `nodeExecuteTools` and `nodeLLMSendToolResults` —
  that's the framework's own placement and what the integration tests cover
  (`integration_AIAgentHistoryCompressionAfterToolCalls`,
  `...BeforeToolResult`). Never put a user message after an unresolved assistant tool
  call — that's what `dropTrailingToolCalls()` exists for.

## 8. Custom compression strategies

Kotlin only (Java users stick to the built-ins via the node builder's
`.compressionStrategy(...)`):

```kotlin
class KeepImportantStrategy : HistoryCompressionStrategy() {
    override suspend fun compress(
        llmSession: AIAgentLLMWriteSession,
        memoryMessages: List<Message>
    ) {
        val originalMessages = llmSession.prompt.messages
        val important = originalMessages.filterIsInstance<Message.Assistant>()
            .filter { m -> m.parts.filterIsInstance<MessagePart.Text>().any { "important" in it.text } }
        // helpers available: composeMessageHistory(...), compressPromptIntoTLDR(llmSession),
        // splitHistoryBySystemMessages(...); you may also issue LLM calls via
        // llmSession.requestLLMWithoutTools() or temporarily swap llmSession.model (restore it!).
        llmSession.prompt = llmSession.prompt.withMessages {
            composeMessageHistory(originalMessages, important, memoryMessages)
        }
    }
}
```

The critical step people forget: a `compress` implementation must **assign the new
messages back** (`llmSession.prompt = ...` / `rewritePrompt`); calling
`composeMessageHistory` alone computes and discards the result.

## 9. Testing compaction

- Compression issues its **own** LLM requests (one per TLDR/chunk/concept) — mocked
  executors must answer them, or tests hang/fail. A catch-all
  `mockLLMAnswer("Summary").asDefaultResponse` handles both the real and compression
  calls; be aware the default response is what the TLDR node will append.
- To assert the resulting history, run a minimal strategy
  (`nodeLLMRequest()` → `nodeLLMCompressHistory<T>()` → `nodeFinish`) with
  `getMockExecutor`, then inspect the prompt/messages the same way
  `HistoryCompressionStrategiesTest` (jvmTest in agents-core) does: build an expected
  compressed message list and compare, remembering TLDR content comes from the mock.
- For tool-loop compaction, mirror `AIAgentNodesHistoryCompressionTest`: assert that
  system + first user message survive, a TLDR assistant message is present, and trailing
  tool calls are preserved for the follow-up request.
- Use deterministic timestamps when testing `FromTimestamp` (messages are sorted by
  `metaInfo.timestamp` in `composeMessageHistory`; the agent clock comes from
  `KoogClock`).

## 10. Quick decision guide

| Situation | Do this |
|---|---|
| Long tool-loop agent hitting token limits | `nodeLLMCompressHistory` between `nodeExecuteTools` and `nodeLLMSendToolResults`, guarded by an `onCondition` size check; or `singleRunStrategyWithHistoryCompression` |
| Multi-phase (subgraph) pipeline, phases produce long chatter | `nodeLLMCompressHistory<String>` between phases, `WholeHistory` |
| Many system messages injected over time | `WholeHistoryMultipleSystemMessages` |
| Only recent context matters (scratchpad-style work) | `FromLastNMessages(n)` |
| Keep a per-phase progress log | `Chunked(chunkSize)` |
| Domain-specific facts matter (support tickets, preferences) | `FactRetrieval(vararg Concept(...), fallback = WholeHistory)` |
| Cheap-model compaction | `nodeLLMCompressHistory(retrievalModel = cheapModel)` |
| Just trim without summarizing | `llm.writeSession { leaveLastNMessages(n) }` (mind the tool-call hazard, §6) |
| Conversation continues across process restarts | `ChatMemory`/persistence — compaction alone doesn't persist anything |
