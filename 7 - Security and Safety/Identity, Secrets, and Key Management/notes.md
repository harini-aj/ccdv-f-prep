## Identity, Secrets, and Key Management

- 7.1 Why identity and secrets management matters
- 7.2 Secrets, credentials, and API keys — definitions and where they must never appear
- 7.3 Storing and injecting secrets safely
- 7.4 API key handling across development and production environments
- 7.5 Key rotation and compromise response
- 7.6 Never ship a key to the client — the backend proxy pattern
- 7.7 Authentication and identity validation
- 7.8 Access approval and level verification
- 7.9 Authorized access monitoring and audit logging
- 7.10 Common exam traps and misconceptions

### 7.1 Why identity and secrets management matters

- **Leaked secret** is a top real-world risk: an API key or `.env` file exposed can grant an attacker full quota, spending authority, and access to production models and data.
- Blast radius expands when an agent or application operates with excessive privileges. If the secret carries broad permissions, the incident affects everything that secret can touch.
- Secrets in logs, error messages, traces, or version control become persistent; they are discoverable by anyone with read access to infrastructure, and their lifetime extends far beyond deployment.
- Secrets are for **authentication only**, not for enforcing policy or restricting agent behaviour — never rely on "the model won't reveal it" as a control.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Protecting Data and Privacy slide — data-type chips (names & IDs, card numbers, health info) and the Minimise / Mask / Control access trio, with the callout that a leaked API key or .env file is a top real-world risk" />
  <figcaption>Figure 1: Protecting data and privacy from the Domain 7 deck — a leaked secret (an API key or a .env file) is a top real-world risk. Minimise what you expose, mask sensitive fields, and control who and what can reach it.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 7.2 Secrets, credentials, and API keys — definitions and where they must never appear

- **API key**: a static credential issued by the Anthropic Console (Anthropic keys use an `sk-ant-...` prefix; Admin API keys use a distinct `sk-ant-admin...` prefix); when leaked, grants the holder every permission the key's scope allows.
- **Credential**: any authentication material (API key, OAuth token, bearer token, password, certificate) used to prove identity to a service.
- **Secret**: a credential that must not be exposed to untrusted actors — API keys, OAuth refresh tokens, database passwords, encryption keys, `.env` files.
- **Where secrets must NEVER appear**:
  - Source code (hard-coded in `.py`, `.js`, `.go`, etc.).
  - Prompts or prompt templates (never pass a secret into `system`, `messages`, or a tool definition sent to Claude).
  - Client-side code or browser bundles — any code the end user downloads and runs (JavaScript, React, mobile apps).
  - Committed configuration (`.env`, `config.json`, YAML checked into git).
  - Logs, error messages, stack traces, debug output.
  - Telemetry / distributed-tracing systems unless they actively scrub secrets.

### 7.3 Storing and injecting secrets safely

- **Environment variables**: set `ANTHROPIC_API_KEY` in the shell or the deployment platform, never in a file committed to git; the app reads it at runtime (`os.environ["ANTHROPIC_API_KEY"]` in Python, `process.env.ANTHROPIC_API_KEY` in Node). The Anthropic SDKs read `ANTHROPIC_API_KEY` from the environment by default.
- **Managed secret stores**: HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, Google Cloud Secret Manager — centralised, access-audited, support rotation. Fetch the secret at runtime; do not cache it to disk.
- **`.gitignore` rule**: add `.env` and `.env.local` in every project so a secret file cannot be committed by accident.
- **Secret scanning as the backstop**: `.gitignore` does not catch a key pasted directly into source or a config file. Run a **secret scanner** in a **pre-commit hook** and again in **CI** (e.g. gitleaks, TruffleHog, detect-secrets) and enable the platform's push-protection / secret-scanning so a commit containing a key is blocked or flagged before it reaches a shared branch.
- **Claude Code credential storage**: after `/login`, Claude Code stores the OAuth credential in the OS secret store where available (e.g. the macOS Keychain), otherwise in a restricted-permission file under the user's `~/.claude/` directory. `/logout` clears it. Credentials are never written into the project or committed.
- **`apiKeyHelper` (Claude Code)**: a script configured in `settings.json` that returns a key/token on demand, so Claude Code can use short-lived credentials from a vault instead of a static key. It is re-invoked on an interval (tunable via `CLAUDE_CODE_API_KEY_HELPER_TTL_MS`, default 5 minutes); Claude Code also refreshes the token immediately on a `401` response from the API.
  - **Error handling**: if the script exits with an error, times out, or returns nothing, Claude Code retries up to three times before failing the request with "Your apiKeyHelper script is failing" — use this to distinguish helper failures from API authentication errors.
- **Redact before the prompt, not after**: do not instruct the model "don't reveal the secret in your context." If a secret reaches the context the model may emit it regardless. Remove it *before* the prompt is built — deterministic, not probabilistic.

### 7.4 API key handling across development and production environments

- **Separate keys per environment**: distinct keys for dev, staging, and production, each with its own usage tracking and spend limit, so a dev mistake (a runaway loop, an expensive test) cannot drain the production budget. Sharing one key across environments makes an incident impossible to isolate.
- **Anthropic Console structure**:
  - **Organization**: the top-level account.
  - **Workspace**: an isolated segment within the organization with its own **API keys**, **spend limit**, and **rate limits** — used to separate teams, projects, or environments and to attribute cost.
  - **API keys are workspace-scoped**: a key created in one workspace is bounded to that workspace's limits and usage reporting.
- **Standard key vs. Admin API key**:
  - **Standard API key**: calls the Messages API and other model endpoints; workspace-scoped.
  - **Admin API key** (`sk-ant-admin...`): calls the **Admin API** (manage organization members, workspaces, workspace members, and API keys) and the **Usage & Cost API**; organization-scoped; held only by trusted backend/administrative tooling, never by application inference paths.
- **Third-party vendor auth = no Anthropic key to manage**: when you invoke Claude through **Amazon Bedrock** or **Google Vertex AI**, you authenticate with the *cloud provider's* identity, not an `ANTHROPIC_API_KEY` — Bedrock uses **AWS IAM credentials / roles** (SigV4-signed requests) via the `AnthropicBedrock` client; Vertex uses **GCP Application Default Credentials / a service account** via the `AnthropicVertex` client. This lets a workload use **short-lived, automatically-rotated cloud credentials** (an instance/pod role) instead of a long-lived static key.

### 7.5 Key rotation and compromise response

- **Scheduled rotation**: rotate keys on a fixed cadence as hygiene; no key should live forever.
- **Immediate rotation on suspicion**: if a key may be exposed (found in a log, a public repo, an email, a shared laptop), **revoke it and issue a new one now** — do not wait for proof of misuse.
- **Write the rotation runbook before you need it**. Typical steps:
  1. Create the new key (Console or Admin API).
  2. Roll it out to the environment (secret store / `.env` / config management).
  3. Verify with a test request.
  4. Revoke the old key.
  5. Watch for `401` authentication errors — they point to a cache or instance still holding the old key.
- **Automatable**: the Admin API can create and delete keys, so CI/CD can run rotation without a human once the runbook exists.

### 7.6 Never ship a key to the client — the backend proxy pattern

- **Rule**: a browser or mobile client must never hold an API key — not in the bundle, not in `localStorage`, not in config.
- **Why**: a key in a front-end bundle **is a public key**. Anyone can read it from the shipped JavaScript, the network tab, or app memory, and then spend your quota and reach your data.
- **Pattern**: `Client → your backend → Anthropic API`. The backend holds the key in a secret store / env var, authenticates the caller, enforces *that user's* permissions, applies per-user rate limits, and logs per-user usage.
- **The latency argument is a distractor**: calling the API straight from the front end to "reduce latency" trades a few milliseconds for full exposure of quota, spend, and data. Not acceptable.
- **Prep-guide self-check**: "A developer wants to call the API directly from a React front end to reduce latency." → **No.** The key ships in the browser bundle and is readable by anyone; route through a backend that holds the key, enforces the user's permissions, rate-limits, and logs.

### 7.7 Authentication and identity validation

- **API key authentication**: every Messages API request carries the key in the `x-api-key` header; Anthropic validates it server-side and returns **`401` / `authentication_error`** for a missing, invalid, or revoked key.
- **Workspace identity**: the workspace is the boundary that a key's usage, limits, and cost are attributed to.
- **Human identity to the Console**: the people who can mint and revoke keys authenticate to the Anthropic Console; for organizations, harden that path with **SSO / SAML** and **MFA**, and manage membership with least privilege (an **Admin** role can manage keys and billing; most members do not need it).
- **The end user's identity is not the agent's identity**: an agent acts *for* a user; it is not its own principal. When the agent calls a tool (reads a file, writes a row, sends mail) it must run under the **operating user's own permissions**.
  - **Anti-pattern**: "give the agent broad access so it doesn't get stuck" — this is **excessive agency** and turns the agent into a **privilege-escalation path**: a way for a user to do what they are not authorised to do.
  - **Pattern**: scope tools per task and per user; the agent can do only what the user could already do.
- **Remote MCP server auth**: authorise remote MCP servers with an **OAuth**-based flow; supply the resulting token via configuration/headers at connect time. **Never hard-code a bearer token** in the server's source or committed config — it becomes a static, discoverable secret. Claude Code refreshes an expired OAuth token and retries once on a `401` from the server.

### 7.8 Access approval and level verification

- **Least privilege on tools** is the single most effective control (it also bounds prompt injection): an agent can only do what it was already permitted to do. If it cannot delete, injection cannot delete.
- **Role-based tool access**: gate which tools an agent may call on the caller's role — a support-rep agent should not hold admin-only database operations.
- **Human-in-the-loop approval** for consequential actions (moving money, sending communications, deleting, publishing, granting access): a person approves before it runs.
  - In Claude Code the **permission prompt** is the built-in gate; `--dangerously-skip-permissions` removes it and belongs only in an isolated sandbox with no production credentials.
  - In agents/workflows, implement the gate with a hook or an explicit approval step.
- **Determinism**: an access rule that must always hold ("never touch `/config`", "every write is logged") belongs in a **`PreToolUse` hook**, which runs as code and can block, not in a system-prompt instruction, which the model only usually follows.

### 7.9 Authorized access monitoring and audit logging

- **Audit-log every tool call**: who, which tool, which arguments, when — so anomalous sequences are detectable and investigable after the fact. A **`PostToolUse` hook** is the natural place to append the record; keep the log append-only / tamper-evident.
- **Usage & Cost API** (Admin API): programmatic access to historical usage and spend — tokens per model / key / workspace, cost per period — for spotting spikes, unusual model use, or off-hours traffic.
- **Structured, request-scoped logging**: attach a unique **request ID** to every log line (model, input/output tokens, latency, `stop_reason`, computed cost, errors) so one request can be traced across services. Anthropic returns a **`request-id`** on every API response for exactly this correlation.
- **Scrub secrets from logs and traces**: prompt logging is valuable *and* is how credentials end up in a log aggregator. Configure the logging/observability pipeline to detect and redact keys, tokens, and PII — do not rely on your code "just not logging it."

### 7.10 Common exam traps and misconceptions

- **"Input sanitisation solves prompt injection."** It does not — the model cannot reliably tell an instruction embedded in data from one you wrote. Reduce blast radius with least privilege and layered defence; assume injection can succeed.
- **"Tell the model not to reveal the secret in its context."** Don't put the secret in the context. Redact before the prompt, not after.
- **"An API key in client-side code is fine if it's obfuscated."** Any key in a browser/mobile bundle is public. Proxy through your backend — no exceptions.
- **"Give the agent broad credentials so it doesn't get stuck."** Excessive agency is the amplifier that turns a mistake or an injection into an incident. Scope per task, not per convenience.
- **"The agent has its operator's permissions."** Enforce the *acting user's* permissions; an agent must not be a privilege-escalation path.
- **Module-wide trap — "retry on `stop_reason: "refusal"`."** A refusal is an expected state; route to a human path, do not resend the same prompt.
