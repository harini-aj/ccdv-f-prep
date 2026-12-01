## Technical Fundamentals

- 1.1 The SDK — A Friendly Wrapper
- 1.2 What the SDK Handles for You
- 1.3 Under the Hood, It's Still REST
- 1.4 Websockets — Keeping a Line Open
- 1.5 REST vs Websocket — Which to Use

### 1.1 The SDK — A Friendly Wrapper

- An **SDK** (Software Development Kit) wraps the REST API so you call clean functions instead of building raw HTTP requests by hand.
- Without an SDK, you construct POST requests manually, set headers (x-api-key, anthropic-version), and stringify JSON bodies.
- With an SDK, one line — `client.messages.create(model, messages)` — handles all that plumbing.
- The SDK hides HTTP mechanics — you work with language-native objects (Python, TypeScript, etc.) while it translates to REST underneath.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Comparison of raw REST API call versus SDK function call" />
  <figcaption>Figure 1: The SDK wrapper.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 What the SDK Handles for You

- **Authentication** — attaches your API key to every request without manual header management.
- **Retries with backoff** — automatically retries failed requests, including HTTP 429 (rate limit) and 529 (overload) errors — the same status codes covered in Domain 4 (Debugging and Error Handling).
- By default, the SDK retries up to **twice** using **exponential backoff**, and respects the API's `retry-after` response header to determine wait times between attempts; you can configure the `max_retries` option if needed.
- **Error parsing** — transforms raw HTTP error responses into readable, typed exceptions.
- **Streaming** — manages the live token feed, buffering and parsing tokens as they arrive.
- These features exist in raw REST but are cumbersome to write; the SDK wraps them in convenient methods, which is why you use an SDK instead of hand-crafting every request.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Four components of SDK functionality: Authentication, Retries with backoff, Error parsing, Streaming" />
  <figcaption>Figure 2: SDK responsibilities.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Under the Hood, It's Still REST

- The **SDK** is a convenience layer, not a different protocol — it sits on top of the REST API.
- Every SDK call becomes a REST request underneath: `client.messages.create()` translates to POST `/v1/messages` with JSON body and headers.
- Everything you know about messages, tools, and JSON still applies — the SDK does not hide that foundation.
- If the SDK can't do something you need, you can drop down to raw REST calls directly without lock-in.

### 1.4 Websockets — Keeping a Line Open

- A **Websocket** is a persistent, bidirectional connection — a metaphorical phone call that stays open, not a series of disconnected letters.
- **REST** closes the connection after each reply; you must reconnect for the next message.
- **Websocket** opens one continuous two-way line that remains live without reopening.
- Websockets are useful for genuinely live, back-and-forth interactions — such as real-time voice streams or rapidly evolving conversations where latency matters.

### 1.5 REST vs Websocket — Which to Use

- **REST** (via SDK) is the default — it fits almost everything, including one-off requests or multi-turn conversations.
- **Websocket** is for continuous, real-time interactions where you need the lowest latency and a persistent stream.
- Most development uses REST; the SDK handles it, it's simpler to reason about, and latency is fine for most applications.
- Reach for a **Websocket** only when you are building something genuinely live and latency-critical — such as real-time voice, live transcription, or streaming responses that must flow continuously.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Comparison table of REST and Websocket characteristics" />
  <figcaption>Figure 3: REST versus Websocket comparison.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
