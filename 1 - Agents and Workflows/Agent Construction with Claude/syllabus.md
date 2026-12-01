# Agent Construction with Claude - Syllabus

## Build Path Options

| Option | Loop Writer | Tool Execution | Built-in Tools | Time to Build | Control Level | Best For |
|--------|-------------|-----------------|-----------------|---------------|---------------|----------|
| **Agent SDK** | Anthropic | Anthropic | Included (Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch) | Fast | Standard behavior | Common patterns, quick deployment |
| **Custom Harness** | You | You | You build them | Slow | Total control | Unusual requirements, specific needs |

## Agent SDK Capabilities

| Tool | Purpose | Common Use Case |
|------|---------|-----------------|
| **Read** | Read files from filesystem | Load configuration, access documents |
| **Write** | Create or overwrite files | Save outputs, generate reports |
| **Edit** | Modify existing files | Update code, fix content |
| **Bash** | Execute shell commands | Run scripts, system operations |
| **Glob** | File pattern matching | Find files by pattern |
| **Grep** | Content search in files | Find text or symbols |
| **WebSearch** | Search the internet | Research topics, gather information |
| **WebFetch** | Fetch web pages | Get content from URLs |

## Custom Harness Pattern

| Step | Code | Purpose |
|------|------|---------|
| **1. Call Model** | `response = client.messages.create(...)` | Send request to Claude with tools |
| **2. Check Stop** | `if response.stop_reason == "tool_use"` | Determine if model wants tool or is done |
| **3. Execute** | `result = run_my_tool(response)` | Run the requested tool |
| **4. Append & Loop** | `send result back, call again` | Add result to history and continue |

### When to Write Custom Harness
- ✓ Custom retry logic needed
- ✓ Approval gates required
- ✓ Custom logging/monitoring
- ✓ Special error handling
- ✗ Don't do for "more control" alone

## Deployment Options

| Option | Loop Runs | Interface | Infrastructure | State Storage | Best For |
|--------|-----------|-----------|-----------------|---------------|----------|
| **Agent SDK** | Your process | Python/TypeScript library | Your infrastructure | Your filesystem | Local work, own services |
| **Managed Agents** | Anthropic's cloud | REST API | Cloud sandbox or self-hosted sandbox | Anthropic-hosted event log | Long-running async production |

### Important Notes on Managed Agents
- Beta product
- Stateful by design
- Not currently eligible for Zero Data Retention or HIPAA
- Self-hosted is a choice INSIDE managed product, not opposite of it

## Safety & Control: Hooks

| Hook Event | Timing | Use Case | Key Point |
|------------|--------|----------|-----------|
| **PreToolUse** | Before tool runs | Block dangerous operations | Can block execution |
| **PostToolUse** | After tool returns | Monitor results | Cannot block |
| **SessionStart** | Session begins | Initialize state | Setup only |
| **SessionEnd** | Session ends | Cleanup | Teardown only |
| **UserPromptSubmit** | User input received | Validate input | Guard entry |
| **Stop** | Agent stops | Final cleanup | Finalization |

### Hook Philosophy
- **Prompting**: Asks Claude nicely (no guarantee)
- **Hooks**: Enforces deterministically (always runs)
- Exam signal: Look for word "deterministic"

## Development Workflow

| Phase | Tool/Method | Considerations |
|-------|------------|-----------------|
| **Design** | Decision Tree | What to build with?<br>Where to run?<br>How to stay safe? |
| **Build** | SDK or Framework | Choose based on requirements |
| **Protect** | Hooks | Hook every destructive action |
| **Test** | Iteration limits | Always set max iterations |
| **Deploy** | SDK or Managed | Choose deployment model |

## 4. Tool Design Best Practices

### Four Core Components of a Tool Definition
| Component | Purpose | Example |
|-----------|---------|---------|
| **Name** | Unique identifier Claude uses to invoke | `search_stocks` |
| **Description** | What tool does; Claude reads to decide when to call | "Search for current stock prices by ticker symbol" |
| **Input Schema** | Arguments required (JSON Schema format) | `{"ticker": "string", "exchange": "string"}` |
| **Implementation** | Function that executes the tool | `def search_stocks(ticker, exchange): ...` |

### Tool Description Quality (Critical for Agent Success)
- Write descriptions as carefully as the system prompt
- Include concrete examples of when/how to use each tool
- Describe what each tool returns explicitly
- Be explicit about error conditions
- Poor descriptions → Agent won't know when to call tool

### Tool Categories

**Server-Side Tools (Anthropic-Provided):**
- Web search and fetch execute on Anthropic infrastructure
- No implementation required from developer
- Examples: Real-time web information, live data lookups

**Custom Tools (Developer-Implemented):**
- Domain-specific operations
- User's own APIs, databases, services
- Implemented via Claude Agent SDK
- Developer maintains control and validation

### Tool Design Best Practices
✓ Keep descriptions concise but comprehensive
✓ Include example inputs/outputs in descriptions
✓ Avoid overlapping tools that cause confusion
✓ Return clear error messages enabling retry
✓ Set maximum tool call limits (10-15 reasonable range)
✓ Implement robust error handling
✓ Use parallel function calling when supported (reduces latency)
✗ Don't create tools for edge cases (bloats context)
✗ Don't return entire API responses (prune before returning)

## 5. Real-World Tool Examples

| Domain | Tool | Example Description |
|--------|------|----------------------|
| **Finance** | Query Stock Data | "Get current or historical stock price data" |
| **Database** | SQL Query | "Execute SQL query against company database" |
| **API** | External Service | "Call REST API to fetch customer data" |
| **Files** | Search Documents | "Search knowledge base for relevant documents" |
| **Code** | Execute Script | "Run Python script with defined parameters" |

## 6. Model Orchestration (Using Appropriate Models)

### Model Selection Strategy
- Don't use frontier model for all tasks
- **Advisor strategy:** Smaller model does work, frontier model sets strategy
- Often achieves frontier-level results at fraction of token cost

| Model | Best For | Token Cost | Latency |
|-------|----------|-----------|---------|
| **Fable 5** | Fast specialist tasks, high volume | Low | Very fast |
| **Sonnet 5** | Balanced quality/speed | Medium | Fast |
| **Opus 5** | Complex reasoning, strategic planning | High | Moderate |
| **Haiku** | Simple tasks, high throughput | Very low | Fastest |

### Example: Effective Model Orchestration
1. Fable 5 performs detailed technical analysis (fast, cheap)
2. Opus 5 reviews strategy and sets next direction (slower, smarter)
3. Result: High quality at lower total cost than all Opus

## 7. Key Principles

| Principle | Meaning | Application |
|-----------|---------|-------------|
| **The Gap** | Space between request and execution | Your code controls tool running<br>Where safety checks live |
| **Iteration Limits** | Always set max iterations | Production requirement<br>Prevents infinite loops |
| **Pruning** | Filter before context | Extract only needed fields<br>Keep context window clean |
| **Default to SDK** | Use SDK until you can't | Only move to custom for named reason |
| **Built-in Tools Ready** | Start working immediately | No tool execution to implement |
| **Transparency First** | Show agent's planning steps | Most successful implementations transparent |
| **Simple Patterns Win** | Start simple before complex | Simple compositions often outperform complex frameworks |

