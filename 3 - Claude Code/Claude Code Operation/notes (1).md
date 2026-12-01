## Claude Code Operation

- 1.1 What Claude Code is
- 1.2 Rules
- 1.3 Skills
- 1.4 Commands (built-in and custom)
- 1.5 Agents (subagents)
- 1.6 Agent Memory
- 1.7 Repository initialization
- 1.8 The CLAUDE.md hierarchy
- 1.9 settings.json configuration
- 1.10 Session management
- 1.11 Run modes — headless, streaming, and auto-mode

### 1.1 What Claude Code is

- **Claude Code** is Anthropic's agentic coding tool: it runs in the terminal, IDE extensions (VS Code, JetBrains), and a desktop app, and works directly inside a project rather than in a standalone chat window.
- It reads and edits files across a codebase, runs shell commands, uses git, and executes multi-step engineering tasks autonomously.
- It is the applied, software-engineering-specific instance of the general agent loop and tool-use patterns covered elsewhere in the blueprint (Domain 1): same read-act-observe loop, same context-management discipline, applied to a real codebase.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="What Is Claude Code" />
  <figcaption>Figure 1: What Is Claude Code.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.2 Rules

- **Rules** are project instructions split into focused, topic-scoped markdown files under `.claude/rules/` (e.g. `testing.md`, `security.md`, `code-style.md`). All `.md` files under the directory are discovered recursively, so rules can be organized into subdirectories.
- A rule can carry YAML frontmatter with a `paths` field (glob patterns, e.g. `src/api/**/*.ts`) to scope it to matching files — a **path-scoped rule** only loads into context when Claude reads a file matching its pattern, keeping unrelated guidance out of context.
- A rule with **no** `paths` field loads unconditionally at session launch, with the same priority as `.claude/CLAUDE.md`.
- **User-level rules** in `~/.claude/rules/` apply to every project on the machine (personal preferences/workflows) and are loaded before project rules.
- Rules keep large projects' instructions modular and let context stay lean — this is the same "targeted context, not everything always loaded" principle tested elsewhere in the blueprint.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Rules — .claude/rules/ directory" />
  <figcaption>Figure 2: Rules — .claude/rules/ directory.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.3 Skills

- A **Skill** is a folder-based capability: a `SKILL.md` file (YAML frontmatter + markdown instructions) under `.claude/skills/<name>/`, optionally with supporting files/scripts in the same folder.
- Required frontmatter: `name` (max 64 chars, lowercase letters/numbers/hyphens) and `description` (max 1024 chars) — the description is what Claude matches against a user's task to decide whether to invoke the skill autonomously, so it must clearly state when the skill applies.
- Optional frontmatter fields include `allowed-tools`, `compatibility`, `license`, and `metadata`.
- **Two invocation paths**: (1) the user explicitly types the slash command form, `/skill-name`, or (2) Claude recognizes a matching task from context and invokes the skill on its own, without being asked.
- House convention: keep the SKILL.md body under ~500 lines; skills load into context only when triggered, unlike CLAUDE.md/Rules which load every session (or on file match).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Skills — SKILL.md structure" />
  <figcaption>Figure 3: Skills — SKILL.md structure.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.4 Commands (built-in and custom)

- **Slash commands** are typed shortcuts (`/command`) that control the session without leaving the terminal.
- **Built-in commands** either run fixed internal logic or are themselves bundled Skills. Exam-relevant examples: `/init` (generate a starting CLAUDE.md), `/clear` (reset session context), `/compact` (summarize/shrink history), `/config` (change settings via menu), `/memory` (browse/edit CLAUDE.md and auto-memory files), `/rewind` (open the checkpoint/rewind menu), `/context` (show what's loaded into the current session), `/status` (show which settings sources are active), `/model` (switch model).
- **Custom commands**: a markdown file becomes a `/command`. There are two formats:
  - **Legacy format**: a plain markdown file in `.claude/commands/` (project-scoped) or `~/.claude/commands/` (personal, all projects) — invoked only by explicit `/name`.
  - **Current/recommended format**: `.claude/skills/<name>/SKILL.md` (i.e., a Skill) — supports the same `/name` invocation *plus* autonomous invocation by Claude when it judges the skill relevant.
- Exam distinction to hold onto: every Skill can act as a custom command, but a legacy custom command is not a full Skill (no autonomous-invocation frontmatter, no bundled supporting files in the same structured way).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Commands — built-in vs custom" />
  <figcaption>Figure 4: Commands — built-in vs custom.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.5 Agents (subagents)

- A **subagent** is a focused helper with its own clean context window, its own system prompt, and its own restricted toolset; it does one job and reports a result back to the main session.
- Defined as markdown files with frontmatter (`name`, `description`, `tools`, `model`) under `.claude/agents/` (project-scoped) or `~/.claude/agents/` (personal, all projects). The frontmatter is metadata/config; the markdown body becomes the subagent's system prompt.
- **Three ways to invoke**: naming the subagent in a natural-language request (Claude decides whether to delegate, informed heavily by the subagent's `description` field — phrasing like "use proactively" in the description encourages auto-delegation), an explicit `@-mention` (guarantees that subagent runs for the task), or session-wide via the `--agent` flag / an `agent` setting.
- **Why subagents are used** (ties to Domain 1 agent-pattern content): context isolation (a subagent can read tens of thousands of tokens and return a small summary, keeping the manager's context clean — generally the primary motivation), specialization (a narrow system prompt + narrow toolset improves reliability on one job), and parallelism (independent subagent tasks can run concurrently).
- Real costs to weigh: more total tokens consumed across the system, more failure modes, harder end-to-end debugging, coordination overhead. A subagent that dumps everything it read back to the manager wastes the isolation benefit.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Agents — subagent delegation" />
  <figcaption>Figure 5: Agents — subagent delegation.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.6 Agent Memory

- Claude Code carries knowledge across sessions through **two complementary systems**, both loaded at the start of every conversation:
  - **CLAUDE.md files** — instructions the developer writes explicitly (see 1.8 for the file hierarchy).
  - **Auto memory** — notes Claude writes for itself, based on corrections and preferences observed during sessions, without the developer doing anything.
- Auto memory records four kinds of note (tagged via a `type` field in each memory file's frontmatter): `user` (role/expertise/preferences), `feedback` (corrections given and approaches confirmed), `project` (ongoing work/decisions/deadlines not derivable from code), `reference` (pointers to where information lives outside the project, e.g. an issue tracker).
- Claude deliberately skips saving anything it could re-derive from the codebase (architecture, file paths) or anything already stated in a CLAUDE.md file.
- **Storage**: each project gets its own memory directory at `~/.claude/projects/<project>/memory/`, containing one `MEMORY.md` index file (one line per memory) plus individual topic files (e.g. `feedback_testing.md`). Only the first 200 lines or 25KB of `MEMORY.md` (whichever is smaller) load at session start; topic files load on demand when Claude reads them. The memory directory is shared across all worktrees of the same git repo but is machine-local (not synced across machines).
- Auto memory is on by default; toggle it with `/memory` or the `autoMemoryEnabled` setting (in `settings.json`). Subagents can optionally maintain their own separate auto-memory directory via a subagent `memory` field.
- Because both CLAUDE.md and auto memory are delivered as context (not enforced configuration), Claude tries to follow them but compliance isn't guaranteed — a hard behavioral block requires a hook instead (Domain 7 territory), not memory.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_6.jpeg" alt="Agent Memory — CLAUDE.md vs Auto memory" />
  <figcaption>Figure 6: Agent Memory — CLAUDE.md vs Auto memory.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.7 Repository initialization

- Running `/init` scans the current repository and generates a starting `CLAUDE.md` automatically: build commands, test instructions, and conventions it can detect from the codebase.
- If a `CLAUDE.md` already exists, `/init` does **not** overwrite it — it suggests improvements instead.
- `/init` also folds in existing agent-config files from other tools when present, e.g. Cursor rules (`.cursor/rules/`, `.cursorrules`) and Copilot instructions (`.github/copilot-instructions.md`).
- This is the fastest way to establish a project's baseline instructions; a developer typically refines the generated file by hand afterward, adding conventions Claude couldn't discover automatically.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_7.jpeg" alt="Starting a project — /init" />
  <figcaption>Figure 7: Starting a project — /init.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.8 The CLAUDE.md hierarchy

- CLAUDE.md files exist at **four scope levels**, loaded in this order — broadest scope first, most specific last:
  - **Managed policy** — organization-wide, IT-deployed (e.g. `/etc/claude-code/CLAUDE.md` on Linux, `C:\Program Files\ClaudeCode\CLAUDE.md` on Windows). Applies to every session on the machine; cannot be excluded by individual settings.
  - **User** — `~/.claude/CLAUDE.md`. Personal preferences across every project on the machine.
  - **Project** — `./CLAUDE.md` or `./.claude/CLAUDE.md`. Team-shared, checked into version control.
  - **Local** — `./CLAUDE.local.md`. Personal, project-specific, kept out of git (`.gitignore`).
- **Key exam nuance**: unlike settings.json (1.9), CLAUDE.md files do **not** override one another — all discovered files are **concatenated** into context. Order just controls salience: content is ordered from the filesystem root down to the working directory, so an instruction closer to where the session was launched is read *last* (freshest in context). Within one directory, `CLAUDE.local.md` is appended right after `CLAUDE.md`.
- Claude Code also loads CLAUDE.md/CLAUDE.local.md from every directory above the working directory at launch, and discovers (but doesn't load until needed) CLAUDE.md files in subdirectories — those load on demand when Claude reads a file in that subdirectory.
- After `/compact`, the project-root CLAUDE.md is specifically re-read from disk and re-injected; nested/subdirectory CLAUDE.md files and path-scoped rules only reload as Claude touches matching files again.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_8.jpeg" alt="The CLAUDE.md hierarchy (deck's simplified framing — see corrected text)" />
  <figcaption>Figure 8: The CLAUDE.md hierarchy (deck's simplified framing — see corrected text).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.9 settings.json configuration

- `settings.json` is the machine-readable control layer: which tools/commands are allowed without asking, environment variables, default model, hooks, and other behavior — enforced by the client regardless of what Claude decides (unlike CLAUDE.md, which is only context).
- **Four scopes** (plus the managed tier), precedence from highest to lowest:
  - **Managed** — `managed-settings.json` / MDM / the claude.ai admin console. Nothing else overrides it, with a short list of security-sensitive exceptions.
  - **Command line** — `--settings` passed at launch, applies for that one session only.
  - **Project local** — `.claude/settings.local.json`. Personal to one project; Claude Code keeps it out of git automatically.
  - **Shared project** — `.claude/settings.json`. Committed, applies to everyone who opens the project.
  - **User** — `~/.claude/settings.json`. Personal, applies across every project on the machine.
- **List-valued keys merge rather than override**: if `permissions.allow` is set in both user and project settings, Claude Code combines both lists rather than one replacing the other. (A few model-list keys like `fallbackModel` are exceptions and take the whole value from the highest-precedence file instead of merging.)
- Example: `{"permissions": {"allow": ["Bash(npm run lint)"], "deny": ["Read(./.env)"]}}` — permission rules by tool name and argument pattern.
- Run `/status` inside a session to confirm exactly which settings sources loaded.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_9.jpeg" alt="settings.json (deck's simplified framing — see corrected text)" />
  <figcaption>Figure 9: settings.json (deck's simplified framing — see corrected text).</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.10 Session management

- **Checkpoints**: Claude Code automatically snapshots file state as work proceeds. Run `/rewind`, or press **Esc twice** with an empty prompt, to open a menu listing each prior prompt and jump back to that point. Up to the 100 most recent checkpoints per session are kept; checkpoints (and the session) are deleted after a 30-day retention period.
- **Exam caution**: a checkpoint restores file/conversation state only — it cannot undo an irreversible external side effect (an API call already sent, an email already delivered, an external system already modified). Treat rewind as "undo my file edits," not "undo everything that happened."
- **Continue vs. resume**: `claude -c` (or `--continue`) picks up the most recent conversation automatically. `claude -r <session-id>` (or `--resume`) picks up one specific session by its ID — this works even from a different working directory on the same machine (Claude Code v2.1.223+), since the session is located by ID rather than by folder.
- **`/clear`**: resets a cluttered session to a fresh context — a session-hygiene move, distinct from a checkpoint rewind (clear discards history going forward; rewind jumps back to a prior point).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_10.jpeg" alt="Session management" />
  <figcaption>Figure 10: Session management.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 1.11 Run modes — headless, streaming, and auto-mode

- These three are independent axes, not alternatives to pick one of — they answer three different questions and can combine.
- **Headless mode — "how is the session invoked?"**
  - Add `-p` (or `--print`) to run non-interactively: `claude -p "Find and fix the bug in auth.py"`. No UI; Claude Code prints the result and exits (exit code 0 on success, non-zero on failure), which makes it scriptable for CI/CD (e.g. an automated PR reviewer, a lint/typo-check step).
  - Reads piped stdin, so `cat log.txt | claude -p "explain this error"` works like a normal CLI filter (capped at 10MB piped input).
  - `--allowedTools` pre-approves specific tools for the run without prompting; a `--permission-mode` can also be set as a session-wide baseline (see auto-mode below).
  - `--bare` strips startup to the essentials for CI: it skips auto-discovery of hooks, skills, custom commands, subagents, plugins, MCP servers, auto memory, and CLAUDE.md, for a faster, more deterministic run (it's slated to become the default for `-p` in a future release).
  - `--continue`/`-c` and `--resume`/`-r <id>` both work with `-p`, letting a script continue a prior headless conversation.
- **Streaming mode — "how does output flow out?"**
  - Controlled by `--output-format`: `text` (default, plain text), `json` (one structured object with `result`, session ID, cost metadata), or `stream-json` (newline-delimited JSON, one event per line, for real-time/programmatic consumption).
  - Add `--verbose --include-partial-messages` to `--output-format stream-json` to receive token-level deltas as they're generated, not just full messages.
  - This is a CLI/API output-format flag, not a `settings.json` toggle.
- **Auto-mode — "how are tool-call permissions decided?"**
  - Set via `--permission-mode auto`. A separate classifier model reviews most proposed tool calls instead of the developer being prompted for each one — it auto-approves routine/safe actions and blocks ones it judges unsafe (e.g. a `rm`/`rmdir` on a path it flags as critical still routes to the classifier even in auto mode).
  - Auto-mode is the **built-in starting permission mode for interactive terminal and VS Code sessions** on Pro, Max, and Team plans. It is *not* the default for `-p`/headless runs — headless defaults to Manual (ask for everything) unless a permission mode is passed explicitly.
  - Other permission modes worth knowing for contrast: **manual** (default for `-p`; asks about everything), **acceptEdits** (auto-approves file writes and common filesystem commands like `mkdir`/`mv`/`cp`, but not arbitrary shell/network calls), **dontAsk** (denies anything not explicitly allow-listed — useful for locked-down CI), **bypassPermissions** (auto-approves everything; use with extreme caution, full system access).
- **The exam-relevant distinction**: streaming governs how *output* is delivered to the consumer; auto-mode governs how *permission/approval* decisions are made. They are orthogonal — a CI pipeline can combine headless + `stream-json` output + `dontAsk` permissions, for example.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_11.jpeg" alt="Interactive vs headless" />
  <figcaption>Figure 11: Interactive vs headless.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_12.jpeg" alt="Streaming mode vs auto-mode" />
  <figcaption>Figure 12: Streaming mode vs auto-mode.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>
