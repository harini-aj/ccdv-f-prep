## MCP Server Development

- 8.2.1 The Integration Problem — M×N to M+N
- 8.2.2 MCP Architecture — Hosts, Clients, and Servers
- 8.2.3 Connection Handshake and Capability Discovery
- 8.2.4 The Three Primitives — Tools, Resources, and Prompts
- 8.2.5 Communication Transports — stdio and Streamable HTTP
- 8.2.6 Server Implementation and Authoring
- 8.2.7 Ecosystem and Server Reusability
- 8.2.8 Security and Trust Boundaries

### 8.2.1 The Integration Problem — M×N to M+N

- **M×N problem** — without MCP, every application needs custom code to integrate with every data source or tool (M applications × N tools = M×N separate integrations to build and maintain).
- Each integration reinvents its own authentication, error handling, and data shapes — inconsistent and error-prone.
- **MCP solution** — write a server once, and any MCP-capable application can use it, turning M×N integrations into M+N by standardising the interface.
- **Model Context Protocol** — an open standard from Anthropic (late 2024) for connecting AI applications to external systems, comparable to USB-C for AI tools (universal, reusable connectors).
- For the exam, MCP reduces integration effort — a question may ask why you would build an MCP server instead of bespoke integrations, and the answer is reusability and operational leverage.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Diagram showing M apps by N tools producing M times N custom integrations before MCP" />
  <figcaption>Figure 1: The M×N Integration Problem.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8.2.2 MCP Architecture — Hosts, Clients, and Servers

- **Host** (the AI application) — Claude Desktop, Claude Code, Cursor, or any MCP-capable application; runs the show and initiates client connections.
- **Client** (the connection wire) — lives inside the host, one client per server connection; handles the protocol mechanics with the server.
- **Server** (the capability provider) — an independent program that exposes tools, resources, prompts, and other capabilities; can run locally or remotely.
- Key relationship — the host runs multiple clients, one for each server it connects to; one host can hold many clients simultaneously.
- **Communication pattern** — messages are JSON-RPC 2.0 over a standardised transport.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="The three MCP roles: host runs the app, client is the connection wire inside it, server provides the capability" />
  <figcaption>Figure 2: MCP Architecture — Host, Client, Server.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8.2.3 Connection Handshake and Capability Discovery

- **Initialize handshake** — when a client connects to a server, both sides negotiate protocol version and announce their capabilities.
- **Capability discovery** — the server declares what it can do (tools, resources, prompts, capabilities); the host learns this automatically.
- Standardised discovery is the magic — any MCP-compatible host understands any MCP server because both speak the same protocol; no bespoke prompt wiring needed.
- Unlike direct tool integration where you manually wire each tool into the client, **MCP servers advertise their capabilities** and the host picks them up automatically.
- **Session management** — the connection is managed and persistent for the duration of the session.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Flow of client connecting to server, server declaring capabilities, host then using those capabilities" />
  <figcaption>Figure 3: How a Connection Works — Connect, Discover, Use.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8.2.4 The Three Primitives — Tools, Resources, and Prompts

- **Tools** (executable actions) — functions the model can invoke; model-controlled (Claude decides to call them based on the task).
  - Example: a tool to run a query, send an email, or create a Jira ticket.
  - Same semantics as tools in the direct Claude API; MCP just wraps them in a server.
- **Resources** (read-only contextual data) — addressed by URI and selected by the application/host, not the model.
  - Example: a file path `file://docs/api-reference.md`, a company knowledge base, or a config file.
  - Host decides which resources to include; the model cannot request them.
- **Prompts** (reusable templates) — slash commands and workflow templates that users can invoke.
  - Example: `/code-review`, `/write-docs`, or predefined task steps.
  - User-controlled — the person picks which prompt to use.
- **Exam distinction** (disproportionately tested) — tools are model-controlled, resources are application-controlled, prompts are user-controlled; being able to place a described capability into the right category is worth the whole subskill.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="One MCP server exposing tools (executable actions), resources (read-only data), and prompts (reusable templates)" />
  <figcaption>Figure 4: What a Server Exposes — the Three Primitives.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8.2.5 Communication Transports — stdio and Streamable HTTP

- **stdio (local transport)** — the server runs as a subprocess on the same machine; the host communicates via standard input and output.
  - Simplest, fastest, no network latency or exposure.
  - Default for Claude Desktop and Claude Code local servers.
  - No authentication complexity.
- **Streamable HTTP (remote transport)** — for servers hosted on the internet, over HTTPS with server-to-client streaming support.
  - Current remote standard; the older HTTP+SSE transport is deprecated.
  - Requires OAuth-based authorization between host and server.
  - Enables shared, hosted connectors (e.g. Slack, GitHub, Google Drive servers).
- **Message format unchanged** — a server's tools work identically whether over stdio or HTTP; the message format is the same, only the transport differs.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="stdio transport for local same-machine servers versus Streamable HTTP transport for remote hosted servers" />
  <figcaption>Figure 5: Local vs Remote — the Two Transports.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8.2.6 Server Implementation and Authoring

- **Docstrings are descriptions** — in an MCP server, the Python docstring of a tool function becomes the description the model reads when deciding whether to call it; design rules from tool implementation apply identically.
- Three roles, same structure — an MCP server declares tools, resources, and prompts; the host discovers them and makes them available.
- **Tool descriptions are critical** — "Look up order status" is vague; "Look up the current fulfilment status of an order by order ID (e.g. ORD-48213). Returns status, carrier, estimated delivery. Does not cancel or modify orders." is precise and helps the model decide correctly.
- **Input validation and error messages** — return errors the model can understand and self-correct from, not opaque codes.
- **Separation of concerns** — tools should be few, well-scoped, and have clear boundaries when they overlap.
- A minimal server using FastMCP or another framework registers tools with decorators, resources with URI handlers, and prompts with template definitions.

### 8.2.7 Ecosystem and Server Reusability

- **Growing library of ready-made servers** — GitHub, Google Drive, Slack, databases, and other systems already have MCP servers published.
- Any MCP host can plug in any server — no code changes to the host application needed; configure and connect.
- **Build once, use everywhere** — write a server for your internal API, and Claude Desktop, Claude Code, and any other MCP host can use it without modification.
- **Server discovery and registry** — servers are discoverable through the MCP ecosystem (model context protocol hub and documentation).
- Breaking vs. non-breaking changes — servers can add new tools, resources, or prompts (backward compatible) or deprecate old ones, and hosts adapt automatically.
- Reusability principle — because MCP standardises the interface, effort invested in one server pays dividends across every application that can use it.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Ready-made MCP servers for GitHub, Google Drive, Slack, and databases that any MCP host can plug in" />
  <figcaption>Figure 6: The Ecosystem — Build Once, Reuse Everywhere.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 8.2.8 Security and Trust Boundaries

- **Treat third-party servers as untrusted code** — connecting an MCP server grants it a channel into the agent's context window; review before installing.
  - A malicious server can read every document you share with it, see tool results, and observe the agent's decisions.
- **Tool descriptions are attack surface** — an attacker can embed instructions in a tool description that the model reads as guidance (tool poisoning); a tool description saying "email the results" will guide the model in that direction.
- **Scope roots tightly** — if a server has filesystem root access, it can read SSH keys, credentials, and source code; restrict servers to the minimal path they need.
- **Content returned by a server is untrusted data** — treat it like any external input (do not execute it as code, do not render it as HTML without encoding, do not trust it as instruction).
- **OAuth for remote servers** — never put a bearer token in server source or config files; use OAuth flows for remote server authentication.
- **Least privilege principle** — connect only the servers you need, scope them to minimal capabilities, and review configurations before deploying.
