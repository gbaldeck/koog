---
sessionId: session-260909-084219-mkjx
---

# Scope & Approach

## Scope

Create `reference/koog-constructs.md` — a comprehensive catalog of every construct available when building agents with Koog.

## What It Covers

The document will catalog every construct across the framework:

1. **Agent Types** — `AIAgent` (basic/builder), `GraphAIAgent`, `FunctionalAIAgent`, `PlannerAIAgent`
2. **Agent Services** — `AIAgentService`, `GraphAIAgentService`, `FunctionalAIAgentService`, `createAgentTool()`
3. **Strategies** — `AIAgentGraphStrategy`, `AIAgentFunctionalStrategy`, `AIAgentPlannerStrategy`, `singleRunStrategy`
4. **Graph Nodes** — All 15+ DSL node types (`nodeLLMRequest`, `nodeLLMRequestOnlyCallingTools`, `nodeLLMRequestWithoutTools`, `nodeLLMRequestForceOneTool`, `nodeLLMRequestMultipleChoices`, `nodeLLMRequestStreaming`, `nodeLLMRequestStructured`, `nodeLLMSendMessage*`, `nodeLLMModerateMessage`, `nodeLLMModerateText`, `nodeLLMCompressHistory`, `nodeExecuteTools`, `nodeExecuteSingleTool`, `nodeLLMSendToolResults*`, `nodeAppendPrompt`, `nodeDoNothing`, `node`, `parallel`)
5. **Graph Edges** — All edge conditions (`forwardTo`, `onCondition`, `onIsInstance`, `onMessageParts`, `onTextMessage`, `onToolCalls`, `onToolCall`, `onSuccessful`, `onFailure`, `asUserMessage`, `asToolResultMessage`, `transformed`, `always`)
6. **Subgraphs** — `subgraph()` DSL, `ToolSelectionStrategy` (ALL/NONE/Tools/AutoSelectForTask), `freshHistory`, LLM model/params overrides
7. **Tools** — `ToolBase`, `Tool`, `SimpleTool`, `AgentContextAwareTool`, annotation-based tools, built-in tools (`SayToUser`, `AskUser`, `ExitTool`, file tools, shell tools, search tools), MCP tools
8. **Tool Registry** — `ToolRegistry`, merging, lookup
9. **Features** — `ChatMemory`, `LongTermMemory`, `OpenTelemetry`, `EventHandler`, `A2A` (client & server)
10. **CLI Agents** — `CliAIAgent`, `ClaudeAgentBuilder`, `CodexAgentBuilder`, `CustomCliAgentBuilder`
11. **Planners** — `SimpleLLMPlanner`, `SimpleLLMWithCriticPlanner`, `GOAPPlanner`
12. **Testing** — `withTesting()`, `testGraph()`, mock LLM, mock tools, graph structure assertions

## Approach

- Follow the existing documentation style (mermaid diagrams, tables, code examples)
- Focus on Kotlin examples per the guidelines
- Organize by construct category with clear hierarchy
- Include purpose, usage pattern, and when-to-use guidance for each construct
- Provide a decision matrix/quick reference at the top


# Delivery Steps

### Write koog-constructs.md

Create the comprehensive document at `reference/koog-constructs.md` covering all constructs found during investigation.

The document will be structured as:
1. Quick reference table mapping construct categories to use cases
2. Agent types section (3 types + service variants)
3. Graph strategy section (strategy builder, nodes, edges, subgraphs)
4. All DSL nodes cataloged with signatures and use cases
5. All edge conditions cataloged with signatures and use cases
6. Tool ecosystem (hierarchy, built-in tools, MCP, annotation-based)
7. Feature ecosystem (memory, tracing, events, A2A)
8. CLI agent builders
9. Planner implementations
10. Testing infrastructure
11. AIAgentService and agent-as-tool patterns
12. Decision guide for choosing the right construct

# Delivery Steps

###   Step 1: Write comprehensive koog-constructs.md
Create `reference/koog-constructs.md` with a complete catalog of all Koog constructs:
- Quick reference decision matrix at the top
- Agent types: AIAgent, GraphAIAgent, FunctionalAIAgent, PlannerAIAgent with builder patterns
- Agent services: AIAgentService, GraphAIAgentService, FunctionalAIAgentService, createAgentTool()
- Graph strategies: strategy() DSL, singleRunStrategy, subgraph() DSL with all options
- All 15+ DSL nodes: LLM request variants (6 types), message nodes, streaming, structured, moderation, compression, tool execution, tool results, prompt nodes, custom nodes, parallel
- All edge conditions: forwardTo, onCondition, onIsInstance, onMessageParts, onTextMessage, onToolCalls, onToolCall, onSuccessful, onFailure, asUserMessage, asToolResultMessage, transformed, always
- Tool hierarchy: ToolBase, Tool, SimpleTool, AgentContextAwareTool + built-in tools + MCP
- Features: ChatMemory, LongTermMemory, OpenTelemetry, EventHandler, A2A client/server
- CLI agents: Claude, Codex, Custom CLI builders
- Planners: LLM-based (SimpleLLMPlanner, SimpleLLMWithCriticPlanner), GOAP
- Testing: withTesting(), testGraph(), mock LLM, mock tools, graph assertions
- Decision guide for choosing the right construct for each use case