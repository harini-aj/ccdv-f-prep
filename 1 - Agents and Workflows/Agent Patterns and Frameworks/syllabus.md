# Agent Patterns and Frameworks - Syllabus

## Workflow Patterns

| Pattern | How It Works | Best For | Example |
|---------|-------------|----------|---------|
| **Chaining** | Output of one step feeds the next | Linear processes | Step 1 → Step 2 → Step 3 |
| **Routing** | Classify first, send to right handler | Multiple handlers per input | Classify request → Route to handler |
| **Parallel** | Run independent steps at once, then combine | Independent work | Run steps 1,2,3 in parallel → Combine results |
| **Orchestrator** | One step plans the work, gathers results | Coordinating multiple workers | Manager plans → Workers execute → Gather results |

## Single Agent vs Manager Pattern

| Aspect | Single Agent | Manager + Subagents |
|--------|-------------|-------------------|
| **Context** | Everything | Only what's needed |
| **Parallel Work** | No | Yes |
| **Token Cost** | Lower | Higher (manager + all subagents) |
| **Complexity** | Low | Higher |
| **Best For** | Simple, narrow tasks | Broad, multi-part tasks |
| **Isolation** | Single context | Fresh context per subagent |

### When to Add a Manager Pattern

✓ **SPLIT CLEANLY** (These signal YES)
- Subtasks are independent
- One agent's context is overflowing
- Parallel speed genuinely matters

✗ **DO NOT SPLIT** (These signal NO)
- Simple three-step task
- Steps depend on each other
- Token cost is main concern

## Subagent Architecture

| Component | Details |
|-----------|---------|
| **Fresh Start** | Each subagent runs its own loop from scratch |
| **One Job** | Narrow, focused responsibility |
| **Own Whiteboard** | Separate context window per subagent |
| **Isolation** | Subagent A never sees subagent B's work |
| **Information Flow** | Only final answer returns to manager |

### Why Subagents Improve Results

| Benefit | Mechanism | Impact |
|---------|-----------|--------|
| **Isolation** | Document read inside subagent, summary returned | Manager stays clean |
| **Containment** | Failure stays in one subagent | Doesn't poison whole run |
| **Speed** | Independent subagents run in parallel | Faster execution |

### Important Note on Parallelization
- You define the capability
- Claude decides when to actually parallelize
- You are not writing the schedule

## Agentic Frameworks

### Framework Purpose
Everyone rebuilds the same loop. Frameworks package that repeated work.

### The Three Major Frameworks

| Framework | Type | Philosophy | Control | Best For |
|-----------|------|-----------|---------|----------|
| **Strands** | Model-driven | Give tools, give goal, model decides | Framework's model | AWS Bedrock optimization, fast agents |
| **LangGraph** | Graph-driven | Agent is state machine with LLM steps | Developer controls branching | Pauseable, resumable, checkpoint workflows |
| **PydanticAI** | Type-driven | Typed outputs, dependency injection | Strict data contracts | Validation-first, less boilerplate code |

### All Frameworks
- Speak MCP (Domain 8)
- Build workflows AND agents (per blueprint wording)

## Build Spectrum

| Dimension | Framework | Agent SDK | Managed Agents | Custom Harness |
|-----------|-----------|-----------|-----------------|-----------------|
| **Code You Write** | Least | Some | Least | Most |
| **Loop Runs** | Your process | Your process | Anthropic's | Your process |
| **Control Level** | Framework model | Standard | Configured | Total |
| **Best For** | Standard flows | Common patterns | Long-running async | Unusual needs |

### Spectrum Direction
```
More speed, tested patterns ←→ More control, more work
```

## Framework Selection Decision Tree

| Question | Answer → Next Decision |
|----------|----------------------|
| **Simple, tested flow?** | YES → Framework<br>NO → Continue |
| **Need data validation?** | YES → PydanticAI<br>NO → Continue |
| **Need branching control?** | YES → LangGraph<br>NO → Continue |
| **On AWS?** | YES → Strands<br>NO → Continue |
| **Fits SDK patterns?** | YES → Agent SDK<br>NO → Custom Harness |

## Control vs Speed Tradeoff

| Level | Speed | Control | Implementation |
|-------|-------|---------|-----------------|
| **Framework** | Fastest | Least | "Pick one flow" |
| **Agent SDK** | Fast | Medium | "Standard with options" |
| **Managed Agents** | Varies | Configured | "Cloud-hosted loop" |
| **Custom Harness** | Slowest | Total | "You write everything" |

## Key Framework Patterns

| Pattern Type | Description | When to Use |
|-------------|-------------|------------|
| **State Machine** | Explicit states and transitions | LangGraph (nodes, edges, conditions) |
| **Tool Dispatch** | Give model tools, let it decide | Strands (model-driven autonomy) |
| **Type Validation** | Strict input/output types | PydanticAI (contract-driven) |
| **Custom Loop** | Write your own iteration | Custom harness (total control) |

## 4. Multi-Agent Communication Patterns

| Pattern | Flow | Best For |
|---------|------|----------|
| **Hierarchical** | Manager → Specialists → Results | Quality-critical, complex routing |
| **Pipeline** | A output → B input → C input | Data transformations |
| **Broadcast** | Coordinator → All agents simultaneously | Independent parallel work |
| **Consensus** | All agents discuss → Common decision | Subjective decisions |

### Important: Parallelization Control
- **You define** the capability
- **Claude decides** when to actually parallelize
- You are NOT writing the execution schedule

## 5. Workflow vs Agent: Production Decision Framework

### Critical Decision Criteria (In Order)
1. **Decision Complexity:** Can if/else rules capture all paths?
   - YES → Use Workflow
   - NO → Use Agent

2. **Predictability:** Are steps known and repeatable?
   - YES → Use Workflow
   - NO → Use Agent

3. **Context Evolution:** Do requirements change at runtime?
   - YES → Use Agent
   - NO → Use Workflow

4. **Compliance:** Do you need strict audit trails?
   - YES → Use Workflow
   - NO → Either could work

5. **Cost Predictability:** Must control token budget tightly?
   - YES → Use Workflow
   - NO → Either could work

### The 95% Production Reality
**95% of production systems use workflows, not pure agents**

Reason: Predictability, cost control, compliance, testability

Solution: **Hybrid Architecture**
- Deterministic supervisor at top (workflow-like routing)
- Agents reason freely inside bounded scopes
- Keeps routing predictable while specialists get autonomy
- Example: Approval workflow (deterministic) + Research agent (autonomous)

| System Type | Workflow % | Agent % | Pattern |
|------------|-----------|--------|---------|
| Compliance-heavy (Finance, Healthcare) | 90-95% | 5-10% | Hybrid with guardrails |
| Knowledge work (Research, Analysis) | 60-70% | 30-40% | Mixed orchestration |
| Creative (Design, Ideation) | 20-30% | 70-80% | Agent-primary |
| Automation (ETL, Data) | 95%+ | <5% | Workflow-primary |

## 6. Framework Deep Dives

### LangGraph (LangChain's Orchestration)
**Architecture:** Graph-based (nodes + edges + state machine)
```
Define State → Define Nodes → Define Edges → Compile Graph
```
| Feature | Details |
|---------|---------|
| **Strengths** | Explicit branching, human-in-loop, checkpoints, pause/resume |
| **MCP Support** | Native Model Context Protocol integration |
| **Send API** | Dynamic worker creation (orchestrator-worker pattern) |
| **Best For** | Complex workflows needing explicit control flow |
| **Community** | Large, well-documented, many examples |
| **Cost** | Free (open-source MIT license) |

### PydanticAI (Type-Safe Agents)
**Philosophy:** Strict data contracts, validation at every step
| Feature | Details |
|---------|---------|
| **Core Innovation** | Automatic argument validation from types |
| **Dependency Injection** | Runtime context passed cleanly |
| **Validation Retries** | Automatic retry on validation failure |
| **IDE Support** | Excellent type hints, autocomplete |
| **Best For** | Applications requiring type safety and validation |
| **Learning Curve** | Easy if familiar with Pydantic models |
| **Cost** | Free (open-source) |

**Key Strength:** Reduces debugging by catching validation errors immediately rather than letting invalid data flow through

### Strands Agents (AWS/Enterprise)
**Target Market:** Enterprise deployments on AWS
| Feature | Details |
|---------|---------|
| **Base Model** | Optimized for Amazon Bedrock |
| **Orchestration** | Native multi-agent coordination |
| **MCP Support** | Built-in Model Context Protocol |
| **Observability** | OpenTelemetry out-of-box |
| **Deployment** | AgentCore for enterprise deployments |
| **Best For** | AWS-native enterprise applications |
| **Enterprise Ready** | Compliance, security, scalability built-in |
| **Available** | Python & TypeScript |

### Claude Agent SDK (Anthropic Native)
**Positioning:** Official Claude agent framework
| Feature | Details |
|---------|---------|
| **Integration** | Seamless with Claude Code capabilities |
| **Models** | Native support for Claude family (Fable, Opus, Sonnet, Haiku) |
| **Hooks** | Lifecycle management (before/after tool, session events) |
| **Skills** | Reusable agent capabilities |
| **Tools** | 8 built-in tools (Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch) |
| **Best For** | Claude-focused applications, rapid prototyping |
| **Quick Start** | Immediate productivity with built-in tools |

## 7. Framework Selection Algorithm

```
START
  ↓
Need typed outputs & validation? → YES → Use PydanticAI
  ↓ NO
Need explicit branching & checkpoints? → YES → Use LangGraph
  ↓ NO
On AWS deploying enterprise? → YES → Use Strands
  ↓ NO
First time building agent? → YES → Use Claude Agent SDK
  ↓ NO
Fits standard patterns? → YES → Choose framework above
  ↓ NO
Need custom control? → YES → Write Custom Harness
  ↓ NO
Use Agent SDK (default)
```

## 8. Practical Recommendations

| Scenario | Recommended Path | Why |
|----------|-----------------|-----|
| Invoice processing (fixed steps) | Workflow + Hooks | Predictable, same for all invoices |
| Customer support (variable Qs) | Agent + Subagents | Open-ended, needs flexibility |
| Data extraction (known structure) | PydanticAI | Type safety, automatic validation |
| Autonomous research (long-running) | Managed Agents | Async, persistent, scalable |
| Approval workflow (human-in-loop) | LangGraph | Pauseable, explicit branching |
| First prototype/learning | Agent SDK | Built-in tools, no setup needed |
| Enterprise AWS deployment | Strands | Bedrock optimization, security |
| Complex orchestration | Supervisor Pattern + Subagents | Quality-critical, multiple domains |
| Speed-critical parallel tasks | Fan-Out Pattern | Independent work, parallelizable |
| Compliance-heavy process | Workflow (95%) + Agent (5%) | Hybrid with guardrails |

## 9. Real-World Production Applications

### High-Impact Deployed Systems

**Financial Services:**
- JPMorgan Chase: Agentic ledger operations monitoring data feeds, flagging anomalies before posting
- Fraud detection agents: Real-time suspicious transaction identification
- Portfolio analysis agents: Regulatory monitoring automation
- Measurable impact: Millions in prevented losses

**E-Commerce & Revenue:**
- Amazon: Recommendation engine drives 35% of revenue
- Dynamic pricing agents: Real-time market response
- Inventory optimization: Automated warehouse management
- Impact: Billions in incremental revenue

**Software Development:**
- Automated code review agents: Security scanning + diff analysis
- Testing agents: Automated validation and bug detection
- Documentation generation: Automated API doc creation
- Pull request analysis: Inline comment generation
- Impact: Developer productivity multiplier

**Customer Experience:**
- SDR outreach automation: Scaled prospecting
- HR onboarding workflows: Process automation
- Support triage: Intelligent issue routing
- Customer inquiry handling: First-contact resolution

### Key Production Lesson
These aren't pilots—they're full deployments solving specific business problems with measurable ROI. Success comes from:
✓ Clear problem definition
✓ Appropriate agent architecture selection
✓ Robust guardrails and validation
✓ Measurement and iteration
✗ Assuming agents solve all problems
✗ Over-automating judgment calls
✗ Ignoring safety and compliance

