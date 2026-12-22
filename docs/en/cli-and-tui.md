# Verso CLI & Interactive TUI

[← Back to Overview](../../README.en.md) · [Русская версия](../ru/cli-and-tui.md)

The standalone `verso` binary shares the exact same Rust engine and local SQLite database as the desktop app: start a session in the GUI and resume it in your terminal (`verso --continue`), or vice versa.

---

## 1. Interactive Terminal UI (`verso` / `verso tui`)

Extract `verso` from the release archive (`verso-cli-<version>-windows-x64.zip`) into a folder on your `PATH` and run it inside any project directory with no arguments to open the full-screen workspace:

```bash
cd /path/to/project
verso
```

### Key Slash Commands in TUI
- `/model` and `/effort` — switch models and reasoning depth (`off`, `low`, `medium`, `high`, `xhigh`, `auto`) on the fly.
- `/mode` — toggle between repository `work` mode and pure `chat`.
- `/btw <question>` — ask a quick side question in an isolated overlay without adding clutter to your main session history.
- `/review` — review uncommitted repository changes (also available directly from the shell via `verso review --uncommitted` or `verso review --base main`).
- `/subagents` (or `/agents`) — inspect active subagents and send follow-up instructions.
- `/sessions` and `/projects` — jump across saved sessions and projects.
- `/recap` — instant local summary of the current session (0 tokens).
- `/doctor prompt-audit` — zero-token breakdown of system prompt size, active rules, and tool schemas.
- `/compact` — summarize and compact conversation context.

Respond to command approval cards in TUI with `y` (allow once), `a` (save to allowlist — disabled for high-risk actions), or `n` (deny).

---

## 2. Headless Automation (`verso -p`)

Use `-p` (`--print`) for scripts, CI pipelines, and multi-agent orchestration:

```bash
# Read-only codebase audit
verso -p "Find N+1 query bottlenecks in the billing module" \
  --permission-mode read-only \
  --effort high

# Scoped autonomous execution with streaming NDJSON events
verso -p "Fix the failing auth test and verify the build" \
  --permission-mode allowlist \
  --output-format stream-json \
  --output-last-message ./last-report.md
```

Useful headless flags:
- `--permission-mode read-only | allowlist | ask` — non-interactive security policy;
- `--output-format text | json | stream-json` — live structured events for reasoning, tool calls, subagent progress, and token usage;
- `--output-schema <file.json>` — enforce a JSON Schema on the final response;
- `--resume <session_id>` / `--continue` / `--ephemeral` — session lifecycle control;
- `--max-turns <N>` and `--allowed-tools <list>` — bound execution depth and tool surface;
- `verso mcp` — run Verso itself as an stdio MCP server for external tools.
