## Agentic Customization

- 1.1 The customization decision space
- 1.2 Built-in tools
- 1.3 Custom tools
- 1.4 Agent Skills
- 1.5 MCP servers
- 1.6 Choosing among them — framework + worked scenarios
- 1.7 Combining them — not mutually exclusive
- 1.8 Related customization surfaces (brief)

### 1.1 The customization decision space

- **Agentic customization** means choosing the right **surface** — the mechanism through which you grant the agent a capability — so you build the least mechanism that does the job.
- Four surfaces available: **built-in tools** (Anthropic-provided, server-side), **custom tools** (your own code, your infrastructure), **Agent Skills** (packaged procedures + assets, portable), **MCP servers** (client-server protocol, reusable across apps).
- This subskill is the WHAT-TO-BUILD decision: which kind of thing? Distinguished from Tool Implementation (Domain 8, Tool Implementation subskill), which is the HOW-TO-BUILD decision: given a tool, how do you structure it well?
- Guiding principle: start at the simplest option and move down only when the option above genuinely cannot meet the requirement (cost, control, reusability, or complexity).

### 1.2 Built-in tools

- **First-party tools** Anthropic ships and operates server-side: web search, code execution, bash, text editor, computer use, web fetch, memory.
- Enabled by adding a `type` and `name` entry to the `tools` array in the Messages API request; **the model already knows them** — no tool definition required beyond the `type` selector.
- Anthropic owns **correctness, versioning and security review** for the tool's implementation — you do not ship or maintain it.
- Some carry **system-prompt injection** (a large system-prompt addition for the tool), **token overhead** (descriptions compete for context), or a **separate billing/pricing tier** (e.g. computer use and other server-side tools can carry usage-based pricing beyond token costs).
- **Choose when:** a first-party tool's capabilities match what you need (lowest effort, highest trust, no custom implementation).
- **Avoid when:** the capability is proprietary/business-specific or the tool's footprint (tokens, cost, latency) is unacceptable.

### 1.3 Custom tools

- **Your own tool definition:** `name`, `description`, and JSON Schema `input_schema` — you define the interface; your application code executes the function.
- **Full control and full responsibility:** runs in your infrastructure, bespoke to one application, you own schema quality, execution correctness, security, maintenance, versioning and the failure path.
- **Not portable:** requires re-implementation for another application (unlike MCPs); coupled to your internal APIs/services.
- **Choose when:** the capability is app-specific, internal/proprietary, or the built-in tool doesn't fit (e.g. your custom ML model, your company's domain logic).
- **Avoid when:** the capability must be shared across multiple applications or teams — use an MCP instead (see 1.5).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Built-in vs Custom Tools — Anthropic-provided vs user-defined capabilities" />
  <figcaption>Figure 1: Built-in vs Custom Tools — Anthropic-provided vs user-defined capabilities.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Agent Skills

- **YAML + Markdown container:** frontmatter (`name`, `description`) + Markdown body + optional bundled scripts/files. Stored as a **`SKILL.md`** file living in its own folder (e.g. `skills/<skill-name>/SKILL.md`), with optional bundled files alongside it, under version control.
- **Progressive disclosure** (near-zero always-on token cost): name and description load always; the Markdown body loads only when the model judges the Skill relevant to the task (description-match, not deterministic injection); bundled files load on demand. Result: a Skill occupies tokens only when actually needed.
- **Model-invoked by description match:** the model reads the Skill's description and decides whether to invoke it — not deterministically injected.
- **Composable:** multiple Skills can stack in one session; each adds its procedures.
- **Portable:** the same Skill works across Claude Code, claude.ai, the API (via the code execution tool), and the Agent SDK — versioned with your repo.
- **KEY POINT — a Skill packages PROCEDURES, not CAPABILITIES:** it is instructions, workflows and helper scripts (formatting style, code-review checklist, document template, deployment runbook). A Skill **cannot** do anything the agent's tools cannot already do; it instructs HOW to use existing capabilities, not WHAT capabilities exist. It is not a permission grant.
- **Choose when:** you have repeatable domain procedures (house style/formatting, review playbook, checklist, document standard, workflow template) that teams reuse across projects.
- **Avoid when:** you need to grant a new capability (use a tool) or the procedure is one-off/app-specific (code it directly).

### 1.5 MCP servers

- **Model Context Protocol** — an open standard from Anthropic (late 2024) for connecting AI applications to external systems and data sources. Comparable to "USB-C for AI tools."

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="The M×N Integration Problem — every app × every tool is a separate integration to maintain" />
  <figcaption>Figure 2: The M×N Integration Problem — every app × every tool is a separate integration to maintain.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="What Is MCP? — one shared protocol turns M×N into M+N; build a connector once, reuse everywhere" />
  <figcaption>Figure 3: What Is MCP? — one shared protocol turns M×N into M+N; build a connector once, reuse everywhere.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Three primitives:**
  - **Tools** — executable actions the model chooses to call: "send an email," "create a Jira ticket," "query the database"
  - **Resources** — read-only contextual data addressed by URI, selected by the host/application: "a file," "a record," "a knowledge-base article"
  - **Prompts** — reusable templates, often surfaced as slash commands, selected by the user: a code-review checklist, a deployment runbook template

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="MCP's Three Primitives — resources query, tools act, prompts standardise" />
  <figcaption>Figure 4: MCP's Three Primitives — resources query, tools act, prompts standardise.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Architecture:** a Host (Claude Desktop, Claude Code, Cursor, any MCP-capable app) runs one client per server; each client connects to a server (independent local process or remote service) that exposes the three primitives. **Capability discovery** happens on connect — the server declares what it can do, so the host learns automatically with no bespoke prompt wiring.
- **Two transports:**
  - **stdio** — server runs as a local subprocess, communicates over standard input/output. Default for Claude Desktop and Claude Code; no network exposure.
  - **Streamable HTTP** — for remote/hosted servers over HTTPS; the current standard for remote transport. Same message format underneath, so a server's tools work either way.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="MCP Transports — stdio (local subprocess) vs Streamable HTTP (remote service)" />
  <figcaption>Figure 5: MCP Transports — stdio (local subprocess) vs Streamable HTTP (remote service).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Reusable and composable:** because MCP is a shared standard, the M×N problem (M applications × N data sources = M×N custom integrations) becomes M+N — each application implements MCP once, each source exposes an MCP server once. **One server serves any MCP-compatible host.**
- **Standard interface:** both host and server follow the protocol; reduces bespoke plumbing and inconsistent auth/error handling.
- **Trust boundary:** "a tool description is text Claude reads — only connect servers you trust." An MCP server has a channel into your agent's context and execution; treat a third-party server as untrusted code (review before connecting, scope its permissions). Cross-ref Domain 7.
- **Statefulness:** an MCP server can be stateful — hold connections, credentials, cached data — unlike a stateless one-shot API call.
- **Choose when:** (a) a capability must be shared across multiple Claude apps or teams (build once, reuse everywhere); (b) a maintained server already exists for the target system (GitHub, Google Drive, Slack, databases); (c) you need standard interoperability.
- **Avoid when:** the capability is one-off/single-app (a custom tool is cheaper) or you cannot trust the server with access to sensitive context.

### 1.6 Choosing among them — framework + worked scenarios

**Axes of comparison:**

- **Reusability / portability:** Built-in = none (Anthropic-only). Custom = none (app-specific). Skill = portable across Claude Code, claude.ai, API, Agent SDK. MCP = portable across any MCP-capable app.
- **Always-on token / context cost:** Built-in = baked into the model (no added definition). Custom = definition always in context (moderate). Skill = name + description only until triggered (minimal). MCP = tool defs in context, same as custom (moderate).
- **Latency:** Built-in = low (Anthropic server-side). Custom = varies (your infrastructure). Skill = none by itself (it orchestrates, it does not execute). MCP = varies (local stdio fast, remote HTTP network-bound).
- **Who hosts / runs it:** Built-in = Anthropic. Custom = you. Skill = you (repo). MCP = you (local) or a third party (remote).
- **Maintenance / versioning:** Built-in = Anthropic. Custom = you (your code). Skill = you (versioned with repo). MCP = you, or the third-party maintainer of a shared server.
- **Trust boundary:** Built-in = vetted by Anthropic. Custom = you own every surface. Skill = trusted instructions (no execution on its own). MCP = **untrusted — review before connecting**.
- **Statefulness:** Built-in = stateless. Custom = you decide. Skill = stateless (instructions). MCP = can be stateful (server-side connections/credentials).
- **Discoverability / how the model finds it:** Built-in = the model already knows them. Custom = explicit entry in the `tools` array. Skill = by description match (model-driven). MCP = capability discovery on connect (automatic, standard).
- **Standard vs bespoke interface:** Built-in = Anthropic's schema. Custom = your schema. Skill = the Skill format (YAML + Markdown). MCP = the Model Context Protocol (open standard).

**Decision ladder:**

1. **Is there a built-in tool that solves it?** → use **built-in** (lowest effort, highest trust, nothing to implement).
2. **Will only this one application use the capability?** → **custom tool** (full control, your infrastructure, bespoke schema).
3. **Is it a repeatable procedure/workflow teams will reuse across projects?** → **Agent Skill** (packaged procedures, portable, versioned with the repo).
4. **Must it be shared across multiple apps/teams, or does a maintained server already exist?** → **MCP server** (standard interface, reuse everywhere, independent maintenance).

**Comparison table:**

| Axis | Built-in Tools | Custom Tools | Agent Skills | MCP servers |
|---|---|---|---|---|
| **Reusability** | None (Anthropic-only) | None (app-specific) | Across Claude Code, claude.ai, API, Agent SDK | Across any MCP-compatible app |
| **Always-on token cost** | None (in the model) | Moderate (definition in context) | Minimal (name + description until triggered) | Moderate (tool defs in context) |
| **Latency** | Low (Anthropic server-side) | Varies (your infra) | None by itself (orchestration only) | Varies (local fast, remote network-bound) |
| **Who hosts / runs** | Anthropic | You | You (repo) | You (local) or third party (remote) |
| **Maintenance / versioning** | Anthropic | You | You (repo) | You or the server's maintainer |
| **Trust boundary** | Vetted by Anthropic | You own every surface | Trusted instructions (no execution) | **Untrusted — review before connecting** |
| **Statefulness** | Stateless | You decide | Stateless | Can be stateful |
| **Discoverability** | Model already knows them | Explicit `tools` array entry | By description match | Capability discovery on connect |
| **Interface** | Anthropic's schema | Your schema | Skill format (YAML + MD) | Model Context Protocol (open standard) |
| **Choose when** | A first-party tool fits the need | Capability is app-specific / proprietary | Repeatable procedure teams reuse | Capability shared across apps/teams; or a server exists |
| **Avoid when** | Need is business-specific | Capability must be shared widely | Procedure is one-off; or you need a new capability | Single-app need; or the server can't be trusted |

**Worked scenarios (one per option):**

1. **Built-in** — A support agent needs current web information to answer questions about recent events. Enable the built-in **web search** tool (`{"type": "web_search", ...}`). Anthropic runs and maintains it; fast, reliable, zero implementation.
2. **Custom tool** — An internal system scores customer-message sentiment with the company's own ML model; no other app uses it. Define a custom `sentiment_analysis` tool (input: message text; output: label + confidence). Your code calls the model and returns the result. Full control, bespoke, not shared.
3. **Skill** — A Claude Code repo has a "code review" workflow (10 style rules, a diff step, a formatter) every team project reuses. Package it as an Agent Skill: `name: code-review`, `description: "Review staged code against house style"`, body = the checklist and examples. It loads only when the agent judges a review is needed; once in the repo, any project invokes it with no re-implementation.
4. **MCP** — The company uses GitHub, Google Drive and Slack; VS Code, Claude Desktop and a custom app all need to reach them. Build or adopt an MCP server per system (tools: create issue, send message; resources: fetch doc, list issues). Configure each client once. All three apps now use the same connectors — M+N, not M×N.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="The MCP Ecosystem — one server (GitHub, Google Drive, Slack, databases) works across any MCP host" />
  <figcaption>Figure 6: The MCP Ecosystem — one server (GitHub, Google Drive, Slack, databases) works across any MCP host.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.7 Combining them — not mutually exclusive

- Built-in, custom and MCP tools all coexist in one request's `tools` array; the agent calls whichever fits.
- A **Skill's bundled scripts can call custom tools** (shell out, hit an API) or sequence several tool types into one workflow.
- **MCP is the natural delivery vehicle for a bundle of custom tools:** prototype as a custom tool with one app; when a second app needs it, wrap it in an MCP server (adds the host/client/discovery layer) and it's reusable from then on.
- **Evolution path:** custom tool (quick, one-off) → MCP server (standard interface, many hosts) once reuse matters.
- A **Skill can orchestrate any tool type** — it standardises the workflow and output; it does not add capability.

### 1.8 Related customization surfaces (brief)

These also shape agent behaviour but are the substance of **other subskills**; kept here as a reference map, not expanded.
- **System prompt** (Domain 6, Prompt Engineering) — persistent role, tone and constraints; **probabilistic** compliance. Use for preferred/style-driven behaviour; not for hard security requirements.
- **Subagents** (Domain 1, Agent Patterns and Frameworks) — context isolation and specialisation; a delegated agent with its own context window, prompt and narrow toolset; enables parallel independent subtasks.
- **Claude Hooks** (Domain 7, Claude Hooks) — **deterministic** code at defined lifecycle points (PreToolUse, PostToolUse, UserPromptSubmit, Stop, …). Use when the requirement says "must" — the hook runs every time regardless of the model's choice.
- **Tool permissions / allow-deny lists** (Domain 7, AI Application Security) — least privilege; the agent can only call tools you explicitly allow. Shrinks the blast radius of prompt injection.
- **CLAUDE.md + settings.json** (Domain 3, Claude Code Operation / Domain 2, Configuration Management) — ambient project context and settings (build commands, conventions, model tier, tool allow-lists); loaded automatically, persists across sessions.
