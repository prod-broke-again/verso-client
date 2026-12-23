# Getting Started

Verso is a local-first AI workspace for development: a desktop app (Windows and macOS), an Android companion, and the `verso` terminal client.

## 1. Installation

Latest builds are published on [Releases](https://github.com/prod-broke-again/verso-client/releases).

| Platform | File | Notes |
| :--- | :--- | :--- |
| Windows x64 | `Verso_<version>_x64-setup.exe` | Not signed with a Microsoft certificate. If SmartScreen warns, choose **More info** → **Run anyway**. |
| macOS (Apple Silicon) | `Verso_<version>_aarch64.dmg` | Ad-hoc signed and not notarized. Move Verso to Applications; if Gatekeeper blocks it, allow it in **Privacy & Security** or run `xattr -dr com.apple.quarantine /Applications/Verso.app`. |
| Android (ARM64) | `Verso_<version>_aarch64.apk` | Distributed outside Google Play. Allow installing from your browser or file manager when prompted. |
| Linux / iOS | — | Prebuilt desktop/iOS builds are not currently published. Standalone CLI archives may be published for Linux. |

## 2. First Launch Without an Account

A Verso account is **not required** for local use: chats, projects, and history stay in a local SQLite database on your machine. Model requests go directly to your chosen provider.

You only need an account if you want to:
- sync chats across devices;
- enable Vault sync for encrypted API key synchronization;
- connect the Android companion to a desktop Work session.

## 3. Connecting an AI Provider

Open **Settings → Providers** and add a profile:

- **OpenAI** — add your API key and enable desired models (e.g., GPT-5).
- **Anthropic** — API key for Claude (Sonnet, Opus, Haiku).
- **Google Gemini** — Google AI Studio / Gemini API key.
- **DeepSeek** — DeepSeek API key.
- **OpenRouter** — a single key for multiple upstream providers.
- **Ollama** — local URL (default `http://127.0.0.1:11434`), runs completely without cloud keys.
- **OpenAI-compatible API** — any compatible endpoint with a custom `Base URL` and key.

For each model, you can toggle visibility in the composer picker and choose a Reasoning Effort level when supported.

## 4. Your First Work Session

1. Create a project (**Projects → New Project**) and attach one or more repository folders.
2. Start a **New Chat** in **Work** mode.
3. Choose a model and reasoning effort if needed.
4. Reference files with `@path/to/file` or describe the task in plain language.
5. Review progress, inline diffs, and command output in the timeline, and roll back via checkpoints (`/undo`) if needed.

## Next Steps

- [Desktop & Agents](desktop-and-agents.md) — Chat/Work modes, Plan Mode, subagents, MCP, Hooks, and Skills.
- [Browser & Browser Bridge](browser-bridge.md) — built-in CDP browser and Chrome/Edge extension.
- [Android Companion](android-companion.md) — QR pairing and P-256 biometric approvals.
- [CLI & TUI](cli-and-tui.md) — `verso tui`, slash commands, and headless mode.
- [Privacy & Security](privacy-and-security.md) — honest data flow and guardrail boundaries.
