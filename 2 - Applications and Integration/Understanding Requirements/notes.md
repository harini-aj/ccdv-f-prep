## Understanding Requirements

- 1.1 Requirement vs. Wish
- 1.2 Functional Requirements
- 1.3 Infrastructure Requirements (Non-Functional)
- 1.4 From Business Need to Build Spec
- 1.5 Four Architecture-Determining Questions
- 1.6 Requirements That Should Stop You (Red Flags)
- 1.7 Measurable vs. Non-Verifiable Acceptance Criteria

### 1.1 Requirement vs. Wish

- A **wish** is a vague business goal or aspiration — "I want Claude to answer customer questions" — not yet a specification.
- A **requirement** is a concrete, actionable specification the build team can use to construct a system.
- The first job in translating a business need is turning the wish into something actually buildable — what must it do, for how many users, how fast, where does the data live?
- A wish is not a spec — you translate it. The exam tests whether you can perform that translation.
- The Exam Guide frames this subskill as "Functional and infrastructure requirements based on business requirements and solution architecture" — the job is to identify what the business need *really* requires, not just restate the surface wish.
- The **business goal** itself is not a derived requirement — "improve customer-satisfaction score this year" is the objective the requirements exist to serve, not a functional or infrastructure requirement.

### 1.2 Functional Requirements

- **Functional requirements** describe *what* the system must DO — observable behaviours and features the user can see and use.
- Test: if you can phrase it as "the system shall…", it is a functional requirement.
- Examples: "look up an order", "answer FAQs", "escalate to a human when stuck", "generate a suggested reply for every incoming ticket", "create a follow-up task in the CRM when a ticket is escalated", "summarise a customs document".
- Beginners focus only on functional requirements and forget the infrastructure side. The exam tests BOTH.
- Functional requirements are the feature list; they drive the build team's roadmap but they do NOT by themselves drive model choice, batch-vs-realtime API selection, or deployment region.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Two cards: FUNCTIONAL 'answer questions about order status' versus INFRASTRUCTURE '500 users at once, reply under 3 seconds, keep data in India'." />
  <figcaption>Figure 1: Two Kinds of Requirements — functional (what the system must DO) vs infrastructure (what it must RUN ON); beginners remember the first and forget the second, the exam tests BOTH.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Infrastructure Requirements (Non-Functional)

- **Infrastructure requirements** — also called **non-functional requirements** or **quality attributes** — describe *what the system must RUN ON*: the operational constraints and capacities the build must satisfy.
- The five infrastructure drivers:
  - **Scale** — how many users / requests at once? (concurrency, throughput, autoscaling target)
  - **Latency** — how fast must it reply? (p95 / p99 latency ceiling, user-perceived time)
  - **Cost** — what is the budget? (per-request cost, total monthly spend)
  - **Security** — how is data protected? (encryption, access control, tenant isolation, compliance)
  - **Location** — where must data live? (data residency, regional isolation, sovereignty)
- These decisions determine model choice, batch vs realtime API, whether you self-host vs use Anthropic's API, and deployment topology (regions, failover).
- A **user-observable performance bound** is still an infrastructure / non-functional requirement, not a functional one — even though "Reply within 6 seconds" is observable by users, it constrains *how well* the system runs, not *what* it does. Observability does not make a latency bound a behaviour.
- **Tenant / data isolation** is a first-class requirement, not an implementation detail — "never expose one customer's data to another" must be stated explicitly and verified.
- Regional failure tolerance / availability ("survive a regional outage") is an infrastructure requirement that drives deployment topology.
- Missing **infrastructure requirements** is what breaks production — the headline exam takeaway. A system that passes a demo but falls over under load, violates data residency, or costs far more than budgeted almost always lost an infrastructure requirement during elicitation.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Five cards — Scale (how many users at once), Latency (how fast must it reply), Cost (what is the budget), Security (how is data protected), Location (where must data live)." />
  <figcaption>Figure 2: Infrastructure Requirements — "How Much / Where": speed, scale, cost, security, location; they decide model choice, batch vs realtime, and whether you self-host — miss them and the app works in a demo but falls over in production.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 From Business Need to Build Spec

- The translation is a funnel — one vague sentence in ("answer customer questions"), a clear spec out ("feature list + constraints, ready to hand to the build team").
- Apply two questions to the business need:
  - **What must it DO?** → functional requirements (the feature list)
  - **What must it RUN ON?** → infrastructure requirements (scale, latency, cost, security, location)
- The overall shape of the system that emerges — business need bound to its functional and infrastructure requirements — is the **solution architecture**.
- Exam pattern: scenarios give you the business need and ask which requirement is *missing* (usually an infrastructure one), or which of four listed statements is the infrastructure/functional/business item.
- Requirements analysis is an SDLC phase that precedes design and build; this subskill is that phase's core activity (the phases themselves belong to the Systems Life Cycle subskill).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Funnel diagram: 'answer customer questions' (vague business need) to 'ask two questions: what must it DO / RUN ON' to 'build spec: feature list + constraints, ready to hand to the build'." />
  <figcaption>Figure 3: From Business Need to Build Spec — a vague business need, then two questions (What must it DO? What must it RUN ON?), then a build spec of feature list plus constraints; the shape of the whole system is the solution architecture.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.5 Four Architecture-Determining Questions

- Four questions to interrogate a requirement with — each drives major architectural decisions:
  - **Is the task bounded or open-ended?** Bounded, known steps, clear end state → **workflow** (deterministic, fixed-step). Open-ended, sequence depends on what is discovered along the way → **agent** (autonomous, adaptive). This single question drives more architectural decisions than any other. (The detailed pattern ladder — single prompt → chain → routing → orchestrator-workers — belongs to Claude Application Design; here it is only the bounded-vs-open-ended split.)
  - **What is the cost of being wrong?** A wrong marketing draft costs an editor five minutes; a wrong refund costs money and trust. High error cost pulls toward narrower scope, deterministic steps, validation gates, and human review.
  - **What latency does the user perceive?** Interactive chat with a human waiting → streaming + fast model, realtime API. Overnight/high-volume/uniform classification run → latency-insensitive → batch processing + smaller model. It is not just "how fast" — it is *who is waiting* and what they expect.
  - **What data does it touch, and under whose authority?** Determines the security model, tool scoping, and often the deployment region — read-only vs read-write, confirmation gates, data residency.
- A **batch signature** scenario — "summarise 40,000 archived support tickets for a quarterly report" — is handled by batch + smaller model, not real-time agent. (Distractors often offer an agent with tools because agents sound more advanced.) Latency-insensitive + high-volume + uniform = batch.

### 1.6 Requirements That Should Stop You (Red Flags)

- Some stated requirements are red flags — stop and have a requirements conversation before designing.
- **"It must be 100% accurate."** LLM systems are probabilistic — no 100% guarantee. Reframe: what accuracy is acceptable, how is it measured (e.g. field-level accuracy on a held-out labelled set), and what happens on the failure path (human review, escalation, alert)? Replace with a measurable threshold.
- **"It should do whatever the user asks."** Unbounded scope + tool access is the classic security failure (excessive agency). Scope must narrow — enumerate the allowed actions.
- **"Just give the agent database access."** Violates least privilege. Correct: read scope only, specific tables not the whole DB, no writes without confirmation, or an API with scoped endpoints in front of the database.
- Common thread: vague, unbounded, or unmeasurable requirements get reframed into scoped, measurable ones *before* design begins — not built as stated.
- Contrast — requirements that are fine as written: "classification must be ≥90% accurate against our labelled set" (well-formed, measurable) and "responses should stream so users see progress" (reasonable UX requirement).

### 1.7 Measurable vs. Non-Verifiable Acceptance Criteria

- A requirement is only useful if you can test whether it was met. Turning a vague brief ("accurate and responds quickly") into engineering requirements means separating *what it must do* from *how well it must operate* and stating both measurably.
- **Measurable / verifiable acceptance criteria** (good):
  - Functional target: field-level extraction accuracy on a held-out labelled set (objectively testable, reflects product behaviour).
  - Operational target: a p95 end-to-end latency ceiling under a defined peak load (verifiable in a load test).
  - Cost target: cost per ticket / request, trackable from billing and logs.
  - Residency: "all data resides in India", auditable from deployment config.
- **Non-verifiable / aspirational criteria** (red flags — the requirement is still fuzzy):
  - "Feels responsive to reviewers during demonstrations" — subjective, not repeatable, not a release gate.
  - "The most senior engineer approves output quality before launch" — a process step / named approver, not a measurable property.
  - "The prompt must stay under N tokens" — an implementation detail; the real requirement is latency or cost.
  - "The output should be impressive" — not measurable.
- When a brief contains a non-verifiable criterion, reframe it: "should be fast" → "p95 latency < 2 s under peak load"; "impressive" → ">90% of surveyed users rate the output accurate and relevant". Writing the acceptance criteria is part of the requirements job, not the build team's guess.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Three takeaway cards numbered 1-3: translate a wish into a spec; functional versus infrastructure; missing infrastructure needs breaks production." />
  <figcaption>Figure 4: Key Takeaways — a wish is not a spec, you translate it; functional = what it does, infrastructure = what it runs on; missing infrastructure needs breaks production.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
