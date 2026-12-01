## Debugging and Error Handling

- 4.1 Error Type Identification
- 4.2 Problem Origin Isolation
- 4.3 Trace Analysis and Failure Mode Identification
- 4.4 Recovery Strategy Selection

### 4.1 Error Type Identification

- The first step in debugging: not every error means the same thing. Classify before you fix.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="The 4-step debugging framework (Type → Origin → Trace → Recover)" />
  <figcaption>Figure 1: The 4-step debugging framework (Type → Origin → Trace → Recover).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **HTTP status codes** are the signal. The same surface symptom ("the request failed") can mean completely different things depending on status code, and each requires a different response.
- **429 (Rate limit)**: Your account sent too many requests; you hit a quota. Temporary and caused by your volume — retryable with backoff.
- **529 (Overloaded)**: The API service is temporarily overloaded. Nothing to do with your request; it's temporary infrastructure load — retryable with longer backoff than 429.
- **400 (Bad request)**: Your request itself is malformed — bad JSON, missing max_tokens, bad role order, wrong parameter types. Never retryable; fixing the request is the only path forward.
- **401 (Authentication)**: Missing or invalid API key — not retryable; credential problem.
- **403 (Permission)**: The key lacks access to the resource or model — not retryable; authorization problem.
- **404 (Not found)**: Unknown model ID or endpoint — not retryable; misconfiguration.
- **413 (Request too large)**: Payload exceeds limits — not retryable; reduce or chunk the request.
- **500 (API error)**: Server-side fault. Temporary — retryable with backoff.
- The core distinction: If the error code is **4xx** (except 429), the request is wrong and will be wrong again. Retrying a 400 will fail the same way every time.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Three common error types and their causes (429 rate limit, 529 overload, 400 bad request)" />
  <figcaption>Figure 2: Three common error types and their causes (429 rate limit, 529 overload, 400 bad request).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 4.2 Problem Origin Isolation

- Once you know the error type, determine where the problem lives: in your code/infrastructure (the integration layer), or in what Claude produced (the model output).
- **Integration layer** ("the plumbing"): Your code, the network, the API call itself, authentication, rate limits, request formatting, infrastructure problems. Examples: 429, 400, timeouts, network failures, SDK misuse, wrong parameter values.
- **Model output** ("the answer"): What Claude actually produced. Examples: JSON with missing fields, hallucinated facts, refusal to answer, incorrect tool call, formatting failures (field name mismatch, wrong data type), answers that violate constraints.
- Why this matters: Fixing the wrong layer wastes hours. A 429 is integration; retrying harder is the fix. A JSON response with a missing field is model output; re-prompting or adjusting the schema is the fix.
- How to distinguish: Read the trace. Is the error coming from the API before the model was invoked (integration), or from what the model returned (output)?

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Integration layer (your code, network, API calls) vs. model output (Claude's response)" />
  <figcaption>Figure 3: Integration layer (your code, network, API calls) vs. model output (Claude's response).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 4.3 Trace Analysis and Failure Mode Identification

- For multi-step systems and agents, read the trace to find exactly where the chain broke.
- The **trace flow**: Request → Tool call → Tool result → Response. Walk each step and find the one where the system failed.
- **Common failure points**:
  - Tool never called (Claude chose not to, wrong tool selected, or integration error prevented execution).
  - Tool called with wrong arguments (misunderstood the request, schema mismatch, hallucinated data).
  - Tool returned an error (downstream system failure, malformed data returned, timeout).
  - Claude misread a correct tool result (hallucination or context confusion).
  - Response incomplete or malformed (truncation, format error, refusal).
- **Failure mode**: The specific step where the chain broke. Naming it points you at the fix. "Tool never called" suggests a prompt or routing issue. "Tool called with wrong arguments" suggests a tool description or schema problem. "Tool returned error" suggests a downstream system issue or edge case not handled.
- For agents specifically: The failure is usually not a reasoning failure — it's a tool failure or a bad tool description. When an agent loops incorrectly or calls the wrong tool repeatedly, look first at tool descriptions, not the model's reasoning.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="The trace flow showing where a failure mode can occur (request, tool call, tool result, response)" />
  <figcaption>Figure 4: The trace flow showing where a failure mode can occur (request, tool call, tool result, response).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 4.4 Recovery Strategy Selection

- Match the recovery to the diagnosis. Don't retry blindly.
- **RETRY (with backoff)**:
  - Use for 429 (rate limit): Wait the duration indicated by retry-after if present; otherwise exponential backoff with jitter. Never immediate retry.
  - Use for 500 (server error): Exponential backoff. Longer backoff than 429.
  - Use for 529 (overloaded): Exponential backoff, longer than 500. The service is slammed.
  - Backoff formula: wait = retry_after or min(cap, base * (2 ** attempt)) + random_jitter. Jitter is critical — without it, all clients retry at the same moment, reproducing the overload.
- **FIX THE REQUEST**:
  - Use for 4xx errors other than 429: 400, 401, 403, 404, 413.
  - The request is malformed or unauthorized. Retrying identical data will fail identically.
  - Diagnose the issue (missing parameter, wrong type, authentication), fix it, then resend.
- **Fix the output**:
  - Use when the model output fails validation (schema, format, missing field).
  - Rewrite the prompt for clarity, add examples, switch to tool use with a schema, or add a repair attempt (show the model its own error and ask it to fix).
  - Retrying the same prompt will produce similar errors.
- The key skill: Matching the recovery to the diagnosis — not retrying blindly.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="RETRY for temporary errors (429, 500, 529) vs. FIX THE REQUEST for client errors (400 and similar)" />
  <figcaption>Figure 5: RETRY for temporary errors (429, 500, 529) vs. FIX THE REQUEST for client errors (400 and similar).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
