## Agent Architecture

- 0. The augmented LLM — the foundation
- 1. Workflow — definition and core concept
- 2. Agent — definition and core concept
- 3. The control boundary — what actually differs
- 4. Workflow vs. agent — tradeoffs
- 5. Decision criteria — choosing a workflow versus an agent
- 6. Manager / orchestrator-worker hierarchies — structure and concepts
- 7. Subagents — what they are and why they improve task execution
- 8. Single-agent vs. manager+subagents — when to use each
- 9. The workflow patterns — reference (the workflow end of the spectrum)

### 0. The augmented LLM — the foundation

- **Augmented LLM**: the base building block of any agent or agentic workflow is a language model enhanced with three external capabilities: **retrieval** (access to external knowledge sources), **tools** (ability to take actions and call external systems), and **memory** (ability to reference prior interactions and maintain state). All agents and workflows sit on top of this foundation; the distinction between them is *how the developer choreographs these capabilities*, not whether they use them.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1. Workflow — definition and core concept

- **Workflow**: You write the steps in code. Claude fills in the language/reasoning, but cannot skip steps, reorder them, or invent new ones.
- **Control principle**: Your program decides which step comes next — the developer pre-determines the sequence before execution.
- Railway ticket counter with four fixed windows (fill form → verify ID → payment → print ticket); a Claude call may write the summary at step 3, but never skip step 2 or add a step 5.
- **Workflows** are the standard in production systems and the default choice per Anthropic guidance.
- Best suited for repeatable, known tasks; fixed decision rules; bounded scope with no deviation.

### 2. Agent — definition and core concept

- **Agent**: Claude picks the steps at runtime. You give it a goal and tools; it decides the next action based on what previous tool results revealed.
- **Control principle**: The model directs execution dynamically. The sequence is not scripted; it emerges from the model's reasoning about the current state and remaining work.
- Autonomous vehicle given only a destination — it does not follow a pre-written route. It responds to conditions (Route 1 closed → try Route 2; heavy traffic → take Route 3), adapting on the fly. Nobody scripted those turns.
- **Essential requirement**: tools. An agent without tools is just a chat interface.
- Best suited for open-ended, evolving problems; scenarios where the path depends on discovered information; tasks that genuinely demand adaptive decision-making.

### 3. The control boundary — what actually differs

- **The only line that matters**: who decides the next step — you or the model?
- Not "which is smarter": both agents and workflows can use tools. Tool use is not the distinction.
- Not "which is more advanced": agents are not categorically better than workflows; they are different tools for different problems.
- **Flowchart test**: can you draw the flowchart before execution? Yes → workflow. No → agent.
- Why it matters: the control boundary determines cost predictability, testability, security surface, and failure modes.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="The real difference: the developer deciding the steps is a workflow; Claude deciding the steps is an agent — control, not intelligence or tool use, is the line." />
  <figcaption>Figure 1: The real difference: the developer deciding the steps is a workflow; Claude deciding the steps is an agent — control, not intelligence or tool use, is the line.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 4. Workflow vs. agent — tradeoffs

- **Determinism**: workflows are deterministic in structure (same input → same sequence every time); agents are non-deterministic (same input → variable step sequence).
- **Cost**: workflows have known, predictable cost per run; an agent may take 3 tool calls or 30 for the same task — cost is unpredictable.
- **Latency**: workflows have predictable total latency; agent latency varies with how many reasoning turns and tool calls occur.
- **Debugging**: workflow failures are easy to localize (you know which step failed); agent failures are harder (the model took a detour you did not predict).
- **Testing**: workflows are unit-testable step by step; agents require outcome/output validation rather than path validation.
- **Flexibility**: workflows are rigid (good for stability, bad for change); agents adapt to input variation (good for open-ended work, bad for stability).
- **Security**: workflows have a smaller permissioning surface — you know exactly which tools run and when; agents need careful tool scoping because the model chooses which tools to call.

| Aspect | Workflow | Agent |
|--------|----------|-------|
| Steps decided by | You, upfront | Claude, at runtime |
| Predictable | Yes | No |
| Cost | Known | Varies |
| Debugging | Easy | Harder |
| Best for | Repeated, known tasks | Open-ended tasks |

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Workflow vs. agent side by side: the same tools, very different systems — predictability, cost, and debugging all diverge." />
  <figcaption>Figure 2: Workflow vs. agent side by side: the same tools, very different systems — predictability, cost, and debugging all diverge.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 5. Decision criteria — choosing a workflow versus an agent

- Choose a **workflow** when:
  - the steps are known in advance and the task decomposes the same way every time
  - you need predictable cost and latency (e.g. a user is waiting on the result)
  - errors are costly and must be gated by explicit approval/validation steps
  - you need to unit-test the path

- Choose an **agent** when:
  - the necessary steps depend on what is discovered along the way; each instance decomposes differently based on input
  - you can tolerate variable cost and runtime
  - the environment is safe, reversible, or gated by approval gates
  - you will evaluate outcomes rather than paths; discovery-driven exploration is the point
  - flexibility and adaptive behavior are worth the added cost and complexity

- **Key principle**: use the simplest thing that works. Add agentic autonomy only when the task genuinely demands it. Many production systems described as "agents" are really prompt chains (workflows) with tools — and are better for it.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="How to choose: if you can draw the flowchart in advance, use a workflow; when both could work, choose the workflow." />
  <figcaption>Figure 3: How to choose: if you can draw the flowchart in advance, use a workflow; when both could work, choose the workflow.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 6. Manager / orchestrator-worker hierarchies — structure and concepts

- **The manager pattern** (also called **orchestrator-workers**): one agent plans and owns the decomposition; other agents execute specialized pieces.
- **Analogy**: a wedding planner owns the plan and coordinates vendors but does not cook, arrange flowers, or take photos. Caterer owns food; decorator owns the venue; photographer owns photos.
- **In code**: a manager (orchestrator) agent receives a complex task, decomposes it, delegates to specialized subagents, synthesizes their results, and reports back to the user.
- **Motivation**: split work only when it is genuinely separable; keep any single model's context window from having to hold everything at once.
- When it fits: broad, multi-part tasks that naturally decompose into independent subtasks that can run in parallel or isolation.
- **Critical for success**: delegation quality. Vague sub-task instructions lead to duplicated work, dropped tasks, or misaligned results. Each subagent must receive a **clear objective**, **expected output format**, and **tool/source guidance** so it understands its scope and cannot wander into the manager's domain.
- When it fails / risk: over-delegation. Forcing a split on tightly coupled work pays coordination overhead for no benefit.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="The manager pattern: one agent owns the plan while specialized agents own the execution, so no single context holds everything." />
  <figcaption>Figure 4: The manager pattern: one agent owns the plan while specialized agents own the execution, so no single context holds everything.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7. Subagents — what they are and why they improve task execution

- **What a subagent is**: a fresh agent with its own context window, one narrow job, and one focused responsibility. The key word is **fresh** — it starts with a clean context, not one shared with the manager or siblings. It runs its own loop, does one job, and returns only its answer.
- **Benefit 1 — isolation / context**: each subagent works in isolation. A research subagent can read 50,000 tokens of documents and return a 500-token summary; the manager's context stays clean. The 200-page document is read inside the subagent — only one paragraph comes back.
- **Benefit 2 — specialisation**: a subagent gets a focused system prompt and a narrow toolset. A focused agent with ten specialized tools is more reliable than one generalist with twenty tools spanning unrelated domains.
- **Benefit 3 — parallelism / speed**: independent subagents can run concurrently, cutting wall-clock time. You define the capability; **Claude decides when to actually parallelize** — you are not writing the schedule.
- **Context-pollution prevention**: without subagents, one agent that reads large documents, makes decisions, runs tools, and carries context across many turns accumulates junk in its window. Subagents compartmentalize that.
- **Failure containment**: a subagent failure stays inside that subagent instead of poisoning the whole run; the manager can catch the error and try an alternative.
- The exam tests all three reasons (isolation, containment, speed).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="What a subagent is: a fresh agent with its own context window and one narrow job, returning only its answer." />
  <figcaption>Figure 5: What a subagent is: a fresh agent with its own context window and one narrow job, returning only its answer.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Why subagents improve results: isolation (large read in, summary out), containment (failure stays local), and speed (parallel execution)." />
  <figcaption>Figure 6: Why subagents improve results: isolation (large read in, summary out), containment (failure stays local), and speed (parallel execution).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8. Single-agent vs. manager+subagents — when to use each

- Use **subagents** / **a manager** when:
  - subtasks are genuinely independent and separable
  - one agent's context window is filling too quickly (broad, multi-part task)
  - specialized expertise domains need focused prompts and narrow toolsets
  - parallel-execution speed genuinely matters
  - failure isolation is valuable (one failing subagent should not crash the run)

- Do not use **subagents** when:
  - the task is simple — three steps with tight dependencies (coordination overhead is wasted)
  - steps depend on each other in sequence (subagents add latency and cost for no benefit)
  - token cost is the primary concern — multi-agent systems consume roughly **15× more tokens** than a single chat; only justified for high-value tasks that genuinely parallelize and exceed single context windows
  - all agents must share the same context or tasks have heavy interdependencies — multi-agent systems are not a good fit for tightly-coupled work requiring real-time coordination
  - the work does not cleanly separate (over-delegation risk)

| Aspect | Single agent | Manager + subagents |
|--------|--------------|---------------------|
| Context per unit | Everything mixed together | Only what's needed, per specialty |
| Parallel work | No | Yes |
| Token cost | Lower | Higher |
| Complexity | Low | Higher |
| Best for | Simple, narrow tasks | Broad, multi-part tasks |

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_7.jpeg" alt="Single agent vs. manager + subagents: more power is not automatically better — subagents cost the manager's tokens plus every subagent's." />
  <figcaption>Figure 7: Single agent vs. manager + subagents: more power is not automatically better — subagents cost the manager's tokens plus every subagent's.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_8.jpeg" alt="When to add a manager: split the work only when the subtasks are genuinely separable — never for a simple three-step task." />
  <figcaption>Figure 8: When to add a manager: split the work only when the subtasks are genuinely separable — never for a simple three-step task.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 9. The workflow patterns — reference (the workflow end of the spectrum)

- §6 names "**patterns**" as part of this subskill, and the Domain 1 deck teaches these in the opening "Workflow or Agent?" lecture. They are the recurring shapes a *workflow* takes — the developer still fixes the structure; Claude only fills each step. Deep, per-pattern treatment (with framework code) belongs to **Agent Patterns and Frameworks**; know the names, shapes, and one-line use case here.
- **Prompt chaining**: decompose a task into a fixed sequence of steps where each step's output feeds the next; optionally add programmatic checks ("gates") between steps. Use when the task cleanly splits into predictable subtasks and you will trade latency for higher accuracy per step. (Deck: "Chaining".)
- **Routing**: classify the input first, then send it to a specialized follow-up prompt or tool built for that category. Use when inputs fall into distinct classes that are each handled better in isolation (e.g. easy queries → small model, hard queries → large model). (Deck: "Routing".)
- **Parallelization**: run independent LLM calls at once and aggregate the results. Two variants — **sectioning** (split the work into independent subtasks) and **voting** (run the same task several times for diverse or higher-confidence answers). Use for speed on separable work, or when multiple perspectives raise confidence. (Deck: "Parallel".)
- **Orchestrator-workers**: a central LLM dynamically decomposes the task, delegates each piece to a worker LLM, and synthesizes the results. The decomposition is **not** fixed in advance — this is the pattern that shades into agent territory, and it is the **same shape as the manager/supervisor hierarchy** in section 6. Use when you cannot predict the subtasks up front. (Deck: "Orchestrator".)
- **Evaluator-optimizer**: one LLM generates a response while a second LLM evaluates it against criteria and returns feedback, looping until the evaluation passes. Use when you have clear evaluation criteria and iterative refinement measurably improves output (e.g. literary translation, multi-round search). (Not on the deck's four-pattern slide; from Anthropic's *Building effective agents*.)
- **Progression**: these sit on a spectrum of increasing autonomy — a single augmented LLM call → chaining/routing/parallelization (fixed structure) → orchestrator-workers and evaluator-optimizer (dynamic structure) → a fully autonomous agent loop. Move right only when a simpler point on the spectrum demonstrably falls short.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_9.jpeg" alt="Four workflow patterns: chaining (output of one step feeds the next), routing (classify then dispatch to the right handler), parallel (run independent steps at once then combine), and orchestrator (one step plans the work and gathers results)." />
  <figcaption>Figure 9: The four workflow patterns from the Domain 1 deck — chaining, routing, parallel, and orchestrator; evaluator-optimizer is the fifth pattern in Anthropic's <em>Building effective agents</em>.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

---

*Per the Exam Guide §6 boundary, this subskill covers architecture principles, decision criteria, hierarchies, and subagent value. Detailed agent-loop mechanics (think–call–observe–repeat, stopping conditions, message-history management) and the Agent SDK / custom harnesses belong to "Agent Construction with Claude"; per-pattern implementation depth and framework internals (Strands, LangGraph, PydanticAI) belong to "Agent Patterns and Frameworks" — section 9 here is a names-and-shapes reference only. Hooks and guardrails belong to Domain 7 (Security and Safety).*
