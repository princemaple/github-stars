---
project: tailremote
stars: 11767
description: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Omarchy), ultra-low-latency, butter smooth, over Tailscale & LAN.
url: https://github.com/LewisOrton/tailremote
---

  

TailRemote
==========

**The fastest remote desktop. 0.5 MB native host (macOS · Windows · Omarchy) over Tailscale & LAN.**

**iPad, Android & Steam Apps · Join TestFlight →**

**Website**  ·  **Docs**  ·  **#1 Benchmark**  ·  **Mac Benchmark**  ·  **SKILL.md**  ·  **Support**

**English** · 简体中文 · 繁體中文 · 日本語 · 한국어 · Deutsch · Français · Español · Português

  
  

  

> Every modern browser already decodes hardware HEVC over WebRTC. Your devices already share an encrypted WireGuard tunnel. Yet remote desktop software still demands 100 MB Electron clients, cloud accounts, and third-party relays.
> 
> **TailRemote is the missing 0.5 MB native host.** Install it on macOS, Windows, or Omarchy (Arch Linux · Hyprland), open a link or scan a QR code on any desktop, iPad, or phone, and your screen is right there - at up to 120fps, peer-to-peer.

  

Real-World Benchmark
--------------------

**▶ 4K60 Video** · **Full Report** · **Mac Benchmark** · **Benchmark Repo**

  

Quick Start
-----------

Ask your agent to install it:

```
Read https://tailremote.com/SKILL.md and install TailRemote on this machine.
```

Or, if you prefer the traditional way:

Platform

Requirements

Direct Download

**macOS**

macOS 13.0+ (Apple Silicon)

TailRemote-arm64.dmg (0.54 MB) · R2 Mirror

**Windows**

Windows 10 / 11 (x64)

TailRemote-windows-x64-setup.exe (0.52 MB) · Portable .zip · R2 Mirror

**Omarchy**

Arch Linux · Hyprland (x86\_64)

Arch `.pkg.tar.zst` (272 KB) · `pacman -U tailremote-*.pkg.tar.zst`

1.  **Install the host** on the machine you want to control - on macOS, drag **TailRemote.app** to `/Applications` and grant **Screen Recording** & **Accessibility**; on Windows, run the single-file installer (see windows/README.md); on Omarchy (Arch Linux · Hyprland), install the `.pkg.tar.zst` package with `sudo pacman -U tailremote-*.pkg.tar.zst` and enable the user service with `systemctl --user enable --now tailremote-host.service`.
2.  **Enable HTTPS Certificates** in your Tailscale Admin Console - or switch TailRemote to **LAN / VPN** mode for local networks, Headscale, NetBird, ZeroTier, or custom WireGuard.
3.  **Connect** by opening `https://<your-machine>.ts.net:7443` in any browser or scanning the QR code in TailRemote - no TailRemote viewer app needed (in Tailscale mode, your viewing device needs tailnet access; in LAN / VPN mode, open directly).

> **Restrictive Tailscale grants / firewalls:** the web UI uses `tcp:7443`, while WebRTC media uses ephemeral peer-to-peer UDP (`udp:*`). Allow both from viewer to host so ICE does not stall at `checking`.

  

How It Compares
---------------

**TailRemote**

TeamViewer / AnyDesk

RustDesk

Parsec

Moonlight + Sunshine

**Browser viewer (no viewer app)**

**Yes (any browser)**

Web (account / cloud)

Web (Pro / preview)

No

No

**Host package size**

**0.54 MB** macOS / **0.52 MB** Win / **272 KB** Omarchy

~100-200 MB+

~20-40 MB

~25-70 MB

~40-100+ MB

**No vendor cloud & no paywall**

**Yes** (AGPL-3.0, Tailscale / LAN)

No (paid / popups)

Self-host or relay

Account / Warp paid

**Yes** (LAN / VPN)

**Hardware HEVC up to 120fps**

**Yes**

No (office FPS)

Partial

**Yes**

**Yes**

**Virtual display + Match screen**

**Yes** (native / 1-click VDD)

Limited / paid

Manual setup

Paid (Warp)

Manual setup

**Remote unlock (Lock / UAC)**

**Yes** (native helper)

**Yes**

**Yes**

Limited

**Yes**

**Agent-ready CLI + `SKILL.md`**

**Yes**

No

No

No

No

**Ad-hoc support for non-tech users**

No (needs Tailscale or LAN/VPN)

**Yes**

**Yes**

Account

No (LAN / VPN)

**Linux host**

**Yes** (Omarchy · Arch / Hyprland)

**Yes**

**Yes**

Client only

**Yes**

**HDR / 4:4:4 / Gamepad streaming**

No (4:2:0 SDR desktop focus)

No

No

**Yes** (4:4:4 paid)

**Yes**

  

Under the Hood
--------------

  
  
  
  

  

-   **Custom pure-C WebRTC engine (`TailRTC`)** - Replaces Google's multi-megabyte `libwebrtc` with a small C11 stack (`tailrtc/`) supporting hardware HEVC/H.264 video (`VideoToolbox`, NVENC, AMF, QuickSync, VA-API), Opus audio (Apple `AudioToolbox` on macOS, in-tree `TailOpus` on Windows & Linux), congestion control, and data channels. Brings the signed macOS `.dmg` down to **`0.54 MB`**.
-   **Zero-framework native hosts** - Written directly against OS APIs: pure AppKit and `Network.framework` on macOS, pure Win32/Direct2D and Winsock2 on Windows (`0.52 MB` installer), and pure C11 Wayland Hub UI, PipeWire audio, Wayland input/clipboard, automatic display wake & sleep inhibit, and Wake-on-LAN on Omarchy (`Arch Linux · Hyprland`, `272 KB` `.pkg.tar.zst` package). No WebView, no FFmpeg, and no bundled runtime DLLs.
-   **Built for desktop and touch** - Opens as a frameless desktop app window on macOS and Windows, or a native Wayland Hub UI on Omarchy; on phones and tablets, adds a smooth local cursor, floating touch controls with one-handed hold-and-slide drag, OS-aware modifier keys (`⌘ ⌃ ⌥ ⇧` / `Ctrl Win Alt`), **`Maxxing`** / **`Data Saver`** stream modes, and drag-and-drop file transfer (**Downloads**, **Desktop**, **Clipboard**).
-   **Virtual displays & remote unlock** - Creates native HiDPI virtual displays on headless Macs, offers a 1-click signed virtual display driver on Windows, supports Hyprland headless virtual displays (`--headless`) on Omarchy, and includes an optional local background helper so you can unlock the Lock Screen and answer UAC prompts remotely.

### `TailRTC` vs. Google `libwebrtc` Benchmark

Measured on Apple M3 Pro (`macOS 27.2`, `swift test -c release`, commit `55cca6c`) on a high-entropy modern desktop workload (`1440p120 HEVC`, `4K60 HEVC`, and impaired `1440p60`), driving both Google `libwebrtc` and `TailRTC` into the same black-box `libwebrtc` receiver through a seeded UDP network-impairment proxy (full details in tailrtc/README.md):

View exact TailRTC vs. libwebrtc benchmark numbers

Workload (Apple M3 Pro, Release)

TailRTC

Google libwebrtc M158

Delta

1440p120 HEVC · Steady p99 (120.3 fps, 0 vs 20 drops)

**11.7 ms**

87.3 ms

**\-87%**

1440p120 HEVC · Full p99 (351/351 vs 341/361 decoded)

**33.4 ms**

159.8 ms

**\-79%**

4K60 HEVC · Full p99 (60.0 fps, 0 vs 11 drops)

**23.9 ms**

151.2 ms

**\-84%**

1440p60 Step 20→4→15 Mbps · p95 (139 vs 2,930 drops)

**126 ms**

1,723 ms

**\-92%**

1440p60 H.264 Clean LAN (0 drops)

**60.0 fps**

0.5 fps

**120×**

1440p60 · 3% Loss + 80 ms RTT (0 queue drops)

**39.6 fps**

4.8 fps

**8.2×**

79.8 KiB DataChannel Ordered Delivery (SCTP)

**24.9 ms**

27.0 ms

**\-8%**

Binary Footprint (compressed signed `.dmg` vs uncompressed arm64 `WebRTC.framework`)

**0.49 MB**

12.1 MiB

**\-96%**

### `TailHTTP` Benchmark (macOS, Windows & Linux)

All three hosts replace third-party HTTP libraries (`FlyingFox 0.27.1` on macOS, `cpp-httplib 0.20.1` on Windows, and `GNU libmicrohttpd 1.0.11` on Linux) with purpose-built RFC 9112 HTTP/1.1 servers (`TailHTTP`, zero external HTTP dependencies) verified against black-box contract tests:

View exact TailHTTP loopback benchmark numbers (macOS · Windows · Linux)

Platform & Baseline

Metric

TailHTTP

Baseline

Delta

**macOS** (M3 Pro, vs. FlyingFox 0.27.1)

256 MiB Download

**1,901 MiB/s**

1,163 MiB/s

**1.63×**

**macOS**

256 MiB Upload

**1,025 MiB/s**

528 MiB/s

**1.94×**

**macOS**

64 MiB Chunked Upload

**513 MiB/s**

121 MiB/s

**4.25×**

**macOS**

256 MiB Peak RAM

**8.3 MiB**

267.8 MiB

**\-97%**

**macOS**

Stripped Binary

**1.47 MiB**

2.28 MiB

**\-35%**

**Windows** (i9-14900K, vs. cpp-httplib 0.20.1)

256 MiB Download

**715 MiB/s**

388 MiB/s

**1.84×**

**Windows**

256 MiB Upload

**697 MiB/s**

568 MiB/s

**1.23×**

**Windows**

Concurrent API + 256 MiB

**10.2k req/s**

1.57k req/s

**6.46×**

**Windows**

256 MiB Peak RAM

**30.8 MiB**

283.4 MiB

**\-89%**

**Windows**

32-Client Keep-Alive

**16.8k req/s**

14.7k req/s

**+15%**

**Linux** (Ryzen 5 4600H, vs. libmicrohttpd 1.0.11)

256 MiB Download

**3,750 MiB/s**

3,281 MiB/s

**+14%**

**Linux**

256 MiB Upload

**2,929 MiB/s**

2,561 MiB/s

**+14%**

**Linux**

64 MiB Chunked Upload

**2,189 MiB/s**

1,791 MiB/s

**+22%**

**Linux**

Concurrent API + 256 MiB

**216.9k req/s**

181.7k req/s

**+19%**

**Linux**

32-Client Keep-Alive (p99 0.35 vs 0.43 ms)

**325.6k req/s**

277.7k req/s

**+17%**

**Linux**

256 MiB Peak RAM

**2.62 MiB**

6.14 MiB

**\-57%**

**Linux**

Stripped Binary

**26.4 KiB**

260.2 KiB

**\-90%**

  

CLI & AI Agents
---------------

macOS, Windows, and Omarchy ship a clean `tailremote` CLI with plain-text output for humans and AI agents (see SKILL.md):

tailremote start                                           # Start host silently & print URL (Omarchy: tailremote up)
tailremote status                                          # URL, displays, permissions, active sessions & peers
tailremote wake <peer|mac\>                                 # Wake a sleeping peer over LAN or Tailnet relay (macOS / Windows)
tailremote display add --width 1920 --height 1080 --hidpi  # Create a 2x HiDPI virtual display (macOS)
tailremote stop                                            # Stop host (Omarchy: systemctl --user stop tailremote-host.service)

**Build from source & development**  

# macOS (Swift 5.10+ / Xcode Command Line Tools)
./macos/install.sh
open ~/Applications/TailRemote.app

# Windows (CMake 3.24+ / Visual Studio 2022 Build Tools)
.\\windows\\build.ps1 -Architecture x64

# Omarchy / Arch Linux (CMake + Ninja + Wayland + PipeWire)
./tailrtc/scripts/build\_mbedtls\_min.sh
cmake -S linux -B linux/build -G Ninja -DCMAKE\_BUILD\_TYPE=Release
cmake --build linux/build

See **docs/DEVELOPMENT.md** for Apple notarization (`macos/release.sh`), benchmark harness, and E2E test instructions.

  

Philosophy
----------

Broader Linux desktop support beyond Omarchy / Hyprland is next.

TailRemote is an **opinionated, open-source** (not open-contribution) project maintained clean-room, so external pull requests and suggested code patches or implementations are not needed or accepted (PRs are closed automatically). What genuinely helps is opening an Issue with clear bug reports and reproduction steps, test cases, real-world diagnostics (including `tailremote status`), or feature and design directions.

  

Star History
------------

  

Support
-------

If TailRemote replaced a paid remote desktop subscription or saved you a headache, consider supporting ongoing development:

* * *

Licensed under AGPL-3.0 · Security · Third-Party Licenses  
Built by Lewis Orton · X (@mumblinglewis) · Support
