# Troubleshooting & FAQ

## Windows SmartScreen Warns During Installation

The `Verso_<version>_x64-setup.exe` installer is not yet signed with a Microsoft certificate. If you downloaded it from the official `prod-broke-again/verso-client` releases page, click **More info** → **Run anyway**.

## macOS Gatekeeper Blocks Launch

The Apple Silicon build is ad-hoc signed and not notarized. After copying to `/Applications`, allow it in **System Settings → Privacy & Security**, or run:

```sh
xattr -dr com.apple.quarantine /Applications/Verso.app
```

## Android Companion Won't Connect

1. Make sure you are signed in to the **same account** on desktop and Android.
2. Check that the desktop host is online with an active **Work session**.
3. If you reinstalled the app or reset keys, remove the old device entry in **Settings → Devices** and pair again via QR.

## Browser Bridge Shows "Disconnected"

1. Confirm that the Verso desktop app is running.
2. Open **Settings → Browser** in Verso and compare the `127.0.0.1:<port>|<token>` string with the extension settings (the port may change after restart).
3. Click reconnect inside the extension.

## Using Verso Without Sending Chats to the Server

Simply do not sign in (or disable sync). In local mode, chats, projects, and history remain in local SQLite, and LLM requests go directly to your chosen provider.

## Where to Find Changelogs and Older Releases

All published releases and version notes are listed on [verso-client releases](https://github.com/prod-broke-again/verso-client/releases).
