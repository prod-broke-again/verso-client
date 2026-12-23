# Privacy & Security

This document describes Verso's actual data flow architecture without marketing shortcuts.

## 1. Local-first by Design

- The desktop client runs locally with your own API keys and local SQLite storage.
- A Verso account is not required for ordinary local use.
- **Model requests go directly from your device to your chosen provider.** The Verso backend does not call language models or proxy LLM traffic.

## 2. What Stays Local vs. What Passes Through the Server

| Data | Without an Account | With an Account (Sync) |
| :--- | :--- | :--- |
| Provider API keys | Local device only (OS secret store). | Never sent to the server unless Vault sync is enabled. **With Vault sync enabled**, the server stores only encrypted keys: the DEK is wrapped with a KEK derived via **`Argon2id`**, and keys are encrypted with **`XChaCha20-Poly1305`**. Decryption requires your recovery phrase (or the DEK from an already unlocked device). |
| Chat text, diffs, commands, and terminal output | Local SQLite on your computer only. | **Sent through the Verso server and stored there** (under TLS and disk encryption). |

> **Important:** when sync is enabled, chats, diffs, commands, and terminal output are **not** end-to-end encrypted (E2EE). Client-side encryption applies only to API keys inside Vault sync.

## 3. Remote Command Approvals (Android Keystore)

When you approve a command from your Android phone:
- the signature is produced by a **P-256** private key stored in **Android Keystore** behind biometrics;
- the desktop host verifies the signature locally — the Verso server cannot forge an approval;
- each approval request expires after **15 minutes (TTL)**.

## 4. Approval Modes & Protected Paths

Desktop sessions support three tool policy modes:

- **`Ask`** — prompts for approval on actions that require confirmation (writes outside safe context, commands, etc.).
- **`AutoRead`** — automatically permits safe read-only shell commands inside the project; everything else prompts.
- **`AllowAll`** — skips most routine prompts inside the project.

Even in `AllowAll`, **protected paths** (such as `.git/`, `.env*`, `.vscode/`, `AGENTS.md`, etc.) still require explicit confirmation, and hard-denied commands remain blocked.

> **Important:** commands on desktop execute **with your OS user permissions and without an OS sandbox**. Approvals, the local allowlist, and protected paths are guardrails, not a sandbox.
