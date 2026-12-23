# Android Companion

The Verso Android app is a mobile companion for chats and remote control of desktop Work sessions. Local repository tools and agent execution run on the desktop host.

## 1. QR Pairing

1. Sign in to the same Verso account on both desktop and Android.
2. On desktop, open **Settings → Devices → Pair Phone**.
3. On Android, scan the QR code and confirm that the verification symbols (SAS) match.
4. Once paired, the phone appears in the desktop host's trusted devices list.

## 2. Monitoring & Controlling a Work Session

While a Work session is open on your desktop host, you can:
- follow run status, live output, and human-readable step labels (reading file, running tests, applying edits);
- **queue follow-up prompts** and edit them before they run;
- answer `ask_user` prompts from the agent;
- manage active `coder` subagents and stop a run;
- pick the model and reasoning effort for the next turn;
- receive push notifications when a run finishes or waits for approval.

## 3. Biometric Approvals (ECDSA P-256)

When the desktop agent asks to approve a sensitive command (such as touching a protected path), the request arrives on your phone as an approval card:
- the signing key is generated and stored inside **Android Keystore** (P-256) gated by biometrics (fingerprint / face);
- the phone signs that specific request and the desktop host verifies the signature locally — **the Verso server cannot forge an approval**;
- each approval request has a **15-minute TTL**.

## 4. Voice Input & "Ask Verso"

- Android supports the system speech recognizer and cloud dictation when an STT profile is configured.
- You can quickly ask a question in a separate chat ("Ask Verso") without interrupting the active desktop Work session.
