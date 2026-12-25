# Getting Started & Connecting Provider Keys

[← Back to Overview](../../README.en.md) · [Русская версия](../ru/getting-started.md)

Verso follows a strict **BYOK (Bring Your Own Key)** model: connect your own AI provider keys or a local Ollama server, and requests travel straight from your device to the provider without middleman markup. No Verso account is required for local desktop or CLI use.

---

## 1. Install Verso

Download the package for your platform from the **[latest release](https://github.com/prod-broke-again/verso-client/releases/latest)**.

### Windows x64 (`Verso_<version>_x64-setup.exe`)
1. Run the downloaded installer.
2. Because the installer is not signed with a commercial Microsoft certificate yet, Windows SmartScreen may show a warning: click **More info → Run anyway**.
3. Once installed, Verso supports built-in automatic updates.

### macOS Apple Silicon (`Verso_<version>_aarch64.dmg`)
1. Open the `.dmg` and drag `Verso.app` into `Applications` (supports Apple Silicon M1–M4 Macs).
2. The app is ad-hoc signed and not notarized by Apple. If macOS Gatekeeper blocks the first launch:
   - go to **System Settings → Privacy & Security** and click **Open Anyway**, or
   - clear the quarantine attribute in Terminal:
     ```bash
     xattr -cr /Applications/Verso.app
     ```

### Android ARM64 (`Verso_<version>_aarch64.apk`)
1. Download the `.apk` on your phone (Android 7.0+, `arm64-v8a`).
2. Allow installation from your browser or file manager when prompted.
3. Subsequent updates can be downloaded directly inside the app settings.

### Windows CLI (`verso-cli`)
Extract `verso.exe` from `verso-cli-<version>-windows-x64.zip` into a directory on your `PATH`.

---

## 2. Connect an AI Provider

Open **Settings → Providers & Models** in the desktop app. Keys are stored locally in your operating system's credential store (Windows Credential Manager or macOS Keychain).

Verso ships with four native Rust LLM drivers:

| Verso Driver | Supported Providers | Base URL & Tips |
| :--- | :--- | :--- |
| **OpenAI (& compatible)** | Native **OpenAI**, **DeepSeek**, **OpenRouter**, **OneProvider**, and any OpenAI-compatible gateway | Leave default for OpenAI; set `https://api.deepseek.com/v1` for DeepSeek (native thinking & `reasoning_content` handling); set `https://openrouter.ai/api/v1` for OpenRouter. |
| **Anthropic** | **Claude** models | Native Messages API with automatic ephemeral prompt caching and extended thinking support. |
| **Google Gemini** | **Gemini** models | Native Google AI Studio streaming API with image, PDF, and thought-signature support. |
| **Ollama** | Local models on your machine | Defaults to `http://127.0.0.1:11434`. No API key required — click fetch models to import your installed local tags. |

After saving a profile, fetch its model list, toggle on the models you want in the picker, and optionally configure **Reasoning Effort** (*Auto / Custom / Disabled*) to unlock the inline thinking effort selector in the chat composer.

---

## 3. Start Your First Project & Work Session

1. Click **Choose Project** on the home screen (or create a project in the left sidebar) and bind one or more local repository folders.
2. Select **Work** mode to enable repository tools, or toggle **Plan** if you want the agent to inspect your codebase strictly read-only and draft a structured Markdown plan before making any edits.
3. Pick an approval mode:
   - **Ask** *(default)* — prompts before file mutations and commands outside your allowlist;
   - **AutoRead** — automatically permits safe read-only commands inside your project folders;
   - **AllowAll** — skips routine prompts inside the workspace while **keeping strict approval gates** on protected paths (`.git/`, `.env*`, `.vscode/`, `AGENTS.md`, `CLAUDE.md`, `.verso/`) and destructive shell commands.
4. Type `@` in the composer to reference files, folders, skills, or MCP resources, and `/` for slash commands (`/compact`, `/autocompact`, `/undo`, `/model`, `/mcp`, `/skills`).

---

## 4. Optional Voice Dictation

Under **Settings → Voice Input**, you can configure cloud speech-to-text:
- **Deepgram (`nova-3`)** — real-time WebSocket streaming with a live cumulative preview as you speak;
- **Groq (`whisper-large-v3-turbo`)** — ultra-fast buffered transcription;
- **OpenAI (`whisper-1`)** — standard Whisper transcription.

You can also enable **LLM Dictation Cleanup** to strip filler words and fix punctuation automatically (with a one-click undo back to raw speech). On Android, native system speech recognition is available out of the box alongside all three cloud providers.
