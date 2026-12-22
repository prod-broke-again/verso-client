# Desktop Harness: Modes, Checkpoints, Background Jobs & Subagents

[← Back to Overview](../../README.en.md) · [Русская версия](../ru/harness-and-agents.md)

Verso's desktop workspace is engineered as a controllable local harness around real repositories rather than a thin chat wrapper.

---

## 1. Session Modes: Chat, Work, and Plan Mode

- **Chat** — lightweight conversation without filesystem or shell tools (optional web search via Gemini, Tavily, Brave, DuckDuckGo, or DeepSeek). Threads can live standalone or inside a project, and can be moved freely via **Move to project…**.
- **Work** — full repository agent equipped with read-before-edit file mutations, project search, repository map, shell execution, Git awareness, browser automation, and subagent delegation.
- **Plan Mode (`Agent / Plan`)** — an enforced architectural phase inside Work threads. While switched to **Plan**, all mutating file and shell calls are blocked by the Rust core: the agent can only inspect code, ask clarifying questions via `ask_user` cards, and save a structured Markdown plan. Only the user can switch the session back to **Agent**.

---

## 2. Shadow Checkpoints & Safe Rollback

Verso never litters your working `.git` history with temporary commits. Instead, each workspace gets an **isolated shadow checkpoint store** (up to 100 automatic snapshots with rotation, excluding `.env` and secrets):

- snapshots are captured automatically before file edits/deletions and non-read-only shell commands;
- the **Changes** card and right-hand inspector render line-by-line diffs across single or multi-folder workspaces;
- `/undo` (or picking an earlier checkpoint) restores files cleanly;
- editing and resending an earlier user message optionally rolls workspace files back to that exact turn.

---

## 3. Non-Blocking Background Commands

When the agent starts a long build, dev task, or test suite:
- click **Move to background** right on the running command card (commands also background automatically when flagged by the agent or after 300 seconds);
- the process receives a `job_id` and moves into the collapsible background jobs bar above the composer with separate `stdout` and `stderr` views;
- your chat unblocks immediately so you can keep working;
- with **Auto-continue** enabled, the exit code and output tail are injected cleanly back to the agent once the thread is free.

---

## 4. Parallel Subagents & `coder` Verification

With multi-agent support enabled, the primary agent can delegate work across three specialized roles tracked live in the right-hand **Agents** panel:

| Subagent | Role | Guardrails & Guarantees |
| :--- | :--- | :--- |
| **`explore`** | Fast read-only scout running at low reasoning effort (up to 3 in parallel). | 20k token budget, read/search tools only — keeps raw file dumps out of your main context window. |
| **`fork`** | Context-inheriting branch that reuses the parent thread's history and prompt cache. | Strictly read-only tools for deep parallel hypothesis checking. |
| **`coder`** | Autonomous worker (up to 3 in parallel) running in an **isolated `git worktree`** (`verso/coder-*`). | 180k token budget with `continue`/`resume`. The harness verifies the coder's written report against the actual `git diff` and executed checks, and **never auto-merges** blindly into your branch. |

If a subagent inspects local images or screenshots during its run, up to 4 unique images are automatically forwarded back to a vision-capable parent model.

---

## 5. Extensibility: MCP, Hooks, Skills & Project Memory

- **Project instructions:** automatically loads `AGENTS.md`, `CLAUDE.md`, modular `.verso/rules/*.mdc` rules, `.versoignore`, and topic-based project memory.
- **MCP servers:** connects to `stdio` and `Streamable HTTP` servers configured in `~/.verso/mcp.json` or project-level `.verso/mcp.json` (project configs require hash-verified approval; per-tool `allow | ask | deny` policies).
- **Hooks:** command hooks in `.verso/hooks.json` across 8 lifecycle events (`PreToolUse`, `PostToolUse`, `SessionStart`, `UserPromptSubmit`, `Stop`, `PreCompact`, `PostCompact`, `InstructionsLoaded`). Hooks follow a tighten-only security model.
- **Skills & custom commands:** reusable `SKILL.md` skills under `.verso/skills/` or `.claude/skills/` (invoked automatically or via `/<skill-name>`), plus custom Markdown commands in `.verso/commands/*.md`.
- **Context management:** live token indicator with manual `/compact` and an interactive `/autocompact` threshold editor.
