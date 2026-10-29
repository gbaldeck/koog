# Koog: Functional Strategy vs. Graph-Based Strategies — Source-Verified Comparison

> Compiled from the working tree at `/Users/graham/workspace/koog` (October 2026 checkout).
> Every claim is marked **[verified]** (read directly from source/tests in this repo),
> **[docs]** (found in `docs/`), or **[inference]** (my reasoning from the above).

---

## 0. Important: the API in this checkout

This codebase uses the **current** Koog API. Several older/external API names do **not** exist
here — grep finds zero hits for any of them:

| Name you may have seen elsewhere | Status in this repo | What exists instead |
|---|---|---|
| `withAIAgent { }` | **[verified] absent** | `AIAgent(promptExecutor = ..., strategy = functionalStrategy { ... })` or `AIAgentFunctional { }` builder |
| `ClassicStrategy` / `"classic"` strategy | **[verified] absent** | `functionalStrategy { }` / `AIAgentFunctionalStrategy` |
| `toolMemory`, `askUserQuestion`, `LLMOutputHandler` | **[verified] absent** | Context methods on the functional context (see §2); no built-in ask-the-user API in either family |

Both strategy families live in **`agents/agents-core`** (there is no separate strategies module):

- Functional: `AIAgentFunctionalStrategy`, `FunctionalAIAgent`, `FunctionalStrategyContext`
  — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentFunctionalStrategy.kt`,
  `.../agent/FunctionalAIAgent.kt`,
  `.../agent/context/AIAgentFunctionalContextBaseCommon.kt`
- Graph: `AIAgentGraphStrategy`, `AIAgentSubgraph`, `strategy("name") { ... }` DSL
  — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt`,
  `.../dsl/extension/AIAgentNodes.kt`, `.../dsl/builder/AIAgentGraphStrategyBuilder.kt`

Also note **[verified]**: the "basic" agents (`AIAgent { prompt(...) }`, `singleRunStrategy()`) are themselves
**graph strategies** under the hood — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentSimpleStrategies.kt`.

---

## 1. Q1 — Feature parity: is the functional strategy "fully supported"?

**Short answer: No — it is first-class but not total. Most features declare support for both
pipelines; two significant ones (Tracing, Persistence/checkpointing) declare graph-only support.**

### The mechanism **[verified]**

`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/AIAgentFeature.kt`
defines three per-pipeline install contracts (lines 40, 54, 68):

```kotlin
public interface AIAgentGraphFeature<TConfig, TFeatureImpl> : AIAgentFeature<...>      // line 40
public interface AIAgentFunctionalFeature<TConfig, TFeatureImpl> : AIAgentFeature<...> // line 54
public interface AIAgentPlannerFeature<TConfig, TFeatureImpl> : AIAgentFeature<...>    // line 68
```

A feature can be installed on a pipeline **only if it implements the matching interface** —
the compiler enforces parity per feature. Confirmed parity map:

| Feature | Functional | Graph | Evidence (all verified) |
|---|---|---|---|
| Chat memory | ✅ | ✅ | `ChatMemoryCommonFeature` implements both Graph & Functional interfaces |
| Long-term memory / RAG | ✅ | ✅ | `LongTermMemoryCommonFeature` implements both |
| Event handling | ✅ | ✅ | `EventHandlerFeature` implements both; used in a functional agent at `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/funApi/FunAgentWithTools.kt` |
| OpenTelemetry | ✅ | ✅ | `OpenTelemetryCommonFeature` implements both |
| Message tokenizer | ✅ | ✅ | implements both |
| A2A (client & server) | ✅ | ✅ | `agents-features-a2a-*` modules implement functional-compatible interfaces |
| ACP | ✅ | ✅ | implements functional-compatible interface |
| **Tracing (`TraceFeature`)** | ❌ | ✅ | `/Users/graham/workspace/koog/agents/agents-features/agents-features-tracing/.../TraceFeature.kt` implements **only** the Graph variant |
| **Persistence / checkpoints** | ❌ | ✅ (+ planner) | `/Users/graham/workspace/koog/agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/Persistence.kt` lines **111–112**: implements `AIAgentGraphFeature` + `AIAgentPlannerFeature` only |

`agents-features-persistence-jdbc` supplies storage backends **for that graph-only feature** — it does not add functional support.

### Why persistence can't (currently) apply to functional **[verified facts + inference]**

Verified facts:
1. **[docs]** `functional-agents.md` lists "No state persistence" as a downside; `graph-based-agents.md` lists "State persistence" as an advantage.
2. **[verified]** The Persistence feature is implemented for graph/planner pipelines only (above).
3. **[verified]** Checkpoints key on the **last executed node** — `/Users/graham/workspace/koog/docs/docs/features/agent-persistence.md`. A functional strategy has no nodes to checkpoint to; only serializable storage values are persisted.
4. **[verified]** The functional run session (`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentRunSessionImpl.kt`) contains **no** resume/checkpoint logic.

**[inference]** The commonly repeated "closures aren't serializable" explanation is directionally right — a functional strategy's local Kotlin variables (loop counters, partial results, in-flight tool state) live on the coroutine stack and have no serializable representation — but no file in this repo states that reason explicitly. The *observable* truth: if a functional run fails mid-loop, you restart from the beginning (or re-seed chat memory); a graph run with persistence can resume from the last completed node.

---

## 2. Q2 — What can you actually do inside a functional strategy?

Everything an agent-loop needs, via `FunctionalStrategyContext` — the API surface is
`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/context/AIAgentFunctionalContextBaseCommon.kt` (843 lines, all verified):

### LLM interaction
```kotlin
functionalStrategy {
    val a = requestLLM("Hello")                       // LLM + tools may be called by executor
    val b = requestLLMWithoutTools("Hello")           // tools suppressed
    val c = requestLLMOnlyCallingTools("Use tools")   // force tool usage
    val d = requestLLMForceOneTool("Call exactly one tool")
    requestLLMStreaming("...").collect { frame: StreamFrame -> /* tokens */ }   // Flow<StreamFrame>
    val e = requestLLMStructured<MySchema>("...")     // structured output
    val f = requestLLMMultipleChoices("...")          // choice selection
}
```

### Tools — including selection and parallelism **[verified]**
```kotlin
// scope the toolset for the next LLM calls (this is how the built-in subtask() does it):
llm.writeSession { tools = listOf(SearchTool) }        // also: model = ..., defaultParams = ...

val results = executeTools(listOf(call1, call2), parallelTools = true)
sendToolResults()                                      // or sendToolResultsParallel(...)
executeSingleTool(call); getToolCalls(); latestTokenUsage()
```

### Built-in loops and sub-decomposition **[verified]**
- `subtask(description) { ... }` and `subtaskWithVerification(...)` — run an inner
  LLM↔tools loop terminated by a `FinishTool`, with `assistantResponseRepeatMax` anti-loop guard.
- `compressHistory()` (LLM-based history compression) — used in `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/funApi/FunAgentWithTools.kt`.
- `moderateMessage(...)` for safety checks; `appendPrompt(...)` for prompt augmentation.

### Typical full loop **[verified, from functional-agents.md + FunAgentWithTools.kt]**
```kotlin
val agent = FunctionalAIAgent(promptExecutor = executor) {
    tools = ToolRegistry { tool(SearchTool) }
    install(ChatMemoryFeature.withLongTermChatMemory(memory))
    install(EventHandlerFeature) { onEvent { event -> /* ... */ } }
    strategy = functionalStrategy {
        var iterations = 0                                    // you own the loop guard
        while (true) {
            val reply = requestLLM(userPrompt)
            val calls = getToolCalls()
            if (calls.isEmpty()) return@functionalStrategy reply.text ?: ""
            if (++iterations > 20) return@functionalStrategy "Iteration limit reached"
            sendToolResults(parallelTools = true)
            compressHistory()
        }
    }
}
```

**Capability summary:** tool calling/selection/parallel tools ✅, memory & RAG ✅, streaming ✅,
structured output ✅, event handling & OpenTelemetry ✅, moderation ✅, subtasks ✅, safety
processors (`ResponseProcessor` from `AIAgentConfig`) ✅. Missing: node-level tracing, checkpoint/resume.
Graph agents get equivalent LLM capability too — graph streaming nodes `nodeLLMRequestStreaming`
(`.../dsl/extension/AIAgentNodes.kt:219`) and `nodeLLMSendToolResultsStreaming` (`:587`) exist, and
`nodeLLMRequestStructured` is defined in the same file (used by `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/structuredoutput/markdown/MarkdownStreamingWithToolsExample.kt`).

---

## 3. Q3 — Termination and limits

| Guard | Graph | Functional | Evidence |
|---|---|---|---|
| `maxAgentIterations` enforcement | ✅ enforced — `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt:297` throws `AIAgentMaxNumberOfIterationsReachedException(context.config.maxAgentIterations)` (also in `AIAgentPlanner.kt` ~L191) | ❌ **not enforced** — the counter exists in config (default 50) but the functional LLM loop has no equivalent throw **[verified: absent in `AIAgentRunSessionImpl.kt` and the functional context]** | verified |
| Repeat-response guard | n/a (subgraphs rely on iterations) | ✅ only inside `subtask()` via `assistantResponseRepeatMax` | verified |
| Token budget | executor/config-level | `latestTokenUsage()` + `compressHistory()` — you implement the policy | verified |
| Checkpoint/resume after crash | ✅ Persistence feature | ❌ restart from scratch (seed chat memory if needed) | verified + docs |

**[inference]** This is the sharpest practical difference: a buggy functional loop can burn tokens
indefinitely unless you write your own counter — as the official `FunAgentWithTools` example itself does.

---

## 4. Q4 — What do the official docs recommend?

All **[docs]**:

- `/Users/graham/workspace/koog/docs/docs/agents/functional-agents.md` — functional = "programmatic control flow ... using standard Kotlin control flow"; listed downsides: **"Not easy to visualize"**, **"No state persistence"**.
- `/Users/graham/workspace/koog/docs/docs/agents/graph-based-agents.md` — graph advantages: **visualization**, **state persistence**, composability of nodes/subgraphs.
- `/Users/graham/workspace/koog/docs/docs/why-koog.md` (line 26): *"Graph workflows with domain modeling ... you gain precise control over agent behavior and significantly improve reliability and predictability"*; (line 29) all patterns — graphs, GOAP/planner, multi-agent — "fully supported and fully composable".
- `/Users/graham/workspace/koog/docs/docs/testing.md` covers only the graph testing DSL — **[verified]** `testGraph`/`graph()`/`withTesting` in `/Users/graham/workspace/koog/agents/agents-test/src/commonMain/kotlin/ai/koog/agents/testing/feature/Api.kt` are bound to `GraphAIAgent.FeatureContext`, i.e. **graph-only structural testing**.
- No doc contains an explicit "prefer functional for X / graph for Y" decision matrix; the guidance is emergent from the feature lists above. **[docs + inference]**

### Testing with functional agents **[verified — works, just different]**
- Mock executor is agent-agnostic: `getMockExecutor`, `mockLLMAnswer`, `mockLLMToolCall` all work with functional agents. Proof: `testPreSeededHistoryIsLoadedInFunctionalStrategy` at `/Users/graham/workspace/koog/agents/agents-features/agents-features-memory/src/jvmTest/kotlin/ai/koog/agents/feature/memory/ChatMemoryTest.kt:407` (uses `getMockExecutor` + functional agent through the standard `testAIAgent` runner).
- What you *lose*: graph structure assertions (`assertSubgraphByName`, `assertEdges`, `verifySubgraph`) — there is no graph to assert on. You test functional agents behaviorally (mocked LLM sequences → final output/tool calls).

---

## 5. Q5 — Hybrid and multi-agent orchestration

**Hybrid is explicitly supported, and in both directions [verified]:**

1. **Agents-as-tools (any outer strategy, functional or graph inner agent, or vice versa):**
   `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentService.kt:370`:
   ```kotlin
   public inline fun <reified Input, reified Output> AIAgentService<Input, Output, *>.createAgentTool(
       name: String, description: String, ...
   )
   ```
   A `FunctionalAIAgent` service variant exists, so a **graph** agent can delegate to a **functional** sub-agent as a tool (and the reverse). Side-by-side examples: `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/banking/routing/RoutingViaGraph.kt` vs `RoutingViaAgentsAsTools.kt`.
2. **Functional sub-decomposition inside one agent:** `subtask()` / `subtaskWithVerification()` (FinishTool-bounded inner loops) — verified in the functional context.
3. **Graph-native decomposition:** subgraphs (`subgraph { }`), `subgraphWithTask`, and the Planner/GOAP strategies (iteration-guarded like subgraphs). Decision matrix in existing doc `/Users/graham/workspace/koog/reference/subagents.md`.
4. **Cross-process multi-agent:** A2A features (`agents-features-a2a-*`) and ACP implement the functional-compatible feature interfaces **[verified]**; examples at `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/a2a/` — note the README describes the **advanced, task-based, streaming** example as a *"Graph-based agent strategy with documented nodes/edges"* while the simple client/server messaging works with basic/functional agents.
5. **There is no built-in human-in-the-loop/tool-approval API in either family [verified: absent].** Closest: hand-rolled confirmation nodes, e.g. `askUserConfirmation` at `/Users/graham/workspace/koog/examples/spring-io-2026/src/main/kotlin/.../BankingAgentService.kt:144` (a graph node — notably easier to pause on a confirmation node in a graph than to interrupt a functional loop **[inference]**). The `agents-cli` `CodexApprovalPolicy` is external-CLI config, not a framework feature.

---

## 6. Bottom line for an architecture decision

| Criterion | Pick |
|---|---|
| Dynamic, code-driven loops; LLM decides everything; few fixed stages | **Functional** — you own control flow, streaming, structured output, tools, memory, events |
| Auditable, resumable, visualizable pipelines; per-node retries/tracing; checkpointing | **Graph** — `maxAgentIterations` enforced, `TraceFeature`, Persistence/jdbc checkpoints |
| Crash-resilient long-running agents | **Graph** (only pipeline with persistence) **[verified]** |
| Hard iteration limits out of the box | **Graph** (functional needs your own counter) **[verified]** |
| Structural unit tests (`testGraph`, `assertEdges`) | **Graph** **[verified]**; behavioral mocking works for both |
| Mixed architectures | Fully supported: `createAgentTool`, subtasks, subgraphs, A2A **[verified]** |

**[inference] Recommendation:** default to functional for compact, autonomous tool-loop agents;
use graph strategies when you need persistence, tracing, iteration enforcement, human gates, or
graph-level test assertions; combine freely via agents-as-tools when one product needs both profiles.

---

## Appendix — Key files
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/context/AIAgentFunctionalContextBaseCommon.kt`
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/entity/AIAgentSubgraph.kt` (iteration guard :297; `ToolSelectionStrategy` :432–481)
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/AIAgentFeature.kt` (:40/:54/:68)
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentService.kt` (:370)
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentRunSessionImpl.kt`
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/agent/AIAgentSimpleStrategies.kt`
- `/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/dsl/extension/AIAgentNodes.kt` (:219, :587)
- `/Users/graham/workspace/koog/agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/Persistence.kt` (:111–112)
- `/Users/graham/workspace/koog/agents/agents-test/src/commonMain/kotlin/ai/koog/agents/testing/feature/Api.kt`
- `/Users/graham/workspace/koog/docs/docs/agents/functional-agents.md`, `.../graph-based-agents.md`, `.../features/agent-persistence.md`, `.../why-koog.md`, `.../testing.md`
- `/Users/graham/workspace/koog/examples/simple-examples/src/main/kotlin/ai/koog/agents/example/funApi/FunAgentWithTools.kt`, `.../banking/routing/`, `.../a2a/`
- Related prior notes: `/Users/graham/workspace/koog/reference/agent-strategies-deep-dive.md`, `/Users/graham/workspace/koog/reference/subagents.md`
