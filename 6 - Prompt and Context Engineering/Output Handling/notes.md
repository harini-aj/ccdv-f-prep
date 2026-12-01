## Output Handling

- 1.1 Structured Output Patterns and Techniques
- 1.2 Response Validation and Repair
- 1.3 Handling Refusals and Errors Gracefully
- 1.4 Defensive Parsing and Skepticism
- 1.5 Consistency Techniques for Reliable Output

### 1.1 Structured Output Patterns and Techniques

- **Structured output** — a defined, machine-parseable shape (JSON, XML, or tool-call schema) — is the foundation for reliable Claude output instead of free-form text.
- Five primary techniques for getting structured output, ranked by reliability:
  - **Tool use with input schema** (highest reliability): Define a tool whose input schema is your target shape and require the model to call it. The schema is enforced by the API, not requested in prose — this converts a formatting hope into a schema contract that prevents preambles, code fences, and field-name mismatches.
  - **JSON schema parameter** (high reliability): Pass your schema natively to the Claude API via the `output_format` parameter with `type: "json_schema"` (requires the `anthropic-beta: structured-outputs-2025-11-13` header). The API enforces the structure — no tool definition needed — and returns valid JSON matching your schema.
  - **Prefill + explicit schema** (high reliability): Show the exact JSON shape in an example, then prefill the assistant turn with the opening brace `{` and use a stop sequence. This forces JSON and skips preamble, but validation is still required.
  - **XML tags around fields** (high, more forgiving): Ask for values inside named tags (e.g., `<name>`, `<amount>`, `<date>`) and parse them. More forgiving of stray prose than bare JSON but still requires parsing.
  - **"Return JSON" in the prompt** (lowest reliability): Just ask in prose. Expect preambles ("Sure, here's the JSON:"), markdown code fences, and occasional malformed output — use only when the contract is not critical.
- When a scenario needs guaranteed structure, **tool use with a defined input schema** is the strongest answer, especially when candidates have only asked for JSON and missed the stronger option.
- **Ordering matters for cacheability**: put stable instructions and examples first, variable content (like the data to parse) last. This stable prefix can be cached, which reduces cost on repeated calls.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Structured outputs comparison: free text versus structured JSON" />
  <figcaption>Figure 1: Structured Outputs — a Predictable Shape: free text your code has to guess vs. structured JSON your code parses.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 Response Validation and Repair

- Never trust the output blindly — validate the response against your schema before acting. The model is non-deterministic — you validate rather than assume.
- A **validation gate** checks whether the response has the right fields, right types, and all required fields present. Only after passing these checks should the app use the output safely.
- The **repair-then-fail pattern**:
  - **First attempt**: Parse and validate the response. If it passes, return it.
  - **One repair attempt**: If validation fails, show the model its own error (e.g., "field 'priority' was missing") and ask it to fix it. A second attempt from the model corrects most failures.
  - **Fail cleanly**: If validation still fails after one repair, do not loop infinitely. Have a defined failure path: queue for human review, fall back to a safe default, or return an honest error — decide this in advance.
- Use **schema enforcement tools** like `jsonschema` (Python) or Pydantic models to catch structural errors programmatically.
- **Failure path discipline** — "graceful degradation" is exam language — means deciding in advance what happens when output validation fails. Silent failure is the worst option; queuing for human review or falling back to a cached default is solid.
- Never render model output as raw HTML and never execute it — this is a security boundary covered in Domain 7.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Response validation gate checking fields, types, and presence before safe use" />
  <figcaption>Figure 2: Validate What Comes Back: response flows through a validation gate (right fields? right types? all present?) before the app uses it safely, catching bad answers.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Handling Refusals and Errors Gracefully

- Two failure modes to plan for:
  - **Refusal**: The model declines the request ("I can't help with that.") when the request violates safety policy or is judged unsafe. The identical request will decline again — retrying is futile.
  - **API error**: Something broke in the request itself (429 rate limit, 500 server error, 529 overloaded). These are transient and retryable, or structural and not — see Domain 2 (Software Engineering Foundations) for the full retry taxonomy.
- The standard response:
  - Catch the refusal or error.
  - Show a helpful message to the user (do not expose raw error text).
  - Retry if it makes sense (only 429, 500, 529) — never retry 400-level errors except 429.
  - Fall back to a safe default (cached response, a simpler task, or an honest "not available right now").
- **Graceful degradation** — how an app behaves when things don't go perfectly — distinguishes "fragile" (crashes, shows errors) from "solid" (degrades, recovers, notifies user). This is production engineering, not just prompt writing.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Decision handling for model refusals and API errors" />
  <figcaption>Figure 3: Handle Refusals and Errors Gracefully: a refusal ('I can't help with that') vs. an API error (429/529) both need a plan — catch it, notify, retry, or fall back.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Defensive Parsing and Skepticism

- **Skepticism toward confident output**: LLMs are fluent, confident, and sometimes wrong. Hallucination — fluent, confident, and completely made up — is the hardest failure mode to catch by inspection. Do not assume the model's confidence is justified.
- **Defensive parsing** — treat model output as untrusted until validated. This is not paranoia; it is engineering.
  - Check types, not just presence: a field marked "int" might come back as a string.
  - Check bounds and enums: if priority is supposed to be `high | medium | low`, reject anything else.
  - Handle partial failures: if one field in a multi-field response is wrong, isolate it and decide whether to repair or fail.
  - Use a strip-fences step: JSON from the model often comes wrapped in markdown code fences (```json ... ```), which must be stripped before parsing.
- **Hallucination mitigation** (from Domain 5): Ground the output in retrieval, examples, and citations. Structured output helps but does not eliminate hallucination — it only makes hallucination machine-parseable.
- **Citations**: When extracting facts from documents or web results, ask Claude to cite the source — unattributed generation from retrieved content is a support burden waiting to happen.

### 1.5 Consistency Techniques for Reliable Output

- **Output naturally varies** because the model is non-deterministic. Temperature 0 reduces variance but does not guarantee byte-identical output on repeated calls — these techniques steady the output toward consistent, repeatable behavior:
  - **Lower temperature**: Controls randomness in token selection; 0 is near-deterministic, higher is more varied. Set lower (0.0–0.1) for extraction, classification, and structured output — this makes the model pick safer, more predictable choices.
  - **Strict schema**: If the output must be JSON, enforce the schema via tool use or prefill + validation. The shape cannot drift if the schema is enforced.
  - **Add examples**: Show 3–5 diverse examples of the exact output you want. Examples teach both the target and the boundaries — examples with edge cases improve robustness.
  - **One clear format**: State the output format explicitly ("respond with only a JSON object"; "use exactly three bullets"). This removes ambiguity.
- None of these makes output perfectly identical, but together they pull it toward reliable, repeatable, unambiguous results.
- **Non-determinism and validation interact**: Because repeated calls can differ, build a system that validates every response, not one that assumes consistency. Validation + repair closes the gap.
