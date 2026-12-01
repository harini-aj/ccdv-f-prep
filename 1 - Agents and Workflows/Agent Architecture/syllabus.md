# Agent Architecture - Syllabus

## 1. Core Definition & Characteristics

| Aspect | Agents | Workflows |
|--------|--------|-----------|
| **Decision Making** | LLM directs execution at runtime | Developer pre-determines steps |
| **Determinism** | Non-deterministic (same input → different outputs) | Deterministic (same input → same output) |
| **Autonomy** | Self-directed, adaptive decisions | Follows fixed decision rules |
| **Tool Usage** | Function calling & invocation | Can use tools, but in predefined order |
| **Best For** | Open-ended, evolving problems | Repeatable, predictable processes |

## 2. Reasoning Patterns in Agent Architecture

### ReAct (Reasoning + Acting) Pattern
| Phase | Description | Example |
|-------|-------------|---------|
| **Thought** | Internal reasoning step | "I need to search for current stock prices first" |
| **Action** | Tool invocation | Call `search_stocks(ticker="AAPL")` |
| **Observation** | Tool result returned | Receive "AAPL: $195.25 (+2.3%)" |
| **Repeat** | Use observation to reason next step | "Prices up; now I'll analyze trends..." |

**Advantages:** Transparent reasoning chain, fully auditable, great for sequential reasoning
**Tradeoff:** Higher token cost due to full reasoning trace

### Chain-of-Thought (CoT) Foundation
- Foundation pattern underlying all agent reasoning
- LLMs solve complex problems better with intermediate reasoning steps
- Every agent loop relies on CoT-style thinking
- Not just prompting: actual thought steps in the loop

### Tree-of-Thoughts (ToT) Pattern
- Treats intermediate thoughts as search nodes
- Generates multiple possibilities at each step (N possibilities instead of 1)
- Explores branches via breadth-first or depth-first strategies
- **Use case:** Creative problem-solving, optimization, exploration tasks
- **Advantage:** Better solutions through exploration
- **Cost:** 3-5x higher token usage for multiple reasoning paths

## Key Concepts

| Concept | Definition | Key Points |
|---------|-----------|-----------|
| **Agent** | A system where Claude picks the steps based on a goal | • Claude decides the next step at runtime<br>• You give the goal and tools<br>• Cannot draw flowchart in advance<br>• Model has autonomy in decision-making |
| **Workflow** | A system where developer decides the steps | • Developer controls the path<br>• Claude handles the language<br>• Steps are fixed and predetermined<br>• Can draw flowchart before execution |
| **Control Boundary** | The real difference between agent and workflow | • Workflow: Developer decides steps<br>• Agent: Claude decides steps<br>• Not about intelligence or tool use<br>• Not about being "smarter" |

## The Agent Loop

| Phase | Description | Purpose |
|-------|-------------|---------|
| **Think** | Claude reasons about next action | Given goal, tools, and history - what should I do next?<br>Reasons only about immediate next action |
| **Call Tool** | Claude requests a tool execution | Claude requests; your code executes<br>The request-execute gap is where control lives |
| **Result Returns** | Tool result appended to history | Claude learns something new<br>Better information for next iteration |
| **Loop Repeats** | Process continues until stop condition | Stops when: goal met, iteration limit hit, or error occurs |

## Core Loop Mechanics

| Component | Details |
|-----------|---------|
| **The Gap** | Space between Claude's request and actual execution<br>Where approvals and safety checks live<br>Your code decides whether to run tool |
| **Iteration Limit** | Production agents ALWAYS set max iterations<br>Prevents infinite loops and billing runaway<br>Difference between demo and real system |
| **Stop Conditions** | Goal met (Claude says done)<br>Limit hit (max iterations reached)<br>Error (unrecoverable failure) |
| **Message History** | Grows with every cycle<br>Each pass starts with more than the last<br>Foundation for agent decision-making |

## Context Window Management

| Issue | Definition | Impact | Solution |
|-------|-----------|--------|----------|
| **Bloat** | Too much data in context | Quality drops silently before visible break | Prune output before it reaches context |
| **Drift** | Goal gets buried in history | Agent solves different problem than asked | Re-anchor the goal periodically |
| **Context Limit** | Fixed size whiteboard | Everything competes for space | Use memory for long-term storage |

## Agent Memory

| Aspect | Context Window | Agent Memory |
|--------|-----------------|--------------|
| **Timing** | Now, immediate | Later, retrieved on demand |
| **Cost** | Every API call | Only when retrieved |
| **Lifespan** | Wiped at session end | Survives across sessions |
| **Access** | Everything present | Fetch what's needed |
| **Use Case** | Current conversation | Long-term knowledge storage |

## Building Blocks

| Building Block | Purpose | Implementation |
|----------------|---------|-----------------|
| **Single Call** | One tool, one answer | No loop needed |
| **Tool-Use Loop** | Steps unknown upfront | Repeats until done |
| **Subagent Dispatch** | Separable subtasks | Loop spawns loops |

## 3. Multi-Agent Orchestration Patterns (Production 2026)

| Pattern | How It Works | Best Use Case | Advantage | Limitation |
|---------|------------|---------------|-----------|-----------|
| **Sequential/Pipeline** | A → B → C linear flow | Multi-step transformations | Clear data flow, easy debug | No parallelism (slower) |
| **Supervisor/Hierarchical** | Central coordinator routes to specialists | Complex routing, quality tasks | Focused agents, high quality | Over-delegation risk |
| **Fan-Out/Parallel** | Multiple independent agents simultaneously | Independent subtasks | Fast execution | Result aggregation complex |
| **Debate/Consensus** | Agents discuss and reach consensus | Subjective decisions | Higher quality decisions | Cost, convergence time |
| **Swarm** | Peer-to-peer, self-organizing agents | Distributed operations | Scalable, resilient | Unpredictable behavior |

### Pattern Selection Decision Tree
- **Linear dependencies?** → Sequential/Pipeline
- **Independent subtasks?** → Fan-Out/Parallel  
- **Need quality over speed?** → Supervisor/Hierarchical
- **Subjective/consensus needed?** → Debate
- **Emergent problem-solving?** → Swarm

## 4. Sub-Agent Architecture (Specialized Agents)

| Concept | Details |
|---------|---------|
| **Fresh Start** | Each sub-agent gets clean context window |
| **Focused Domain** | Single responsibility (e.g., research, coding, planning) |
| **Bounded Context** | Prevents context pollution between tasks |
| **Clean Communication** | Parent passes focused instructions → Sub-agent solves → Returns results |
| **Isolation Benefit** | 200-page document read inside subagent, only paragraph returns to parent |
| **Failure Containment** | One subagent failure doesn't poison whole run |
| **Parallelization** | Independent subagents can run simultaneously |

### When to Use Sub-Agents
✓ Single agent's context window filling too quickly
✓ Specialized expertise domains needed (research, coding, analysis)
✓ Preventing context bloat from multiple task types
✓ Scaling complex problems across focused agents
✗ Don't use for simple 3-step tasks (coordination overhead)
✗ Don't use for dependent steps (need sequential flow)

## 5. Sub-Agent vs Single Agent Trade-offs

| Consideration | Single Agent | Multiple Sub-Agents |
|---------------|-------------|-------------------|
| **Context Window** | Everything mixed together | Dedicated per specialty |
| **Token Efficiency** | Lower total tokens | Higher (manager + all subagents) |
| **Reasoning Quality** | Diffused across domains | Focused expertise |
| **Debugging** | Everything in one trace | Isolated traces, clearer signals |
| **Complexity** | Simpler to build | More coordination overhead |
| **Speed** | Sequential processing | Potential parallelism |

## 6. Context & Memory Architecture

### Context Window as Whiteboard
- Fixed size (e.g., 200K tokens for Claude)
- Everything competes for space (system prompt, conversation, tool outputs)
- Quality degrades silently before visible errors
- Each loop writes more onto same whiteboard

### Token Budget Strategy
1. **Prune aggressively:** Extract only needed fields from tool results
2. **Compress history:** Summarize old turns, keep recent ones full
3. **Use memory:** Long-term storage outside context window
4. **Plan carefully:** Token cost is not a soft limit, it's a hard constraint

### Memory vs Context
- **Context:** Now (immediate), costs every call, wiped at session end
- **Memory:** Later (persistent), costs only on retrieval, survives sessions
- **Strategy:** Keep recent in context, move old to memory

## 7. Safety & Control in Agent Architecture

### External Control Mechanisms
- Place model inside larger governed system
- Constrain inputs, outputs, actions, environmental interaction
- Add supervisory components beyond just the model
- Shift responsibility to architecture, not just prompt

### Layered Guardrails Approach
1. **Input guardrails:** Screen every user request before reaching agent
2. **Output guardrails:** Filter every agent response before user sees it  
3. **Agent-level governance:** Enforce constraints during execution
4. **Environmental controls:** Permission isolation, action validation, audit trails, rollback mechanisms

### Key Safety Principle
**External control beats internal prompting.** Hooks enforce deterministically; prompts ask nicely (no guarantee).

