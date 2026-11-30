> Part of the `koog-agent-development` skill. Source-verified against koog 1.4.0. Paths like `docs/docs/...` or `examples/...` refer to the koog repository checkout (github.com/JetBrains/koog); this file is self-contained for answering questions and writing code.

# Koog 1.4.0 — What Changed

Koog **1.4.0** was published on 27 November 2026. One breaking change (Exposed 1.6.0, §B); everything else corrects broken behavior or adds data. Bump coordinates to `ai.koog:koog-agents:1.4.0`.

## A. Tracing and observability overhaul (#2298, #2303, #2227/#2340)

- `addLangfuseExporter()` (on `OpenTelemetryConfig`) now sends `x-langfuse-ingestion-version: 4`, so traces use the Langfuse v4 observations-first data model. Parameters are `langfuseUrl`, `langfusePublicKey`, `langfuseSecretKey`, `timeout`, `traceAttributes` — keys default to `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` env vars, URL to `LANGFUSE_HOST` or `https://cloud.langfuse.com`. Use `addLangfuseSpanAdapter()` for reshaping only.
- Langfuse span attributes: input history and response are single `gen_ai.prompt` / `gen_ai.completion` **JSON arrays** (OpenAI message shape) — the old indexed attributes (`gen_ai.prompt.0…`) are gone; all parts and all parallel tool results survive. `gen_ai.conversation.id` on `create_agent` / `execute_tool` spans enables session filtering; `koog.node.input`/`output` map to `langfuse.observation.input`/`output`; run input/output are copied onto the root `create_agent` observation.
- The `invoke_agent` span now reports the **live conversation and real token usage** (previously it echoed the configured prompt with zero usage). With `setShutdownOnAgentClose(true)`, `closeSdks()` **flushes** the batch processor before shutdown — set it in short-lived processes or final spans are lost.
- Google client puts `thoughtsTokenCount` (and 1.3.0's `cachedContentTokenCount`) into `ResponseMetaInfo.metadata` (streaming + non-streaming); Langfuse maps them to `langfuse.observation.usage_details`. `ResponseMetaInfo` fields: `timestamp`, `totalTokensCount`, `inputTokensCount`, `outputTokensCount`, `modelId`, `metadata: JsonObject?`.

## B. BREAKING — Exposed 1.6.0 (#2321)

`agents-features-sql` and `agents-features-chat-memory-sql` now expose **Exposed 1.x** types (fixes CVE-2026-108474). Affected only if you touch the Exposed-typed surface (pass a `Database` to a provider, implement `ExposedPersistenceFilter`, subclass `CheckpointsTable` / `ChatHistoryTable`):

| Old (Exposed 0.x) | New (Exposed 1.6.0) |
|---|---|
| `org.jetbrains.exposed.sql.Database` | `org.jetbrains.exposed.v1.jdbc.Database` |
| `org.jetbrains.exposed.sql.Table` | `org.jetbrains.exposed.v1.core.Table` |
| `org.jetbrains.exposed.sql.*` | `org.jetbrains.exposed.v1.core.*` / `…v1.jdbc.*` |

`SqlExpressionBuilder` member operators (`eq`, `less`, `greaterEq`, `isNotNull`, `like`, `and`, `or`) are now top-level functions. The graph `Persistence` feature (snapshot module) is **not** affected.

## C. Missing-tools part ordering (#2318)

`MissingToolsConversionStrategy.Missing` (the default for `AIAgentConfig.missingToolsConversionStrategy`) now emits `Message.User(parts = [Tool.Result(present), Text(converted-missing)])` — present tool results **before** converted text. Before, an unregistered tool called in parallel made Anthropic (direct or via Bedrock Converse) reject the whole request. No API change.

## D. Bedrock Converse fixes (#2316)

String tool args (`"1917"`) stay strings on history replay (were converted to numbers and rejected); `BedrockConverseParams.requestMetadata` actually reaches `ConverseRequest`/`ConverseStreamRequest`; nested object tool params keep `required` / `additionalProperties` in the schema.

## E. Bedrock AgentCore runtime SSE (#2292) and housekeeping

`respondTextStream` / `respondInvocationText` (koog-bedrock-agentcore-runtime) now write one `data:` field per line of a chunk (SSE spec). #2333 (Dokka/CI) has no user impact.

---

# Koog 1.3.0 — What Changed

Koog **1.3.0** was published on 23 September 2026. This document summarizes the feature-level changes shipped in 1.3.0 and the follow-up fixes merged shortly after, based on the six commits preceding the current `develop` branch:

| Commit | PR | Area | Type |
|---|---|---|---|
| `13236b54` | #2248 | Langfuse tracing | Bug fix |
| `5e81c227` | #2249 | Google/Gemini token accounting | Bug fix |
| `46e944cd` | #2230 | LLM provider model catalogs | New models |
| `16d83270` | #2254 | Version bump 1.2.0 → 1.3.0 | Release |
| `07405545` | #2292 | Bedrock AgentCore (Ktor) runtime | Bug fix |
| `22e342e0` | #2298 | Langfuse tracing | Behavior change |

No public API was removed. The only removed *behavior* is the old Langfuse indexed-attribute format (#2298) and the incorrect multi-line SSE framing (#2292), both replaced by corrected formats.

---

## 1. New ready-made model definitions for every provider (#2230)

Ready-made `LLModel` constants — with correct capabilities, context windows, and pricing — were added for the latest models, so they no longer need to be hand-written:

| Provider | New model constants |
|---|---|
| Anthropic (`AnthropicModels`) | `Sonnet_5`, `Opus_5`, `Opus_4_8` |
| OpenAI (`OpenAIModels`) | `GPT5_6Sol`, `GPT5_6Terra`, `GPT5_6Luna` |
| Google (`GoogleModels`) | `Gemini3_5FlashLite`, `Gemini3_6Flash`, `Gemini3_7Flash` |
| Bedrock (`BedrockModels`) | `AnthropicClaude5Opus`, `AnthropicClaude5Sonnet`, `AnthropicClaude48Opus`, `AmazonNova2Lite` |
| DashScope (`DashscopeModels`) | `QWEN3_5_PLUS`, `QWEN3_7_MAX`, `QWEN3_8_MAX` |
| DeepSeek (`DeepSeekModels`) | `DeepSeekV4FlashVisionExp` |
| Mistral AI (`MistralAIModels`) | `Ministral3_3B`, `Ministral3_8B`, `Ministral3_14B` |
| Ollama (`OllamaModels`) | `QWEN_3_6_27B`, `QWEN_3_8_27B` |
| OpenRouter (`OpenRouterModels`) | `Claude4_7Opus`, `Claude4_8Opus`, `Claude5Opus`, `Claude5Sonnet`, `GPT5_6Sol`, `GPT5_6Terra`, `GPT5_6Luna`, `Gemini3ProPreview` |

These are purely additive — use them wherever an `LLModel` is expected:

```kotlin
AIAgent.builder()
    .promptExecutor(AnthropicLLMClient(apiKey))
    .llmModel(AnthropicModels.Sonnet_5)
    .build()
```

No existing models were removed.

---

## 2. Google prompt-cache token counts are now visible (#2249)

`GoogleUsageMetadata` now reads Gemini's `cachedContentTokenCount` (reported on implicit and explicit cache hits) and carries it into `ResponseMetaInfo.metadata` under the same key, in both the streaming and non-streaming paths.

**Why it matters:** previously `ResponseMetaInfo` reported the full prompt size on a cache hit, so any cost calculation built on top of Koog counted cached prompt tokens as fresh ones. The value now flows the same route the Anthropic and Bedrock clients already use for their cache counts, and also reaches the OpenTelemetry attribute `gen_ai.response.metadata`.

```kotlin
// After executing a prompt against a Gemini model:
val cachedTokens = response.metaInfo.metadata["cachedContentTokenCount"]
```

---

## 3. Langfuse tracing: empty reasoning parts no longer erase assistant text (#2248)

Google sends assistant messages where a signature-only `Reasoning` part (empty content) sits next to the real `Text` part. The `LangfuseSpanAdapter` previously took the reasoning branch first and wrote an empty completion, so Gemini responses appeared in Langfuse as:

```json
{ "role": "assistant", "content": "" }
```

Fixed: reasoning parts that carry no content are skipped, and `finish_reason` is now written in every branch (previously only the last branch wrote it).

---

## 4. Langfuse tracing: every message part is now shown (#2298)

The biggest behavioral change in this set. `LangfuseSpanAdapter` previously lost message parts on their way to Langfuse:

| Response shape | Models affected | What Langfuse showed before |
|---|---|---|
| Signature-only thinking block next to text | All Claude 5 models | empty output `""` |
| Readable reasoning next to text | Claude with thinking, Gemini with `includeThoughts` | reasoning only, no answer |
| Text next to a tool call | Claude, Gemini | tool call only, no text |
| Several tool results in one message | parallel tool calls | first result only |
| Reasoning only, answer cut by `max_tokens` | Claude with thinking | empty output |

### New attribute format

The adapter now writes **two single JSON-array attributes** per inference span instead of many indexed ones:

- `gen_ai.prompt` — the whole input history as one JSON array.
- `gen_ai.completion` — the response as one JSON array.

Each message uses the OpenAI message shape, which Langfuse renders as a chat:

- `content` is a string; when the message carries readable reasoning, `content` becomes a list of `reasoning` and `text` blocks in the original order.
- `tool_calls` holds each tool call with its `id`, name, and arguments.
- Each tool result is a separate `tool` message with its `tool_call_id`, so Langfuse pairs it with its call.
- Completion messages carry `finish_reason`.
- Signature-only reasoning parts are dropped from both prompt and completion.

**Removed:** the old indexed attributes `gen_ai.prompt.{i}.*` / `gen_ai.completion.{i}.*`. The original `gen_ai.input.messages` / `gen_ai.output.messages` attributes stay on the span unchanged, and the Weave adapter keeps the old format.

**Why one attribute per list:** the OpenTelemetry SDK keeps 128 attributes per span by default. With one attribute per message field, a run with ~15 tool-call rounds hit that limit and the SDK silently dropped the completion and token-usage attributes. Langfuse reads a single `gen_ai.prompt` / `gen_ai.completion` attribute as the whole input/output — the same shape OpenRouter sends.

> Note: without `setVerbose(true)` the JSON value is hidden in Langfuse (roles included), as before.

If you built dashboards or queries against the old indexed attributes, migrate them to parse the two JSON arrays.

---

## 5. Bedrock AgentCore (Ktor) runtime: spec-compliant SSE framing (#2292)

In `koog-bedrock-agentcore-runtime`, `respondTextStream` and one-shot `respondInvocationText` (with `Accept: text/event-stream`) wrote each chunk as a single `data: $chunk\n\n` event. Per the SSE spec, every *line* of an event needs its own `data:` prefix — so spec-compliant clients dropped text after an embedded newline, and a `\n\n` inside a chunk ended the event early.

Fixed: each chunk is now split on `\r\n`, `\r`, and `\n` and written as one `data: <line>` field per line, terminated by a blank line:

```
data: Hello
data: world

```

Chunks without newlines keep the exact same wire format as before. Only clients that received multi-line chunks see the (corrected) framing.

---

## 6. Version bump to 1.3.0 (#2254)

- `gradle.properties` bumped `1.2.0` → `1.3.0`; `CHANGELOG.md` gained the 1.3.0 section.
- `README.md`, `docs/docs/module-versioning.md`, quickstart/versioning snippets, and `mkdocs.yml` updated to reference 1.3.0 (stable) / 1.3.0-beta (beta) module versions.

Update your dependency coordinates accordingly:

```kotlin
dependencies {
    implementation("ai.koog:koog-agents:1.3.0")
}
```
