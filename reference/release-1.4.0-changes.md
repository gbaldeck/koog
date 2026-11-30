# Koog 1.4.0 — What Changed

Koog **1.4.0** was published on 27 November 2026. This document summarizes the changes shipped in 1.4.0, based on the non-release commits merged since 1.3.0:

| Commit | PR | Area | Type |
|---|---|---|---|
| `e2ffe1fe` | #2227, #2340 | Langfuse / OpenTelemetry tracing | Behavior change + fixes |
| `709079e4` | #2303 | Google/Gemini token accounting → Langfuse | Improvement |
| `22e342e0` | #2298 | Langfuse tracing (message parts) | Behavior change *(described in `release-1.3.0-changes.md` §4; first **released** in 1.4.0)* |
| `0f10e56d` | #2318 | Tool loop / missing tools | Bug fix |
| `f45362a3` | #2316 | Bedrock Converse client | Bug fixes |
| `07405545` | #2289, #2292 | Bedrock AgentCore (Ktor) runtime SSE | Bug fix *(described in `release-1.3.0-changes.md` §5; first **released** in 1.4.0)* |
| `70f42a2f` | #2321 | SQL persistence modules (Exposed) | **Breaking** |
| `78c6b997` | #2333 | Build & CI (Dokka shards) | None (no user-facing impact) |
| `b1fb988f` | #2343 | Version bump 1.3.0 → 1.4.0 | Release |

There is **one breaking change**: the Exposed 1.6.0 upgrade (#2321), which affects only consumers of `agents-features-sql` and `agents-features-chat-memory-sql` that touch the Exposed-typed surface. Everything else is additive or a bug fix that corrects previously broken behavior.

---

## 1. Tracing and observability overhaul

Three commits (#2298, #2303, #2340) together rework how Koog traces land in Langfuse. Read as one story: the span **attribute format** was fixed (#2298), **token accounting** was extended (#2303), and the **ingestion path** was moved to the Langfuse v4 data model (#2340).

### 1.1 Every message part is now visible in spans (#2298)

`LangfuseSpanAdapter` writes the whole input history and the response as single `gen_ai.prompt` / `gen_ai.completion` JSON arrays in the OpenAI message shape, instead of one indexed attribute per part. Answer text, readable reasoning, **all** tool calls, and **all** parallel tool results now appear. Previously, Claude 5 signature-only thinking blocks produced empty outputs, text sitting next to reasoning or tool calls was lost, and only the first of several parallel tool results was kept. Writing one attribute per message list also keeps long runs under the OpenTelemetry SDK's 128-attributes-per-span limit.

> **Downstream consumer caveat:** dashboards or queries that parsed the old indexed attributes (e.g. `gen_ai.prompt.0`, `gen_ai.completion.0.content`, …) — including OTel-based tooling such as TruLens — need to be re-keyed to the two JSON-array attributes.

(Full format details are in `release-1.3.0-changes.md` §4; 1.4.0 is the first release that contains this change.)

### 1.2 Gemini cached and thinking tokens reach cost data (#2303)

The Google client now also puts `thoughtsTokenCount` into `ResponseMetaInfo.metadata`, in both the streaming and non-streaming paths — alongside the `cachedContentTokenCount` added in 1.3.0:

```kotlin
// After executing a prompt against a Gemini model:
val thinkingTokens = response.metaInfo.metadata["thoughtsTokenCount"]
val cachedTokens = response.metaInfo.metadata["cachedContentTokenCount"]
```

`LangfuseSpanAdapter` turns the cached and thinking token counts into `langfuse.observation.usage_details`, so Langfuse prices Gemini calls correctly (reasoning tokens no longer billed as plain output). Spans from other providers do not change.

### 1.3 Langfuse v4 data model (#2227, #2340)

`addLangfuseExporter` now sends the `x-langfuse-ingestion-version: 4` header on every request, so traces use Langfuse's v4 observations-first data model with real-time processing, instead of the delayed legacy ingestion path. No configuration change is required — the exporter behaves correctly against current Langfuse cloud/self-hosted out of the box.

The same change enriches the trace shape:

- The run **input and output are copied onto the root `create_agent` observation**, so a session overview shows what went in and came out without opening child spans.
- `gen_ai.conversation.id` is set on `create_agent` and `execute_tool` spans, so those spans can be **filtered by session** in Langfuse.
- `koog.node.input` / `koog.node.output` on node spans are mapped to `langfuse.observation.input` / `langfuse.observation.output`, making per-node payloads visible as first-class observation I/O.

```kotlin
install(OpenTelemetry) {
    // Keys default to the LANGFUSE_PUBLIC_KEY / LANGFUSE_SECRET_KEY env vars;
    // the URL defaults to LANGFUSE_HOST or https://cloud.langfuse.com.
    addLangfuseExporter()
    setShutdownOnAgentClose(true) // recommended — see §1.5
}
```

### 1.4 `invoke_agent` span reports the real conversation and usage (#2340)

Previously the `invoke_agent` span ended with the *configured* prompt (usually just the system prompt) and **zero token usage**, because it read `context.config.prompt.messages`. It now reads the live conversation (`context.llm.prompt.messages`), so the span carries the agent's actual assistant responses and real token counts.

### 1.5 Shutdown now flushes the batch processor (#2340)

With `setShutdownOnAgentClose(true)`, `closeSdks()` now **flushes the batch span processor before shutdown**. Before this fix, the final spans of a short-lived process — including the `create_agent` and `invoke_agent` root spans — could be dropped by the un-flushed batch queue. The official troubleshooting guidance is now: set `setShutdownOnAgentClose(true)` unless you manage SDK shutdown yourself.

---

## 2. BREAKING — Exposed upgraded to 1.6.0 (#2321)

`agents-features-sql` and `agents-features-chat-memory-sql` upgraded JetBrains Exposed from **0.61.0 to 1.6.0**. This pulls in upstream fixes including **CVE-2026-108474**, resolved in Exposed 1.5.1+.

Koog's own logic is unchanged; the breaking part is that these two modules now **expose Exposed 1.x types through their public API**.

### Who is affected

You must act **only if** you reference the Exposed-typed surface of those modules:

- Passing a `Database` to a persistence provider,
- Implementing `ExposedPersistenceFilter`,
- Subclassing `CheckpointsTable` or `ChatHistoryTable`.

If you only use the Koog-level configuration (e.g. `Database.connect(...)` in your own code and hand the datasource to the provider's Kotlin DSL without naming Exposed types), the upgrade is transparent — though you must still ensure a single consistent Exposed version on your classpath.

### Migration

1. Upgrade your own Exposed dependency to **1.6.0**.
2. Change imports from the old package layout to the new one:

| Old (Exposed 0.x) | New (Exposed 1.x) |
|---|---|
| `org.jetbrains.exposed.sql.Database` | `org.jetbrains.exposed.v1.jdbc.Database` |
| `org.jetbrains.exposed.sql.Table` | `org.jetbrains.exposed.v1.core.Table` |
| `org.jetbrains.exposed.sql.*` (general) | `org.jetbrains.exposed.v1.core.*` / `org.jetbrains.exposed.v1.jdbc.*` |

3. The former `SqlExpressionBuilder` member operators — `eq`, `less`, `greaterEq`, `isNotNull`, `like`, `and`, `or` — are now **top-level functions**; remove any explicit `with(SqlExpressionBuilder)` receivers and import the functions directly.

> **Not affected:** the graph `Persistence` (checkpointing) feature from `agents-features-snapshot`. Checkpoint storage you configure with `install(Persistence) { storage = ... }` does not go through the Exposed modules; only the SQL-backed checkpoint/chat-history implementations in `agents-features-sql` and `agents-features-chat-memory-sql` changed. This also means `functional-strategy-feature-gap-workarounds.md` (which discusses snapshot-based checkpointing) needs no changes for 1.4.0.

There are **no other breaking changes in 1.4.0**.

---

## 3. Tool-loop correctness: missing tools no longer poison parallel results (#2318)

`AIAgentConfig.missingToolsConversionStrategy` decides what happens when the model calls a tool that is not in the request. The default, `MissingToolsConversionStrategy.Missing`, converts each missing tool's result into a text part in place. The old position was buggy when the model made **parallel calls** and only some tools were registered: the user message became

```
Message.User(parts = [ Text(converted-missing-result), Tool.Result(present-result) ])
```

Anthropic models — called directly or via Bedrock Converse — require tool results to *open* the message that answers the assistant turn (`tool_use ids were found without tool_result blocks immediately after`), so they rejected the **whole request** with a 400. One call to an unregistered tool (say, removed at runtime by a kill switch) failed the entire run instead of handing the model a recoverable error.

**Now:** present tool results are kept **ahead of** the text parts converted from missing tools:

```
Message.User(parts = [ Tool.Result(present-result), Text(converted-missing-result) ])
```

Notes:

- The fix is in the strategy itself, so it applies once to **every** client. OpenAI-compatible clients already sent tool results ahead of a user message's other parts and never saw the problem.
- No public API changed; behavior only. If you implemented a custom `MissingToolsConversionStrategy`, you own your own ordering — the base strategies' `transform` helpers now place converted text parts after existing tool results.

---

## 4. Bedrock Converse fixes (#2316)

Three correctness fixes for the `BedrockLLMClient` Converse path. No public API change.

### 4.1 String tool arguments stay strings on history replay

String tool-call arguments were heuristically converted to numbers when history was replayed — `"1917"` became a `Document.Number` that Smithy rejected, failing the request, and `"Infinity"`/`"NaN"` failed outright. Strings now stay strings, and non-finite numeric literals fall through as strings:

```kotlin
// Tool args like these previously broke Bedrock requests on the next turn:
// { "id": "1917", "note": "NaN" }
```

### 4.2 `requestMetadata` now reaches Bedrock

`BedrockConverseParams.requestMetadata` was read into the request params but never set on `ConverseRequest` / `ConverseStreamRequest`, so it never appeared in Bedrock invocation logs. It is now propagated on both the regular and streaming paths:

```kotlin
BedrockLLMClient(..., params = BedrockConverseParams(
    requestMetadata = mapOf("traceId" to "..."),
))
```

### 4.3 Nested object parameters keep schema constraints

`BedrockToolSerialization` dropped `required` and `additionalProperties` for **nested object** parameters. They are now emitted when set, matching the Anthropic client's behavior — so nested `required` fields and `additionalProperties: false` are enforced by the model again. When unset, `additionalProperties` is still left out, so existing schemas are unchanged.

---

## 5. Bedrock AgentCore (Ktor) runtime: spec-compliant multi-line SSE (#2292)

`respondTextStream` and `respondInvocationText` (with `Accept: text/event-stream`) in the `koog-bedrock-agentcore-runtime` module wrote each chunk as a single `data: $chunk\n\n` event. Per the SSE spec every line of an event needs its own `data:` prefix, so spec-compliant clients dropped text after an embedded newline, and `\n\n` ended the event early.

Each chunk is now split on `\r\n`, `\r`, and `\n` and written as one `data: <line>` field per line, terminated by a blank line. Newline-free chunks keep the exact same wire format.

(Implementation details are in `release-1.3.0-changes.md` §5; 1.4.0 is the first release that contains the fix.)

Note: plain Ktor endpoints that use `respondOutputStream` / the `SSE` plugin directly — as in `agent-streaming.md` §5 — were never affected; this fix is only about the AgentCore runtime helpers.

---

## 6. Housekeeping

- **Version bump 1.3.0 → 1.4.0** (#2343): `gradle.properties`, README, and docs version tables updated. Bump your coordinates: `implementation("ai.koog:koog-agents:1.4.0")`.
- **Sharded Dokka, tuned CI memory, GitHub Actions bumps** (#2333): split Dokka generation into four shards aggregated in a separate job; lower default Gradle heap, capped worker/Kotlin-daemon memory. **No user-facing or API impact** — listed only for completeness.

---

## Migration checklist

1. Bump coordinates to `ai.koog:koog-agents:1.4.0` (or the individual modules).
2. **SQL users only:** if you touch Exposed types via `agents-features-sql` / `agents-features-chat-memory-sql`, upgrade Exposed to 1.6.0 and re-import per §2.
3. **Langfuse dashboards/queries:** if anything parsed the old indexed `gen_ai.prompt.N` / `gen_ai.completion.N` attributes, re-key it to the `gen_ai.prompt` / `gen_ai.completion` JSON arrays (§1.1); optionally exploit `gen_ai.conversation.id` for session filtering (§1.3).
4. **Short-lived processes:** set `setShutdownOnAgentClose(true)` in the OpenTelemetry feature so final spans are flushed (§1.5).
5. **Cost tracking on Gemini:** read `thoughtsTokenCount` / `cachedContentTokenCount` from `ResponseMetaInfo.metadata` if you price reasoning tokens separately (§1.2).
6. Nothing to do for §3 (missing tools), §4 (Bedrock Converse), or §5 (AgentCore SSE) — previously broken paths simply work now.
