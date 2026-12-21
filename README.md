# Dev Planner

Dev Planner is a personal project provided without public support or warranty. This repository supplies packages for signed in-app updates. Projects and profiles stay on each computer. Optional local network pairing shares account labels, status and timers.

## Install version 1.1.0

Open [Dev Planner 1.1.0](https://github.com/trexlivestream-star/DevPlanner/releases/tag/v1.1.0) and expand **Assets**. Download the installer for your computer, `Installation.md` and `SHA256SUMS.txt`. Use the guide to verify the checksum before opening the installer.

| Your computer | Download | Installation |
|---|---|---|
| Windows 11, x64 | `DevPlanner-1.1.0-Windows-x64-Setup.exe` | Run setup with Microsoft Edge WebView2 Runtime already installed. Setup stops if it is missing. |
| macOS 14 or later, Apple Silicon | `DevPlanner-1.1.0-macOS-arm64.dmg` | Drag the app to Applications. |

Windows setup has no Authenticode signature and does not include or download WebView2. The Mac app is signed locally without Apple notarization. Keep system protections enabled. The updater uses `latest.json` and verifies a separate signature for each platform. Use the disk image for manual Mac installation.

## Updates

Quit the app completely before a manual update. Keep a verified local copy of your data. Install this version manually if your current copy has no update connection. For later versions, use **App Settings → This device → Check now**. Daily GitHub checks are enabled by default and can be turned off there. GitHub receives ordinary connection information such as your IP address.
