# CLI & TUI (`verso`)

The `verso` terminal client exposes the same agent core directly in your shell — either as an interactive full-screen TUI or in headless mode for scripts and CI.

## Interactive Mode (`verso tui`)

Run `verso tui` (or simply `verso` inside a project directory).

### Useful Slash Commands

| Command | Purpose |
| :--- | :--- |
| `/effort` | Quickly pick the reasoning effort level for the current model. |
| `/subagents` | Inspect active and completed subagents (`explore` / `coder`). |
| `/btw` | Ask a brief side question without polluting the main task context. |
| `/review` | Review current repository changes. |
| `/recap` | Local summary of the current session from history (0 LLM tokens). |
| `/doctor prompt-audit` | Audit local instruction files and system rules (0 LLM tokens). |
| `/undo` | Roll back to the previous checkpoint. |

### Approvals & Navigation

- Sensitive or protected actions open a compact approval card with quick keys: **`y`** (allow once), **`a`** (allow for session / allowlist), and **`n`** (deny).
- Tool outputs and diffs collapse neatly so small terminals stay readable.

## Headless Mode & Automation

- **`verso -p "<task>"`** — run a single task without the interactive UI and exit with a status code.
- **`verso -p "/recap"`** and **`verso -p "/doctor prompt-audit"`** — deterministic local commands (0 LLM tokens).
- **`--output-format stream-json`** — streaming JSON events for orchestrators and scripts.
- **`verso mcp`** — expose an MCP interface for external clients.
- **`verso daemon`** — background host daemon for remote connections and task queues.
