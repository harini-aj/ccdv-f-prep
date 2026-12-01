## Model Selection and Tradeoffs

- 1.1 The Three Model Tiers (Haiku, Sonnet, Opus)
- 1.2 The Quality / Latency / Cost Trade-off Triangle
- 1.3 Deep Thinking Capabilities (extended thinking, adaptive thinking, effort levels)
- 1.4 Model Selection Methodology
- 1.5 Re-evaluation and Pinning Across Releases

### 1.1 The Three Model Tiers (Haiku, Sonnet, Opus)

- **Haiku**: fastest and cheapest tier; built for high-volume, simple work — classification, routing, extraction, moderation, simple structured output. The trade-off is lowest capability.
- **Sonnet**: balanced middle tier; the default for most production work. Strong at most tasks with moderate price. Handles RAG, chat, agents, code assistance, multi-turn conversation.
- **Opus**: most capable tier; highest cost and latency. Reach for genuinely hard problems — deep reasoning, complex multi-step agents, difficult code, ambiguous analysis.
- **Fable** (frontier tier): advanced capability with additional safeguards; some queries route to Opus by design. Verify current model IDs against docs.claude.com.
- All tiers share the same request/response structure and **message shapes** — switching tiers is only a `model` parameter change.
- Current **model family** (as of 2026): Claude Opus 5, Claude Sonnet 5, Claude Haiku 4.5, Claude Fable 5. **Model IDs** change with releases; confirm against docs.claude.com.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Three tiers, one family — Haiku (fastest, cheapest) through Sonnet (balanced) to Opus (most capable)" />
  <figcaption>Figure 1: Three tiers, one family — Haiku (fastest, cheapest) through Sonnet (balanced) to Opus (most capable).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 The Quality / Latency / Cost Trade-off Triangle

- Every **model selection** balances **quality** (capability), **latency** (speed), and **cost**. You cannot maximize all three at once.
- **Quality vertex**: Opus is highest quality but slower and more expensive.
- **Latency vertex**: Haiku and Sonnet achieve low latency; Opus is slower. Perceived latency (helped by streaming) differs from total latency.
- **Cost vertex**: Haiku is cheapest, Opus most expensive; cost correlates with model size and capability.
- **No universal "best" model** — only the best fit for the task's actual needs. A task needing careful multi-step reasoning cannot run on Haiku no matter how cheap; that is a capability difference, not just a price difference, and the exam tests this distinction.
- **Sonnet** is the middle position — balanced across all three axes and the recommended starting point.
- **Batch API** (asynchronous processing) reduces cost ~50% by trading latency (5+ min queue time); often a better lever than downgrading model tiers for latency-tolerant work.
- **Prompt caching** reduces both cost (up to 90%) and latency (up to 80%) by reusing cached prompt context; a lever affecting both axes simultaneously.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="The trade-off triangle — quality, latency, and cost" />
  <figcaption>Figure 2: The trade-off triangle — quality, latency, and cost; there is no single best model, only the best fit.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Deep Thinking Capabilities (extended thinking, adaptive thinking, effort levels)

- **Extended thinking**: a deliberate reasoning phase where the model reasons before answering. Improves quality on hard tasks (tricky math, multi-step logic, careful planning) but uses more tokens and takes longer — a deliberate choice, not always-on.
- **Adaptive thinking**: the model decides on its own when a question needs deep thought and when a quick answer suffices. You steer with **effort levels** (low → max) instead of setting a fixed thinking-token budget. It replaced the older manual thinking-token budget; the exam may name both.
- **Effort levels**: low, medium, high, xhigh, max — from quicker/cheaper toward more reasoning and the hardest work.
- **Thinking support** (as of August 2026):
  - **Haiku 4.5**: supports extended thinking, but NOT **adaptive thinking**.
  - **Sonnet 5**: supports adaptive thinking (on by default); manual extended-thinking budgets removed.
  - **Opus 4.7+**: supports adaptive thinking.
  - **Fable 5**: supports adaptive thinking.
- **Adaptive thinking** boundary: tasks requiring adaptive thinking cannot run on Haiku. This is a capability-selection issue, not a cost-vs-quality tradeoff — Haiku is unsuitable when the task needs autonomous deep reasoning.
- The **course deck** states flatly "deep thinking = Opus and Sonnet, not Haiku." As of 2026 that is only partly true — Haiku 4.5 adds extended thinking, but the adaptive-thinking boundary (Opus/Sonnet/Fable yes, Haiku no) still holds and is the point the exam emphasizes.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="The course deck's simplified rule on deep thinking" />
  <figcaption>Figure 3: The course deck's simplified rule — deep thinking on Opus and Sonnet, not Haiku. See the notes above for the current nuance (Haiku 4.5 adds extended thinking; the adaptive-thinking boundary still excludes Haiku).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Model Selection Methodology

- **The simple rule**: start with **Sonnet**. Move only when you must — down to **Haiku** for high-volume simple work, up to **Opus** only when Sonnet genuinely struggles with the reasoning.
- Don't **pay for Opus by default**; don't cripple a hard task with Haiku. Sonnet is the middle point that handles most production work.
- **Evidence-driven selection procedure**:
  1. Prototype on the strongest model (Opus) to establish whether the task is achievable at all. If the best model can't do it, the task needs redesign, not a different model.
  2. Freeze an eval set with the strong model's output as the quality baseline.
  3. Step down a tier and re-run the evals. If quality holds, keep the cheaper model and step down again.
  4. Stop one tier above where quality breaks.
- **What NOT to do**: pick a tier off a price list and hope. Common distractor on selection items.
- **Routing beats choosing**: a Haiku classifier triages incoming requests — simple ones answered by Haiku, hard ones escalated to Sonnet or Opus. Routinely cuts cost by more than half at equal quality; often the correct answer on selection items.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="How to choose the right model" />
  <figcaption>Figure 4: How to choose — default to Sonnet, drop to Haiku for high-volume simple tasks, escalate to Opus only when Sonnet genuinely struggles.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.5 Re-evaluation and Pinning Across Releases

- **Breaking changes** across releases: when a new model ships, behavior can change. A task that needed Opus on an older model may now run well on Sonnet. Even tokenization can shift, moving token cost and context efficiency.
- **Model deprecation lifecycle**: models move through stages — Active (fully supported) → Legacy (no updates) → Deprecated (existing users only, with a retirement date) → Retired (no longer available). At least 60 days' notice precedes retirement; plan migrations to recommended successors well in advance.
- **Re-evaluation requirement**: when new models become available, re-test tasks that depended on a specific tier — don't assume the old choice still holds. This is why tasks are tested against eval sets.
- **Model pinning**: model IDs can be aliases that silently move to newer versions on release, causing surprise regressions. Pin explicit dated versions in production (e.g., `claude-sonnet-5-20250101`) rather than ambiguous aliases (e.g., `claude-sonnet-5`) for reproducibility. (Connects to configuration management — pin your model version so a release doesn't change behavior without you deciding.)
- **Configuration management**: model selection is a configuration choice, not hardcoded. Pin model IDs per environment (dev, staging, production) so you can move one environment forward and test before rolling out everywhere.
- **Verification step**: after a model update, re-run your eval set before shipping to production — quality and cost may both change.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Breaking changes across model releases" />
  <figcaption>Figure 5: Breaking changes across releases — re-evaluate against your eval set and re-pin the model version when a new model ships.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
