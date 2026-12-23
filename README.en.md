<p align="center">
  <a href="README.md">🇷🇺 Русский</a> · <strong>🇬🇧 English</strong>
  &nbsp;|&nbsp;
  <a href="https://github.com/prod-broke-again/verso-client/releases"><strong>Download Verso</strong></a>
  &nbsp;|&nbsp;
  <a href="docs/en/getting-started.md">Documentation</a>
</p>

# Verso — a workspace for coding agents

Bring your own model and open a local project. In **Work**, a coding agent can inspect files and make changes. Follow each step in the chat, review the diff and decide which commands to run.

[![Watch Verso investigate two bugs and show the proposed fixes](assets/work/en/poster-en.png)](assets/work/en/Verso-30s.mp4)

**[Watch the 30-second overview](assets/work/en/Verso-30s.mp4)** · [Walk through the fixes](docs/en/work-session.md)

## Follow a change from request to review

| Question | Where to look |
| --- | --- |
| Which files did the agent read?<br>[7 s](assets/work/en/files.mp4) | Expand **Explored** in chat and compare the steps with the **Files** tab. |
| What changed?<br>[7 s](assets/work/en/changes.mp4) | Open an edit to compare the removed line with its replacement. |
| Which command needs approval?<br>[7 s](assets/work/en/approval.mp4) | Review the command and working directory before allowing one run or declining. |

## Explore Verso

- **[Chat and Work](docs/en/desktop-and-agents.md)**. Discuss code in Chat and assign changes in Work. Use Plan Mode to agree on steps before edits.
- **[Parallel work and rollback](docs/en/desktop-and-agents.md)**. Delegate investigation and edits to separate agents. Use checkpoints to restore project files.
- **[Android](docs/en/android-companion.md)**. Monitor a session and respond to approvals from your phone.
- **[Browser](docs/en/browser-bridge.md)**. Inspect the page, console and network requests.
- **[Terminal](docs/en/cli-and-tui.md)**. Work from the command line with `verso tui`.

Local work requires your own provider, such as DeepSeek, OpenAI, Anthropic or Ollama. A Verso account is required for sync and remote control.

This repository hosts builds, documentation and release notes. The source code of Verso is private.

---

## Downloads & Installation

| Platform | Package | Notes |
| :--- | :--- | :--- |
| Windows x64 | `Verso_<version>_x64-setup.exe` | Not signed with a Microsoft certificate; SmartScreen may warn (**More info** → **Run anyway**). |
| macOS Apple Silicon | `Verso_<version>_aarch64.dmg` | Ad-hoc signed and not notarized. No Intel Mac build is published. |
| Android ARM64 | `Verso_<version>_aarch64.apk` | Distributed outside Google Play. |
| Linux desktop / iOS | — | Prebuilt desktop/iOS builds are not currently published. |

> Some releases also include standalone CLI archives for Windows and Linux.

---

## Privacy & Security

- **Local-first.** The client works offline with your own API keys and local SQLite. An account is only required for cross-device sync and remote control.
- **API keys are never sent in plaintext.** Without Vault sync, keys stay on your device. With Vault sync enabled, the server stores only encrypted keys (`Argon2id` + `XChaCha20-Poly1305`).
- **Model requests go directly to your provider.** The Verso backend does not call LLMs.
- **When sync is enabled, chat text, diffs, commands, and terminal output pass through the Verso server and are stored there** (under TLS and disk encryption). This is **not** E2EE: client-side encryption applies only to API keys in Vault sync.
- **Remote command approvals** are signed with the phone's P-256 key in Android Keystore behind biometrics; the desktop host verifies the signature locally (15-minute TTL).
- **Desktop commands run with your OS user permissions and without an OS sandbox.** `Ask` / `AutoRead` / `AllowAll`, allowlists, and protected paths (`.git/`, `.env*`, `.vscode/`, `AGENTS.md`, etc.) are guardrails, not a sandbox.

See [Privacy & Security](docs/en/privacy-and-security.md) for full details.

---

## Documentation

- [Getting Started & Installation](docs/en/getting-started.md)
- [Desktop & Agents](docs/en/desktop-and-agents.md)
- [Browser & Browser Bridge](docs/en/browser-bridge.md)
- [Android Companion](docs/en/android-companion.md)
- [CLI & TUI (`verso`)](docs/en/cli-and-tui.md)
- [Privacy & Security](docs/en/privacy-and-security.md)
- [Troubleshooting & FAQ](docs/en/troubleshooting.md)
