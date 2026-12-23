# Desktop & Agents

Verso combines a regular AI chat with an autonomous coding agent that operates on your local repositories.

[Walk through a Work session with recordings and screenshots](work-session.md)


## Chat Modes

- **Standalone Chat** — a regular conversation with no project attached. Supports image and PDF attachments as well as voice input via a configured STT provider.
- **Project Chat** — a conversation with project context (memory rules, project instructions, file structure) without direct repository edits.
- **Work Session** — the agent works in your local project folder: reads and edits files, searches code, runs shell commands, uses Git, and can delegate subtasks to subagents.

## Plan Mode

In Plan Mode, the agent explores the codebase first and saves a structured plan (`save_plan`) before making destructive changes. The plan opens in a right-hand panel so you can review steps and approve execution.

## Checkpoints & `/undo`

Before editing files in a Work session, Verso creates shadow checkpoints:
- a compact `ChangesCard` summarizes modified files with `+added / -removed` line counts;
- clicking opens an inline diff with syntax/line highlighting;
- rolling back or running `/undo` restores project files to a selected checkpoint without losing your conversation history.

## Background Jobs (`job_id`)

Long-running commands (such as `cargo test`, `npm run build`, or full builds) can be moved to the background with **Move to background**:
- the agent receives a `job_id` without blocking the conversation;
- running jobs appear in the `BackgroundJobsBar` above the composer with elapsed time, status, and quick stop;
- completion status and tail output are reported back into the session.

## Subagents

The agent can run child agents in parallel and display their progress in the **AgentsPanel**:

- **`explore`** — read-only codebase researcher (search, file reads, context gathering).
- **`coder`** — implementation agent working in an isolated Git worktree (`verso/coder-*`) to avoid conflicting with your main working tree before review.
- **`fork`** — branches off the current session context to test a hypothesis or alternate approach independently.

Each subagent reports live status, elapsed time, and token usage.

## Agent Extensions

- **MCP servers** — connect external tools over the Model Context Protocol in **Settings → MCP**.
- **Hooks** — custom scripts triggered on agent lifecycle events (**Settings → Hooks**).
- **Skills** — reusable instruction packs and workflows (**Settings → Skills**).
- **Project memory** — persistent project rules automatically included in Work sessions.
