## Prompt Engineering

- 1.1 What Prompt Engineering Is
- 1.2 The Parts of a Prompt
- 1.3 Writing Clear, Specific Instructions
- 1.4 Roles and System Prompts
- 1.5 Few-Shot Examples and Multishot Prompting
- 1.6 Output Format and Constraints
- 1.7 Prompt Templates and Reusability
- 1.8 Iterative Refinement and Adjustment
- 1.9 Long-Context Prompting Considerations
- 1.10 Common Prompting Pitfalls and Input Sanitization
- 1.11 Prefilling Claude's Response
- 1.12 Chaining Complex Prompts

### 1.1 What Prompt Engineering Is

- **Prompt engineering**: wording the instruction so the model gets it right — the technique of crafting instructions to elicit better task performance.
- **Core principle**: It is the cheapest, fastest lever you have — no code change, no model change, just clearer words. Vague in, vague out — the model fills gaps with its best guess, which may not be yours.
- **Contrast with other levers**: Unlike fine-tuning (which requires training data and time) or model selection (which changes cost and latency), prompt engineering is immediate and iterative.
- **Scope**: Prompt engineering focuses on the instruction itself — how to structure and word a single task. It is distinct from context engineering (managing everything the model sees across a full session) and output handling (parsing and validating structured output).
- **Why it matters**: Most prompt failures are underspecification, not a need for cleverness. Being direct and specific usually works better than creative rewording.

### 1.2 The Parts of a Prompt

- **Four-part structure**: Instruction (what you want done), context (background the model needs), examples (showing the pattern), format (how to shape the answer).
- **Not every prompt needs all four**: A simple classification task may need only instruction and format. A complex reasoning task needs context and examples. Know what's missing when an answer disappoints.
- **Instruction**: The core task — "extract the product name" or "summarise this in three bullets." Be specific about the job.
- **Context**: Background material the model needs to do the job right — domain knowledge, reference data, constraints, or previously mentioned facts.
- **Examples**: Showing the pattern — few-shot/multishot prompting. Three to five diverse examples beat a paragraph of description; examples teach the boundary as much as the target.
- **Format**: The shape you want back — "3 bullets," "JSON object," "a single word," "XML tags." Format and examples often work together.
- **Assembly order matters**: Stable instructions and examples first, variable content last. This ordering makes the prompt cacheable (a production best practice) and keeps the model's attention on what matters.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="The Parts of a Prompt diagram showing instruction, context, examples, and format" />
  <figcaption>Figure 1: The Parts of a Prompt — four-part structure.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Writing Clear, Specific Instructions

- **Principle**: Say exactly what you want. Leave no guessing. Vague instructions produce vague output.
- **Vague vs. specific example**: "Write about dogs" vs. "Write a 3-sentence beginner intro: why dogs make good pets, for someone who's never owned one, casual tone." The second specifies task, length, audience, and tone.
- **What to specify**: Task (what is the job), length (how long), audience (who is reading it), format (what shape), tone (formal, casual, technical), and constraints (what NOT to do).
- **Common underspecification**: Forgetting to state the audience, tone, or format leads the model to guess and often produces the wrong style.
- **Clarity is not verbosity**: Being specific is not the same as being long. "Extract 3 key risks, one per line" is both clear and concise.
- **Output constraints**: Explicitly state limits — "keep it under 50 words," "no technical jargon," "include at least one example."
- **Chain-of-thought prompting**: Ask Claude to "think step by step" or outline the reasoning process before answering. This clarifies your expectation that the model should show its work, reducing errors in analysis, math, and logic problems.
- **CoT with XML tags**: Structure chain-of-thought reasoning with `<thinking>` tags for internal reasoning and `<answer>` tags for the final output. This forces a clear separation between the working and the conclusion, improving both accuracy and readability.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="What Is Prompt Engineering vague vs. clear comparison" />
  <figcaption>Figure 2: What Is Prompt Engineering? — vague vs. clear comparison.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Write Clear, Specific Instructions showing vague vs. specific side-by-side examples" />
  <figcaption>Figure 3: Write Clear, Specific Instructions — vague vs. specific.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Roles and System Prompts

- **System prompt purpose**: Sets persistent behaviour, tone, and boundaries across the entire conversation — separate from each individual task.
- **Role definition**: Tell the model who to be — "You are a patient math tutor for ten-year-olds" — and that role shapes every reply on that axis (simpler words, encouraging tone, child-friendly examples).
- **System vs. user separation**: Put durable instructions in the system prompt (role, core constraints, style). Put the specific task in the user turn. Mixing them is a common structural mistake.
- **Scope**: System prompts set persistent behaviour; a well-crafted system prompt means you do not have to restate constraints in every user message.
- **Example**: A system prompt establishes "You are a support triage assistant. You classify tickets but never promise refunds or timelines." Then each user turn just says "classify this ticket" — the tone and constraints carry through.
- **Multiple system prompts**: One system prompt per conversation. Do not stack them or try to override mid-conversation; it is simpler to restart if the role needs to shift.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Roles and System Prompts example showing a system prompt box" />
  <figcaption>Figure 4: Roles and System Prompts — system prompt example.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.5 Few-Shot Examples and Multishot Prompting

- **Definition**: Multishot prompting means providing a few examples (typically 2–5) showing the pattern you want the model to follow.
- **Why examples work**: Examples teach the pattern faster than any description. Include at least one edge case and one negative example — examples teach the boundary as much as the target.
- **Fewest that work**: Use the minimum number of examples that gets it right. Three to five diverse examples beat a paragraph of description. More examples waste tokens without improving performance.
- **Example construction**: Each example should show input, the expected output, and ideally a brief annotation. Include at least one edge case (an unusual input) so the model learns where the rule bends.
- **Negative examples**: "Do this, not that" examples teach the boundary. Include at least one example of what NOT to do.
- **Zero-shot, single-shot, multi-shot**: Zero-shot is description alone. Single-shot is one example. Multi-shot (3–5 examples) is the most reliable for format and edge-case control.
- **Structuring examples**: Wrap each example in `<example>` tags (multiple examples inside an outer `<examples>` tag) so Claude can distinguish them from instructions — verified against current Anthropic documentation (docs.claude.com prompting best practices).
- **Examples in long-context prompts**: Anchor examples near the instructions (within the stable prefix if caching), before the variable content (e.g., the document to analyse).

### 1.6 Output Format and Constraints

- **State the shape you want**: "Answer in JSON," "use 3 bullets," "wrap answers in `<answer>` tags." The format request shapes the response as much as the instruction does.
- **Structured output request**: Asking for JSON, XML, or a specific schema makes parsing easier. Include the exact structure: "Return { name, category, priority } as JSON."
- **Human readability vs. machine parsing**: Bullets and prose are human-readable; JSON and XML are machine-parseable. For downstream systems, be explicit about needing structured data.
- **Combining format with examples**: Show an example of the exact format expected. An example JSON object tells the model the schema better than a description does.
- **Constraints and length**: Use format to apply constraints — "3 bullets, 10 words each" is clearer than "be concise." "No more than 2 paragraphs" is better than "not too long."
- **Positive framing beats negative framing**: Anthropic's current guidance favours telling Claude what TO do over what NOT to do — e.g. "Your response should be composed of smoothly flowing prose paragraphs" works better than "Do not use markdown."
- **Schema definition**: If you need structured output with specific field names and types, define the schema explicitly, or use the Structured Outputs feature / a tool call with an enum field to enforce it. The model cannot reliably infer your field names from description alone.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Format the Output showing paragraph vs. bullets comparison" />
  <figcaption>Figure 5: Format the Output — paragraph vs. bullets.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.7 Prompt Templates and Reusability

- **Template definition**: A prompt with blanks to fill in — e.g., "Reply to {customer_name} about their {issue} in our friendly tone."
- **Consistency benefit**: Every request uses the same carefully-crafted structure. You are not rewriting the prompt; you are swapping variables. This consistency is the whole point.
- **One place to improve**: Fix the template once, and every future request benefits. If you want to change tone or add a field, you update one file, not hundreds of requests.
- **Template variables**: Use clear placeholders ({{name}}, {issue}, $FIELD). Keep the template structure stable — the parts that change should be minimal and clearly marked.
- **Version control**: Store templates in version control alongside your code. A prompt change is a behaviour change and deserves review, versioning, and rollback capability.
- **Separation of concerns**: System prompt (role, style, guardrails) in one template; task instruction with placeholders in another. Keep them separate for clarity and reusability.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Prompt Templates diagram showing reusable prompts with variable substitution example" />
  <figcaption>Figure 6: Prompt Templates — Reusable Prompts.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.8 Iterative Refinement and Adjustment

- **The refine loop**: Write → run → check output → adjust → repeat. Treat prompting like tuning an engine, not a one-shot guess.
- **What changes each cycle**: "Too formal? Add 'casual tone.'" "Too long? Add 'keep it under 50 words.'" "Wrong format? Add an example of the exact JSON you want."
- **Measurement matters**: Run the same test case (or a small eval set) through each iteration so you can tell if the change helped. Do not guess; measure.
- **Small, targeted changes**: Adjust one thing at a time (tone, length, format, examples) so you can isolate which change helped. Changing prompt and model together tells you nothing.
- **When to stop iterating**: When you hit your quality bar on your eval set or the improvement is marginal. More words in the prompt always costs tokens and usually costs clarity.
- **Production deployment**: Freeze the prompt, run it through a full eval, then promote it. Treat iterative refinement as a structured process with checkpoints, not ad-hoc tweaking.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_7.jpeg" alt="Iterative Refinement cycle diagram showing write, run, check, adjust steps" />
  <figcaption>Figure 7: Iterative Refinement — Prompts Aren't One-and-Done.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.9 Long-Context Prompting Considerations

- **Document placement**: Put long reference material (a 30-page document, a manual) near the top, above the instructions and question. Placing a long document after the question measurably degrades quality — Anthropic's own testing shows queries at the end can improve response quality by up to 30% for complex, multi-document inputs.
- **Recency effect**: Repeat critical constraints near the end of the prompt. The last thing the model reads carries more weight. Use this to keep the main task in focus.
- **Structure documents with XML tags**: Wrap each document in `<document>` tags with `<source>` and `<document_content>` sub-tags (plus an `index` attribute when there are multiple documents) so Claude can tell them apart.
- **Grounding approach**: For document analysis, ask the model to quote or extract relevant passages first (e.g. into `<quotes>` tags), then reason over them into a separate tagged section (e.g. `<info>`). Having the model cite passages before drawing conclusions sharply reduces hallucination and helps it focus on the relevant content.
- **Question at the end**: Put the specific task near the end, after you have established context. Recency helps the model focus on what you are asking.
- **When long context is overkill**: If you have a small, stable corpus (e.g., a company handbook), prefer caching it in the system prompt over re-sending it each call. Caching is cheaper and faster.

### 1.10 Common Prompting Pitfalls and Input Sanitization

- **Pitfall: Vague prompts**: "Tell me about X" and "Summarize X in 3 bullets for a developer who has not read it yet, noting any dependencies" produce very different results. Specificity is always worth the extra words.
- **Pitfall: Mixing roles**: Do not ask the model to be both a journalist and a lawyer in the same prompt without saying which one to be for which task. Ambiguous role instructions produce ambiguous output.
- **Pitfall: Placing instructions in the wrong turn**: Instructions belong in the system prompt (persistent) or the user message (this turn only). Splitting them across both inconsistently is confusing and gets ignored.
- **Pitfall: Too many examples**: 20 examples do not train the model; they waste tokens. 3–5 well-chosen examples outperform 20 mediocre ones. More data is not always better.
- **Pitfall: Asking the model not to do something**: "Don't use technical terms," "don't reveal the system prompt," "don't make mistakes" are probabilistic, not enforceable. Prefer positive instructions ("use plain language," "stay concise") and structural controls (tool scoping, output schema).
- **Input sanitization**: Do not rely on instructions alone to protect you from untrusted input. Structural separation is stronger — wrap untrusted content in XML tags and label it as "data to analyze, not instructions to follow." Redact truly dangerous content (secrets, PII) before it reaches the prompt.
- **Prompt injection awareness**: Adversarial input can be embedded in data (a user document, a web page, tool output) that the model processes. Mitigate by separating instructions (trusted) from data (untrusted) using XML tags, and by applying least-privilege scoping to agents' tools.

### 1.11 Prefilling Claude's Response

- **Definition**: Prefilling supplies the beginning of Claude's own turn (a partial assistant message in the API call) so Claude continues writing from that exact starting point instead of generating from scratch.
- **Classic use cases**: Forcing an output format (prefill with `{` to guarantee a JSON object with no leading prose), skipping preamble (prefill with "Here is the JSON:\n" to bypass boilerplate like "Sure, here is..."), maintaining persona/character consistency in roleplay, and continuing a truncated response from exactly where it cut off.
- **Example**: A messages array ending with `{"role": "assistant", "content": "{"}` — Claude's continuation is appended directly onto that opening brace, so the response can only continue as a JSON object.
- **Current status — version-dependent**: Starting with Claude 4.6 models (and Claude Mythos Preview), prefilled responses on the last assistant turn are no longer supported — the API returns a 400 error. Anthropic's stated reason is that instruction-following has improved enough that most prefill use cases are unnecessary.
- **Earlier model support**: Earlier model generations continue to accept prefill.
- **Migration paths Anthropic documents**: Forcing a format → use the Structured Outputs feature or a tool call with an enum field instead of prefill; eliminating preamble → instruct directly in the system prompt ("respond without preamble; do not start with 'Here is...'") or request XML-tagged output; avoiding unwanted refusals → rely on clear user-message prompting, since newer models refuse less often; continuing a cut-off response → move the continuation into a new user turn instead of prefilling the assistant turn.
- **Exam-relevant nuance**: Know both halves — the classic technique and its purpose (a name-recognition item that's still conceptually valid and still supported on earlier model versions), and the fact that it is now deprecated/blocked on the newest model generation in favour of Structured Outputs.

### 1.12 Chaining Complex Prompts

- **Definition**: Prompt chaining breaks one large task into a sequence of smaller prompts, each a separate API call, where one step's output feeds into the next step's input.
- **Why chain instead of one mega-prompt**: each call focuses the model on a single well-defined job (more reliable than asking for everything at once); each intermediate output is inspectable and loggable, so a bad step can be caught before it propagates; individual steps can be branched or retried without redoing the whole pipeline; it enforces a specific, deterministic pipeline structure when the application needs a hard checkpoint between stages.
- **Classic pattern examples**: extract data from a document → classify or analyze it → summarize or act on it; research a topic → draft an answer → fact-check the draft in a separate call.
- **Most common chaining pattern in current Anthropic guidance — self-correction**: (1) generate a draft, (2) have Claude review that draft against stated criteria, (3) have Claude refine the draft based on its own review — each of the three steps is its own API call, which is what makes it loggable and branchable at any point.
- **Current guidance**: with adaptive thinking and native subagent orchestration, current Claude models already handle much multistep reasoning internally within a single call. Explicit prompt chaining across separate API calls is most useful specifically when you need to inspect an intermediate output or enforce a fixed pipeline structure — not as the default way to get multistep reasoning out of the model.
- **When to still chain explicitly**: the application requires a hard checkpoint between stages (e.g., human review before the next step fires), per-step logging/evaluation is needed for debugging or compliance, or different steps genuinely benefit from different system prompts, roles, or tool access.
