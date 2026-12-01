## Context Engineering

- 1.1 Context Engineering vs Prompt Engineering
- 1.2 The Attention Budget and Finite Context
- 1.3 Context Rot and Performance Degradation
- 1.4 Tool Output Pruning and Context Bloat Prevention
- 1.5 Compaction and Conversation Management
- 1.6 Retrieval-Augmented Generation (RAG)
- 1.7 Just-in-Time Context Loading
- 1.8 Context Isolation Through Subagents

### 1.1 Context Engineering vs Prompt Engineering

- **Context Engineering**: Deciding EVERYTHING the model sees on a call — including system prompt, retrieved documents, conversation history, tool definitions, and stored memory. As apps grow into agents, context engineering becomes the more important skill than prompt engineering.
- **Prompt Engineering**: Wording one instruction well — typically about a sentence. Focuses on clarity and specificity of a single task.
- **The Pipeline**: Context engineering manages the whole pipeline — system, conversation, tools, retrieved material, and stored memory. Prompt engineering is just one component (the system and instruction layer).
- As apps grow into agents, context engineering becomes the more important skill — the window is finite and must be curated strategically across entire sessions, not just optimized within a single turn.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Context Engineering vs Prompt Engineering — the pipeline view" />
  <figcaption>Figure 1: Context Engineering vs Prompt Engineering — the pipeline view.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 The Attention Budget and Finite Context

- **Attention as a scarce resource**: Every token you add spends a limited amount of the model's attention budget — like limited working memory. Context is a finite resource with diminishing returns.
- **The goal is curation, not maximization**: Aim for the SMALLEST set of high-value tokens, not the biggest pile. Cut low-signal content BEFORE it enters the context, not after.
- **Position matters**: Material at the very start and very end of a long context is attended to more reliably than material buried in the middle. This is why arrangement of the prompt matters for cacheability and attention.
- **Arrangement is critical**: Put key instructions up front and label each document clearly so the model finds what it needs. This is not just organization — it is the whole technique.
- High-value content (core instructions, key examples) should get prime position; low-signal content (padding, redundant context) should never enter.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Attention Budget — how token positioning affects recall" />
  <figcaption>Figure 2: Attention Budget — how token positioning affects recall.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Context Rot and Performance Degradation

- **Definition**: As the window fills, the model's ability to recall any single fact goes down — and it starts BEFORE the size limit.
- **Counter-intuitive truth**: A bigger context window does not fix this. It raises the ceiling but does not change the curve. Context rot is a performance degradation curve, not a hard limit.
- **Mechanism**: Instructions given at turn 2 lose force by turn 40; irrelevant material dilutes attention on the important facts. Stuffing everything in makes answers worse, not better.
- **Happens before hard limit**: Recall accuracy degrades well before hitting the token hard limit. You hit functional degradation long before overflow.
- A larger context window is not a solution to context rot — it raises the ceiling and does not change the curve. This point is frequently tested.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Context Rot curve — recall accuracy vs tokens in window" />
  <figcaption>Figure 3: Context Rot curve — recall accuracy vs tokens in window.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Tool Output Pruning and Context Bloat Prevention

- **The problem**: One unbounded query result (database fetch, search output) can consume the entire context window and degrade model performance.
- **Truncation strategy**: Truncate large tool outputs BEFORE they enter the context on the return path. Do not let a single tool result bloat the conversation.
- **Scope discipline**: Tool definitions sit in the context on every call. Twenty tool schemas is a standing tax on every request. Prune tools to what the task actually needs.
- **Conversation re-billing**: Resent conversation history is paid for on every turn. A 30-turn conversation re-bills turn 1 thirty times. Pruning and compaction are cost and context controls.
- Context is a finite resource — cut low-signal content before it enters, not after. This includes trimming tool results, reducing tool definitions, and managing history.

### 1.5 Compaction and Conversation Management

- **Compaction technique**: When conversation history crosses a threshold, summarise the older portion and replace it, retaining decisions, constraints and open questions while discarding the raw transcript.
- **When to compact**: Set a threshold you control (e.g., history exceeds 5,000 tokens), not when the API errors. Proactive compaction prevents degradation.
- **What to preserve**: Keep critical decisions, constraints, context, and open questions. Discard old back-and-forth that is no longer needed but still costs tokens on every re-send.
- **Interaction with cost**: Because history is resent every turn, compaction is both a context control AND a cost control — especially important for long-running agents and multi-turn conversations.
- A production-shaped Claude client should implement "summarise-and-compact when history exceeds a token threshold you set."

### 1.6 Retrieval-Augmented Generation (RAG)

- **RAG definition**: Retrieval-Augmented Generation = search first, pull only the few relevant chunks, put just those in the prompt. This is the direct answer to context rot.
- **The pipeline**: 500-page document store → retriever extracts 3 relevant chunks → into the prompt. Fetch the 2 paragraphs that answer the question, not the whole manual.
- **Chunking strategy**: Chunk on semantic boundaries, not fixed character counts. Keep overlap so context is not severed mid-idea.
- **Hybrid retrieval beats single modality**: Semantic (embedding) plus keyword retrieval beats either alone, especially for identifiers, product codes and names that embeddings handle poorly.
- **Reranking before context**: Rerank the top-k retrieved results before it reaches the context window. Retrieval recall and generation precision are different problems.
- When the corpus is small and stable, skip retrieval entirely — put the whole corpus in the prompt and cache it. This is often the right answer and is routinely missed.
- **Citations**: For any factual system, always cite sources — unattributed generation from retrieved documents becomes a support burden.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="RAG pipeline — retrieve relevant chunks, not the whole store" />
  <figcaption>Figure 4: RAG pipeline — retrieve relevant chunks, not the whole store.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.7 Just-in-Time Context Loading

- **Definition**: Keep references (file paths, query templates, web links) — load data only when needed. The agent loads the actual content at runtime, right when it uses it, not all upfront.
- **Keep lightweight references**: Store not the actual data but just pointers — file paths, stored query IDs, web links. The context holds labels; the store holds content.
- **Anthropic's recommendation**: For long-running agents, load late, keep the window lean. This is the recommended pattern for agents.
- **Claude Code implementation**: Claude Code works this way: runs a targeted query when required, not the whole database in context.
- Lighter context window means better recall on the relevant material, and only load what is actually needed — saves both tokens and quality.
- Agents write durable facts to a file or database outside the window and read them back on demand when needed.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Just-in-Time Context — keep references, load on demand" />
  <figcaption>Figure 5: Just-in-Time Context — keep references, load on demand.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.8 Context Isolation Through Subagents

- **Why subagents**: Subagents earn their cost in three specific ways: context isolation, specialisation, and parallelism.
- **Context isolation (primary reason)**: Each subagent works in its own context window. A research subagent can read 50,000 tokens of documents and return only a 500-token summary, keeping the manager's context clean.
- **Specialisation**: A subagent gets a focused system prompt and narrow toolset, which improves reliability over one generalist with many tools.
- **Parallelism**: Independent subtasks run concurrently, cutting wall-clock time.
- **The working desk metaphor**: Treat the context window like a working desk, not an archive. Delegate context-heavy exploration to a subagent that returns only its conclusion. The 40,000 tokens it read never touch the manager's window.
- **Multi-step agentic workflows**: In hierarchical designs, a manager (orchestrator) model decomposes a task and delegates pieces to subagents, then synthesises their results. This is the pattern for managing context in long-running agents.
- The real cost is paid when a subagent returns everything it read to the manager — you have spent extra tokens to achieve nothing. Subagents must return summaries or conclusions, not raw material.
