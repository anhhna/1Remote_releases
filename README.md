# 1Remote releases

Installers for the 1Remote host app: the part that runs on your computer and serves its terminals, screen and files to your phone or browser.

**Download:** https://1remote.infinyt.app/download, or pick a file from [Releases](https://github.com/anhhna/1Remote_releases/releases).

| Platform | File |
|---|---|
| macOS (Intel + Apple silicon) | `1Remote-macos-universal.dmg` |
| Windows x64 | `1Remote-windows-x64-setup.exe` |
| Linux arm64 | `1Remote-linux-arm64.deb`, `1Remote-linux-arm64.AppImage` |
| Linux x64 | `1Remote-linux-amd64.deb` |
| Android (phone client) | `1Remote-android.apk` |

## First launch

The macOS app is signed and notarized by Apple. On first launch the app installs its bundled host into `~/.1remote` (it needs Node.js 22.14 or newer, and downloads it if missing). Then scan the QR code from https://1remote.infinyt.app on your phone to pair.

The Windows installer is not code-signed yet, so SmartScreen may warn on first run ("More info" → "Run anyway").

The Android app is the phone side: it opens the 1Remote web client and pairs with your host. Allow installs from your browser when Android asks.

The desktop app updates itself from this repository's latest release.

This repository only holds release files; there is no source code here.
