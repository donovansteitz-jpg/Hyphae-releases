# Hyphae Downloads

Hyphae is a music app for Windows, macOS and Linux. It plays your own library, downloads music from Deezer, and draws a visualizer behind the player. It also makes playlist links that you can send to other people, and it can run as a small server on your own network.

Hyphae is closed-source software by LUDUS Software LLC. This repository holds official binary installers only. The source code is private.

## Download

All installers are on the [Releases page](https://github.com/donovansteitz-jpg/Hyphae-releases/releases/latest). Each release carries files with these names, where `<version>` is the release number:

| Platform | File | Notes |
| --- | --- | --- |
| Windows 10/11 (x64) | `Hyphae-<version>-win-x64.exe` | Installer for Intel and AMD PCs |
| Windows 11 (arm64) | `Hyphae-<version>-win-arm64.exe` | Installer for Windows on ARM PCs |
| macOS (Apple silicon) | `Hyphae-<version>-mac-arm64.dmg` | For M1, M2, M3 and M4 |
| macOS (Intel) | `Hyphae-<version>-mac-x64.dmg` | For Intel Macs |
| Linux (x64) | `Hyphae-<version>-linux-x86_64.AppImage` | AppImage for Intel and AMD PCs |
| Linux (arm64) | `Hyphae-<version>-linux-arm64.AppImage` | AppImage for ARM PCs |

The current release is **Hyphae 2.4.0**. Hyphae 2.4.0 has the new name and logo. Earlier downloads under the old name are no longer offered, and the app copies your settings and data from the old app folders on the first start.

## Install

### Windows

1. Download the `.exe` file for your PC: `x64` for Intel and AMD, or `arm64` for Windows on ARM.
2. Run it. Windows SmartScreen may warn because the file is not signed. Choose **More info**, then **Run anyway**.
3. Choose an install folder and finish. Start Hyphae from the Start menu.

### macOS

1. Download the `.dmg` for your Mac. Use `arm64` for Apple silicon and `x64` for Intel.
2. Open the image and drag **Hyphae** to **Applications**.
3. The app is not signed. Open it once with Control-click (or right-click) and choose **Open**, then **Open** again. If macOS blocks it, open **System Settings > Privacy & Security** and choose **Open Anyway**.

### Linux

1. Download the `.AppImage` file for your PC: `x86_64` for Intel and AMD, or `arm64` for ARM.
2. Make it executable: `chmod +x Hyphae-*-linux-x86_64.AppImage` or `chmod +x Hyphae-*-linux-arm64.AppImage`.
3. Run it: `./Hyphae-*-linux-x86_64.AppImage` or `./Hyphae-*-linux-arm64.AppImage`.
4. If your system has no FUSE, run it with `--appimage-extract-and-run`.

The app is not signed yet. Windows SmartScreen and macOS Gatekeeper ask for a confirmation on the first start.

## Updates

The desktop app asks this Releases page for the newest version at start and every 6 hours. When a newer version exists, it downloads the installer for your system in the background and checks its SHA-256 checksum. Choose **Restart and install** in the banner or **Settings > Updates**, or quit the app and let the update install for the next start.

## License

Hyphae is proprietary, closed-source software of LUDUS Software LLC. All rights reserved. You may install and use official binary installers. You may not copy, modify, reverse engineer or redistribute the Hyphae source code.

Hyphae includes third-party components with their own licenses, including deemix (GPL-3.0-or-later) and FFmpeg (GPL/LGPL, depending on the build). Their notices and source links are in `THIRD_PARTY_NOTICES` inside each installer.
