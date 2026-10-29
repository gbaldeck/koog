# Porting Persistence, Max-Iterations, and Tracing to Koog Functional Strategies

> Source-verified analysis of the working tree at `/Users/graham/workspace/koog` (October 2026).
> **[verified]** = read from source/tests in this repo; **[inference]** = reasoned from the above; **[docs]** = from `docs/`.
> Companion doc: `reference/functional-vs-graph-strategies.md`.

## TL;DR verdicts

| Capability | (a) User-side today | (b) Framework port difficulty |
|---|---|---|
| Max-iterations enforcement | **Approximatable — clean** (feature counting `LLMCallStarting` + throwing; interceptors have no catch, throws abort) | **Trivial** — counter + throw in the functional LLM path; config field (`maxAgentIterations`) already exists |
| Tracing (`Tracing` feature) | **Approximatable — near-complete** (all event hooks except node/subgraph exist on the functional pipeline; OTel already covers functional) | **Near-mechanical** — add an `AIAgentFunctionalFeature.install` overload; generic `StrategyStartingEvent` already exists |
| Checkpointing / resume | **Approximatable at safe points only** — public `AdditionalInputs.Storage` round-trip + public storage serialization APIs enable restart-from-checkpoint; mid-loop continuation resume is **impossible in principle** | **Partial port possible** — message/model/tools/storage restore is strategy-agnostic; the missing primitive is a "resume point" inside an opaque lambda; requires structured-loop framework support or user-declared safe points |

---

## 0. Ground truth: what the functional pipeline actually exposes

### 0.1 One shared pipeline API; graph only adds node/subgraph

`AIAgentFunctionalPipeline` (`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/pipeline/AIAgentFunctionalPipeline.kt`) extends `AIAgentPipeline`, whose API is `AIAgentPipelineAPI`:
`/Users/graham/workspace/koog/agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/pipeline/AIAgentPipelineAPI.kt`.

**Available on the functional pipeline (all `[verified]`, line refs in AIAgentPipelineAPI.kt):**

| Group | Triggers (fired) | Interceptors (public, registerable by any feature) |
|---|---|---|
| Agent | `onAgentStarting` :70, `onAgentCompleted` :79, `onAgentExecutionFailed` :89, `onAgentClosing` :99 | `interceptAgentStarting/Completed/ExecutionFailed/Closing` :311–329 |
| Strategy | `onStrategyStarting` :118, `onStrategyCompleted` :127 | `interceptStrategyStarting/Completed` :332–341 |
| LLM call | `onLLMCallStarting/Completed/Failed` :141–173 | `interceptLLMCallStarting/Completed/Failed` :344–359 |
| Tools | `onToolCallStarting/Completed/Failed`, `onToolValidationFailed`, `collectToolCallMetadata` :180–250 | `interceptToolCallStarting/Completed/Failed`, `interceptToolValidationFailed`, `provideToolCallMetadata` :386–426 |
| Streaming | `onLLMStreamingStarting/FrameReceived/Failed/Completed` :257–298 | matching `interceptLLMStreaming*` :362–383 |
| Environment | `onAgentEnvironmentTransforming` :106 | `interceptEnvironmentCreated` :305 |

**Graph-only additions** (`AIAgentGraphPipelineAPI.kt` lines 24–137): `onNodeExecutionStarting/Completed/Failed`, `onSubgraphExecutionStarting/Completed/Failed` + interceptors. **That is the entire gap.**

### 0.2 The functional path fires all shared hooks

`FunctionalAIAgent.prepareContext` (`.../agent/FunctionalAIAgent.kt` lines 81–136) wraps:
- the user's executor in `ContextualPromptExecutor` (line 119) → fires `onLLMCallStarting/Completed/Failed` + all streaming hooks for **every** `requestLLM*`/`requestLLMStreaming`/`requestLLMStructured` call (`.../feature/ContextualPromptExecutor.kt` lines 43–99; note lines 47–67: an `onLLMCallStarting` interceptor may **mutate `context.llm.prompt` and the modified prompt is used**);
- the environment in `ContextualAgentEnvironment` (line 114) → fires `onToolCallStarting/Completed/Failed/ValidationFailed` + `collectToolCallMetadata` for every `executeTool(s)`/`sendToolResults` (`.../environment/ContextualAgentEnvironment.kt` lines 101–145; functional context tool calls route here: `.../context/AIAgentFunctionalContextBaseCommon.kt` lines 305–325, 773–775).
- Strategy events fire around `strategy.execute` for *all* pipelines in `AIAgentRunSessionImpl.run` (lines 86–95).

**One real gap [verified]:** `onAgentEnvironmentTransforming` is fired **only** by `GraphAIAgent.kt:187`. `FunctionalAIAgent.prepareContext` never calls it, so `interceptEnvironmentCreated` (environment decoration) **does not work for functional agents** even though the API is shared. Any tool-veto/approval on functional must use `interceptToolCallStarting` + throw (§2).

### 0.3 Abort semantics — throws propagate

`AIAgentPipelineImpl.invokeRegisteredHandlersForEvent` (`.../feature/pipeline/AIAgentPipelineImpl.kt` lines 830–850) iterates handlers and calls `handler.handle(context)` with **no try/catch**. Combined with the call sites:
- throw in `interceptLLMCallStarting` → aborts before the executor call (`ContextualPromptExecutor.execute` line 51 is outside the try),
- throw in `interceptToolCallStarting` → tool never runs (`ContextualAgentEnvironment.executeTool` line 101 precedes `environment.executeTool` line 129),
the exception propagates into the functional strategy body (where the user can catch it) or fails the run. `EventHandlerConfig` does not catch user-handler exceptions either (no catch/throw anywhere in `agents-features-event-handler/.../EventHandlerConfigCommon.kt`). **Verified.**
**[inference] Caveat:** during `parallelTools` execution a throw cancels sibling tool calls via the enclosing coroutine scope; guard-aborts are cleaner at `LLMCallStarting` (sequential point).

### 0.4 What installing an `AIAgentFunctionalFeature` gives you

Interface (`.../feature/AIAgentFeature.kt` line 54): `install(config: TConfig, pipeline: AIAgentFunctionalPipeline): TFeatureImpl` + a storage `key` + `createInitialConfig(agentConfig)`. You get: the pipeline (all §0.1 interceptors), `pipeline.config` (AIAgentConfig incl. `maxAgentIterations`, serializer), and every event context carries `context: AIAgentContext` → `context.runId`, `context.storage` (public, `.../context/AIAgentContext.kt:97`), `context.llm` (prompt/model/tools via read sessions), `context.executionInfo`. Feature instance is reachable via public `session.feature(...)` extensions (`.../agent/session/AIAgentRunSession.kt` lines 89–114).

**Template — `ChatMemory.Feature.install(config, pipeline: AIAgentFunctionalPipeline)`** (`.../agents-features-memory/.../feature/ChatMemory.kt` lines 66–111): hooks `interceptStrategyStarting` → load history keyed by `runId`, re-seed via `ctx.context.llm.writeSession { prompt = prompt.withMessages(...) }`; `interceptStrategyCompleted` → store `context.llm.prompt.messages`. Same `installInternal` for all pipelines. Full list of functional-capable features **[verified]**: ChatMemory, LongTermMemory, EventHandler, MessageTokenizer, OpenTelemetry, A2A client/server, ACP.

**EventHandler template** (`.../agents-features-event-handler/.../EventHandler.kt`): functional install = `registerCommonPipelineHandlers` (lines 86–206) — the exact recipe for any user feature.

### 0.5 The session's public state round-trip (critical for persistence)

`AIAgentRunSessionImpl.run` (`.../agent/AIAgentRunSessionImpl.kt` lines 53–135), **strategy-agnostic**:
- before `strategy.execute`: `AdditionalInputs.Storage` → `context.storage.putAll(sessionInputs.storage)` (line 63);
- in `finally` (**executes even when the run throws**, lines 118–124): `sessionInputs.storage.clear(); sessionInputs.storage.putAll(context.storage)` — the caller's `AIAgentStorage` is written back with the context storage, **including on failure**.
`AdditionalInputs`/`AdditionalInputs.Storage` and `AIAgent.createSession` are public (`.../agent/session/AIAgentRunSession.kt` lines 15–24; `.../agent/AIAgent.kt:45`). `AIAgentStorage` public API incl. `toSerializedMap()` / `putAllSerialized()` (`.../agent/entity/AIAgentStorageAPI.kt` lines 17–96; non-serializable values are silently omitted).

---

## 1. Max-iterations

### Verdict
**(a) User-side: yes, cleanly.** The interceptor path exists and aborts. No new framework API needed.

### User-side sketch (feature, ~40 lines)
```kotlin
class IterationLimitExceeded(val limit: Int) : Exception("Agent iteration limit ($limit) reached")

object MaxIterationsGuard {
    val key: AIAgentStorageKey<MaxIterationsGuard> = createStorageKey("max-iter-guard")

    fun feature(limit: Int) = object : AIAgentFunctionalFeature<FeatureConfig, MaxIterationsGuard> {
        override val key = MaxIterationsGuard.key
        override fun createInitialConfig(agentConfig: AIAgentConfig) = object : FeatureConfig() {}
        override fun install(config: FeatureConfig, pipeline: AIAgentFunctionalPipeline): MaxIterationsGuard {
            val counts = ConcurrentHashMap<String, Int>()
            pipeline.interceptLLMCallStarting(this) { ctx ->
                val n = counts.merge(ctx.context.runId, 1) { a, b -> a + b }!!
                if (n > limit) throw IterationLimitExceeded(limit)   // no catch in pipeline -> aborts
            }
            pipeline.interceptAgentCompleted(this) { counts.remove(it.runId) }
            pipeline.interceptAgentExecutionFailed(this) { counts.remove(it.runId) }
            return MaxIterationsGuard()
        }
    }
}
// install: FunctionalAIAgent(...) { install(MaxIterationsGuard.feature(20)) { } }
```
Simpler alternatives **[verified options]**:
1. **Plain loop counter in the strategy** — the officially modeled pattern (`FunAgentWithTools.kt` does exactly this).
2. **EventHandler one-liner** — `install(EventHandler) { onLLMCallStarting { /* count + throw */ } }` (throws propagate, §0.3).
3. Token budget: `latestTokenUsage()` + `compressHistory()` on the functional context (context API lines in `AIAgentFunctionalContextBaseCommon.kt`).
4. Loop-specific anti-stall: `subtask()` already has `assistantResponseRepeatMax`.

If you throw, catch `IterationLimitExceeded` inside the strategy to return a graceful `Output` instead of failing the run.

### Framework-side port (b)
Trivial. Facts: `config.maxAgentIterations` already exists (default 50) and is consumed **only** at `AIAgentSubgraph.kt:297` (`AIAgentMaxNumberOfIterationsReachedException`) and `AIAgentPlanner.kt` (~:191). The functional context already receives an `AIAgentStateManager` (`FunctionalAIAgent.kt:105`) but nothing increments `iterations` on this path. A port = increment/compare in `ContextualPromptExecutor.execute` (or in the functional context's `requestLLM*` funnel) and throw the same exception. One design question the graph punts on: whether nested `subtask()` LLM calls share the counter (they share the same context/session, so a naive counter counts them too — arguably correct for cost capping, not for "outer iterations").

---

## 2. Persistence / checkpointing

### What a graph checkpoint actually is **[verified]**
`AgentCheckpointData` (`/Users/graham/workspace/koog/agents/agents-features/agents-features-snapshot/src/commonMain/kotlin/ai/koog/agents/snapshot/feature/AgentCheckpointData.kt`, lines 51–64): `checkpointId`, `createdAt`, `messageHistory: List<Message>`, `llmParams`, `llmModel`, `tools`, `storage: JSONObject` (serialized `AIAgentStorage`), `agentIterations`, `version`, plus **pipeline-specific properties**: `GraphCheckpointProperties(nodePath, lastOutput)` (:204–207) or `PlannerCheckpointProperties(executionPoint, state, plan)` (:217–221). Note: the class constructor is **`internal`** (:51) — users cannot build checkpoints with the snapshot module's own model.

Runtime behavior (`Persistence.kt` lines 110–250): graph install hooks `interceptStrategyStarting` (restore latest checkpoint), `interceptNodeExecutionCompleted` (checkpoint after **every business node**, :146–161), `interceptStrategyCompleted` (tombstone, :163–172). Restore mechanics (`AIAgentGraphStrategy.restoreDefault`, lines 105–141): re-seed messages/model/params/tools, `storage.putAllSerialized(data.storage)`, restore `iterations`, and **`setExecutionPointAfterNode(nodePath, lastOutput)`** — the one thing with no functional analogue. `runFromCheckpoint` (:267–302) just injects `GraphAgentContextData` into session storage via `AdditionalInputs.Storage` and lets the strategy consume it at start.

### Why exact resume is impossible for functional **[inference from verified facts]**
A functional strategy is an opaque `suspend AIAgentFunctionalContext.(Input) -> Output` lambda (`AIAgentFunctionalStrategy.kt` lines 42–50 — `execute` just calls the user function). Its position = coroutine stack + local Kotlin variables; nothing enumerates "current node", nothing can reconstruct arbitrary continuations, and no serializable representation exists. `toAgentContextData` (AgentCheckpointData.kt :230–260) returns `null` for anything that isn't graph/planner. The graph's `nodePath + lastOutput` is exactly the encoding of "where the interpreter was" — functional has no such enumerable position. **Mid-loop continuation resume: impossible in principle without restructuring the loop into a checkpointable form.**

### What IS user-side approximatable today (all public API) **[verified components]**

**Pattern A — restart + re-seed (ChatMemory does 80% of it):**
`ChatMemory` already persists conversation on strategy completion and reloads on strategy start. Weakness **[verified]**: on a failed run `interceptStrategyCompleted` never fires (exception skips it, `AIAgentRunSessionImpl.kt` lines 88–115), so nothing is stored on crash. Fix: incrementally store in `interceptLLMCallCompleted` / `interceptToolCallCompleted` (both carry everything needed: prompt, response / tool args, result). On restart, seed happens via `llm.writeSession { prompt = prompt.withMessages(saved) }` (ChatMemory.kt :95–103) or restore tools/model in the same session block.

**Pattern B — checkpoint round-trip through public storage (recommended):**
```kotlin
@Serializable data class FunCheckpoint(val iteration: Int, val partial: String, val done: Boolean)

object FunCheckpointFeature {
    val ckptKey: AIAgentStorageKey<FunCheckpoint> = createStorageKey("fun-checkpoint")
    val feature = AIAgentFunctionalFeature<UnitConfig, FunCheckpointFeature> { /* install: */
        // pipeline.interceptToolCallCompleted(this) { ctx ->
        //     ctx.context.storage.set(ckptKey, myEncode(ctx.context))   // durable per iteration
        // }
    }
}

// Caller side (public API only):
val carry = AIAgentStorage(agent.agentConfig.serializer)          // survives the run, even on failure
val session = agent.createSession(sessionId)
try {
    session.run(input, AdditionalInputs.Storage(carry))           // injected before strategy.execute
} catch (e: Exception) {
    val last: FunCheckpoint? = carry.get(ckptKey)                 // written back in `finally`
    // restart: session.run(input, AdditionalInputs.Storage(carry)) — strategy reads ckptKey
}
```
and **cooperate inside the strategy** (the unavoidable part):
```kotlin
strategy = functionalStrategy { input ->
    val start = (storage.get(FunCheckpointFeature.ckptKey))?.iteration ?: 0
    var i = 0
    while (true) {
        if (i >= start) { /* do the work */ }                     // fast-forward skipped iterations
        storage.set(FunCheckpointFeature.ckptKey, FunCheckpoint(i, partial, done = false))
        val calls = getToolCalls(); if (calls.isEmpty()) break
        sendToolResults()
        i++
    }
}
```
Design constraints for Pattern B: each iteration must be a **restartable idempotent unit** (or accept re-running it); side-effecting tools need rollback actions (the graph's `RollbackToolRegistry` concept is replicable by the strategy itself, or the checkpoint is taken *after* tool completion so completed tools are not re-run); storage values must be serializable (`toSerializedMap` omits non-serializable values — `AIAgentStorageAPI.kt` :82–85).

**Pattern C — push the durable loop down:** wrap the resumable loop as a graph subgraph (or a sub-agent run through `AIAgentService.createAgentTool`, `AIAgentService.kt:370`) and let the real Persistence feature checkpoint it, keeping the functional agent as the outer brain.

### Framework-side port (b)
A `Persistence.install(config, pipeline: AIAgentFunctionalPipeline)` could restore everything except the execution point (restore of messages/model/tools/storage is pipeline-agnostic, and `AdditionalInputs.Storage` injection already works for functional sessions). The missing primitive is a **functional resume point**. Realistic framework designs:
1. **Safe-point checkpoints**: new shared hooks like `onIterationStarting/Completed` fired by the functional context's LLM-loop helpers (`subtask`, `sendToolResults*`) + `FunctionalCheckpointProperties(iteration, lastToolResults, extraJson)`; the strategy opts in and reads its state at start. This formalizes Pattern B.
2. **Structured loops**: expose the tool-loop as a framework-driven generator (like planner's `PlannerAgentExecutionPoint`) so position becomes enumerable — a significant redesign of the functional executor path.
Neither exists; see §4 for roadmap evidence (none).

---

## 3. Tracing

### What `Tracing` (TraceFeature) actually hooks **[verified]**
`/Users/graham/workspace/koog/agents/agents-features/agents-features-trace/src/commonMain/kotlin/ai/koog/agents/features/tracing/feature/Tracing.kt` (line 102: implements **only** `AIAgentGraphFeature`). Its install registers interceptors for: agent (4), strategy (2 — but line 179 casts `strategy as AIAgentGraphStrategy` and line 187 serializes the graph via `startNodeToGraph()`), node (3), subgraph (3), LLM call (3), LLM streaming (4), tool call (4). **Everything except node/subgraph/strategy-graph-serialization is on the shared base pipeline.** It is a pure observer: converts contexts into `FeatureMessage` events streamed to `messageProcessors` (file/log/remote writers).

### OpenTelemetry already covers functional **[verified]**
`OpenTelemetry.kt` functional install (lines 263–270) runs `installCommon` (lines 289+): agent create/invoke spans, **LLM-call spans (:519)**, **tool-call spans (:664)**, streaming hooks, metrics (`createMetricCollector` :298). Graph install merely *adds* node spans (:96–174) and subgraph spans (:180+).

**Diff, functional today:** OTel spans = agent, strategy?, LLM calls, tool calls, streaming, metrics. Missing vs graph: per-node/per-subgraph spans — **which have no functional analogue** (a functional strategy has one anonymous "node": the lambda; your own phases could be modeled as nested LLM calls or as agent-tools which each get their own spans).

### Verdicts
**(a) User-side: near-complete today.**
- Install `OpenTelemetry` on the functional agent → production-grade tracing of LLM/tool/agent activity.
- Debugger already supports functional strategies (emits `FunctionalStrategyStartingEvent`; test `/Users/graham/workspace/koog/agents/agents-core/src/jvmTest/kotlin/ai/koog/agents/core/system/feature/DebuggerStrategyEventsTest.kt:111`, noting "does not have a graph field").
- To replicate `Tracing`'s event stream: `EventHandler` covers every non-node event with zero code; a tiny custom feature can emit the same `LLMCallStartingEvent`/`ToolCallCompletedEvent` objects — the event classes live in core (`.../feature/model/events/`), independent of the trace module.

**(b) Framework port: ~30 lines.** Add `AIAgentFunctionalFeature` to `Tracing.Feature`, factor `install` into `installCommon` (everything except node/subgraph regions) + graph extras. The generic `StrategyStartingEvent` **already exists** (`.../feature/model/events/strategyEvents.kt:58`) alongside `GraphStrategyStartingEvent` (:39) — designed exactly for non-graph strategies. Output would equal graph tracing minus node/subgraph events, with `StrategyStartingEvent` instead of the graph-structure dump.

---

## 4. Roadmap evidence

**[verified] None found in-repo.** No TODO/FIXME in `agents-features-snapshot`, `agents-features-trace`, `AIAgentFunctionalContextBaseCommon.kt`, or `AIAgentFunctionalStrategy.kt` about functional support. No grep hits for roadmap/planned statements about these ports in `docs/` (only functional-agents.md's static "No state persistence" downside, and why-koog.md's graph advocacy at line 26). The existence of the generic `StrategyStartingEvent`, the shared `AIAgentPipelineAPI` refactor, and the shared planner checkpoint path read as architecture that *permits* the ports; nothing signals scheduling.

---

## 5. Key files index

- Shared pipeline API: `agents/agents-core/src/commonMain/kotlin/ai/koog/agents/core/feature/pipeline/AIAgentPipelineAPI.kt`
- Graph-only additions: `.../feature/pipeline/AIAgentGraphPipelineAPI.kt`; `.../feature/pipeline/AIAgentGraphPipeline.kt`
- Handler loop (no catch): `.../feature/pipeline/AIAgentPipelineImpl.kt` :830–889
- LLM hooks firing: `.../feature/ContextualPromptExecutor.kt` :43–99 (prompt mutation :47–67)
- Tool hooks firing: `.../environment/ContextualAgentEnvironment.kt` :101–145
- Functional agent wiring: `.../agent/FunctionalAIAgent.kt` :81–136 (env-transform gap vs `GraphAIAgent.kt:187`)
- Strategy-agnostic storage round-trip: `.../agent/AIAgentRunSessionImpl.kt` :61–64, :117–125
- Public session/storage APIs: `.../agent/session/AIAgentRunSession.kt` :15–114; `.../agent/entity/AIAgentStorageAPI.kt` :17–96
- Feature interfaces: `.../feature/AIAgentFeature.kt` :40/:54/:68
- Functional templates: `agents-features-memory/.../ChatMemory.kt` :66–111; `agents-features-event-handler/.../EventHandler.kt` :86–206
- Max-iterations: `.../agent/entity/AIAgentSubgraph.kt` :297; planner `.../planner/AIAgentPlanner.kt` ~:191; unused-on-functional `AIAgentStateManager` (`FunctionalAIAgent.kt:105`)
- Checkpoint model: `agents-features-snapshot/.../feature/AgentCheckpointData.kt` :51–64, :204–221, :230–260; `.../feature/Persistence.kt` :110–250, :267–302; restore mechanics `.../agent/entity/AIAgentGraphStrategy.kt` :105–141
- Tracing: `agents-features-trace/.../feature/Tracing.kt` :102–488; events `.../feature/model/events/strategyEvents.kt` :39/:58
- OTel functional coverage: `agents-features-opentelemetry/.../feature/OpenTelemetry.kt` :263–270 (functional install), :289+ (common spans), :519/:664 (LLM/tool spans)
- Debugger functional support: `agents-core/src/jvmTest/.../DebuggerStrategyEventsTest.kt` :111
