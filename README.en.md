<p align="center">
  <a href="https://versocode.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.png">
      <img alt="Verso Code" src="assets/logo-light.png" height="50">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Local-first AI agent harness on your hardware — desktop workspace, terminal TUI, browser bridge, and biometric Android remote control.</strong>
</p>

<p align="center">
  <a href="https://github.com/prod-broke-again/verso-client/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/prod-broke-again/verso-client?style=flat-square&label=release&color=6FE3B4&labelColor=121418"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Android-1E232A?style=flat-square&labelColor=121418">
  <img alt="Architecture" src="https://img.shields.io/badge/architecture-Local--First%20%C2%B7%20BYOK%20%C2%B7%20Rust-1E232A?style=flat-square&labelColor=121418">
  <a href="https://versocode.tech"><img alt="Website" src="https://img.shields.io/badge/live%20preview-versocode.tech-6FE3B4?style=flat-square&labelColor=121418"></a>
</p>

<p align="center">
  <a href="README.md">Русский</a> &nbsp;·&nbsp;
  <strong>English</strong> &nbsp;·&nbsp;
  <a href="https://github.com/prod-broke-again/verso-client/releases/latest">Download</a> &nbsp;·&nbsp;
  <a href="#guides">Guides</a> &nbsp;·&nbsp;
  <a href="https://versocode.tech">Interactive Preview</a>
</p>

---

**Verso** unites a desktop workspace, a terminal client (`verso` TUI / CLI), a browser automation bridge, and an Android companion app on top of a single Rust core. Bring your own provider API keys (BYOK): model requests go directly from your device to the provider, the agent works in your local repository behind automatic checkpoints and approval guardrails, and you can follow live runs or sign sensitive command approvals with biometrics from your phone.

> [!NOTE]
> This repository publishes prebuilt installers, user guides, and release notes (source code is closed). Explore an interactive UI preview at **[versocode.tech](https://versocode.tech)**.

---

## Download

Grab the latest installers from **[Releases](https://github.com/prod-broke-again/verso-client/releases/latest)**:

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows x64** | `Verso_<version>_x64-setup.exe` | Desktop app + auto-updater. Unsigned (SmartScreen: *More info → Run anyway*). |
| **macOS Apple Silicon** | `Verso_<version>_aarch64.dmg` | M1–M4 Macs (`arm64`), ad-hoc signed and not notarized (no Intel Mac build). |
| **Android ARM64** | `Verso_<version>_aarch64.apk` | Remote companion & standalone chat client (Android 7.0+, outside Google Play). |
| **Verso CLI / TUI** | `verso-cli-<version>-windows-x64.zip` | Standalone terminal TUI and headless CLI for Windows x64. |
| **Linux / iOS** | — | Public builds for Linux and iOS are not published yet. |

---

## What's Inside the Harness

- **Desktop Workspace (Windows & macOS):** `Chat`, `Work`, and strict `Plan Mode` (locks out mutating tools until you approve a Markdown plan), multi-folder projects, one-click **backgrounding** for long builds/tests without blocking chat, and **shadow checkpoints** for instant file rollback (`/undo`) without polluting your `.git`.
- **Parallel Subagents:** concurrent read-only `explore` scouts, context-inheriting `fork`, and isolated `coder` workers running in separate `git worktree` checkouts — the harness cross-checks the coder's report against the actual `git diff` and never auto-merges blindly.
- **Android Remote with Hardware Signatures (P-256 Keystore):** follow live steps and diffs from your PC without VPNs, queue prompts, steer background subagents, and sign sensitive command approvals with biometrics using a hardware-backed Android Keystore key verified directly by your host PC.
- **Built-in Browser & Chrome Extension:** compact AX accessibility snapshots instead of bloated raw HTML, live console/network logs, trusted-domain rules, and an automatic pause guard when you take manual control of the tab.
- **Terminal TUI & CLI (`verso`):** shares the local SQLite session database with desktop, supports isolated side questions (`/btw`), diff reviews (`/review`), zero-token prompt diagnostics (`/doctor prompt-audit`), and scriptable `verso -p` (`stream-json`) runs.
- **True BYOK & Extensibility:** native drivers for **OpenAI**, **Anthropic**, **Google Gemini**, **DeepSeek**, **OpenRouter**, and local **Ollama**; per-model reasoning effort levels; streaming voice dictation with LLM cleanup; **MCP**, **Hooks**, **Skills**, and `AGENTS.md` / `CLAUDE.md` project rules.

---

## Privacy in Brief

- **Local-first:** no account needed for local use; SQLite data and keys stay on your device. Model requests go straight to your chosen provider — Verso's server never calls LLMs.
- **Key Vault:** without Vault sync, keys never leave your device; with Vault sync enabled, the server stores only ciphertext (`Argon2id` + `XChaCha20-Poly1305`), unlockable only by your recovery phrase or an unlocked device.
- **Cloud sync:** when enabled, chat text, diffs, commands, and terminal output pass through and are stored on the Verso server under TLS and disk encryption (**not** E2EE — only Vault keys are client-side encrypted).
- **Command guardrails:** commands run with your OS user permissions without an OS sandbox; `Ask` / `AutoRead` / `AllowAll`, scoped allowlists, and protected paths (`.git/`, `.env*`, `.vscode/`, `AGENTS.md`, `.verso/`) act as guardrails.

---

## Guides

1. **[Getting Started & Provider Keys](docs/en/getting-started.md)** — installation, SmartScreen/Gatekeeper notes, connecting providers, and voice setup.
2. **[Desktop Harness, Checkpoints & Subagents](docs/en/harness-and-agents.md)** — Work vs. Plan Mode, background jobs, rollback, MCP, Hooks, and Skills.
3. **[Android Remote & Browser Bridge](docs/en/android-and-browser.md)** — QR host pairing, P-256 Keystore biometric approvals, and the Chrome extension.
4. **[Terminal TUI & CLI](docs/en/cli-and-tui.md)** — terminal slash commands and `verso -p` headless automation.
5. **[Privacy & Security Model](docs/en/privacy-and-security.md)** — data flows, Key Vault cryptography, and protected-path rules.

Bug reports & ideas — **[GitHub Issues](https://github.com/prod-broke-again/verso-client/issues)**. Device management — **[versocode.tech/account](https://versocode.tech/account)**.
