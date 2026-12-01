## Basic Understanding of LLMs

- 1.1 Tokens
- 1.2 Context Windows
- 1.3 Sampling
- 1.4 Non-determinism
- 1.5 Next-token Generation
- 1.6 Model Options (fast mode, extended thinking, adaptive thinking, effort levels)
- 1.7 Fundamental Prompting Techniques (zero-shot, single-shot, multi-shot)

### 1.1 Tokens, Context Windows, and Sampling

- Models process tokens, not characters or words.
- A rough English heuristic is ~4 characters per token, or ~0.75 words.
- Code, JSON, non-Latin scripts and unusual identifiers tokenise far less efficiently — a JSON payload can cost two to three times what its character count suggests.
- You are billed per token in and per token out at different rates.
- Output typically costs several times more than input.
- Verbose output formats are a direct cost multiplier.
- Models write one token at a time.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Illustration of tokenization and context windows" />
  <figcaption>Figure 1: Context windows.</figcaption>
</figure>

- The context window is measured in tokens.
- The window holds the entire request — system prompt, all message history, tool definitions, tool results, documents — plus the generated output. It is a budget, not a container you should fill.
  - Filling the window degrades quality. Attention is finite; relevant instructions compete with irrelevant filler. More context is not more capability.
  - Position matters. Material at the very start and very end of a long context is attended to more reliably than material buried in the middle.
  - Overflow is a hard error, not graceful truncation. Enforce your own budget.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Illustration of sampling variability in model outputs" />
  <figcaption>Figure 2: Sampling variability.</figcaption>
</figure>

- Sampling makes the same prompt vary in output, even with the same model and parameters.

### 1.3 Sampling (continued)

- **Temperature**: Controls randomness when selecting the next token. 0 is near-deterministic; higher values allow more varied choices. Use near 0 for extraction, classification, and structured output (where consistency matters); higher values for creative drafting (where variety is desirable).
- **Top_p**: Nucleus sampling — restricts the model's choice to the smallest set of tokens whose cumulative probability exceeds the threshold. Tune this or temperature, not both; they serve overlapping purposes.
- **Stop_sequences**: Strings that halt generation immediately when produced. Useful for delimiting structured output or ensuring the model stops at a specific boundary.
- **Max_tokens**: A hard cap on output length — required in every request. Set it to what the task actually needs; it also bounds your worst-case cost and latency.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.png" alt="Sampling and determinism parameters table" />
  <figcaption>Figure 3: Sampling parameters and determinism.</figcaption>
</figure>

### 1.4 Non-determinism

- The same prompt, sent multiple times to the same model with the same parameters, can produce different outputs.
- This is normal, not a bug — it is a direct consequence of sampling. The model picks from a ranked list of token candidates; even with low temperature, the choice includes an element of randomness.
- **Temperature 0** is not a guarantee of identical output. Floating-point arithmetic non-determinism and infrastructure variation (different servers, GPU scheduling) mean repeated calls can still differ. Never design a system that requires byte-identical responses; instead, design one that validates the response's content or structure.
- Lower temperature reduces variance but does not eliminate it.
- This variability is why testing a Claude application differs fundamentally from testing deterministic code. A single test pass proves nothing; you must test on distributions.

### 1.5 Next-token Generation

- LLMs generate output one token at a time, not all at once. They predict the most likely next token given all previous context, then feed that prediction back in and repeat.
- Each step: given "The sky is blue," the model predicts the next token (e.g., "and"), producing "The sky is blue and." That new string becomes input for the next prediction.
- The full output emerges token by token, without a pre-written plan. There is no internal "roadmap" — only a loop of prediction → feedback → prediction.
- This is why you can interrupt generation mid-sentence (streaming makes this visible) and why output length and model size both drive latency — generating 2,000 tokens requires 2,000 sequential steps.
- Sampling applies at every step, not once at the start. Each token selection uses the sampling parameters, so variance compounds over longer outputs.

### 1.6 Model Options (fast mode, extended thinking, adaptive thinking, effort levels)

- **Fast mode**: The default. The model generates a response directly without extra internal reasoning. Best for most everyday tasks — summaries, rewrites, simple questions, extraction. No extra reasoning step means lower latency and lower cost.
- **Extended thinking**: Available on Opus and Sonnet (not Haiku). The model reasons step by step in a scratchpad before producing its answer. Dramatically improves quality on hard problems — tricky math, multi-step logic, careful planning — but uses more tokens and takes longer. A deliberate, explicit choice for genuinely hard tasks, not an always-on mode.
- **Adaptive thinking** replaces older manual thinking-token budgets. The model decides on its own when a question needs deep thought and when a quick answer will do. You don't set a fixed thinking budget; instead, you steer the depth with an effort level parameter.
- **Effort levels**: Low, medium, high, xhigh, max. Lower = quicker and cheaper (less reasoning); higher = more thorough reasoning and better quality on hard tasks. The model allocates its reasoning effort based on your hint and the task difficulty.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Overview of thinking modes and prompting basics" />
  <figcaption>Figure 4: Thinking modes and prompting basics overview.</figcaption>
</figure>

### 1.7 Fundamental Prompting Techniques (zero-shot, single-shot, multi-shot)

- **Zero-shot**: No examples. The prompt states the task and constraints, and the model relies entirely on its pre-training. Example: "Classify this review as positive or negative." Simple and often sufficient; always try this first before adding examples.
- **Single-shot**: Provide one example of the desired input and output pattern. "Example: 'Great!' → positive. Now classify: 'Terrible.' → ?"
- **Multi-shot**: Provide several examples (typically 3–5) to establish the pattern more clearly, especially for edge cases. Include at least one negative example and one edge case so the boundary is clear, not just the target.
- The skill: Using the fewest examples that achieve the job. More examples cost more tokens. Three well-chosen diverse examples often beat ten similar ones.
- Ordering matters: Zero-shot is fastest and cheapest. Add examples incrementally if zero-shot alone is not reliable. Adding examples without measuring the return is waste.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Zero-shot prompting example" />
  <figcaption>Figure 5: Zero-shot prompting.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Single-shot and multi-shot prompting examples" />
  <figcaption>Figure 6: Single-shot and multi-shot prompting.</figcaption>
</figure>
