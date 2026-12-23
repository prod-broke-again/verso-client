# Browser & Verso Browser Bridge

Verso can inspect and interact with web pages in two ways: the built-in CDP browser panel inside a Work session, and the **Verso Browser Bridge** MV3 extension for Chrome, Edge, and Yandex Browser.

## Built-in Browser Panel

In a Work session, the agent can open local or external pages, capture a compact accessibility (AX) DOM snapshot, inspect console errors and network requests, and take screenshots to verify layout.

- Approval policies apply to sensitive actions and untrusted domains.
- Manage **trusted domains** in **Settings → Browser**.
- You can take over manually at any time and continue in the same tab.

## Verso Browser Bridge Extension (MV3)

The extension is a thin client to the local Verso bridge (`127.0.0.1:<port>`). **No API keys are stored in the extension**: models, profiles, and projects are chosen inside Verso, while the extension supplies isolated tabs, `chrome.debugger` diagnostics, and a Side Panel.

### Side Panel Modes

- **Chat** — works only with the active `http(s)` tab, without a project attached.
- **Work** — runs inside a selected project; start a new or continue an existing Work chat.

### Installation

1. Build the extension from `extensions/verso-browser-bridge`:
   ```sh
   cd extensions/verso-browser-bridge
   npm install
   npm run build
   ```
2. Open your browser's extensions page (`chrome://extensions`, `edge://extensions`, or `browser://extensions`).
3. Enable **Developer mode** → **Load unpacked** → select `extensions/verso-browser-bridge/dist`.
4. Pin the Verso Bridge icon to the toolbar.

> Side Panel requires Chromium 114+. On older builds, the panel opens in a separate window.

### Pairing with Verso

1. In Verso, open **Settings → Browser** and copy the pairing string `127.0.0.1:<port>|<token>` (or confirm the one-click pairing banner inside Verso).
2. In the extension settings (gear icon), paste the string and connect.

### Tab Isolation & Console Capture

- Session tabs are grouped via `chrome.tabGroups` with the label `Verso · …`.
- Closing a session only closes tabs opened by the extension; your own tabs are simply ungrouped.
- `document_start` capture runs on allowed domains (default: `localhost`, `127.0.0.1`) to record `console.error` and early page errors.
