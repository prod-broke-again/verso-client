# Privacy & Security Model

[← Back to Overview](../../README.en.md) · [Русская версия](../ru/privacy-and-security.md)

This document details how Verso stores data, protects credentials, verifies remote approvals, and guards host command execution.

---

## 1. Local Mode (No Account Required)

- **Local SQLite storage.** Conversation history, project bindings, allowlists, and shadow checkpoints live locally on your machine.
- **OS SecretStore.** AI and STT provider keys are stored in your platform's credential store (Windows Credential Manager, macOS Keychain, Android Keystore AES-256-GCM, or encrypted `0700` `FileSecretStore` on headless Linux).
- **Direct provider connections.** Requests to language models and speech-to-text services go directly from your active device to your chosen provider's API. The Verso backend never proxies LLM calls.

---

## 2. Cloud Sync & Encrypted Key Vault

Signing in to a Verso account enables multi-device sync and remote Work control, governed by two distinct boundaries:

1. **Client-Side Encrypted Key Vault:**
   - If Vault sync is disabled, your API keys never leave your device.
   - If Vault sync is enabled, the server stores **only ciphertext**: a random Data Encryption Key (DEK) is wrapped by a Key Encryption Key derived from your recovery phrase via `Argon2id`, and provider keys are encrypted with `XChaCha20-Poly1305`.
   - Only your recovery phrase (or the SecretStore of an already-unlocked device) can decrypt the Vault.
2. **Synced Session Content:**
   - When cloud sync is enabled, chat messages, Work attachments, diffs, commands, and terminal output pass through the Verso server over TLS and are stored on encrypted server disks so your phone and secondary workstations can follow live runs.
   - **Important:** chat text, diffs, and command output are **not** end-to-end encrypted (E2EE) — client-side encryption applies specifically to provider keys in the Key Vault.

---

## 3. Cryptographic Remote Approvals (Android Keystore P-256)

When approving host commands from an Android phone:
- during device pairing, Android generates a non-exportable **ECDSA P-256 (`secp256r1`)** keypair inside hardware-backed Android Keystore (StrongBox where available, falling back to TEE) with user authentication required;
- tapping **Allow** requires biometric / device authentication and signs the decision payload hash with a **15-minute TTL**;
- the desktop or VPS host cryptographically verifies that signature against your paired phone's public key before executing the command. Even a compromised relay server cannot forge a valid approval signature.

---

## 4. Host Execution Guardrails & Protected Paths

Commands on a desktop or server host run with your OS user's permissions (invoked via structured `argv` without shell interpolation wherever possible), **without an operating-system sandbox**.

To keep local execution safe, Verso enforces layered guardrails:
- **Approval modes:** `Ask` (confirm everything outside your allowlist), `AutoRead` (auto-approve verified read-only commands inside the workspace without shell metacharacters), and `AllowAll` (streamline active development).
- **Scoped allowlists:** rules match `argv` prefixes within an explicit scope (`session`, `folder`, `project`, or `global`). Generic interpreters and command wrappers (`sh`, `bash`, `powershell`, `sudo`, `env`, `xargs`, `python -c`, `node -e`, etc.) are never blindly auto-approved.
- **Always-protected paths & destructive patterns:** even inside a project folder and even under `AllowAll`, explicit confirmation is mandatory for:
  - `.git/`, `.env*`, `.envrc`
  - `.vscode/`, `.idea/`, `.devcontainer/`
  - `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, `.verso/mcp.json`, `.verso/hooks.json`, and shell startup configs
  - destructive command patterns (`rm -rf`, `git push --force`, `git reset --hard`, `curl | sh`, and similar).
