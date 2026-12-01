## Systems Life Cycle

- 2.1 Why Systems Have a Life Cycle
- 2.2 The Five Stages: Plan → Build → Test → Deploy → Operate
- 2.3 Life-Cycle Frameworks: Waterfall vs. Agile / Iterative
- 2.4 What Makes Claude Systems Different
- 2.5 The Claude Production Pipeline — Eight Steps from Idea to Production
- 2.6 Why the Order Matters: Evals Before Optimization
- 2.7 The "Operate and Maintain" Reality
- 2.8 The Feedback Loop: Operate Feeds Plan

### 2.1 Why Systems Have a Life Cycle

- Shipping is the start, not the finish — a new developer thinks the system is done at launch; in reality a system has to be run, watched, fixed, and improved for years. That whole journey is the **systems life cycle** (the **SDLC** — software / systems development life cycle).
- Analogy: a house keeps needing repairs even after it is built — **build is the beginning, not the end**.
- The life cycle exists because **requirements change, user needs evolve, inputs drift, and performance degrades** over time — a system left untouched does not stay healthy.
- **Systems life cycle management** encompasses the concepts and frameworks used to **develop, implement, operate, and maintain** IT systems across that whole span.
- Treating operation and maintenance as an afterthought is the most common and most expensive mistake in production software.

### 2.2 The Five Stages: Plan → Build → Test → Deploy → Operate

- **Plan** — define requirements, scope, success metrics, and constraints before writing code.
- **Build** — write and integrate the application: code, prompts, tools, API calls, configuration.
- **Test** — validate against the requirements: functional tests, eval sets, error and edge-case scenarios.
- **Deploy** — release to users; typically behind a **feature flag** and to a **fraction of traffic** first.
- **Operate** — monitor quality, cost, latency, and errors; detect and respond to issues; collect user feedback.
- It is a loop, not a straight line — each stage feeds the next, and Operate feeds back into Plan for the next round (see 2.8).
- Every stage has its own deliverables and exit criteria; skipping or rushing a stage pushes risk downstream where it is more expensive to fix.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Plan, Build, Test, Deploy, and Operate stages in a loop" />
  <figcaption>Figure 1: The Five Stages — a Loop, Not a Line.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.3 Life-Cycle Frameworks: Waterfall vs. Agile / Iterative

- Framework names like **Waterfall** and **Agile** are just different orderings and rhythms of the same five stages — they do not add or remove stages.
- **Waterfall** — run the five stages **once, in sequence**. Fits **stable, well-understood requirements**. Predictable timeline and cost; low iteration overhead. Weakness: inflexible to change, and problems surface late.
- **Agile / iterative** — **repeat the five stages in short cycles** (sprints of days–weeks). Fits **evolving or uncertain requirements**. Fast feedback, low risk per cycle, easy to adapt. Weakness: more process overhead, less predictable total end date.
- Choice driver: **how well the requirements are understood and how fast they change**, not team preference.
- Claude and LLM systems lean iterative because behavior is discovered empirically (via evals) rather than fully specified up front.

### 2.4 What Makes Claude Systems Different

- **Ordinary software** — `same code → same behaviour`. It changes only when *you* change the code.
- **A Claude app** — `same code → new model → shift`. It can behave differently **when the model updates, even with your code untouched** — a new model version can improve quality, regress on your task, or drift in tone/format.
- Consequences for the life cycle:
  - **Version pinning is a life-cycle activity, not an optional extra.** Pin the **exact model version string** in configuration and treat that pin as part of the release. Aliases are fine for experimentation, but they auto-migrate to the newest snapshot — a production app should only move to a new model version as a **deliberate, eval-gated change**, never silently.
  - **Testing and evals become mandatory** because you cannot rely on deterministic output across model updates (and even temperature 0 is not bit-identical).
  - A **model upgrade is a change that must be tested** — re-run the eval set against the new version and compare to the baseline before rolling out. Treat it as a flagged migration, not a silent swap.
  - You also **cannot unit-test a probabilistic output** the way you test deterministic code — hence **eval sets with graded criteria** instead of exact-match assertions.
  - **Anthropic publishes a deprecation schedule** and provides at least 60 days notice before a model is retired; impacted customers are notified by email and documentation. Track model lifecycle status (Active, Legacy, Deprecated, Retired) and plan migrations well before sunset dates.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Contrast between normal software with same code and same behavior versus Claude apps where same code with a new model can shift behavior" />
  <figcaption>Figure 2: What Makes Claude Apps Different — the Model Can Change Under You.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.5 The Claude Production Pipeline — Eight Steps from Idea to Production

- A concrete ordering of how an LLM feature moves from idea to production and stays healthy there:
  1. **Scope** — define the task, the **cost of being wrong**, and the **success metric** before writing a prompt.
  2. **Prototype** — take the fastest path to a working call using the **strongest model** to establish whether the task is achievable **at all**. If the best model cannot do it, the task needs redesign — it is not a model-selection problem.
  3. **Build the eval set early** — **20–100 representative cases** with known-good outputs. Without this you are tuning blind.
  4. **Optimize** — *only now* try smaller/cheaper models, prompt caching, and batching — **measuring against the eval set each time**.
  5. **Harden** — error handling and retries, **guardrails**, rate limiting, secrets management, and **human review on the risky path**.
  6. **Ship behind a flag** — release to a **fraction of traffic**, with **structured logging** from day one.
  7. **Monitor** — track quality, cost, latency, refusal rate, and **user corrections as a quality proxy**.
  8. **Iterate** — **re-run evals on every prompt or model change. Prompt changes are deploys.**
- Steps 1–4 map onto Plan / Build / Test; 5–6 onto Deploy; 7–8 onto Operate — the same five stages at finer grain.

### 2.6 Why the Order Matters: Evals Before Optimization

- The single step candidates get wrong: establishing the eval set before optimization.
- If you **shrink the model first and build evals second**, you have **no baseline** and cannot tell whether quality dropped.
- Correct order: **prototype on the strongest model** → **prove feasibility** → **freeze an eval set as the quality bar** → **then optimize downward**, re-running the frozen eval set after each change.
- The frozen eval set is also what lets you **attribute a regression** — when something breaks after multiple changes, roll back and re-apply **one change at a time** against the eval set.
- An eval set of only easy cases measures nothing — it must contain representative and hard cases.

### 2.7 The "Operate and Maintain" Reality

- **Building takes weeks; operating takes years.** Most of a system's life is after launch, and that is where most of the real work and cost live.
- **Maintenance is a first-class stage, not an afterthought.**
- Core operate-stage activities:
  - **Monitor quality** — accuracy, relevance, hallucination rate, and user corrections as a proxy signal.
  - **Control cost** — tokens per request, cost per feature, trend over time.
  - **Watch latency** — response time, time to first token, perceived lag.
  - **Handle errors** — retryable vs. non-retryable classes, backoff with jitter, guardrails, graceful degradation when the API is unavailable.
  - **Update prompts** — quality drifts as real-world inputs move away from what the prompt was written for; prompt updates are routine, and each one is a deploy.
- **Structured logging is mandatory** — per call, log request ID, model, input/output tokens, latency, `stop_reason`, and computed cost. Without it you cannot diagnose a post-launch problem.
- The model itself can be **deprecated/retired** on a published schedule, forcing a migration — another reason operate-stage monitoring and pinned versions matter.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="A short bar labeled BUILD slash weeks next to a long bar labeled OPERATE and MAINTAIN slash years, showing the relative time and effort" />
  <figcaption>Figure 3: The "Operate and Maintain" Trap — Weeks to Build, Years to Operate.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.8 The Feedback Loop: Operate Feeds Plan

- The stages feed each other — a problem you spot while **operating** becomes a **requirement** in the next **planning** round: a quality gap becomes a scope refinement, a cost overrun becomes an optimization requirement, a recurring user confusion becomes a UX requirement.
- This is why the life cycle is drawn as a **loop, not a line** — and why requirements work never truly ends.
- **Iteration mechanics:** every prompt change and every model upgrade triggers a **re-run of the eval set** to catch regression before it reaches users; prompt versions and model versions are tracked and rollable, exactly like code.
- Done well, the loop is a **ratchet** — each operate→plan pass tightens requirements, evals, and guardrails so the system gets more reliable over its life rather than decaying.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="An Operate box showing 'spot a problem' with an arrow labeled 'feeds' pointing to a Plan box showing 'new requirement'" />
  <figcaption>Figure 4: The Loop Connects Back — Operating Feeds the Next Plan.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
