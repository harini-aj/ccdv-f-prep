## Agent Construction with Claude

- 1. Three Build Decisions
- 2. Core Agent Loop and The Gap
- 3. The Stopping Problem (Termination & Iteration Limits)
- 4. Production Loop Practices (Six Key Details)
- 5. Agent SDK — Built-in Tools
- 6. Custom Harness — Writing the Loop Yourself
- 7. Agent SDK vs Custom Harness Comparison
- 8. Deployment Models (Agent SDK vs Managed Agents)
- 9. Hooks for Deterministic Actions

*This subskill covers agent construction methods and platforms only — tool-description quality, real-world tool examples, and model orchestration belong to Domain 8 (Tool Implementation) and Domain 5 (Model Selection) respectively.*

### 1. Three Build Decisions

Before building an agent, every developer faces three binary choices:
- **What to build with**: Claude Agent SDK (Anthropic writes the loop) or custom harness (you write the loop).
- **Where it runs**: Your process (agent on your infrastructure) or Anthropic's infrastructure (Managed Agents in the cloud).
- **How to stay safe**: Hooks that enforce deterministically or prompts that ask nicely.

- These three decisions structure nearly every exam scenario. The exam signals expect you to name the specific decision being tested in a scenario, not just describe what an agent is.
- **Default to the SDK**: the key principle is to default to the SDK for the first decision, and move to a custom harness only when you can name a specific thing the SDK will not let you do. "I want more control" alone is not an exam-rewarded answer.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2. Core Agent Loop and The Gap

An agent is fundamentally a loop that repeats until a stop condition is met. Understanding the loop removes the mystery:

- **Claude thinks**: Given the goal, tools, and history, Claude reasons about ONE thing only — the immediate next action, not the whole plan.
- **Claude calls a tool**: Claude does not execute anything. It returns a request (e.g. "call this tool with these inputs").
- **The Gap**: Your code sits between Claude's request and tool execution. This is where approvals, safety checks, and all control live.
- **Result returns**: The tool result is appended to the message history.
- **Loop repeats**: Claude sees the new result and loops back to step 1 with better information.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Illustration of the core agent loop: Claude thinks, calls tool, result returns, loop repeats" />
  <figcaption>Figure 1: The core agent loop: Claude thinks → calls a tool → result returns → loop repeats, until a stop condition is met.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Illustration of the gap: step 2 of the loop where your code decides whether to run the requested tool" />
  <figcaption>Figure 2: Step 2 of the loop — Claude requests a tool, your code ("the gap") decides whether to run it; approvals and safety checks live there.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **The key metaphor for exams**: Claude never runs anything itself. That gap is where control lives, and deterministic safety lives there too.
- **Message history grows on every cycle**: Pass 1 has the goal and initial tools; Pass 2 adds the first result; Pass 3 adds the second result — the context window fills on every iteration.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 3. The Stopping Problem (Termination & Iteration Limits)

Production agents ALWAYS set the iteration limit. This is the difference between a demo and a real system. A loop with no exit runs forever and bills you forever.

**Three basic stop conditions**:
- **Goal met**: Claude says the task is done (natural stop_reason: "end_turn").
- **Limit hit**: Maximum iteration count reached (step cap, budget cap, or time cap).
- **Error**: An unrecoverable failure occurs.
- The stop_reason field in Anthropic's Claude Messages API tells you why Claude finished generating a response. \
The official stop reasons: \
**end_turn**: Claude finished its response naturally. You can use the response right away. \
**max_tokens**: The response hit your max_tokens limit and was cut off. You can raise the limit or ask Claude to continue. \
**stop_sequence**: Claude hit a custom stop sequence you defined. Check the field to see which sequence fired. \
**tool_use**: Claude wants to call a tool. Run the tool and send the result back in your next API call. \
**pause_turn**: A server-side tool loop (like web search) reached its iteration limit. Send the assistant content back unchanged to let Claude continue. \
**refusal**: Claude declined to respond due to safety or policy guardrails. This comes as a normal 200 response with a stop_details object naming the category. You can retry using a fallback model. \
model_context_window_exceeded: The response filled the model's maximum context window. Treat the response as truncated.
**In production, ship at least a step cap and a budget cap**. Every agent that has ever run up a surprising bill was missing at least one. Common caps:
- **Step cap**: Max iterations (e.g. 15 steps) — prevents infinite looping.
- **Budget cap**: Max total tokens or spend — caps worst-case cost.
- **Time cap**: Wall-clock deadline — prevents runaway processes.
- **Explicit signal**: A submit_result tool the model calls when finished (more reliable than inferring completion from the absence of tool calls, which conflates "finished" with "gave up").

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Illustration of the stopping problem with three exit paths: goal met, limit hit, error" />
  <figcaption>Figure 3: The stopping problem: a loop exits on goal met, limit hit, or unrecoverable error — production agents always set an iteration limit.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

**Three loop shapes** (match the shape to how much is unknown at the start):
- **Single call**: no loop — one tool, one answer.
- **Tool-use loop**: repeats until done — steps unknown upfront.
- **Subagent dispatch**: loop spawns loops — separable subtasks.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Illustration of three loop shapes: single call, tool-use loop, and subagent dispatch" />
  <figcaption>Figure 4: Three loop shapes: single call (no loop), tool-use loop (repeats until done), subagent dispatch (loop spawns loops).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Exam signal**: When a scenario describes a runaway agent bill, the answer is always a missing iteration limit.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 4. Production Loop Practices (Six Key Details)

The difference between a hand-written loop and a production-grade one is in six details that all matter:

- **Tool result format**: Results go back in a `user` message as `tool_result` blocks with the `tool_use_id` matching the originating tool_use block exactly. Mismatched IDs are a hard error. (Never send tool results as an assistant message.)
- **Check `stop_reason` fully**: After each model response, check `stop_reason` to decide what to do next. Common values: `tool_use` (execute tools), `end_turn` (agent is done), `max_tokens` (output truncated), `pause_turn` (server tools running; loop again), `refusal` (Claude declined), `model_context_window_exceeded` (context limit hit). Your harness must handle all of them, not just `tool_use`.
- **Error handling**: Return errors to the model rather than crashing. Set `is_error: true` so Claude can try an alternative approach. A crashed process has thrown away all context and work; the model can adapt if it sees the error.
- **Iteration caps**: Always cap steps, wall-clock time, and total tokens. This is production discipline, not optional.
- **Truncate large outputs**: One unbounded query result can consume the entire window. Filter tool output before it reaches the context — return the answer, not the entire response (e.g. extract 3 fields from 500 lines of JSON).
- **Parallel tool calls**: A single assistant turn may contain multiple `tool_use` blocks (the model requests several tools at once). Execute all of them and return all results in one `user` message.
- **Log every step**: Track the tool called, arguments, result size, token cost, and latency per call. Agent debugging without traces is guesswork.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 5. Agent SDK — Built-in Tools

The **Claude Agent SDK** is Claude Code packaged as a library. It runs the agent loop for you and includes eight built-in tools ready to use immediately — no tool execution to implement yourself.

| Tool | Purpose | Scope |
|------|---------|-------|
| **Read** | Read files from filesystem | Load configuration, documents, retrieve saved state |
| **Write** | Create or overwrite files | Save outputs, persist agent decisions, cache results |
| **Edit** | Modify existing files in-place | Update code, fix structured data, append to logs |
| **Bash** | Execute shell commands | Run scripts, system operations, git commands |
| **Glob** | File pattern matching | Find files by pattern without listing directories |
| **Grep** | Content search in files | Search text, find symbols, pattern matching in code |
| **WebSearch** | Search the internet | Research topics, gather current information (Anthropic infrastructure) |
| **WebFetch** | Fetch web pages | Get content from URLs, convert HTML to markdown (Anthropic infrastructure) |

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Illustration of the Claude Agent SDK as Claude Code packaged as a library with eight built-in tools" />
  <figcaption>Figure 5: The Claude Agent SDK is Claude Code packaged as a Python/TypeScript library, shipping eight built-in tools.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Key insight**: The SDK is NOT a generic agent framework. It is Claude Code itself, packaged so your code drives the loop instead of a person at a terminal. Same agent loop, same context management, same built-in tools.
- **Availability**: Python and TypeScript.
- **Renamed**: it was previously called the "Claude Code SDK"; it is now the "Claude Agent SDK."
- **Beyond built-in tools**: the SDK also supports subagents, hooks, MCP servers (connect external tools/data), and permission modes for gating tool use.
- **Permission modes**: Control tool execution at the session level. Four modes: `default` (prompt for approval the first time each tool is used), `acceptEdits` (auto-approve file edits; useful for long-running agents), `plan` (Claude may analyze and propose but execute nothing), and `bypassPermissions` (approve all tool use — no prompts). Layer on `allowedTools` / `disallowedTools` and `canUseTool` callbacks / `PreToolUse` hooks for finer per-call control.
- **Session persistence**: Agent SDK sessions persist the conversation history, not the filesystem. Use `continue` or `resume` options on `query()` to pick up an existing session; attach a `session_store` adapter to mirror transcripts to your own backend for recovery.
- **Streaming input mode**: The preferred way to use the SDK for interactive agents; enables the agent to run as a long-lived process, handle user interruptions, surface permission requests, and manage sessions dynamically during execution.
- **Two SDK interaction modes**: The Python and TypeScript SDKs offer `query()` for one-shot, stateless questions without conversation history, and `ClaudeSDKClient` for multi-turn, stateful conversations with streaming responses. Choose `query()` for isolated tasks; use `ClaudeSDKClient` for agents that need to maintain context across multiple steps.
- **Exam pattern**: When a question asks "which tool would be best for this task," check whether the task fits one of these eight. If yes, the Agent SDK is the fastest answer. If you need a tool that is not built-in (e.g. "query a database," "call an internal API"), you need either a custom tool or MCP.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 6. Custom Harness — Writing the Loop Yourself

When the SDK's standard behavior does not fit, write the loop yourself using the Client SDK (the plain Messages API). The loop is simple:

```python
while not done:
    response = client.messages.create(
        model=MODEL,
        max_tokens=2048,
        system=SYSTEM_PROMPT,
        tools=TOOLS,
        messages=messages,
    )
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason != "tool_use":
        return final_text(response)  # done

    # Execute tools and return results
    results = []
    for block in response.content:
        if block.type != "tool_use":
            continue
        try:
            output = dispatch(block.name, block.input)
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": truncate(output),   # filter before context
            })
        except Exception as e:
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": f"Error: {e}",
                "is_error": True,              # let the model recover
            })

    messages.append({"role": "user", "content": results})

raise AgentLimitExceeded("hit MAX_STEPS without completing")
```

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Illustration of the custom harness: a while-loop calling the model, checking for tool use, executing tools, and looping" />
  <figcaption>Figure 6: Writing the loop yourself — the custom harness is a while-loop: call the model, check for tool_use, execute, call again.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **That while-loop IS the harness**. You implement the tool loop yourself.

**Write the harness when you need**:
- Custom retries (e.g. exponential backoff with special logic).
- Your own approval gates (e.g. "pause before destructive actions").
- Your own logging (e.g. structured tracing for compliance).
- Special error handling (e.g. escalate certain failures immediately).

**Never write a harness for**:
- "More control" alone — not an exam-rewarded reason.
- What the SDK already does — duplicating work wastes time.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7. Agent SDK vs Custom Harness Comparison

| Dimension | Agent SDK | Custom Harness |
|-----------|-----------|-----------------|
| **Who writes the loop** | Anthropic | You |
| **Built-in tools** | Included (8 tools ready) | You build them |
| **Time to build** | Fast | Slow |
| **Control level** | Standard behavior | Total control |
| **Best for** | Common patterns | Unusual requirements |

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_7.jpeg" alt="Comparison table of Agent SDK vs custom harness across key dimensions" />
  <figcaption>Figure 7: Agent SDK vs custom harness: who writes the loop, built-in tools, time to build, control, best-for — default to the SDK.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Default to SDK**. The exam expects: move only when you can name the specific thing the SDK will not let you do.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8. Deployment Models (Agent SDK vs Managed Agents)

Two deployment paths exist. Confusing them is a common exam trap.

| Aspect | Agent SDK | Managed Agents |
|--------|-----------|----------------|
| **Who runs the loop** | Your process (you control) | Anthropic (in the cloud) |
| **Interface** | Python or TypeScript library | REST API |
| **Where it runs** | Your infrastructure | Cloud sandbox, or self-hosted sandbox |
| **Session state** | Your filesystem | Anthropic-hosted event log |
| **Best for** | Local work, your own services | Long-running, async production |

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_8.jpeg" alt="Comparison of Agent SDK and Managed Agents deployment models" />
  <figcaption>Figure 8: Where your agent runs: Agent SDK (your process/library/infra) vs Managed Agents (Anthropic cloud, REST API, cloud or self-hosted sandbox; beta; not ZDR/HIPAA eligible).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Critical exam nuance**: Self-hosted is a choice INSIDE the Managed Agents product — not the opposite of it. You choose sandbox placement (cloud or self-hosted) as a configuration option for data residency, not as a separate product path.
- **Beta and compliance caveat**: Managed Agents is in beta. Because sessions are stateful by design, it is not currently eligible for Zero Data Retention (ZDR) or HIPAA coverage. (Verify — beta scope may change.) Flag this in scenarios requiring those guarantees.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 9. Hooks for Deterministic Actions

**Prompting asks nicely. Hooks enforce deterministically.** A hook always runs; a prompt might not. Look for the word "deterministic" — it is the exam signal for hooks.

- **The distinction in the gap**: Claude asks for a tool; the loop checks a hook before executing. PreToolUse fires BEFORE the tool runs and can block it.

**Named hook events** (agent-construction subset — Domain 7's "Claude Hooks" subskill has the full reference):
- **PreToolUse**: fires before tool execution; **can block** the call.
- **PostToolUse**: fires after the tool returns; **cannot block** (observe/log/annotate only).
- **SessionStart** / **SessionEnd**: setup / teardown only.
- **UserPromptSubmit**: fires when user input is received; guard the entry point.
- **Stop**: agent about to stop; finalization.

- **How a hook controls the loop**: a hook is an external command. A non-zero exit code (or a JSON decision payload on stdout) tells the harness to block the tool and feed the reason back to the model. Because it is code, not a request, it runs every time regardless of what the model "decides."

**Minimal PreToolUse example** — deterministically block deletes:

```python
# hook: PreToolUse, matches Bash
import json, sys
event = json.load(sys.stdin)
cmd = event["tool_input"].get("command", "")
if "rm -rf" in cmd:
    print(json.dumps({
        "decision": "block",
        "reason": "Destructive delete blocked by policy — request human approval."
    }))
    sys.exit(0)
sys.exit(0)  # allow everything else
```

- **Exam patterns**:
  - "Make sure the agent never deletes files without approval." → PreToolUse hook that blocks delete operations.
  - "The model sometimes forgets to log its actions." → PostToolUse hook that logs every tool call (model behavior is not enforceable; the hook is).
  - "We ask the model nicely to validate all SQL before running it." → wrong; the model is probabilistic. Right answer: PreToolUse hook that validates SQL.
- **Analogy**: a pressure-cooker valve does not decide whether to release steam — it just does, every time. Hooks are the valve; prompts are a polite request.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_9.jpeg" alt="Illustration of hooks for deterministic safety with a PreToolUse hook blocking actions" />
  <figcaption>Figure 9: Hooks for deterministic safety: a PreToolUse hook fires before the tool runs and can block it — prompting asks nicely, a hook enforces.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
