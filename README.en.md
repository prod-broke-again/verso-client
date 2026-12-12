# Verso — AI coding workspace

<div align="right"><a href="README.md">🇷🇺 Русский</a> · <strong>🇬🇧 English</strong></div>

Verso lets you use an AI agent in your own project. The agent works with files and commands on your computer, while you can follow its actions and review the result. You can also monitor and control a Work session from an Android phone.

**Download the latest release:** [Verso releases](https://github.com/prod-broke-again/verso-client/releases)

**Closed source:** this repository publishes ready-to-install builds and release notes, not the source code.

## What is Verso?

Verso is a desktop app with AI chat and a coding agent. It connects to an AI provider you choose and gives the agent tools to work with your project. Model requests go directly to the provider; Verso does not sell model access or run models on its own server.

In a regular chat, the agent answers questions. In a Work session, it can inspect a repository, edit files, and run commands. You can follow its work and review changes before keeping them in your project.

## What the app can do

- **Three chat modes.** Standalone Chat for a regular conversation; Project Chat with the context of a selected project; and Work Session, where an agent works with a local repository on your computer.
- **Project workspaces.** Projects can include multiple folders, a file tree, project context and memory, and references to files or line ranges.
- **Agent tools.** In a Work session, the agent can read and edit files, search the project, run shell commands, and use Git. Tool activity and command output appear in the chat.
- **Review and control.** Verso shows diffs, creates checkpoints, and lets you roll changes back. Approval modes include Ask, AutoRead, and AllowAll: Ask requests approval for actions that require it; AutoRead automatically permits only safe read-only shell commands within the project; AllowAll skips most prompts. Protected paths still require approval, while hard-denied actions remain blocked.
- **Extensions.** Desktop agent sessions support MCP servers, Hooks, Skills, Plan Mode, and subagents: the read-only explore agent and a coder that works in a separate Git worktree.
- **Attachments and voice.** Chats accept images and PDF files. Voice input is available through a supported STT provider on desktop and the system speech recognizer on Android.
- **Android companion.** Pair a phone with a desktop Work session to see its status and live output, queue prompts, stop a run, and approve a command using an Android Keystore key protected by biometrics. The phone can receive notifications when work finishes.

## A typical workflow

1. Choose a provider and configure the provider's model access. Model access and billing are handled by that provider.
2. Start a chat or create a project. To work with local code, open a Work session on desktop and select the project folder.
3. Describe the task. The agent inspects the project, uses its available tools, and shows its progress.
4. Review the result, including file changes, diffs, and command output. Undo changes or continue the conversation if needed.
5. Pair your phone if you want to monitor the Work session remotely.

## Where work runs and how data is handled

- The desktop app stores chats and project data locally. A Verso account is not required for ordinary local use.
- Requests to your selected language model go directly from your device to the provider. Verso does not proxy model requests.
- AI provider requests require internet access and configured access to the provider's model. Local data storage does not mean that AI generation works offline.
- Signing in enables sync and remote control. Remote use requires a paired phone and an online desktop host with an active Work session. When sync is enabled, chat text, diffs, commands, and terminal output are sent through the Verso server and stored there.
- API keys stay on your device unless Vault sync is enabled. With Vault sync enabled, the server stores encrypted key data. End-to-end encryption applies to the Vault, not to chats, diffs, or command output.
- Command approvals are guardrails, not an operating-system sandbox. Commands run on the desktop host with that user's permissions.

## Downloads and availability

| Platform | Package | Notes |
| :--- | :--- | :--- |
| Windows x64 | <code>Verso_&lt;version&gt;_x64-setup.exe</code> | The installer is not signed with a Microsoft certificate; SmartScreen may show a warning. |
| macOS Apple Silicon | <code>Verso_&lt;version&gt;_aarch64.dmg</code> | Ad-hoc signed and not notarized. No Intel Mac build is published. |
| Android ARM64 | <code>Verso_&lt;version&gt;_aarch64.apk</code> | The APK is distributed outside Google Play. |
| Linux desktop | — | No prebuilt desktop app is currently published. |
| iOS | — | No public build is currently available. |

Some releases may also include standalone CLI archives for Windows and Linux.

### Installation

- **Windows:** download and run the installer. It is not signed with a Microsoft certificate, so SmartScreen may warn about the publisher.
- **macOS:** download the DMG for Apple Silicon. Gatekeeper may warn because the app is ad-hoc signed and not notarized.
- **Android:** install the ARM64 APK. You may need to allow installation from the browser or file manager you used to download it.

Android is a companion for chats and remote Work sessions. Local repository tools and agent execution are available on the desktop host. Verso does not currently include a built-in task scheduler or a dedicated dashboard for agent diagnostics and performance comparisons.

## Source code

Verso is currently distributed as closed-source software. This repository hosts release binaries and version notes; the source code is not published here. No open-source release has been announced.
