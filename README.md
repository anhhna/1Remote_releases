# 1Remote releases

Installers for the 1Remote host app: the part that runs on your computer and serves its terminals, screen and files to your phone or browser.

**Download:** https://1remote.infinyt.app/download, or pick a file from [Releases](https://github.com/anhhna/1Remote_releases/releases).

| Platform | File |
|---|---|
| macOS (Intel + Apple silicon) | `1Remote-macos-universal.dmg` |

## First launch

The macOS app is signed and notarized by Apple. On first launch the app installs its bundled host into `~/.1remote` (it needs Node.js 22.14 or newer, and downloads it if missing). Then scan the QR code from https://1remote.infinyt.app on your phone to pair.

The desktop app updates itself from this repository's latest release.

This repository only holds release files; there is no source code here.
