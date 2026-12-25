# Android Remote Control & Verso Browser Bridge

[← Back to Overview](../../README.en.md) · [Русская версия](../ru/android-and-browser.md)

Two signature capabilities set Verso apart: hardware-signed remote control of desktop and VPS sessions from an Android phone, and token-efficient live browser automation.

---

## Part 1. Android Companion & Biometric Approvals

The Android app is a native Flutter client backed by the shared Rust core (`verso-mobile-ffi`), local SQLite storage, and Android Keystore hardware cryptography.

### Pairing Your Phone with a Workstation or VPS
1. Sign in to the same Verso account on your host machine and on Android (Email OTP / password, GitHub, Yandex ID, or Telegram) and enable cloud sync.
2. On desktop, open **Settings → Sync & Devices → Pair Device** to display a pairing QR code.
3. Scan the QR code from the Verso Android app and confirm with biometrics (or verify the SAS words when linking an existing host). During pairing, your phone registers the public half of its hardware-backed P-256 signing key.

### What You Can Do Remotely
- **Live Session Feed & Prompt Queue.** Switch between online hosts (Windows PC, MacBook, or Linux VPS), follow human-readable step summaries (tap any step to inspect full command output or diffs), send new prompts, edit queued messages, answer `ask_user` questions with photo/file attachments, or abort a run.
- **Hardware-Backed Biometric Approvals (ECDSA P-256).** Whenever a host agent requests a sensitive command or protected file edit:
  1. Your phone receives a push notification carrying only opaque request identifiers (private command strings are never exposed in push payloads).
  2. Tapping **Allow** triggers Android's biometric prompt and signs the request payload hash using a non-exportable ECDSA P-256 key inside Android Keystore (StrongBox or TEE).
  3. Signatures carry a **15-minute TTL**. The host verifies your phone's cryptographic signature directly before spawning the command — even the relay server cannot forge an approval.
- **Remote Subagent Control.** Inspect token budgets, elapsed time, and live steps of background `coder` subagents running on your PC, and stop, follow up, or resume them straight from your phone.
- **Standalone Mobile Chats.** Run direct `Chat` threads on Android against your synced provider profiles (unlocking keys locally from Key Vault via your recovery phrase), complete with persistent drafts, cloud/system dictation with LLM cleanup, and Android's **"Ask Verso"** action in the system text-selection menu of any app.

---

## Part 2. Built-in Browser & Verso Browser Bridge

Inside Work sessions, the agent can launch pages, verify UI changes, inspect console errors, and test interactive flows.

### Two Operating Modes
Configured under **Settings → Browser**:
1. **Built-in Browser *(default)*** — Verso manages a dedicated Chromium session over CDP and automatically reveals the right-hand **Browser** tab (with live screencast, URL bar, console, and network inspector) as soon as the agent navigates.
2. **Verso Browser Bridge Extension** — lets the agent interact with tabs in your daily Chrome / Chromium browser over a local token-authenticated bridge (`127.0.0.1:17420`):
   - open the extension's Side Panel and pair with Verso in one click;
   - use the Side Panel composer in **Chat** mode (tab-scoped questions) or **Work** mode (full project thread with attachments and voice input).

### Token Efficiency & Safety
- **AX Snapshots Instead of Raw HTML.** The page reader produces compact accessibility trees with stable element refs (`e1`, `e2`…) and pagination so the agent can click, fill forms (`fill`, `select`, `hover`), and wait for network idle (`wait_for`) without burning context on raw markup.
- **Trusted Domains.** Whitelist local dev servers (such as `http://localhost:3000`) or staging domains in Browser settings to let the agent iterate without repetitive confirmation popups.
- **Manual Takeover Guard.** If you click or type directly inside a tab under agent control, automated browser actions pause immediately until you hand control back.
