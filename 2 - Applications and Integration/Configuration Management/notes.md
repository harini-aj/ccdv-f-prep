## Configuration Management

- 2.1 What Configuration Is
- 2.2 CLAUDE.md — Standing Instructions
- 2.3 settings.json — The Control Panel
- 2.4 Pinning the Model Version
- 2.5 Versioning Prompts and Plugins
- 2.6 Key Takeaways

### 2.1 What Configuration Is

- **Configuration** is the settings *around* your app — not the code itself, but the **instructions, settings, and versions** the code runs with.
- Three tiers: **instructions** (CLAUDE.md), **settings** (settings.json), **versions** (model, prompts, plugins).
- Manage it well and the app **behaves the same tomorrow as today**; manage it badly and it **drifts for reasons you can't explain**.
- Configuration files are **code too** — checked into **Git**, reviewed in PRs, diffed, rolled back.
- CLAUDE.md and settings.json **guide** behaviour; hard **enforcement** is permissions and hooks (Domain 7).

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="Diagram showing configuration as three tiers: instructions (CLAUDE.md), settings (settings.json), and versions (model, prompts, plugins)." />
  <figcaption>Figure 1: Configuration is the settings around your app — instructions, settings, versions.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.2 CLAUDE.md — Standing Instructions

- **CLAUDE.md** is a Markdown file of **persistent, standing instructions** — the project's rulebook, auto-loaded into context at the **start of every conversation/session**.
- It **travels with the project** (checked in), so the whole team gets the **same Claude behaviour**.
- Good contents: coding standards, build/test commands, project conventions, architecture notes, "never touch `/secrets`". Keep it **concise and bulleted** — an over-long file dilutes instruction adherence; treat it as a living prompt and refine it when Claude misbehaves.
- **Memory-file hierarchy** — every discovered file is **concatenated** into context (files don't overwrite each other); when two instructions conflict, the one **read later — closer to your working directory — effectively wins**, and a **managed-policy CLAUDE.md can't be excluded**. Load order, broadest scope → most specific:
  - **Managed policy** CLAUDE.md — org-wide, deployed by IT (macOS `/Library/Application Support/ClaudeCode/CLAUDE.md`; Linux/WSL `/etc/claude-code/CLAUDE.md`; Windows `C:\Program Files\ClaudeCode\CLAUDE.md`); org content can also be inlined via the `claudeMd` key in `managed-settings.json`
  - **User** memory — `~/.claude/CLAUDE.md` — personal defaults across all your projects
  - **Project** memory — `./CLAUDE.md` or `./.claude/CLAUDE.md` (team-shared, checked in)
  - **`CLAUDE.local.md`** (project root, gitignored) — personal project-specific preferences; loads alongside `CLAUDE.md` and is treated the same way
  - **Nested / subdirectory** CLAUDE.md — loaded **on demand** when Claude reads files in that subtree
- **Split large instructions**: move topic- or path-specific rules into `.claude/rules/*.md` (optional `paths:` frontmatter scopes a rule to matching files); in monorepos, `claudeMdExcludes` in settings skips ancestor CLAUDE.md files from other teams.
- **`@path` imports**: a CLAUDE.md can include other files with `@path/to/file` (e.g. `@README.md`, `@~/.claude/personal-prefs.md`); recursive up to a **maximum depth of four hops**; import syntax inside code spans/blocks is ignored; imported files still load into context at launch, so imports aid organisation, not token cost.
- **Bootstrap & edit**: `/init` generates a starting CLAUDE.md from the codebase (suggests improvements rather than overwriting an existing one); `/memory` lists and opens the memory files in your editor; `/context` shows which memory files actually loaded this session; starting an input with `#` appends that line to a memory file.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_2.jpeg" alt="Illustration of CLAUDE.md as the project's rulebook that travels with the repo, guiding behavior without enforcement." />
  <figcaption>Figure 2: CLAUDE.md — the project's rulebook that travels with the repo; it guides, it does not enforce.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.3 settings.json — The Control Panel

- **settings.json** is the **structured (JSON) control panel** for Claude Code: permissions, environment, model, hooks, MCP/plugin enablement.
- Framing: **"what Claude should KNOW" = CLAUDE.md** (prose) · **"what Claude CAN DO" = settings.json** (machine-readable).
- **Edit settings**: the `/config` command opens an interactive menu to change settings (theme, editor mode, model, etc.); `/status` shows which settings files are active; you can also edit `.claude/settings.json` directly and Claude Code reloads on save.
- **Settings precedence** (highest → lowest):
  - **Enterprise managed policy** (`managed-settings.json`, system-wide, not overridable)
  - **Command-line arguments**
  - **`.claude/settings.local.json`** — personal project settings, auto-gitignored
  - **`.claude/settings.json`** — shared project settings, checked in
  - **`~/.claude/settings.json`** — user settings, all projects
- **Common blocks**: `permissions` (`allow` / `ask` / `deny` rules, `defaultMode`, `additionalDirectories`), `env` (vars injected into every session), `model` (default model override), `hooks` (shell commands on lifecycle events), `enabledPlugins`, `enableAllProjectMcpServers` / `enabledMcpjsonServers`, `apiKeyHelper`, `outputStyle`, `statusLine`, `includeCoAuthoredBy`, `cleanupPeriodDays`.
- **Don't confuse the files**: `settings.json` = Claude Code behaviour/permissions · `.mcp.json` = project-scoped MCP server definitions (checked in) · `~/.claude.json` = per-user Claude Code state (MCP servers, history), **not** the settings file.
- **Keep secrets out** of settings.json — reference a secret manager via `env` / `apiKeyHelper`, never literal API keys; version the file in Git alongside CLAUDE.md.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_3.jpeg" alt="Comparison diagram of settings.json as the machine control panel versus CLAUDE.md as prose instructions." />
  <figcaption>Figure 3: settings.json — the machine control panel: what Claude CAN DO vs. what CLAUDE.md says Claude should KNOW.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.4 Pinning the Model Version

- **Alias vs. snapshot**: an alias such as `claude-sonnet-4-5` (or an "auto/latest" selector) **points at the newest snapshot and moves over time**; a **dated snapshot** such as `claude-sonnet-4-5-20250929` is **immutable**.
- **Why it matters**: on an alias, a model upgrade can **change behaviour with no code change** — silent regressions. (SDLC lecture: "the model can change under you" — pinning is the fix.)
- **Production rule**: **pin the exact dated snapshot you ran your evals against**. Aliases are fine for local experimentation / low-stakes dev where staying current matters more than stability.
- **Where you set it**: `model` in `.claude/settings.json`, the `--model` CLI flag, the `ANTHROPIC_MODEL` env var, or the `model` parameter on each Messages API request.
- **Deprecation & migration**: Anthropic publishes deprecation and retirement dates; requests to a **retired** snapshot start failing. Migrate deliberately — freeze an eval set, run the new model against it, diff behaviour, cut over, then **re-pin** to the new dated snapshot.
- **Externalise the value**: keep the model ID (and `temperature`, `max_tokens`, …) in **config, not hard-coded** in source, so a change is one reviewed diff.
- **Per-environment config**: separate dev / staging / prod settings, each with its own key, spend limits, and model pin.
- Current tiers for reference: **Claude Opus 5**, **Claude Sonnet 5**, **Claude Haiku 4.5** (`claude-haiku-4-5-20251001`), **Claude Fable 5**.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_4.jpeg" alt="Timeline showing how model aliases drift to newer versions over time while pinned dated snapshots remain immutable." />
  <figcaption>Figure 4: Pin the model version — "latest" drifts under you; a pinned dated snapshot does not.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.5 Versioning Prompts and Plugins

- **Prompts are code**: a prompt edit is a **behaviour change and a deploy**. Keep system prompts / templates in the repo, review them in PRs, tag versions — so you can **diff what changed and roll back** a change that hurt quality.
- **Tie prompt versions to evals**: record which prompt version produced which eval score; never ship a prompt change without re-running the eval set.
- **Anthropic Console** prompt tooling (generate / improve / test, saved prompt versions) supports this, but the **source of truth for a production app is your version control**.
- **Plugins are dependencies**: a plugin **bundles** slash commands, subagents, hooks, MCP servers, and skills. Track **which plugins are installed and at which version**, exactly like any package dependency.
- **Where installs are recorded**: `enabledPlugins` in settings.json — a `"marketplace-name": ["plugin-name"]` map; marketplaces are added with `/plugin marketplace add <repo>` and described by `.claude-plugin/marketplace.json`. Use **`extraKnownMarketplaces`** in `.claude/settings.json` to register team-wide or org-wide plugin marketplaces so the whole team auto-discovers plugins without manual `/plugin marketplace add` steps.
- **Plugin manifest** — `.claude-plugin/plugin.json`: `name`, `version` (semver), `description`, plus optional component paths (`commands`, `agents`, `hooks`, `mcpServers`).
- **Pin plugin / marketplace versions**: point a marketplace at a specific **git tag or commit** rather than a moving branch, so a teammate's `plugin update` can't silently change behaviour.
- **Migrations run side-by-side**: feature-flag the new prompt / plugin / model, run old and new in parallel, compare, then cut over.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_5.jpeg" alt="Diagram illustrating version control for prompts and plugin dependencies with rollback capability." />
  <figcaption>Figure 5: Version your prompts and plugins — roll back a change that hurt quality; track plugin dependencies and versions.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

### 2.6 Key Takeaways

- **Configuration = the settings around your app**, not the code: instructions (CLAUDE.md), machine settings (settings.json), pinned versions (model, prompts, plugins).
- **CLAUDE.md = what Claude should KNOW; settings.json = what Claude CAN DO.** Both are layered (enterprise → user → project → local) and both live in **Git**.
- **CLAUDE.md guides; it does not enforce** — enforcement is permissions and hooks.
- **Pin the model to a dated snapshot in production**; move to a new version on purpose, then re-test and re-pin.
- **Treat prompts as code** — version control, review, roll back, tie to eval results.
- **Treat plugins as dependencies** — track which ones and which versions, pin them, feature-flag migrations.
