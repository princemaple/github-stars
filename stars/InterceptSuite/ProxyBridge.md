---
project: ProxyBridge
stars: 7220
description: Proxy Client to force proxy to any Windows, MacOS, Linux, Android & iOS Application TCP and UDP traffic
url: https://github.com/InterceptSuite/ProxyBridge
---

ProxyBridge
===========

 

ProxyBridge is a free, open-source proxy client (Proxifier alternative) for **Windows**, **macOS**, **Linux**, **iOS** and **Android**. It forces the applications you choose to use a SOCKS5 or HTTP proxy for their TCP and UDP traffic, even apps with no proxy settings or that ignore them, with no changes to the app.

Tip

**ProxyBridge routes your traffic - InterceptSuite lets you see inside it.** Full MITM proxy with SSL/TLS inspection, live request editing, scripting, and support for TCP, UDP, StartTLS, DTLS, QUIC and more. Built by the same team. **Try InterceptSuite →**

Table of Contents
-----------------

-   Download
-   Features
-   Screenshots
-   Inspect redirected traffic with InterceptSuite
-   License
-   Author
-   Credits

**💖 Support ProxyBridge Development**  
_If you find ProxyBridge useful, consider sponsoring to support ongoing development and new features!_  
  

Sponsored  

**NodeMaven**: The most efficient proxy provider for Web Scraping and Automation with the Highest Quality IP on the market.

**Why NodeMaven?**

-   ZIP targeting
-   99.9% uptime
-   IP filtering: all proxies have fraud score <97%
-   No KYC required
-   Unique free tools: Proxy Bandwidth Checker, Meta Tag Checker, IP Lookup and others!

**Special codes for ProxyBridge users:**

-   `PB2X` - 2X traffic for Black Friday
-   `PB35` - 35% off Mobile and Residential Proxies
-   `PB25` - 25% off ISP (Static) Proxies

Download
--------

**Download ProxyBridge**  
Windows x64 · macOS (x64 & arm64) · Linux (x64 & ARM64)

The Android and iOS are under testing right now, hence build version is not yet availabe till final release. The iOS and Android apps are in iOS and Android, with build steps in each README if you want to try.

Older versions

Caution

**Beware of fake ProxyBridge downloads.** Some unofficial sites distribute malware under the ProxyBridge name. Download only from this repository or interceptsuite.com/download/proxybridge, or build from source. ProxyBridge contacts no server except its update feed (`download.interceptsuite.com/proxybridge.json`), on launch or when you check for updates.

Features
--------

-   **Per-process routing** - send traffic from chosen applications through SOCKS5 or HTTP proxies, or direct, or block it
-   **Works with proxy-unaware apps** - system-level interception, no changes to the application
-   **TCP and UDP** - HTTP/HTTPS, HTTP/3, SSH, RDP, databases, games, DTLS, DNS and more
-   **Flexible rules** - match processes, IPs, ports, protocols and host names, with wildcards and IPv4/IPv6
-   **GUI and CLI** on Windows, macOS and Linux, with profiles and rule import/export
-   **iOS and Android apps** - route a phone's traffic through a proxy by destination: domain, IP or CIDR, port and protocol

Screenshots
-----------

-   macOS screenshots
-   Windows screenshots
-   Linux screenshots
-   iOS screenshots
-   Android app

Inspect redirected traffic with InterceptSuite
----------------------------------------------

**InterceptSuite** is a cross-platform MITM proxy for inspecting, intercepting, and modifying network traffic. Use ProxyBridge to redirect application or system traffic to InterceptSuite's SOCKS5 proxy and inspect supported protocols in real time.

With InterceptSuite, you can:

-   **Intercept TLS/SSL:** Decrypt and inspect encrypted connections using MITM.
-   **Inspect multiple protocols:** Work with TCP, UDP, STARTTLS, DTLS, QUIC, and custom protocols.
-   **Modify traffic live:** Edit requests and responses before forwarding them.
-   **Analyze and replay:** Inspect traffic and replay captured data during testing.
-   **Automate workflows:** Use scripting to customize traffic handling and analysis.

**ProxyBridge gets the traffic to the proxy. InterceptSuite gives you the tools to inspect and work with it.**

**Start your free trial — no credit card required →**

License
-------

MIT License - See LICENSE file for details

Author
------

Sourav Kalal (X, LinkedIn) / InterceptSuite (X, LinkedIn)

Credits
-------

**Windows Implementation:** This project is built on top of WinDivert by basil00. WinDivert is a powerful Windows packet capture and manipulation library that makes kernel-level packet interception possible. Special thanks to the WinDivert project for providing such a robust foundation.

Based on the StreamDump example from WinDivert: https://reqrypt.org/samples/streamdump.html

The Windows GUI and CLI are written in native C using the Win32 API, keeping the footprint small and startup instant.

**macOS Implementation:** Built using Apple's Network Extension framework for transparent proxy capabilities on macOS.

**Linux Implementation:** Built on eBPF with a GTK3 GUI. See Linux/README.md.

**iOS Implementation:** Built on a Network Extension packet tunnel. The packet stack that turns the device's packets into TCP connections and UDP flows is hev-socks5-tunnel by heiher (MIT licence), which includes lwIP and other open-source libraries. Special thanks to the hev-socks5-tunnel project. See iOS/README.md.

**Android Implementation:** Built on the Android `VpnService`. The packet stack that turns the device's packets into TCP connections and UDP flows is hev-socks5-tunnel by heiher (MIT licence), which includes lwIP and other open-source libraries. Special thanks to the hev-socks5-tunnel project. See Android/README.md.
