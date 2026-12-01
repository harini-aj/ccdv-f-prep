## Claude API Mechanics

- 2.1 The Messages API Request Structure
- 2.2 Messages API Response and Stop Reasons
- 2.3 Message Roles and Conversation Management
- 2.4 Tools: Definition and Discovery
- 2.5 Tool Use Round Trip and Execution
- 2.6 Streaming: Mechanics and Event Sequencing
- 2.7 Vision: Images and Document Inputs
- 2.8 Extended Thinking and Reasoning
- 2.9 Prompt Caching: Mechanism and Economics
- 2.10 Batch API: Asynchronous Processing
- 2.11 Third-Party Vendors: Bedrock and Vertex
- 2.12 Data Access Patterns: Realtime vs. Streaming vs. Batch

### 2.1 The Messages API Request Structure

- The Messages API is a **REST endpoint** (`POST https://api.anthropic.com/v1/messages`) that is the core of every Claude interaction. Every call is a JSON request body sent over HTTP; everything else (tools, streaming, vision) is an add-on to this shape.
- **Five core request parameters** that appear on nearly every question:
  - `model`: the Claude model ID to invoke (e.g., `claude-sonnet-5`, `claude-haiku-4-5-20251001`).
  - `max_tokens`: hard cap on output length;. Caps output only, not total context. If generation stops early, check `stop_reason`.
  - `system`: top-level parameter (NOT a message role) carrying persistent instructions and role definition. This is the single most common wrong answer in API mechanics items — system is not a valid role in the messages array.
  - `messages`: array of message objects alternating user and assistant roles; the first must be user. Only `"role": "user"` and `"role": "assistant"` are valid in this array.
  - `max_tokens` and `model` are required; `system` is optional but near-universal.
- **Other common parameters**: `temperature` (0 near-deterministic, higher = more varied; temperature 0 is not a guarantee of identical output due to floating-point non-determinism), `top_p` (nucleus sampling), `stop_sequences`, `stream` (true for SSE streaming), `tools`, `tool_choice`, `thinking`.
- **Content field polymorphism**: `content` can be a plain string (simple text) or an array of typed content blocks. Multimodal requests (vision, tool use, extended thinking) require the array form.
- **Stateless by design**: Claude has no server-side memory. Every turn resends the entire history; conversation memory is the application's responsibility.

- **Required Parameters** \
**model**: Specifies the targeted AI model variant (e.g., claude-opus-5-5 or claude-sonnet-5). \
**messages**: An array of input message objects representing the conversation history. Each message must contain a role (user or assistant) and its corresponding content. 
- **Required Request Headers**
In addition to the request body parameters, your API request must include these mandatory HTTP headers for authentication and routing:
**x-api-key**: Your unique Anthropic API credential string.
**anthropic-version**: The API version date specifying the API contract layer to target (e.g., "2023-06-01").

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Every Claude call is a list of system, user, and assistant messages; you send the list and get one message back." />
  <figcaption>Figure 1: The Messages API — the Core of Everything.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.2 Messages API Response and Stop Reasons

- The response is a JSON object; the assistant's reply is in `content`, always an **array of typed blocks**.
- **Critical response fields**:
  - `content`: array of blocks, each with a `type` ("text", "thinking", "tool_use", "redacted_thinking"). Never blindly index `content[0]` — with extended thinking or tool use, a thinking or tool_use block may come first; filter by type.
  - `stop_reason`: why generation stopped; the value determines how to handle the response.
  - `usage`: object with `input_tokens`, `output_tokens`, plus `cache_creation_input_tokens` and `cache_read_input_tokens` for cache diagnostics.
  - `id`: unique message identifier for logging/tracing.
  - `model`: the model actually used.
  - `role`: always `"assistant"` on a response.
- **Stop reason values** (know all):
  - `end_turn`: model finished naturally → return the response.
  - `max_tokens`: hit the output cap → response is truncated; raise the cap or continue generation; treat as incomplete.
  - `stop_sequence`: hit a configured stop sequence → check which one; may be expected in structured output.
  - `tool_use`: model wants to call a tool → execute tool(s) and send results back next turn.
  - `refusal`: model declined for safety reasons → do not retry the same prompt; surface gracefully.
  - `pause_turn`: a long-running server-side turn was paused → send the response back unmodified to continue.
- **Streaming responses** carry the final `stop_reason` on the `message_delta` event rather than in a single response body.

### 2.3 Message Roles and Conversation Management

- **Three roles**, each with a distinct job:
  - `system`: persistent standing instructions — a top-level parameter, NOT an entry in the messages array. Sets role, tone, constraints, boundaries. One system block per request, at the start.
  - `user`: what the person says or the task prompt. Carries specific, variable content.
  - `assistant`: Claude's reply from a previous turn. Resending earlier assistant turns is how the model keeps continuity across a multi-turn conversation.
- **Conversation structure rules**:
  - Messages alternate `user` → `assistant` → `user` → `assistant` …; consecutive same-role messages violate the contract.
  - The first message in the array must be `user`.
  - You may **prefill** the final assistant turn to constrain the start of the response (e.g., `{"role": "assistant", "content": "{"}` to force JSON).
- **Stateless implication**: the API tracks no conversation state server-side. Multi-turn conversations are built by appending to a list in your application and **resending the entire history** on every new turn. This makes conversation memory (full history vs. sliding window vs. compaction/summarization) an application design problem, not an API feature. Longer histories cost more input tokens every turn.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="The three conversation roles: system sets the rules, user asks, assistant answers; the whole history goes back on every call because Claude has no memory between calls." />
  <figcaption>Figure 2: Three Roles in a Conversation.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.4 Tools: Definition and Discovery

- **Tools let Claude request an action** instead of only producing text — look up an order, check the weather, run a query. This is the request-execute gap: Claude identifies the action, your code executes it, the result flows back.
- **Tool definition structure** (the model reads this):
  - `name`: machine-readable identifier (e.g., `get_order_status`).
  - `description`: what the tool does, when to use it, what it returns, and what it does NOT do. **The description is the interface** — the model picks tools from descriptions alone. Vague descriptions are the most common cause of wrong tool selection, far more common than schema errors.
  - `input_schema`: a JSON Schema object (`type`, `properties`, `required`) describing the parameters.
- **Design rules**:
  - Few well-scoped tools beat many overlapping ones; ~20 fuzzy-boundary tools produce wrong selections and burn context on every call.
  - Make boundaries explicit ("use `search_docs` for how-to questions; use `search_tickets` for this customer's past issues").
  - Keep results small and structured — return only the needed fields, not whole records.
  - Make errors instructive ("Order not found. IDs start with ORD-; you supplied INV-9921, which is an invoice number") so the model can self-correct.
  - Separate read tools from write tools; gate writes behind explicit confirmation.
- **Tool selection** is driven by the description + context, not the schema — a better description beats every other optimization.

### 2.5 Tool Use Round Trip and Execution

- **The full cycle**:
  1. **Request** — send `messages` + `tools` to the API.
  2. **Response** — model returns `stop_reason: "tool_use"` with one or more `tool_use` blocks (each has `id`, `name`, `input`).
  3. **Append** — append the assistant message verbatim to the history.
  4. **Execute** — your application runs the tool. The API never executes tools; this is a security property.
  5. **Return result** — send a new **user** message containing `tool_result` blocks, each with a `tool_use_id` that exactly matches the originating `tool_use` block (mismatched IDs are a hard error). Use `is_error: true` to signal a failed tool call.
  6. **Loop** — the model may return text, another `tool_use`, or a terminal stop reason; repeat until done.
- **Handle tool failures inside the loop**: return the error to the model (`is_error: true`) so it can adapt. Crashing the process discards all prior work and context.
- **Parallel tool calls**: a single assistant turn can contain multiple `tool_use` blocks; execute all and return all results in one user message (one `tool_result` per call).
- **`tool_choice` parameter**:
  - `auto` — model decides whether to use tools (normal agents).
  - `any` — model must call some tool.
  - `tool` — model must call one specific named tool (used to force structured output through a schema).
  - `none` — no tools this turn (e.g., final summarization).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Tool round trip: Claude requests an action, your code runs the lookup, the result returns, Claude replies." />
  <figcaption>Figure 3: Tools — Claude Asks, Your Code Does, the Result Returns.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.6 Streaming: Mechanics and Event Sequencing

- **Streaming changes perceived latency for interactive use; it changes nothing about total cost or token count.** Words appear as they are written rather than all at once.
- **When to stream**: for a human watching an interface (chat, UI). Do NOT stream for machine consumers or batch jobs — the exam frames this as a UX choice, not a correctness one.
- **Server-Sent Events (SSE) sequence** when `"stream": true`:
  - `message_start` — first; includes the message shell and `usage.input_tokens`.
  - `content_block_start` — a new content block begins (with its `index` and `type`).
  - `content_block_delta` — repeated many times; carries `text_delta`, `input_json_delta` (tool arguments), or `thinking_delta`.
  - `content_block_stop` — that block is complete.
  - `message_delta` — carries the final `stop_reason` and updated `usage.output_tokens`.
  - `message_stop` — final event.
  - `ping` events can appear anywhere and should be ignored.
- **Common streaming bug**: concatenating all deltas into one string when multiple content blocks interleave. Accumulate deltas per block `index` and render progressively.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Without streaming the whole answer appears at once after a wait; with streaming words appear as they are written. Only when the user sees output changes, not the output itself." />
  <figcaption>Figure 4: Streaming — Watch the Answer Arrive.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.7 Vision: Images and Document Inputs

- **Claude can process images and documents** (PDFs), not just text — send a photo or an invoice and ask for extraction or analysis.
- **How they are passed**: as content blocks inside a `user` message's `content` array, not as separate parameters. Each block has:
  - `type`: `"image"` or `"document"`.
  - `source`: either `type: "base64"` with `data`, or `type: "url"`.
  - `media_type`: MIME type (`image/jpeg`, `image/png`, `image/webp`, `image/gif`, `application/pdf`).
- **Trade-off**: vision expands input capability but **adds tokens and latency** — larger images cost more tokens. Use it for tasks that genuinely benefit from seeing rather than describing.
- **Image size constraints and scaling**: images larger than 1568 pixels on the long edge (or ~1600 tokens) are automatically scaled down while preserving aspect ratio; images over 8000×8000 pixels are rejected. Requests with more than 20 images per request have a stricter 2000×2000 pixel limit. For best latency, resize images to 1.15 megapixels or less.
- **Request limits**: up to 100 images per standard request (600 with 1M context window); 32 MB total request size limit.
- Document (PDF) input is handled like images but with document media types; Claude can read both text and visual layout of a PDF.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Two input upgrades: vision takes images in (send a photo, ask for the total); extended thinking reasons on a scratchpad before the final answer. Both cost more tokens and time." />
  <figcaption>Figure 5: Two Input Upgrades — Vision and Extended Thinking.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.8 Extended Thinking and Reasoning

- **Extended thinking** lets Claude reason on an internal scratchpad before answering — like showing working on a maths problem. Enable it with a `thinking` parameter carrying a `budget_tokens` allowance (which must be less than `max_tokens`; minimum budget is 1,024 tokens).
- **Thinking tokens are billed as output tokens**, at the normal output rate — no discount. The reasoning does not lower your bill; it can raise answer quality on hard tasks. Inspect `usage.output_tokens_details.thinking_tokens` in the response to see how many thinking tokens were actually used (the model may not consume the entire budget).
- **Use it for** complex reasoning, multi-step analysis, hard decisions. Do NOT use it for classification or simple extraction — you pay output tokens for no gain.
- **Response structure**: with thinking enabled, the `content` array may lead with a `thinking` block; code that reads `response.content[0].text` blindly will break. Always filter blocks by `type`. Thinking blocks must be preserved and passed back unmodified in multi-turn tool-use loops.
- **Exam framing**: thinking improves hard tasks at the cost of more tokens and time — a tradeoff to be chosen consciously, not a default.

### 2.9 Prompt Caching: Mechanism and Economics

- **Prompt caching stores a prefix of your prompt so later requests that reuse that exact prefix skip reprocessing it** — one of the highest-leverage optimizations for repeated large stable context.
- **How it works**:
  - Stable content (system prompt, reference documents, instructions, tool definitions) goes at the **start** of the request and is marked with `cache_control: {"type": "ephemeral"}`.
  - The first request writes that prefix to cache; later requests with a byte-identical prefix read it back.
  - Variable content (the user's changing input) goes **after** the cache breakpoint.
- **Critical rule: the cached prefix must be byte-identical on every call.** A single injected variable (timestamp, request ID, user name) near the top breaks the prefix on every call — the cache never hits, you pay the write premium every time, and the "optimization" becomes a cost increase.
- **Classic cache bug**: a system prompt that starts with `"Current time: {{timestamp}}"` — cache breaks every call — every request is a write with no reads — the bill goes up.
- **Pricing**: cache **writes** cost more than normal input (~25% premium); cache **reads** cost roughly a tenth (~10%) of normal input. Break-even is about 2–3 reads; caching a prefix used once is a net loss.
- **Lifetime / TTL**: the default entry lives ~5 minutes, refreshed on every hit; a longer (1-hour) TTL option exists at a higher write price. Verify hits via `usage.cache_creation_input_tokens` and `usage.cache_read_input_tokens` — both zero means the prefix is not stable.
- **Minimum cacheable length**: short prefixes are not cached (roughly 1024 tokens for large models, 2048 for the smallest).
- Caching **stacks with batch** — a batch of requests sharing a long cached prefix is the cheapest configuration available.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="A big prompt is sent once and stored in the cache; later calls pull it cheaply. Cache reads cost roughly a tenth of normal input." />
  <figcaption>Figure 6: Prompt Caching — Don't Pay Twice.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.10 Batch API: Asynchronous Processing

- **The Batch API (Message Batches) accepts many requests for asynchronous processing at about 50% of standard token price**, returned within a stated window (target 24 hours; often much faster) rather than immediately.
- **Use batch when** the workload is high-volume, uniform, and latency-insensitive: bulk classification, backfills, offline enrichment, evaluation runs, nightly reports. Exam signature: "200,000 archived contracts classified for a quarterly report, due in five days."
- **Do NOT use batch when a user is waiting on the result** — there is no urgent batch.
- **Mechanics**: submit a batch of individual request objects (each with a `custom_id`); poll the batch's `processing_status` / results URL; retrieve results, which may arrive in any order (match on `custom_id`). Individual requests in a batch can succeed or fail independently.
- **Cost/latency trade**: ~50% cheaper in exchange for "results later, not now."
- **Stacks with prompt caching** for the cheapest possible bulk configuration.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_8.jpeg" alt="10,000 non-urgent documents processed together as one batch, results by morning at about half the cost." />
  <figcaption>Figure 7: The Batch API — Bulk and Cheap.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.11 Third-Party Vendors: Bedrock and Vertex

- **Claude is available through several front doors to the same model**:
  - **Anthropic API** — Anthropic's own service (docs.claude.com); newest features land here first.
  - **Amazon Bedrock** — Claude inside AWS: AWS billing, IAM, security, and data residency; model IDs and auth follow AWS conventions.
  - **Google Vertex AI** — Claude inside Google Cloud: GCP billing, IAM, security, and data residency.
- **Why it matters**: if a company already runs on AWS, Bedrock keeps billing, security, and data in one place instead of spanning providers — same for GCP and Vertex. Procurement, compliance, and existing cloud commitments often decide this.
- **Caveat**: not every feature is available on every vendor, and some are **Anthropic first-party only**; new models/features may reach Bedrock and Vertex later.
- **Exam context**: "our whole stack is on AWS" → reach for Bedrock; "we're a Google Cloud shop" → Vertex.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_7.jpeg" alt="The same Claude model through three front doors: Anthropic API, Amazon Bedrock, Google Vertex. 'Our whole stack is on AWS' points to Bedrock; some features are first-party only." />
  <figcaption>Figure 8: Where Claude Runs — Anthropic, Bedrock, Vertex.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.12 Data Access Patterns: Realtime vs. Streaming vs. Batch

- **Three patterns**, each a different urgency/cost trade:
  - **Realtime (sync)** — the plain call: ask and wait for the whole answer. One urgent request. Used when a user is waiting.
  - **Streaming** — the same request as realtime, but the answer arrives in pieces over SSE for a watching user. Dramatically better perceived latency; **total cost is identical**. Used for interactive chat/UI where a human sees progress.
  - **Batch** — thousands of non-urgent requests, processed later and ~50% cheaper. Used when results are needed in hours, not seconds.
- **Decision guide**:
  - Is a user waiting? → realtime, or streaming if the UX benefits from progressive output.
  - Non-urgent, cost is the priority, results by morning? → batch.
  - Simple one-off machine call? → realtime (no streaming).
- **Trade-off summary**: realtime is responsive but full price; batch is cheap but slow; streaming is realtime price with better perceived responsiveness.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_9.jpeg" alt="The three data access patterns: realtime (plain sync call, ask and wait), streaming (same request, answer arrives in pieces for a watching user), batch (thousands of non-urgent requests, processed later and cheaper)." />
  <figcaption>Figure 9: The Three Data Access Patterns.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
