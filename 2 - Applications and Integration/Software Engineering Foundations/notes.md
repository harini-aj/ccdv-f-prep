## Software Engineering Foundations

- 1.1 REST APIs and HTTP Fundamentals
- 1.2 JSON Data Format and Serialization
- 1.3 Asynchronous Programming Concepts
- 1.4 Error Handling and HTTP Status Codes
- 1.5 Exponential Backoff with Jitter and Rate Limiting
- 1.6 Idempotency, Timeouts, and Observability
- 1.7 Version Control and Prompt Management
- 1.8 Code Review and SDLC Integration
- 1.9 Refactoring Patterns

### 1.1 REST APIs and HTTP Fundamentals

- **API (Application Programming Interface)**: A contract between your code and a service — your code makes a request, the API carries it and returns a response. The waiter between you (the diner) and the kitchen (Claude).
- **REST (Representational State Transfer)**: An architectural style built on HTTP that standardises how requests and responses are structured. Every Claude API call is a REST API call.
- **Request structure**: a **Method** (e.g. POST), an **Address/URL** (e.g. `/v1/messages`), optional **Headers** (e.g. `x-api-key`, `content-type`), and a **Body** (data sent as JSON).
- **Response structure**: always predictable and structured — a **status code** (200, 429, 500…), **headers** (metadata), and a **body** (the result, usually JSON).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="An API sits between code and Claude like a waiter between a diner and the kitchen" />
  <figcaption>Figure 1: An API sits between your code and Claude like a waiter between a diner and the kitchen — your code orders, the API carries the request and brings the answer back.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Statelessness**: the API has no memory between calls. Every turn you resend the entire conversation history — the application owns conversation memory, not the server. Fundamental to Claude's design and a frequent exam point.
- **Resources and endpoints**: REST models the world as resources at fixed endpoints. `/v1/messages` is a resource; you POST to it to create a message.
- **HTTP verbs / idempotency**: GET is safe/read-only; POST creates; PUT replaces; DELETE removes. **GET, PUT, DELETE are idempotent** — calling them multiple times has the same effect as calling once, making them safe to retry. **POST is not idempotent** — a retry of a failed POST request may create duplicate records, making idempotency keys essential for safety.
- **Exam focus**: candidates are tested on the API being stateless, requests following a fixed shape, and conversation history being the developer's responsibility — not the API's.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="A REST request with HTTP method, URL, and JSON body going out, and a JSON response coming back" />
  <figcaption>Figure 2: Every Claude API call is a REST request — an HTTP method, a URL, and a JSON body go out; a predictably-shaped JSON response comes back.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 JSON Data Format and Serialization

- **JSON (JavaScript Object Notation)**: a lightweight, text-based format for structured data. Every message to Claude and every reply from Claude is JSON.
- **Key-value pairs**: `{ "key": "value" }`. Keys are always strings in double quotes; values can be strings, numbers, booleans, null, objects, or arrays.
- **Data types**: strings are quoted (`"text"`), numbers are unquoted (`42`, `3.14`), booleans are `true`/`false`, `null` = absence, objects nest, arrays are ordered lists (`[a, b]`).
- **Serialization vs parsing**: serialization = app data → JSON for transmission; parsing = received JSON → app objects. Both must handle edge cases (missing fields, unexpected types).
- **Schema / contract**: a schema defines required fields, types, and constraints. The Messages request has a schema; violate it and you get a `400`.
- **Common pitfalls**: unquoted keys, trailing commas, mixed-type arrays, circular references that cannot be serialized. JSON has no built-in comment syntax and does not allow trailing commas after the last element — tools that try to parse relaxed JSON often fail.
- **Content-Type header**: HTTP requests sending JSON include `Content-Type: application/json` to signal the body format. Many APIs require this header; omitting it can lead to `400` errors or misinterpretation of the body.
- **Why it matters for Claude apps**: the Messages request is JSON; streaming events are JSON; tool results are JSON; structured-output validation is JSON parsing. Malformed JSON is caught immediately as a `400`.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="A JSON message showing labelled boxes of key-value pairs" />
  <figcaption>Figure 3: A JSON message is just labelled boxes of key → value pairs; every request to Claude and every reply is JSON.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Asynchronous Programming Concepts

- **Synchronous**: your code sends a request and *waits*, doing nothing else, until the response arrives. The thread blocks.
- **Asynchronous**: your code sends a request and *continues other work*; a callback fires or a future resolves when the response is ready. Non-blocking I/O.
- **When sync is fine**: one quick question, a user is waiting, simplicity matters more than latency.
- **When you need async**: many requests at once (e.g. 100+ documents in parallel), or progressive/streamed output. Sync would freeze the app on every API call.
- **Concurrency vs parallelism**: concurrency = interleaving many in-flight tasks via an event loop; parallelism = truly simultaneous execution on multiple cores. Async is about **concurrency**, not parallelism.
- **Event loops**: in async runtimes (JS, Python asyncio) an event loop manages a queue of pending operations; when one waits on I/O the loop switches to another task, and resumes the first when its I/O completes.
- **Primitives**: callbacks fire on completion; promises/futures represent a pending result; async/await is syntactic sugar that makes async code read like sync code. All three solve "wait for I/O without blocking".
- **Why async matters for Claude apps**: Claude calls have latency (time-to-first-token, generation time). A synchronous app blocks on every call; async lets you serve many users or process many documents without freezing. The Batch API is async by design.
- **Exam pattern**: "process 1000 documents in parallel" → async. "one user waiting, needs streaming" → still async in shape.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Synchronous code waiting at a counter while asynchronous code takes a token and works on other tasks" />
  <figcaption>Figure 4: Synchronous code waits at the counter doing nothing; asynchronous code takes a token and does other work until the answer is ready.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Error Handling and HTTP Status Codes

- The prep guide frames this subskill as **"ordinary distributed-systems questions wearing an LLM costume."** If you have built a resilient service against a third-party API, you already know most of it.
- **Status-code families**: `2xx` success; `4xx` client error (your fault — usually NOT retryable); `5xx` server error (their fault — usually retryable).

| Status | Error type | Cause | Retry? |
|---|---|---|---|
| 400 | `invalid_request_error` | Malformed request — bad JSON, missing `max_tokens`, bad role order | **No.** Fix the request. |
| 401 | `authentication_error` | Missing or invalid API key | **No.** Fix credentials. |
| 403 | `permission_error` | Key lacks access to the resource or model | **No.** Configuration error — surface and alert. |
| 404 | `not_found_error` | Unknown model ID or endpoint | **No.** Check the model name. |
| 413 | `request_too_large` | Payload exceeds limits | **No.** Reduce or chunk the input. |
| 429 | `rate_limit_error` | Rate or token limit exceeded | **Yes** — respect `retry-after`, then exponential backoff with jitter. |
| 500 | `api_error` | Server-side fault | **Yes** — backoff. |
| 529 | `overloaded_error` | API temporarily overloaded | **Yes** — backoff, longer. |

- **THE RULE**: retry only `429`, `500`, `529`. Never retry a `4xx` other than `429` — the request is wrong and will be wrong again. **An exam distractor that retries a `400` is always incorrect.**
- **`refusal`** (`stop_reason: "refusal"`) is an expected state, not an error to retry — surface it gracefully; retrying the same prompt is a common wrong answer.
- **Observability for debugging**: capture the HTTP status, the error type, the response body, and the request ID so you can tell a transient network blip (many short timeouts) from a rate-limit problem (many 429s) from a malformed request (400s) from a model refusal.

### 1.5 Exponential Backoff with Jitter and Rate Limiting

- **Exponential backoff**: on a `429/500/529`, don't retry immediately — wait 1s, then 2s, 4s, 8s… capped at a maximum (e.g. 60s). Each retry waits roughly twice as long as the last.
- **Why**: retrying immediately hammers an already-overloaded API and turns a brief limit into a sustained outage.
- **Jitter**: add randomness (e.g. up to +25%) to each wait. Without it, every client that hit the limit at the same instant retries at the same instant — a **thundering herd** that reproduces the overload. *Jitter is not optional polish; it is the point.*
- **Sketch**: `wait = retry_after or min(cap, base * 2**attempt); wait += random(0, wait*0.25)`. Honour the server's `retry-after` hint when present.
- **Max attempts**: cap at ~5. After that, assume the failure is not transient and fail rather than retry forever.
- **Rate limits**: enforced independently on **requests per minute (RPM)**, **input tokens per minute (ITPM)**, and **output tokens per minute (OTPM)** — you can breach any one on its own. Response headers report remaining quota and reset times; read them proactively rather than waiting to be refused.
- **High volume**: queue and throttle client-side rather than fire-and-retry. Retries do not create capacity — they just burn billable attempts (and double-bill; aggressive retry logic on a failing prompt is an invisible cost leak).
- **Exam focus**: the retryable set `{429, 500, 529}` vs non-retryable `4xx`; jitter as the reason backoff-without-jitter fails; output tokens being rate-limited independently.

### 1.6 Idempotency, Timeouts, and Observability

- **Idempotency**: if a request times out you do not know whether it was processed; a blind retry can double-charge or double-send. Attach an **idempotency key** so a retry of the same request is treated as the same operation.
- **Timeouts**: always set them, and set them **longer than you think** for large `max_tokens` values. A long generation is not a hung connection — set timeout > expected generation time, not under it.
- **Structured logging** — log per call: **request ID**, **model**, **input tokens**, **output tokens**, **latency**, **`stop_reason`**, and **computed cost**. Without token accounting you cannot answer "why did the bill triple?"
- **Graceful degradation**: decide in advance what happens when the API is unavailable — cached response, smaller model, queue for later, or an honest error. **Silent failure is the worst option.**
- **Exam patterns**: costs rising with no code change → broken idempotency (double-charges) or a retry storm. "Worked in testing, fails under load" → missing timeouts. Cost/latency spike with a growing conversation → unbounded history or a broken cache prefix.

### 1.7 Version Control and Prompt Management

- **Version control (Git)**: records every change and lets you roll back to any point — shared, unlimited undo for a team.
- **Commit**: a snapshot at a moment in time — message, hash, timestamp. Revert to any commit.
- **Branch**: work on a separate line (e.g. `feature/retry-logic`) without touching `main`; merge back when ready — lets teams work in parallel.
- **Merge**: combine changes from one branch into another; if both changed the same lines you resolve **conflicts** manually. **Merge vs Rebase** — merge preserves history (each branch's changes are visible); rebase rewrites commits to be linear (cleaner history, but never rebase shared/public branches, only private feature branches).
- **Atomic commits**: each commit should be a logically complete, reviewable unit of work — a fix to one bug, a feature's first integration test, or a single refactoring. Avoids mixing unrelated changes; reviewers can understand the change in minutes.
- **Secrets in .gitignore**: never commit API keys, credentials, or `.env` files to version control. Use `.gitignore` to exclude them; use environment variables or secret managers to provide them at runtime. Even if deleted later, secrets remain in git history forever — prevention is far cheaper than recovery.
- **Pull request (PR)**: a proposal to merge — reviewed, revised, approved, merged.
- **Prompts are code**: keep prompts, system instructions and `CLAUDE.md` in the repository, reviewed like code. When a prompt change makes answers worse you can see exactly what changed and revert it. **A prompt change is a behaviour change.**
- **Configs are code too**: model IDs, `temperature`, `max_tokens`, `top_p`, system prompts belong in versioned configuration, not hard-coded literals. Configuration drift is a major source of production incidents.
- **Rollback**: version control makes reverting a bad prompt change or model upgrade instantaneous.
- **Exam focus**: prompts and configs must be versioned and reviewed like code — never tweaked in a chat window and left undocumented.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_7.jpeg" alt="Version control with all changes saved and any change rolled back" />
  <figcaption>Figure 7: Version control is shared, unlimited undo — every change saved, any change rolled back.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.8 Code Review and SDLC Integration

- **Code review**: before code ships, another developer reads it — spotting bugs, risky logic, security issues, and deviations from team standards. A second pair of eyes with no attachment to the approach.
- **Benefits**: catches bugs before production; spreads knowledge (reviewer and author both learn); keeps quality and consistency up; trains juniors.
- **Workflow**: developer opens a PR → reviewer reads, approves or requests changes → author revises → reviewer approves → merge to `main`.
- **Automated vs human review**: linters, type checkers and tests run automatically and catch style/breakage fast; human review focuses on logic and design. Code review is a checkpoint in the SDLC's **Build** and **Test** stages.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_8.jpeg" alt="Code review with developer A proposing and developer B reading and approving" />
  <figcaption>Figure 8: Code review is a second pair of eyes before code ships — developer A proposes, developer B reads and approves.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **SDLC (Software Development Life Cycle)**: the journey from idea to production and beyond. Five stages: **Plan → Build → Test → Deploy → Operate** — a loop, not a line. Frameworks (Waterfall, Agile) are just different orderings/rhythms of the same five stages — Waterfall runs them once in order, Agile repeats them in short cycles.
- **What makes Claude apps different**: the model can change behaviour even when your code doesn't — a model update is a behaviour change. This makes **testing and version pinning** part of the life cycle, not optional extras. You cannot unit-test a probabilistic output, and the "same" system degrades as inputs drift.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="The SDLC five-stage loop: Plan, Build, Test, Deploy, Operate" />
  <figcaption>Figure 5: The SDLC is a five-stage loop — Plan → Build → Test → Deploy → Operate; Waterfall runs it once, Agile repeats it in short cycles.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Integrating Claude work into the SDLC** (order matters):
  1. **Scope** — define the task, the cost of being wrong, and the success metric before writing a prompt.
  2. **Prototype** — fastest path to a working call; use the strongest model to prove feasibility.
  3. **Build the eval set early** — 20–100 representative cases with known-good outputs, frozen *before* optimisation. This is the step candidates get wrong — shrink the model first and you have no baseline.
  4. **Optimise** — only now try smaller models, caching, batching, measuring against the eval set each time.
  5. **Harden** — error handling, guardrails, rate limiting, secrets, human review on the risky path.
  6. **Ship behind a flag** — to a fraction of traffic, with logging.
  7. **Monitor** — quality, cost, latency, refusal rate, and user corrections as a quality proxy.
  8. **Iterate** — re-run evals on every prompt or model change. **Prompt changes are deploys.**
- **The "operate and maintain" trap**: building takes weeks; operating takes years — that is where most of the real work lives. A jump in refusals or error rate is a signal to investigate. A problem found while operating becomes a requirement in the next planning round.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Building takes weeks, operating and maintaining takes years" />
  <figcaption>Figure 6: Building takes weeks; operating and maintaining takes years — most of a Claude system's life is after launch.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.9 Refactoring Patterns

- **Refactoring**: changing code to make it cleaner, faster or more maintainable **without changing its behaviour or output**. Same result, better code.
- **Small-scale (low-risk)**: rename a variable/function for clarity; extract a repeated block into a helper; simplify a conditional; remove dead code; reorder methods for readability. A few unit tests confirm nothing broke. Can be done frequently.
- **Large-scale (higher-risk)**: restructure many files at once; change the module/package architecture; migrate frameworks; replace a legacy subsystem; rename core entities across the codebase. Needs a comprehensive test suite, integration testing, staged rollout, and monitoring.
- **When to refactor**: code is hard to read/maintain (technical debt); a feature keeps landing in a tangle; a new hire struggles with unclear structure; duplicated logic could be unified; poor structure hides performance issues.
- **Refactoring safely**: have a good test suite **before** you start (the tests prove you didn't break anything); refactor small chunks at a time with small commits; run tests after every change; never refactor and add a feature in the same commit; use feature branches so you can roll back. For legacy code with no test coverage, write **characterization tests** first — feed the existing code varied inputs and capture its outputs, building a regression net that will alert you if you break the original behaviour during refactoring.
- **Named refactoring patterns**: IDEs automate the common, mechanical refactorings — **extract method** (pull repeated logic into a helper function), **inline** (replace a one-use function call with its body), **rename** (update all references to a symbol), and **move** (relocate a method to a different class). These are low-risk, high-frequency; use them frequently.
- **When not to refactor**: tight deadline, or the code is about to be deleted. Refactor on the critical path, not in the corners.
- **Claude Code and refactoring**: Claude Code is routinely used to modernise messy codebases — extracting functions, renaming entities, reorganising files — automating small-scale refactoring at scale.
- **Exam focus**: small-scale refactoring is low-risk and frequent; large-scale needs planning, tests, and staged rollout. Refactoring safely (tests first, small commits, behaviour unchanged) is a discipline the exam tests.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_9.jpeg" alt="Refactoring changes code without changing behaviour" />
  <figcaption>Figure 9: Refactoring changes code without changing behaviour — small changes are low-risk; large restructures need more testing and review.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
