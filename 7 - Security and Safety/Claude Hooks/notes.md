## Claude Hooks

- 1.1 What Claude hooks are and why they matter for safety
- 1.2 Hook lifecycle events
- 1.3 PreToolUse hooks — validation and blocking destructive actions
- 1.4 PostToolUse hooks — output handling, logging, auto-formatting
- 1.5 Other guardrail-relevant events
- 1.6 Hooks vs. prompt instructions — determinism
- 1.7 Hook configuration in settings.json
- 1.8 Hook input and output protocol
- 1.9 Security considerations for hooks themselves
- 1.10 Hooks in the Defence-in-Depth model
- 1.11 Common guardrail hook patterns

### 1.1 What Claude hooks are and why they matter for safety

- **Hook**: a user-defined command Claude Code runs automatically at a fixed point in the agent lifecycle. Configured in `settings.json`, not in the prompt. Usually a shell command; can also be an HTTP call, an MCP tool call, or an LLM prompt/agent evaluation.
- **Core value — determinism**: A hook is application code that runs every time its event fires, regardless of what the model "decides." A system-prompt or `CLAUDE.md` instruction is only a request the model usually — but not always — honours.
- **Guardrail role**: hooks convert a safety policy from "the model was told not to" into "the tool call is physically blocked" or "the audit record is physically written." Probabilistic compliance becomes guaranteed enforcement.
- **Signal that a hook is required**: the requirement says must, always, never, without exception, every time, cannot be bypassed, or regardless of prompt.
- **When a prompt instruction is the right tool instead**: advisory/style/tone guidance, best-effort preferences, or anything needing the model's judgement.
- **Scope**: Hooks are defined for Claude Code (also surfaced through the Claude Agent SDK). They are separate from, and complementary to, the permission system and `permissions.deny` rules.

### 1.2 Hook lifecycle events

- Pick the event that sits before the risk (to block) or after the action (to verify, log, or clean up).
- **Guardrail-critical events — know these well**:
  - **PreToolUse**: fires before a tool call executes; can block. Inspect `tool_name` + `tool_input`, then allow/deny/ask. Stops `rm -rf`, writes to protected paths, commits to protected branches, DB deletes with no `WHERE`, secret exfiltration.
  - **PostToolUse**: fires after a tool call succeeds (result available, before Claude reacts); does not block the call (it already ran) but can add context, replace the output shown to Claude, or mark the result blocked. Use for audit logging, auto-format/lint after edits, output validation.
  - **UserPromptSubmit**: fires when the user submits a prompt, before Claude sees it; can block. Scan input for secrets/PII, inject standing context every turn, reject a non-compliant request. Its stdout (exit 0) is injected into Claude's context.
  - **Stop / SubagentStop**: fires when Claude (or a subagent) finishes responding; can block (force it to keep working). Run the test suite, verify completion criteria, block "done" until state is valid. `stop_hook_active` flag guards against infinite loops.
  - **SessionStart / SessionEnd**: session begins/resumes, or ends. Load conventions/check correct branch at start; flush audit logs/remove temp credentials/cleanup at end. SessionEnd hooks share a small total time budget — keep them fast.
  - **PreCompact**: before context compaction. Snapshot must-keep facts before transcript detail is compressed away.
  - **Notification**: when Claude Code emits a notification (permission prompt, idle, etc.). Route alerts to Slack/email/paging.
- **The full event set is large** (~30+ events in current Claude Code). Beyond the seven above, events group roughly as: per-tool (`PostToolUseFailure`, `PostToolBatch`, `PermissionRequest`, `PermissionDenied`), per-turn (`UserPromptExpansion`, `StopFailure`), agent/task (`SubagentStart`, `TaskCreated`, `TaskCompleted`, `TeammateIdle`), context/config (`InstructionsLoaded`, `ConfigChange`, `CwdChanged`, `DirectoryAdded`, `FileChanged`), model/compaction (`PostCompact`, `PreModelSwitch`, `PostModelSwitch`), worktree (`WorktreeCreate`, `WorktreeRemove`), MCP elicitation (`Elicitation`, `ElicitationResult`), plus `Setup` and `MessageDisplay`. For the exam, the seven guardrail-critical events are what matters; the rest are breadth.
- **Events that can block the underlying action**: PreToolUse, UserPromptSubmit, UserPromptExpansion, Stop, SubagentStop, PostToolBatch, TaskCreated, TaskCompleted, TeammateIdle, ConfigChange, WorktreeCreate, PreModelSwitch.
- **Cannot block**: PostToolUse, PreCompact, SessionStart, Notification, PermissionRequest/Denied.

### 1.3 PreToolUse hooks — validation and blocking destructive actions

- **Firing point**: after Claude proposes a tool call, before it runs. Hook receives the tool name and full arguments on stdin.
- **Outcomes**: exit `0` + `permissionDecision: "allow"` runs without prompting; `"deny"` (equivalently exit `2`) blocks the call and returns reason to Claude; `"ask"` falls through to the normal permission prompt.
- **`matcher`** narrows the hook to specific tools: `"Bash"`, `"Edit|Write"`, `"*"` or omitted for all, `"mcp__<server>__<tool>"` or regex for MCP tools. The **`if`** field narrows further by argument using permission-rule syntax: `"Bash(rm *)"`, `"Edit(*.env)"`.
- **Canonical guardrail patterns**:
  - Block dangerous shell — match `Bash`, deny `rm -rf`, `git push --force`, `sudo`, `curl … | sh`, disk formatting.
  - Protect paths — match `Edit|Write`, deny if `file_path` is outside an allowlist (`src/`, `docs/`, `tests/`) or hits a denylist (`.env`, `.git/`, `*.pem`, lockfiles, CI config, `infra/prod/`).
  - Protect branches — match `Bash`, deny `git commit`/`push` when the current branch is `main` or `release/*`.
  - Enforce query safety — match the DB tool, deny `DELETE`/`UPDATE` with no `WHERE`.
  - Block secret exfiltration — deny `WebFetch`/`Bash` calls whose args/body contain values matching secret patterns.
  - Require human approval — return `"ask"` for a high-risk class so a person must confirm.
- **Why PreToolUse beats a prompt rule**: the model cannot skip it, misread it, or be argued out of it by a crafted or injected prompt.

### 1.4 PostToolUse hooks — output handling, logging, auto-formatting

- **Firing point**: after the tool ran successfully; result available; Claude has not reacted. Input includes `tool_name`, `tool_input`, `tool_response`.
- **Cannot un-run the tool**, but can: add context for Claude (`additionalContext`), replace the output Claude sees (`updatedOutput`), or mark the result blocked so Claude must address it.
- **Canonical patterns**:
  - **Deterministic audit log**: append `{timestamp, tool, args, files touched, user}` to an audit trail after every write/exec. Satisfies "every change must be recorded, no exceptions."
  - **Auto-format / lint**: after `Edit|Write` on code, run prettier/black/gofmt/`eslint --fix` so the model cannot leave unformatted code.
  - **Post-edit validation**: run a type-check or fast test after edits; feed failures back via `additionalContext`.
  - **Secret redaction**: sanitize tool output before it is logged.
- **Contrast**: PreToolUse = prevent; PostToolUse = react/record/clean up.

### 1.5 Other guardrail-relevant events

- **UserPromptSubmit**: stdout on exit 0 is injected into Claude's context (a property shared with `SessionStart`, `UserPromptExpansion`, `PostModelSwitch`). Guarantee standing context every turn ("prod deploy freeze in effect", "you are on branch X"). Can `deny` to reject a prompt outright (e.g. it contains a live credential).
- **Stop / SubagentStop**: gate completion. Block "I'm done" until tests pass or all items processed. Guard against infinite loops with `stop_hook_active`.
- **SessionStart**: load project conventions, check the correct branch is out, set environment — deterministically, every session.
- **SessionEnd**: flush audit logs, remove temp credentials, cleanup worktrees (fast — shared time budget).
- **PreCompact**: snapshot must-keep facts before the transcript is compacted and detail is lost.

### 1.6 Hooks vs. prompt instructions — determinism

- **Prompt instruction** ("Always run the linter before committing") — probabilistic. Followed most of the time. Fails under confusion, long context, prompt injection, or the model simply choosing otherwise.
- **Hook** (PostToolUse runs the linter) — deterministic. Runs on 100% of matching events. Not part of the model's decision space.
- **Decision rule**: requirement says must/always/never/without exception/cannot be bypassed → **hook**. Requirement is guidance/preference/judgement → prompt or `CLAUDE.md`.
- **Classic exam distractor**: "add a line to the system prompt or `CLAUDE.md` telling Claude never to …" when the scenario demands a guarantee. Wrong precisely because prompt compliance is not guaranteed. Documentation, code review, and "training the team" are likewise not enforcement.

### 1.7 Hook configuration in settings.json

- **Shape**:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/block-rm.sh", "timeout": 30 }
        ]
      }
    ]
  }
}
```
- `hooks.<EventName>` → array of matcher groups; each group = `{ matcher, hooks: [ … ] }`; each hook entry = `{ type, command|url|server+tool|prompt, …, timeout }`.
- **`type`**: `command` (shell — most common for guardrails), `http` (POST JSON to a URL), `mcp_tool` (invoke an MCP tool), `prompt` or `agent` (an LLM evaluates).
- **`matcher`**: `"*"` or omitted = all; `"Edit|Write"` = exact names; anything with regex metacharacters = unanchored regex. The field it matches depends on the event (tool name for tool events, session source for `SessionStart`, filename for `FileChanged`, …).
- **`if`**: extra argument-level filter using permission-rule syntax — `"Bash(git push *)"`, `"Write(**/*.env)"`.
- **`timeout`**: seconds, per hook command (default ~600 for `command`; shorter for `prompt`/`agent`).
- **`args`**: array → runs the script via exec (no shell) — safer against injection than a single big `command` string.
- **`disableAllHooks: true`** is the kill switch; **`allowManagedHooksOnly`** (admin) restricts execution to policy-defined hooks.
- **Where hooks live (scope + trust)**:
  - `~/.claude/settings.json`: all your projects (not committed)
  - `.claude/settings.json`: this project, whole team (committed)
  - `.claude/settings.local.json`: this project, just you (not committed, gitignored)
  - Enterprise managed policy settings: org-wide, admin-set (committed by admin)
  - Plugin `hooks/hooks.json`, skill/subagent frontmatter: while that plugin/skill is active (committed)
- **Snapshot at startup**: the hook config is captured when the session starts. Editing `settings.json` mid-session does not silently change what runs — a safety property that stops a malicious file edit from installing a live hook. Use `/hooks` to view what is active.

### 1.8 Hook input and output protocol

- **Input — JSON on stdin**: Common fields: `session_id`, `transcript_path`, `cwd`, `permission_mode`, `hook_event_name` (plus `prompt_id`; `agent_id` / `agent_type` inside subagents). Event-specific: tool events add `tool_name`, `tool_input`, `tool_use_id` (+ `tool_response` for PostToolUse); `UserPromptSubmit` adds `prompt`; `SessionStart` adds the source. `$CLAUDE_PROJECT_DIR` and similar are also available as env vars.
- **Output — two channels**:
  - **Exit code**:
    - `0` = success. stdout is generally not shown to Claude — except `UserPromptSubmit`, `UserPromptExpansion`, `SessionStart`, `PostModelSwitch`, where stdout is injected into context.
    - `2` = blocking error. Blocks the action where the event supports it; stderr (or the JSON reason) is the message. For PreToolUse this cancels the tool call and tells Claude why.
    - any other non-zero = non-blocking error. stderr shown to the user; the action proceeds. (Exception: `WorktreeCreate` aborts on any non-zero exit.)
  - **Structured JSON on stdout (with exit 0)** — finer control than exit codes:
    - Common: `continue` (false → Claude stops entirely), `stopReason`, `suppressOutput`, `systemMessage`.
    - **PreToolUse**: `hookSpecificOutput.permissionDecision` = `"allow"` | `"deny"` | `"ask"` (current docs also show `"block"`), plus `permissionDecisionReason`. Legacy form: top-level `decision: "approve"` | `"block"`.
    - **PostToolUse**: `hookSpecificOutput.additionalContext` (text for Claude), `updatedOutput` (replace tool output); or `decision: "block"` + `reason`.
    - **UserPromptSubmit**: `additionalContext` to inject; `permissionDecision: "deny"` + reason to reject the prompt.
    - **Stop / SubagentStop**: `decision: "block"` + `reason` forces Claude to continue working.
- **Multiple hooks on one event**: every matching hook runs in parallel, each gets the same stdin. Outcomes are aggregated — most restrictive wins (any `deny` / exit 2 blocks); all `additionalContext` strings are concatenated. Order is non-deterministic — don't have two hooks mutate the same thing.

### 1.9 Security considerations for hooks themselves

- **Hooks run arbitrary commands with the full permissions of the user running Claude Code.** No sandbox, no per-run confirmation. Same filesystem, env-var, credential, and network access as that user.
- **Threat**: a malicious or sloppy hook can read `~/.ssh`, exfiltrate `.env`/API keys, wipe files, inject a backdoor, or `curl … | sh`. A hook committed in a repo's `.claude/settings.json` runs on your machine when you clone and use it.
- **Anthropic's stated safeguards / best practices**:
  - Review every hook before enabling it, exactly as you would a script added to `.bashrc`. Be especially wary of hooks in untrusted repos.
  - Validate & sanitize input — parse the JSON with `jq`, don't string-munge; never trust `tool_input.file_path` / `.command`.
  - Always quote shell variables — `"$VAR"`, `"$CLAUDE_PROJECT_DIR"`. Unquoted values word-split and glob-expand (injection).
  - Block path traversal (`..`), use absolute paths, normalise separators on Windows.
  - Skip sensitive files — never read/log/modify `.env`, `.git/`, keys, tokens.
  - Prefer `args: []` (exec form) over one large shell string.
  - Least privilege — the hook does only its one job; use `if` to scope tightly.
  - Config is snapshotted at startup, so a mid-session edit to `settings.json` does not take effect immediately.
  - **`allowManagedHooksOnly`** / managed policy settings let an org force-limit hooks to admin-approved ones; **`disableAllHooks`** is the kill switch.
  - Anthropic's guidance: prefer permission rules for hard access control; use hook denials as defence-in-depth, not the only lock.
  - In shared/CI environments, control who can write the hook config files.

### 1.10 Hooks in the Defence-in-Depth model

- Hooks are one layer among several; each layer catches what the previous one misses:
  - **Guidance**: `CLAUDE.md` / system prompt. Advisory only, no enforcement.
  - **Scope limiting**: permission rules / `permissions.deny` / tool allowlists. Decide which tools exist for the agent (coarse; "bash can slip past").
  - **Deterministic enforcement**: hooks. Decide what those tools may do and what must happen around them.
  - **Containment**: OS sandbox, container, network-egress limits, non-prod credentials. Bound the blast radius.
  - **Human approval**: permission prompts / returning `"ask"` for high-risk actions. `--dangerously-skip-permissions` removes this safety net.

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

<figure>
  <img src="image_1.jpeg" alt="The Defence-in-Depth enforcement ladder from the Domain 7 deck showing hooks as the enforce layer" />
  <figcaption>Figure 1: The Defence-in-Depth enforcement ladder from the Domain 7 deck. Hooks are the "enforce" layer — inspect and hard-block an action — stacked above advisory CLAUDE.md guidance and coarse permission blocks ("bash can slip past"), and below the OS sandbox that contains what runs; a human approves the riskiest actions via the permission prompt.</figcaption>
</figure>

<div style="border-top: 2px solid blue; margin: 1em 0;"></div>

- **Hooks vs. permissions**: permissions answer "can the agent call Write at all?"; hooks answer "where can it write, and what runs afterwards?" Permissions are a coarse gate; hooks are programmable policy (content of a command, cross-field rules, side effects like logging/formatting). Docs recommend permissions as the primary hard control and hooks to add checks permissions can't express.
- **Hooks vs. prompts**: prompts guide, hooks enforce. Never rely on a prompt for a "must/never" safety property.
- **Complementary, not redundant**: a robust Claude app uses the prompt for intent, permissions to shrink the tool surface, hooks to enforce the non-negotiables and record everything, the sandbox to contain a failure, and human approval at the top for the rare irreversible action.

### 1.11 Common guardrail hook patterns

| Goal | Event | Sketch |
|---|---|---|
| Never delete recursively | PreToolUse `Bash` | deny if `command` matches `rm -rf` / `rm -r` |
| Never touch prod infra / secrets | PreToolUse `Edit\|Write` | deny if `file_path` ∈ denylist (`.env`, `infra/prod/**`, `*.pem`) |
| No direct commits to `main` | PreToolUse `Bash` | deny `git commit` / `push` when branch == `main` |
| No DB delete without `WHERE` | PreToolUse (db tool) | deny if SQL lacks `WHERE` |
| Every write is audit-logged | PostToolUse `Edit\|Write\|Bash` | append record to audit file |
| Code always formatted | PostToolUse `Edit\|Write` | run formatter on `file_path` |
| No secrets in user prompts | UserPromptSubmit | scan `prompt`, `deny` on match |
| Not "done" until tests pass | Stop | run tests, `decision:"block"` on failure |
| Standing context every turn | UserPromptSubmit / SessionStart | echo context to stdout (injected) |
| Alert on risky permission prompts | Notification | forward to Slack |
