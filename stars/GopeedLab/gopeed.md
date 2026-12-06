---
project: gopeed
stars: 28916
description:   A fast, modern download manager for HTTP, BitTorrent, Magnet, HlS(m3u8), FTP and ed2k. Cross-platform, built with Golang and Flutter.
url: https://github.com/GopeedLab/gopeed
---

Official Website · Extension Store · Download

English | 中文 | 日本語 | 正體中文 | Tiếng Việt

🚀 Introduction
---------------

**Gopeed is a modern, high-speed download manager for desktop, mobile, and the web.** It’s free and open source, with support for **HTTP, FTP, HLS, BitTorrent files, magnet links, and ed2k**.

✨ Features
----------

-   ⚡ **High-speed downloads** — combine concurrent tasks, multi-connection HTTP transfers, and peer-to-peer BitTorrent downloads to make the most of your bandwidth.
-   🧲 **Multiple protocols** — download via HTTP/HTTPS, FTP/FTPS/FTPES, HLS, BitTorrent, magnet links, and ed2k. FTP supports files and directories. HLS downloads merge on-demand `.m3u8` segments into a single playable file.
-   🌱 **Full-featured BitTorrent** — use DHT peer discovery, uTP transport, Web Seeds, selective file downloads, tracker management (including WebTorrent trackers), peer and piece statistics, and ratio- or time-based seeding limits.
-   📋 **Flexible task management** — pause, resume, retry, run batch operations, search, filter by status, organize with categories, and recover tasks after a restart.
-   🪶 **Lightweight native experience** — the main interface is rendered natively with Flutter. No Electron. No WebView shell. Enjoy a smaller footprint, lower overhead, and responsive performance.
-   💻 **Cross-platform** — available for Windows, macOS, Linux, Android, iOS, and the web, with Docker and QNAP deployment options.
-   🎨 **Customizable appearance** — follow your system theme or choose light or dark mode, with eight accent colors.
-   📐 **Responsive interface** — task lists, navigation, settings, and detail views adapt to phones, tablets, and resizable desktop windows.
-   🗣️ **Available in 20+ languages** — including English, Simplified and Traditional Chinese, Japanese, Korean, and many more.
-   🌐 **Browser integration** — send downloads from Chrome, Edge, Firefox, and other compatible browsers directly to Gopeed.
-   🧩 **JavaScript extensions** — add support for video platforms, AI model hubs, cloud storage services, and other download sources.
-   🎬 **Built-in FFmpeg** — JavaScript extensions can use the bundled WebAssembly runtime to merge separate video and audio tracks without re-encoding.
-   🤖 **AI integration** — use Gopeed's MCP endpoint to connect compatible AI agents and create, inspect, or manage downloads with natural language.
-   🔌 **Automation-ready** — integrate with Gopeed through its REST API, CLI, authenticated web UI, webhooks, and post-download scripts.
-   🛠️ **Built-in essentials** — customize headers and the User-Agent, use proxies and GitHub mirrors, receive notifications, and extract archives automatically.

🤖 AI Integration
-----------------

Connect Gopeed to an AI agent and manage downloads with natural language. For example, you can say:

> Download the latest Gopeed client for Windows.

Tool

Description

`resolve_task`

Resolve a download URL or URI and return its resource metadata and files before creating a task.

`create_task`

Create and start a task from a resolved resource ID or a direct download request.

`list_tasks`

List tasks, optionally filtering them by ID or status.

`get_task`

Get the request, resource, options, and current progress for one task.

`get_task_status`

Get lightweight runtime status and per-file progress for one task.

`get_task_stats`

Get protocol-specific statistics, including HTTP connections or BitTorrent peers and seeding data.

`pause_task`

Pause a task.

`continue_task`

Continue a paused or failed task.

`delete_task`

Delete a task, optionally deleting its downloaded files.

⬇️ Download
-----------

-   Official Download
-   GitHub Releases

### 🛠️ Command-line tool

Install the CLI with `go install`:

go install github.com/GopeedLab/gopeed/cmd/gopeed@latest

🔌 Browser Extension
--------------------

Use the Gopeed browser extension to send downloads from Chrome, Edge, Firefox, and other compatible browsers directly to Gopeed: GopeedLab/browser-extension

📱 WeChat Official Account
--------------------------

Follow Gopeed's official WeChat account for updates and news.

💝 Donate
---------

If Gopeed is useful to you, please consider supporting its development. Thank you!

👨‍💻 Development
-----------------

The Flutter app lives in `ui/flutter`. Windows, macOS, and Linux call the Go core through Dart FFI. Android and iOS use platform channels and gomobile. Flutter Web uses the Go REST API, which native clients can also enable for external integrations.

### 🌍 Environment

1.  Go 1.27.4
2.  Flutter 3.41.6

### 📋 Clone

git clone git@github.com:GopeedLab/gopeed.git

### 🤝 Contributing

See CONTRIBUTING.md.

### 🏗️ Build

#### Desktop

Set up Flutter desktop development using the official Flutter desktop guide, and make sure a working C toolchain is available for cgo. Then run the commands for your platform.

Commands:

-   Windows

go build -tags nosqlite -ldflags="\-w -s" -buildmode=c-shared -o ui/flutter/windows/libgopeed.dll github.com/GopeedLab/gopeed/bind/desktop
cd ui/flutter
flutter build windows

-   macOS

go build -tags nosqlite -ldflags="\-w -s" -buildmode=c-shared -o ui/flutter/macos/Frameworks/libgopeed.dylib github.com/GopeedLab/gopeed/bind/desktop
cd ui/flutter
flutter build macos

-   Linux

go build -tags nosqlite -ldflags="\-w -s" -buildmode=c-shared -o ui/flutter/linux/bundle/lib/libgopeed.so github.com/GopeedLab/gopeed/bind/desktop
cd ui/flutter
flutter build linux

#### Mobile

Mobile builds also require a working cgo toolchain. Install and initialize `gomobile`:

go install golang.org/x/mobile/cmd/gomobile@latest
go get golang.org/x/mobile/bind
gomobile init

Commands:

-   Android

gomobile bind -tags nosqlite -ldflags="\-w -s -checklinkname=0" -o ui/flutter/android/app/libs/libgopeed.aar -target=android -androidapi 21 -javapkg="com.gopeed" github.com/GopeedLab/gopeed/bind/mobile
cd ui/flutter
flutter build apk

-   iOS

gomobile bind -tags nosqlite -ldflags="\-w -s" -o ui/flutter/ios/Frameworks/Libgopeed.xcframework -target=ios github.com/GopeedLab/gopeed/bind/mobile
cd ui/flutter
flutter build ios --no-codesign

#### Web

Build the web app and server:

cd ui/flutter
flutter build web
cd ../../
rm -rf cmd/web/dist
cp -r ui/flutter/build/web cmd/web/dist
CGO\_ENABLED=0 go build -tags nosqlite,web -ldflags="\-s -w" -o bin/ github.com/GopeedLab/gopeed/cmd/web

❤️ Credits
----------

### 👥 Contributors

### 🏢 JetBrains

📄 License
----------

GPLv3
