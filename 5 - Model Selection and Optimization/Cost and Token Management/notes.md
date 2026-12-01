## Cost and Token Management

- 5.1 Token Pricing Mechanics
- 5.2 Usage Tracking and Monitoring
- 5.3 Cost Modeling Before Scaling
- 5.4 Prompt Caching for Cost Optimization
- 5.5 Cost Optimization Strategy and Priorities

### 5.1 Token Pricing Mechanics

- You pay per token consumed — both **input tokens** (what you send) and **output tokens** (what Claude generates).
- Output tokens typically cost several times more than input tokens for the same model.
- Your bill = (input tokens × input rate) + (output tokens × output rate), plus the model tier selected.
- A rough English heuristic is ~4 characters per token, or ~0.75 words.
- Code, JSON, non-Latin scripts and unusual identifiers tokenize far less efficiently — 2-3 times worse.
- **Output token cost burden**: Output tokens are the single largest cost driver in most applications because they are typically 3–5x more expensive than input tokens. A 20,000-token prompt producing 100 tokens is usually much cheaper than a 500-token prompt producing 2,000 tokens.
- The **context window** is measured in tokens and holds the entire request — system prompt, all message history, tool definitions, tool results, documents — plus the generated output. It is a budget, not a container you should fill.
- **Hidden cost sources**: Re-sent conversation history is re-billed on every turn. Tool definitions sit in context on every API call. Retries double-bill.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Where the Cost Comes From: input vs. output token billing" />
  <figcaption>Figure 1: Where the Cost Comes From.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 5.2 Usage Tracking and Monitoring

- Every API response includes a **usage object** with input_tokens and output_tokens — this is your only ground truth.
- **Structured logging is essential**: Log request ID, model used, input tokens, output tokens, latency, stop_reason, and computed cost per call.
- **Proactive quota monitoring**: Response headers report remaining quota and reset times for rate limits.
- **Scaling signal**: Track token usage per feature, per user cohort, and per task type to identify which workloads are driving cost.

### 5.3 Cost Modeling Before Scaling

- **Model your cost before you scale**: Use this formula — (tokens per request) × (requests per day) × (model price per token) = monthly cost.
- The inputs you need to estimate: tokens per request, requests per day, model price per token.
- **Outcome of modeling**: Shows whether your design is affordable at scale and whether a cheaper model or shorter prompt would fit your budget.
- **Common mistake**: Underestimating output tokens. Most teams focus on trimming input when output is the real cost driver.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Model Your Cost Before You Build: cost estimation formula" />
  <figcaption>Figure 2: Model Your Cost Before You Build.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 5.4 Prompt Caching for Cost Optimization

- **Caching** stores a stable prefix of your prompt so subsequent requests reusing that exact prefix skip reprocessing it.
- Later reads on a cache hit cost a fraction of fresh input — typically ~0.1x base input price, a 90% discount.
- **Critical requirement**: The cached content must be stable byte-for-byte. Put stable material first, variable material last.
- **Classic cache bug**: Injecting a timestamp, request ID, or user name into the system prompt breaks the prefix on every call. Cache never hits, and you pay the write premium every time.
- **Pricing mechanics**: A cache write costs ~1.25x the base input price (5-minute TTL) or ~2x (optional 1-hour TTL); a cache read/hit costs only ~0.1x base input price.
- **Break-even calculation**: Because writes cost more than a normal input token, you need roughly 2 cache hits (5-minute TTL) to break even versus not caching at all; more hits than that is pure savings.
- **Cache lifespan**: 5 minutes by default, refreshed at no extra cost on every cache hit; an optional 1-hour TTL exists at a higher write cost for less frequently reused content.
- **Cache checkpointing**: For long growing prompts, mark checkpoints so stable earlier sections stay cached as conversation extends.
- **Highest-impact for repeated-context**: Caching is the single highest-leverage cost lever you have for repeated-context workloads.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Prompt Caching — Reuse the Expensive Part: cache flow diagram" />
  <figcaption>Figure 3: Prompt Caching — Reuse the Expensive Part.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 5.5 Cost Optimization Strategy and Priorities

- **The official cost-optimization order** (cut waste before you cut intelligence):
  1. **Cache** — reuse repeated context via prompt caching; the single highest-leverage lever for repeated-context workloads.
  2. **Batch** — group non-urgent work into the Batches API at roughly 50% off standard token price.
  3. **Shorten prompts** — trim what you actually send; usually a smaller win than caching or batching.
  4. **Downgrade model** — drop to a cheaper/smaller model, but ONLY as a last resort, since it degrades quality unpredictably without evidence it still meets the task bar.
- **Additional levers** (complementary techniques, not part of the official 4-step order): routing easy requests to a cheaper model via a lightweight classifier, compacting long conversation history into a model-written summary, constraining output explicitly with tight `max_tokens` and structured formats, and pruning tool definitions down to only what the task needs — all reduce token volume but sit alongside, not inside, the core order.
- **Exam insight**: The exam frequently presents a high-cost scenario and asks which optimization fits. The answer usually ranks high on the official order (cache, then batch) — downgrading the model is rarely the correct first move.
- **Batching and caching stack**: A batch of requests sharing a long cached prefix is the cheapest configuration available.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="The Cost-Optimization Order: 4-step priority diagram" />
  <figcaption>Figure 4: The Cost-Optimization Order.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
