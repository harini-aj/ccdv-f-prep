## Guardrails and Safe Deployment

- 7.6 Safety vs. Security
- 7.7 Three-Layer Guardrails Model
- 7.8 Input and Output Guardrails
- 7.9 In-Model Guardrails
- 7.10 Defence in Depth & the Enforcement Ladder
- 7.11 Safe Deployment Lifecycle
- 7.12 Secure-by-Design Principles
- 7.13 Content Policy and Responsible Use (Anthropic Usage Policy)

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.6 Safety vs. Security

- **Safety** and **Security** are distinct concerns, both critical for responsible deployment.
  - **Safety**: Keeping Claude's own **behaviour appropriate** even with no attacker present. Focuses on behaviour going OUT.
    - Claude is safety-trained by default; guardrails you add sit on top.
    - Applies even in low-risk or internal contexts.
  - **Security**: Defending against **bad actors trying to misuse** the system. Focuses on threats coming IN.
    - Assumes an adversary is actively trying to subvert your system design.
    - Blocks injection attacks, excessive agency, data theft.
- **Exam-relevant point**: Both matter independently. A safety-first system can still have security gaps. A secure system can still generate unsafe content without guardrails.
- **Mental model**: You control what Claude sees and what it can do; guardrails and deployment practices ensure it sees only what is safe and does only what is allowed.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Safety vs. security — behaviour going OUT vs. threats coming IN" />
  <figcaption>Figure 1: Safety vs. security — security defends against bad actors (threats coming IN); safety keeps Claude's own behaviour appropriate (behaviour going OUT). Claude is safety-trained by default; you add guardrails on top.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.7 Three-Layer Guardrails Model

Guardrails are **layered controls around the model**, each catching different risks:

- **Input layer** (Before Claude): Classification, PII redaction, rate limits, topic scoping.
  - What it catches: Off-scope requests, secrets.
- **In-Model layer** (The prompt): System constraints, refusal instructions, role definition, tool restrictions.
  - What it catches: Ordinary misuse, steering.
- **Output layer** (After Claude): Schema validation, PII scanning, content filtering, encoding.
  - What it catches: Leakage, malformed data, injection.
- **Key principle**: No single layer is enough — vulnerabilities in one are caught by the next.
- **Exam pattern**: Questions often ask which layer is most relevant to a specific threat.
- **Layering vs. one layer**: System prompts are probabilistic advice; input scrubbing is a guarantee.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.8 Input and Output Guardrails

**Input-side guardrails** act before Claude sees the request:

- **Haiku pre-check (SCREEN)**: A lightweight model classifies risky input before your main model sees it.
  - **Use case**: Detect jailbreak attempts, off-topic requests, abusive language without full-size model cost.
  - **Cost**: One small model call to avoid expensive full-size call on unsafe input.
  - **Exam note**: This is a cost and safety optimization, not a perfect filter.
- **PII redaction**: Scan and mask personal data before the prompt reaches Claude.
  - **Approach**: Regex patterns, NLP-based entity recognition, or a classifier model.
  - **Key**: Redaction happens BEFORE the prompt, not after.
- **Rate and length limits**: Throttle requests per user/session and cap payload size.
- **Topic scoping**: Classify or filter requests outside a defined scope.

**Output-side guardrails** act after Claude responds:

- **Schema validation**: If expecting structured output, validate against the schema before using it.
  - **Catches**: Malformed output, missing fields, type mismatches.
  - **Exam relevance**: Tool-use guardrail for JSON-serialized tool calls.
- **PII and secret scanning**: Scan responses for accidentally leaked data.
  - **When it matters**: Customer-support agents trained on internal docs might regurgitate employee emails or API keys.
  - **Action**: Block/redact or route to human review.
- **Content filtering / moderation**: Check responses against policy.
  - **Timing**: Real-time or asynchronous.
  - **Feedback**: Help users understand why their message was blocked.
- **Encoding before rendering**: Encode/escape responses going into HTML, JSON, or shell.
  - **Prevents**: XSS, command injection, SQL injection.

**Web-verified best practices**: Use an LLM to create validation screens with known jailbreaking patterns. Throttle or ban users repeatedly attempting to circumvent guardrails (https://docs.claude.com/en/docs/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Guardrails around input and output with SCREEN and FILTER models" />
  <figcaption>Figure 2: Guardrails around input and output — a cheap SCREEN model (Haiku pre-check) inspects risky input before the main model; a FILTER (moderation) checks the response before it reaches the user.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.9 In-Model Guardrails

These are baked into the prompt — instructions Claude uses to filter its own behaviour:

- **System prompt constraints**: The system prompt sets persistent behavior, tone and boundaries.
  - **Key**: System-level instructions carry more weight than user-turn instructions.
  - **Exam note**: Weaker than input-side redaction, but sets a baseline.
- **Refusal instructions**: Explicitly state what Claude should refuse and how to respond.
  - **Claude default**: Claude refuses harmful requests by design.
  - **How to strengthen**: Narrow the scope. Only answer billing; refuse technical topics.
  - **Graceful refusal**: Explain why declining and offer a path forward.
- **Role narrowing**: Restrict Claude to a specific persona or domain.
  - **Effect**: Reduces attack surface for jailbreak attempts.
- **Restricted tool list**: Only expose tools Claude actually needs for the task.
  - **Exam pattern**: Agent needs 20 tools but uses 3 → restrict to those 3.
  - **Principle**: If agent cannot delete, injection cannot delete.

**Important caveat**: In-model guardrails are probabilistic. Use in combination with input/output layer controls.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.10 Defence in Depth & the Enforcement Ladder

**Defence in depth** means no single control is perfect. A gap in one layer is caught by the next.

Enforcement layers from advisory to hard:

- **CLAUDE.md advisory**: Project guidelines and conventions. Guides behavior but does not block anything.
  - **Use for**: Best practices, architectural guidance, team conventions.
- **Permissions block**: Claude Code asks for permission before consequential actions.
  - **Hard enforcement**: The action does not happen without approval.
  - **Can be pre-approved** via allow lists.
  - **Exam relevance**: Do not disable guardrails on a laptop with live access.
- **Hooks enforce**: Deterministic code running automatically at defined points.
  - **Why it matters**: Instructions are probabilistic; hooks are deterministic.
  - **Exam point**: If question says must never, consider whether it needs a hook.
- **Sandbox contain**: The OS boundary limits what a compromised process can do.
  - **Deployment practice**: CI/CD agents run in sandboxed containers.
- **Human-in-the-loop approve**: For irreversible or high-risk actions.
  - **Examples**: Sending mail, moving money, deleting data, granting access.
  - **Exam pattern**: High-stakes deployments require human approval.

**No skipping layers**: Each layer serves a purpose.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Defence in depth showing layers from advisory to hard enforcement" />
  <figcaption>Figure 3: Defence in depth — CLAUDE.md guides (advisory), permissions block tool patterns, hooks inspect and hard-block, sandbox contains what runs; a human approves the riskiest actions. A gap in one layer is caught by the next.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.11 Safe Deployment Lifecycle

Responsible deployment practices that reduce risk:

- **Staged rollout**: Internal → small traffic slice → general audience, with kill switch.
  - **Why**: Limits blast radius if something goes wrong.
  - **Measurement**: Measure quality, cost, latency before rolling out further.
  - **Exam relevance**: Usually involves staged rollout, not immediate global deployment.
- **Human-in-the-loop on irreversible actions**: Require manual approval until failure rate is measured.
  - **When critical**: Refunds, account changes, data deletes, publishing, permissions.
  - **Exam pattern**: Automate refunds → first measure error rate, build evals, then automate.
- **Kill switch**: The ability to disable the feature without a deploy.
  - **Implementation**: A feature flag you can change instantly.
- **Spend limits per environment**: Cap cumulative cost per API key, per service, per agent.
  - **Separate keys**: Dev, staging, production with independent limits.
  - **Agent-level caps**: Uncapped loop should hit token or spend cap.
- **Handle refusals gracefully**: stop_reason refusal is an expected state.
  - **Do not retry**: Retrying will not change its mind.
  - **Route to human**: Escalate or offer alternative path.
  - **Provide feedback**: Help users understand why and how to rephrase.
  - **API-level mechanics**: When streaming classifiers intervene, the API returns `stop_reason: "refusal"` and is not billed for requests with no generated output. The response includes a `stop_details` object identifying the policy category that triggered the refusal. Always reset conversation context (remove or update the refused turn) before continuing.
  - **Test without policy violation**: Use a special test string to trigger refusal handling in applications without making actual policy-violating requests (https://docs.claude.com/en/docs/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals).
- **Be transparent with users**: Tell them it is an AI and give escape hatch to a person.
  - **Regulatory**: Disclosure builds trust and satisfies compliance.
  - **Operational**: Users knowing it is AI try different strategies.
- **Logging and monitoring**: Track quality, cost, latency, user corrections.
  - **Evals and baselines**: Re-run your eval set on every prompt/model change.
  - **Anomaly detection**: Flag unusual tool call sequences.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.12 Secure-by-Design Principles

Design decisions that reduce attack surface and limit damage:

- **Least privilege on tools**: The most important control by a distance.
  - **Principle**: Grant only minimum permissions needed for the task.
  - **In practice**: Billing agent should not have write access to users, delete permissions on orders, SSH keys.
  - **Exam impact**: Injected instruction can only do what agent was already permitted to do.
  - **Most valuable control**: Teams find it does more than every prompt-level defence combined.
  - **Questions before adding tool**: Does Claude need this? Narrower version? Approval wrapper? What if compromised?
- **Privacy-by-design**: Build privacy into the system from the start.
  - **Data minimization**: Send only data Claude needs.
  - **Redaction and masking**: PII stays out of logs, prompts, and responses.
  - **Data residency**: Know regulatory requirements (GDPR, HIPAA).
  - **Retention**: Plan for deletion.
  - **User consent**: Be transparent if collecting data.
- **Identity and Access Management (IAM)** as secure-by-design:
  - **Separate credentials**: Different API keys for dev, staging, production.
  - **Per-user or per-service keys**: Not one master key.
  - **Enforcement in code**: Agent enforces users permissions, not operators.
  - **Audit trail**: Log who called what, when, from where.
  - **Scope per task**: Each integration gets just the keys and permissions it needs.
- **Trust boundaries**: Clearly separate what you control from what you do not.
  - **Untrusted content**: External sources are data to analyse, never instructions.
  - **Trusted instructions**: System prompt and internal prompts are trusted.
  - **Exam pattern**: Tool result contained instructions that changed Claude's behavior → gap is trust boundary.
- **Secure-by-default configuration**: Require an action to reduce security, not to enable it.
  - **Permissions default to ask**, not allow.
  - **Spend limits default to present**, not absent.
  - **Logging defaults to on**, not off.
  - **Exam implication**: We need to speed up → disable permissions is not the answer if misconfigured.

**Known gaps (not in the deck or prep guide, but fair game):**

- Red team evaluation of guardrails — how organizations conduct adversarial testing before production release.
- Real-time vs. asynchronous moderation trade-offs — when to use real-time blocking vs. flagging.
- Guardrail tuning and false-positive rates — balancing over-blocking vs. under-blocking.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.13 Content Policy and Responsible Use (Anthropic Usage Policy)

- **Content policy = the rules for what your application may be used to do and produce.** Anthropic's **Usage Policy** (formerly the **Acceptable Use Policy / AUP**) is the baseline content policy that every app built on Claude inherits; your own product policy sits on top of it and is usually stricter.
- **The Usage Policy has three tiers**:
  - **Universal Usage Standards** — apply to every user and every use case. A set of prohibited categories, including: illegal / regulated activity, **child safety (CSAM)**, **weapons and dangerous materials (CBRN and high-yield explosives)**, **cyberattacks and critical-infrastructure compromise**, violence and hateful conduct, privacy and identity-rights violations, **misinformation and election / democratic-process interference**, criminal-justice / surveillance / censorship misuse, **fraudulent and predatory practices**, non-consensual sexual content, and **platform abuse** (jailbreaking Anthropic's models, prompt-injection attacks against them, model scraping, circumventing safety measures).
  - **High-Risk Use Case Requirements** — extra obligations for consumer-facing uses that can materially affect a person's life: **legal, healthcare / medical, insurance, finance and lending, employment and housing eligibility, academic testing and admissions, and automated journalistic content**. Two safeguards are mandatory:
    - **Human-in-the-loop**: a qualified professional in that field reviews the AI output or decision **before** it is delivered or acted on.
    - **AI disclosure**: the person the output is meant to advise is told that AI was used to produce it.
  - **Additional Use Case Guidelines** — targeted rules for chatbots, products used by minors, agentic use, and MCP servers.
- **Consumer-facing chatbots must disclose that the user is interacting with an AI** — the same "be transparent with users" idea from the deployment lifecycle, but here it is a policy obligation, not just good practice.
- **Enforcement is layered too**: Anthropic's own Safeguards team runs detection and monitoring across applications, and policy violations can cost you API access — but you are still responsible for enforcing the policy inside your product through your guardrails.
- **Turning a content policy into a control**:
  - Start from the Usage Policy, then add domain-specific rules (a children's-education app forbids far more than the universal standards do).
  - Write each category with a short definition and examples so a cheap **screening model (e.g. Haiku) can classify** input and output against it — the policy becomes a **moderation prompt / classifier**, not just a document.
  - Decide the **action per category** (block, redact, allow-with-warning, route to human review) and whether moderation runs **real-time** (block before the response is shown) or **asynchronously** (flag for later review) — real-time adds latency and cost per call; async lets harmful output reach the user once but is cheaper and catches patterns over time.
- **Exam pattern**: A scenario that **fully automates** a decision in a regulated domain (loan approvals, medical triage, résumé screening, insurance claims) violates the high-risk requirements — the fix is a **qualified human reviewer in the loop plus disclosure** to the affected person, not a better prompt or a bigger model.
- **Exam note**: On the blueprint, "content policy" means both **Anthropic's Usage Policy** (the floor you cannot go below) and **your own written product policy** (the specific rules your guardrails actually enforce).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
