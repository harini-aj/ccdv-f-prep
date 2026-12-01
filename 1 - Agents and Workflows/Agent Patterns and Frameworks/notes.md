## Agent Patterns and Frameworks

- 1.1 Named Composition Patterns for Multi-Step Tasks
- 1.2 Tool-Use Loop as a Reusable Pattern
- 1.3 Manager/Supervisor Pattern and Subagent Architecture
- 1.4 Context-Window Management Patterns
- 1.5 Memory as a Pattern for Multi-Step Task State
- 1.6 Multi-Agent Orchestration Patterns
- 1.7 Workflow vs. Agent Production Architectures
- 1.8 Agentic Frameworks: Strands, LangGraph, PydanticAI
- 1.9 Build Spectrum and Framework Selection

### 1.1 Named Composition Patterns for Multi-Step Tasks

- **Prompt chaining** — Fixed sequence; each call's output feeds the next, often with a programmatic gate between steps.
  - **Signature**: "First extract, then validate, then format."
  - **Use when**: Decomposition is stable and latency trade-off for accuracy is acceptable.
  - Trade latency for accuracy by controlling the sequence; each step produces output that becomes input to the next.
  - Common gate operations: validation checks, filtering, transformation.

- **Routing** — Classify the input first, then dispatch to a specialized handler.
  - **Signature**: "Billing questions need different handling from technical ones."
  - **Use when**: Input categories are distinct enough that one prompt handling all of them handles all of them poorly.
  - **Primary cost lever**: Route easy work to cheap models; route hard cases to capable models.
  - Avoids one-size-fits-all penalty; specialized prompts outperform generalist prompts on distinct categories.

- **Parallelization** — Two distinct flavors, each serving different needs.
  - **Sectioning**: Split independent subtasks, run concurrently, combine results (e.g., checking a document against five compliance rules at once).
  - **Voting**: Run the same task multiple times, aggregate for confidence; useful for high-stakes classification where a single sample is too noisy.
  - **Key uncertainty**: You define the capability; Claude decides when to actually parallelize. You are not writing the execution schedule.

- **Orchestrator–workers** — A central model decomposes dynamically and delegates to workers.
  - **Signature**: "The subtasks cannot be predicted until we see the input."
  - **Natural home**: This is where you cross from fixed workflow into agentic territory; this is the natural home of subagents.
  - Central model plans and coordinates; workers execute focused subtasks in isolation.

- **Evaluator–optimiser** — One call generates, a second critiques against explicit criteria, the first revises. Loop until evaluator passes or you hit a cap.
  - **Signature**: "Quality improves noticeably when a human gives feedback."
  - **Requires**: Good critique criteria must be articulated or you loop without improving.
  - **Always cap iterations** to prevent infinite loops.
  - Driven by explicit, measurable feedback, not guessing at quality.

- **Autonomous agent loop** — Model plans, calls tools, observes results, decides next action, repeats until done.
  - **Requires**: Tools, a termination condition, and (in any environment where actions have consequences) human approval gates on destructive operations.
  - **Differs from chaining**: The model decides the sequence at runtime based on what it discovers; you don't know the path in advance.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Four workflow patterns — chaining, routing, parallel, orchestrator" />
  <figcaption>Figure 1: Four workflow patterns — chaining, routing, parallel, orchestrator.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 Tool-Use Loop as a Reusable Pattern

- **The core loop mechanics** — The same loop appears in every agent; frameworks package it to avoid rebuilding.
  - **Four steps repeat**: Claude thinks (given goal, history, tools) → calls a tool (with inputs) → result returns (appended to history) → loop repeats.
  - **History grows**: Each pass adds more context (the tool result); Claude loops back with better information.
  - Each cycle, Claude reasons about the *immediate next action* only, not the whole plan.

- **Production-grade loop details** — Six details distinguish a demo from a shipping agent.
  1. Tool results go back in a `user` message as `tool_result` blocks, with `tool_use_id` matching the originating block exactly. Mismatched IDs are a hard error.
  2. Return errors to the model as `tool_result` blocks with `is_error: true`; let it adapt. A crashed process loses all work and context.
  3. **Always cap iterations**: Step limit, wall-clock time, token budget. Uncapped loop = uncapped bill.
  4. Truncate large tool outputs before they enter context. One unbounded query result can consume the entire window.
  5. Handle parallel tool calls: a single assistant turn may contain several `tool_use` blocks; execute all and return all results in one user message.
  6. Log every step: tool name, arguments, result size, token cost. Agent debugging without traces is guesswork.

- **Termination conditions** — Loops must be explicitly told when to stop.
  - **Natural**: `stop_reason` is not `tool_use`; the model considers the task complete.
  - **Step cap**: Maximum tool-use iterations reached.
  - **Budget cap**: Maximum tokens or spend exceeded.
  - **Time cap**: Wall-clock deadline exceeded.
  - **Explicit signal**: A `submit_result` tool the model calls when finished — more reliable than inferring from absence of tool calls.
  - **Human interrupt**: The user can stop it.
  - **Production minimum**: Ship at least a step cap and a budget cap. Every surprising bill traces to a missing one.

- **Why loops are reusable patterns** — Everyone rebuilds state handling, retries, and iteration logic; frameworks package this repeated work so teams don't reinvent it.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="The agent loop — think, call tool, observe, repeat" />
  <figcaption>Figure 2: The agent loop — think, call tool, observe, repeat.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Manager/Supervisor Pattern and Subagent Architecture

- **The manager pattern** — One agent owns the plan; others own execution. No single whiteboard holds everything.
  - **Analogy**: Wedding planner (owns plan), caterer (food only), decorator (venue only), photographer (photos only). Planner doesn't cook; each specialist works alone.
  - **Manager responsibilities**: Decompose the task, delegate to subagents, gather results, synthesise.
  - **Benefit**: Each subagent's context stays focused; no single whiteboard must hold all intermediate work.

- **What a subagent is** — A fresh agent, one job, its own whiteboard.
  - **Fresh start**: Each subagent runs its own loop from scratch; each has its own context window.
  - **One job**: Narrow, focused responsibility; deep expertise in one area.
  - **Own whiteboard**: Separate context window per subagent.
  - **Isolation**: Subagent A never sees subagent B's work; the manager receives only the final answer.
  - **Information flow**: Only the result returns to the manager; the 40,000 tokens the subagent read never touch the manager's window.

- **Why subagents improve results** — Know these three reasons because items test *why* you would use one.
  1. **Context isolation**: A research subagent reads 50,000 tokens of documents and returns a 500-token summary. Manager stays clean.
  2. **Specialisation**: Narrow system prompt + focused toolset improve reliability over one generalist with twenty tools.
  3. **Parallelism**: Independent subtasks run concurrently, cutting wall-clock time.
  4. **Containment** — a failure stays inside one subagent instead of poisoning the whole run.

- **The cost of subagents** — More total tokens (manager + all subagents), more failure modes, harder debugging, coordination overhead.
  - **Antipattern**: A subagent that returns everything it read to the manager has spent money to achieve nothing.
  - **Decision rule**: Only split if subtasks are independent, one agent's context is overflowing, or parallel speed genuinely matters.

- **Single agent vs manager+subagents**:

| Aspect | Single agent | Manager + subagents |
|--------|--------------|---------------------|
| Context per unit | Everything | Only what's needed |
| Parallel work | No | Yes |
| Token cost | Lower | Higher (pay manager + all subagents) |
| Complexity | Low | Higher |
| Best for | Simple, narrow tasks | Broad, multi-part tasks |

- **When to split**:
  - Split when: subtasks are independent, one agent's context is overflowing, parallel speed genuinely matters.
  - Don't split: simple three-step task, steps depend on each other, token cost is the main concern.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="The manager pattern — one agent plans, subagents execute" />
  <figcaption>Figure 3: The manager pattern — one agent plans, subagents execute.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Context-Window Management Patterns

- **The context window as a whiteboard** — Fixed size; everything competes for space.
  - **One whiteboard**: System prompt, message history, tool definitions, tool results, documents, generated output all share the same budget.
  - **It fills silently**: Quality drops before anything visibly breaks.
  - **You manage it**: Context window is a budget, not a container you should fill. Filling it degrades quality; attention is finite.

- **Two distinct failures** — Different problems, different fixes.
  - **Bloat**: Too much volume. Junk tool output crowds out what matters. Fix: reduce what goes in.
  - **Drift**: Goal fades. Original instruction (buried at turn 14) is invisible by turn 40; the agent quietly solves a different problem. Fix: re-anchor the goal.

- **Four management techniques** — Treat the context window like a working desk, not an archive.
  1. **Pruning tool output**: Filter *before* it lands in the context. Return the answer (3 fields), not the entire response (500 lines of JSON). Cheapest fix, most often skipped.
  2. **Compaction**: When history crosses a threshold, summarise older turns and replace them, keeping recent turns intact. One summary block replaces 16 turns. You trade detail for room.
  3. **Structured note-taking / external memory**: Agent writes durable facts to a file or store outside the window; reads them on demand. Context holds pointers; the store holds content.
  4. **Just-in-time retrieval**: Don't preload everything that might be relevant. Give the agent a tool to fetch what it needs when it needs it. Lighter, usually more accurate.

- **Compaction specifics** — Summarise old turns, keep recent ones intact.
  - Do this at a threshold you set, not when the API errors.
  - Retain decisions, constraints, open questions while discarding transcript.
  - **Be honest about the cost**: Compaction is lossy; it can lose a detail that mattered.

- **Context rot** — Model performance degrades as context fills, well before the hard limit.
  - Instructions given at turn 2 lose force by turn 40.
  - A bigger context window is not a solution; it raises the ceiling and does not change the curve.
  - Frequently tested on the exam.

- **Context editing (Agent SDK and API)** — Beta feature that automatically clears older tool results and thinking blocks when conversation context approaches token limits.
  - Works in combination with the memory tool so important facts are saved to memory before results are cleared from context.
  - Enables long-running agentic workflows that would otherwise exceed context limits.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="The context window as a whiteboard — everything competes for space" />
  <figcaption>Figure 4: The context window as a whiteboard — everything competes for space.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.5 Memory as a Pattern for Multi-Step Task State

- **Context window vs. memory** — Two distinct systems serving different needs.
  - **Context window** ("the whiteboard"): Wiped at the end of every session. Costs tokens on every single call. Everything is right here.
  - **Memory** ("the filing cabinet"): Survives after the session ends. Costs only when you retrieve it. Holds what Claude can go and fetch.
  - **Key insight**: Memory lives *outside the model* — in a file, a database. That is the whole idea.

- **How agents use memory** — Two actions only: write on the way out, read on the way in.
  - **Write path**: Agent writes down what is worth keeping — a decision, a user preference, a result.
  - **Read path**: Agent reads back only the relevant notes, not the whole cabinet.
  - **Antipattern**: Reading everything back rebuilds bloat; selectivity is the point.

- **Memory vs context strategy** — Use memory for long-lived state; use context for immediate work.
  - Memory for: preferences that persist across sessions, decisions made earlier, facts learned about the user, extracted knowledge.
  - Context for: current task, immediate history, active tool results, the goal being pursued right now.
  - Memory is cheap (read once when needed); context is expensive (re-billed every turn).

- **Why memory matters for patterns** — Multi-step tasks accumulate state that would bloat the context if held there.
  - Offload facts to memory files/stores to keep the context focused on the task at hand.
  - Later sessions retrieve only what's relevant.

- **The memory tool (Agent SDK)** — Built-in tool in Claude Agent SDK and Messages API for durable, persistent storage.
  - Claude can create, read, update, delete files in a memory directory outside the context window.
  - Designed for agent workflows: Claude receives warnings as context approaches limits and can proactively save facts to memory before they're cleared.
  - Memory persists across sessions; later sessions retrieve only relevant notes, not the entire history.

### 1.6 Multi-Agent Orchestration Patterns

- **Four communication/orchestration patterns** for agents working together:

- **Hierarchical (Manager → Specialists → Results)** — One agent routes and synthesises.
  - **Best for**: Quality-critical, complex routing decisions.
  - Manager classifies incoming work, sends to specialist, waits for results, synthesises into response.

- **Pipeline (A output → B input → C input)** — Sequential agents; output of one feeds input to next.
  - **Best for**: Data transformations where each step has a clear dependency on the prior one.
  - Similar to prompt chaining but with agent autonomy at each stage.

- **Broadcast (Coordinator → All agents simultaneously)** — Coordinator sends task to all agents at once.
  - **Best for**: Independent parallel work.
  - All agents work concurrently; results are gathered and combined.

- **Consensus (All agents discuss → Common decision)** — Multiple agents deliberate toward agreement.
  - **Best for**: Subjective decisions where multiple perspectives improve confidence.
  - Voting or debate-based patterns; agents argue and refine until consensus emerges.

- **Parallelization control** — You define the capability; Claude decides when to actually parallelize. You are not writing the execution schedule.

- **Summary table**:

| Pattern | Flow | Best for |
|---------|------|----------|
| Hierarchical | Manager → Specialists → Results | Quality-critical, complex routing |
| Pipeline | A output → B input → C input | Data transformations |
| Broadcast | Coordinator → all agents at once | Independent parallel work |
| Consensus | All agents discuss → common decision | Subjective decisions |

### 1.7 Workflow vs. Agent Production Architectures

- **The production reality** — The large majority of production systems are workflows, not pure agents.
  - **Reason**: Predictability, cost control, compliance, testability.
  - **Solution**: Hybrid architecture — deterministic supervisor at top (workflow-like routing), agents reason freely inside bounded scopes.
  - Keeps routing predictable while specialists get autonomy.
  - **Example**: Approval workflow (deterministic) + research agent (autonomous).

- **Decision criteria in order**:
  1. **Decision complexity**: Can if/else rules capture all paths? YES → Workflow. NO → Agent.
  2. **Predictability**: Are steps known and repeatable? YES → Workflow. NO → Agent.
  3. **Context evolution**: Do requirements change at runtime? YES → Agent. NO → Workflow.
  4. **Compliance**: Do you need strict audit trails? YES → Workflow. NO → Either could work.
  5. **Cost predictability**: Must control token budget tightly? YES → Workflow. NO → Either could work.

- **Exam rule**: When both a workflow and an agent could work, choose the workflow.

- **Hybrid architecture by system type**:

| System type | Workflow % | Agent % | Pattern |
|-------------|-----------|---------|---------|
| Compliance-heavy (finance, healthcare) | 90–95% | 5–10% | Hybrid with guardrails |
| Knowledge work (research, analysis) | 60–70% | 30–40% | Mixed orchestration |
| Creative (design, ideation) | 20–30% | 70–80% | Agent-primary |
| Automation (ETL, data) | 95%+ | <5% | Workflow-primary |

### 1.8 Agentic Frameworks: Strands, LangGraph, PydanticAI

- **Why frameworks exist** — Everyone rebuilds the same loop.
  - State handling, retries, the loop itself — identical code written three times by three teams.
  - **Framework solution**: Package the repeated work so you don't write it again.
  - All three speak MCP (Domain 8). All three build workflows as well as agents (per blueprint wording).

- **Strands Agents** — Model-driven, optimized for AWS Bedrock.
  - **Philosophy**: Give the model tools, give it a goal, get out of the way.
  - **Control**: Framework's model decides; you configure.
  - **Strengths**: Fast agents, model autonomy, Bedrock optimization.
  - **Features**: Native multi-agent coordination, MCP support, OpenTelemetry built-in, AgentCore for enterprise deployments.
  - **Available**: Python & TypeScript.
  - **Best for**: AWS-native enterprise applications.

- **LangGraph** — Graph-driven, state machine with LLM steps.
  - **Philosophy**: Agent is an explicit state machine; you control branching.
  - **Architecture**: Define state → define nodes → define edges → compile graph.
  - **Strengths**: Explicit branching, human-in-the-loop, checkpoints, pause/resume, dynamic worker creation (Send API for orchestrator-worker pattern).
  - **Community**: Large, well-documented, many examples.
  - **Best for**: Complex workflows needing explicit control flow; pauseable/resumable workflows.
  - **Cost**: Free (open-source, MIT license).

- **PydanticAI** — Type-driven, strict data contracts.
  - **Philosophy**: Typed outputs, automatic validation from types, dependency injection.
  - **Core innovation**: Automatic argument validation from types; catches errors immediately.
  - **Dependency injection**: Runtime context passed cleanly.
  - **Validation retries**: Automatic retry on validation failure.
  - **Strength**: Reduces debugging by catching validation errors immediately rather than letting invalid data flow through.
  - **Best for**: Applications requiring type safety and validation.
  - **Cost**: Free (open-source).

- **Framework comparison**:

| Framework | Type | Philosophy | Control sits with | Best for |
|-----------|------|-----------|-------------------|----------|
| Strands | Model-driven | Give tools + goal, model decides | Framework's model | AWS Bedrock, fast agents |
| LangGraph | Graph-driven | Agent is a state machine | Developer (branching) | Pauseable, resumable, checkpointed workflows |
| PydanticAI | Type-driven | Typed outputs, DI | Strict data contracts | Validation-first, less boilerplate |

- **Model Context Protocol (MCP)** — Open standard (like USB-C for AI) for connecting agents and LLMs to external systems (data sources, tools, workflows).
  - All three frameworks and the Claude Agent SDK support MCP servers natively; hundreds of pre-built servers available.
  - MCP is the common integration substrate across frameworks — why the ability to "speak MCP" is a key feature. Enables frameworks to interoperate with the same tools.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="The three agentic frameworks — Strands (model-driven), LangGraph (graph-driven), PydanticAI (type-driven)" />
  <figcaption>Figure 5: The three agentic frameworks — Strands (model-driven), LangGraph (graph-driven), PydanticAI (type-driven).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.9 Build Spectrum and Framework Selection

- **The build spectrum** — One spectrum, not four separate worlds. Trade-off: more speed and tested patterns ↔ more control and more work.

| Dimension | Framework | Agent SDK | Managed Agents | Custom Harness |
|-----------|-----------|-----------|----------------|----------------|
| Code you write | Least | Some | Least | Most |
| Loop runs in | Your process | Your process | Anthropic's infrastructure | Your process |
| Control level | Framework's model | Standard behaviour | Configured | Total |
| Best for | Standard flows | Common patterns | Long-running async | Unusual needs |

- **Key distinction — Managed Agents** — Only Managed Agents moves the loop off your infrastructure.
  - Anthropic runs the loop; you submit work via REST API.
  - Sessions are stateful by design.
  - Self-hosted is a choice *inside* the managed product, not the opposite of it. Data-residency scenarios point at the sandbox setting.
  - Beta: currently not eligible for Zero Data Retention or HIPAA coverage.

- **Claude Agent SDK** — Anthropic's native agent framework; Claude Code packaged as a library.
  - **Integration**: Same agent loop and context management that power Claude Code.
  - **Built-in tools**: Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch — immediate productivity, no tool execution to implement.
  - **Features**: Hooks for deterministic actions, Skills for reusable capabilities.
  - **Best for**: Claude-focused applications, rapid prototyping, first agent build.
  - **Common misconception**: The Agent SDK is NOT a generic agent framework — it is Claude Code as a library.

- **Framework selection decision tree**:
  1. **Simple, tested flow?** YES → Framework. NO → continue.
  2. **Need data validation?** YES → PydanticAI. NO → continue.
  3. **Need branching control?** YES → LangGraph. NO → continue.
  4. **On AWS?** YES → Strands. NO → continue.
  5. **Fits SDK patterns?** YES → Agent SDK. NO → Custom Harness.

- **Practical selection**:

| Scenario | Recommended path | Why |
|----------|-----------------|-----|
| Invoice processing (fixed steps) | Workflow + hooks | Predictable, same for all invoices |
| Customer support (variable questions) | Agent + subagents | Open-ended, needs flexibility |
| Data extraction (known structure) | PydanticAI | Type safety, automatic validation |
| Autonomous research (long-running) | Managed Agents | Async, persistent, scalable |
| Approval workflow (human-in-the-loop) | LangGraph | Pauseable, explicit branching |
| First prototype / learning | Agent SDK | Built-in tools, no setup |
| Enterprise AWS deployment | Strands | Bedrock optimization, security |

- **When to move to a custom harness** — Only when you can name the specific thing the framework/SDK will not let you do.
  - **Not a valid reason**: "I want more control."
  - **Valid reasons**: Custom retry logic, approval gates you control, bespoke logging/monitoring, unusual state-machine logic.
  - **Default**: Stay with the Agent SDK or a framework; drop to custom only for a named reason.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="The full build spectrum — Framework → Agent SDK → Managed Agents → Custom Harness" />
  <figcaption>Figure 6: The full build spectrum — Framework → Agent SDK → Managed Agents → Custom Harness.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
