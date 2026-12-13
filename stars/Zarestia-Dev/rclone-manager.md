---
project: rclone-manager
stars: 1266
description: RClone Manager is a cross-platform GUI application designed to help users manage Rclone remotes efficiently.
url: https://github.com/Zarestia-Dev/rclone-manager
---

RClone Manager
==============

🇺🇸 English • 🇹🇷 Türkçe • 🇨🇳 简体中文 • 🇹🇼 繁體中文 • 🇫🇷 Français • 🇪🇸 Español • 🇧🇷 Português-Brasil • 🇷🇺 Русский • 🇯🇵 日本語 • 🇸🇰 Slovenčina • Help to translate • Crowdin

**A powerful, cross-platform GUI for managing Rclone remotes with style and ease.**  
_Built with Angular 22 + Tauri · Linux • Windows • macOS • Android (Beta) • ARM Support_

* * *

Overview
--------

**RClone Manager** simplifies remote file management and synchronization. Using Rclone as its backbone, it offers a desktop environment with a built-in file manager (**Nautilus**) to transfer, mount, and serve remote files effortlessly.

-   📂 **Nautilus File Manager:** Browse, edit, move, copy, rename, and delete remote files.
-   👁️ **File Viewer:** Inline previews for videos, images, PDFs, audio, and text.
-   ⚡ **Visual Workflows:** Design and automate multi-step cloud pipelines with an interactive node-based canvas, cron triggers, folder watchers, and instant alert notifications.
-   🚀 **Quick Runs:** Trigger one-click cloud operations and custom CLI flag presets directly from a status-aware card grid.
-   ⚙️ **Mount & Serve:** Easy mount controls and serve management (WebDAV, SFTP, HTTP, FTP).
-   🔄 **Job Watcher:** Real-time transfer monitoring and bandwidth control.
-   📱 **Android SAF & DocumentsProvider:** Access cloud remotes natively in system file pickers via Storage Access Framework and in-process VFS mount bridge without root.
-   🌐 **Server Mode:** Run on a VPS/NAS with RClone Manager Server. Server documentation and the Linux service template live in `backend/server/`.

* * *

Screenshots
-----------

  
Dashboard - Quick Runs, Mounts & remote overview at a glance

  
Workflow Builder - Design and automate multi-step cloud pipelines on an interactive node canvas

  
Nautilus - Browse, transfer, and manage files across all your remotes

_📖 Want to see more? Check out the **Wiki Gallery** for all features._

* * *

Installation & Downloads
------------------------

Install RClone Manager using your preferred package manager, or download standalone binaries directly from the Releases page.

### Linux

Source

Version

Install Command / Download

**AUR**

`yay -S rclone-manager`

**AUR (Git)**

`yay -S rclone-manager-git`

**Flathub**

`flatpak install io.github.zarestia_dev.rclone-manager`

**Direct Download**

Latest Releases (.deb, .rpm, .pkg.tar.zst, .AppImage, Portable zip)

> 📚 **Guide:** Wiki: Installation - Linux (troubleshooting Flatpak, snapshots, etc.)

### macOS

Source

Version

Install Command / Download

**Homebrew**

`brew tap Zarestia-Dev/zarestia && brew trust zarestia-dev/zarestia && brew install --cask rclone-manager`

**Direct Download**

DMG Installer

> 📚 **Guide:** Wiki: Installation - macOS (macFUSE & Gatekeeper fixes)

### Windows

Source

Version

Install Command / Download

**Winget**

`winget install RClone-Manager.rclone-manager`

**Chocolatey**

`choco install rclone-manager`

**Scoop**

`scoop bucket add extras && scoop install rclone-manager`

**Direct Download**

Installer / Portable EXE

> 📚 **Guide:** Wiki: Installation - Windows (WinFsp mounting requirements & SmartScreen)

### Android (Beta)

Source

Version

Install Command / Download

**Direct Download**

APK Downloads (arm64-v8a, armeabi-v7a, x86\_64, x86)

> 📱 **Storage Access Framework (SAF):** Features native `DocumentsProvider` (`RcloneDocumentsProvider`) integration and an in-process VFS mount bridge, exposing mounted cloud remotes directly to Android system file pickers and external apps without requiring root or `/dev/fuse`.
> 
> 📚 **Guide:** Wiki: Android Support (Beta) (Go engine / librclone details, SAF provider & setup)

> 🛠️ **System Requirements:** Mounting drives requires WinFsp (Windows), macFUSE (macOS), or FUSE3 (Linux). Rclone itself is downloaded automatically if missing. See Wiki: System Requirements.

* * *

Development & Support
---------------------

-   **Building from Source:** Refer to the Building Guide.
-   **Code Quality:** Check out LINTING.md for style guidelines.
-   **Troubleshooting:** Visit our Troubleshooting Wiki or read ISSUES.md for platform-specific notes.

* * *

Contributing
------------

We welcome contributions of all forms!

-   🌍 **Translations:** Join the Crowdin Project or read the Translation Guide.
-   🐛 **Bugs & Features:** Open an issue or check the Project Board.
-   🔧 **Code changes:** Please read CONTRIBUTING.md before submitting a Pull Request.
-   👥 **Contributors:** Check out CONTRIBUTORS.md to see everyone who has helped build RClone Manager.

* * *

License & Support
-----------------

-   **License:** Licensed under the GNU GPLv3 – free to use, modify, and distribute.
-   **Support:** If you like this project, please consider leaving a ⭐ on GitHub!

Made with ❤️ by the Zarestia Dev Team  
Powered by Rclone | Built with Angular & Tauri
