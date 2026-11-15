---
project: ProxyBridge
stars: 7123
description: Simple Proxy Client to force proxy to any Windows/MacOS/Linux Application TCP and UDP traffic
url: https://github.com/InterceptSuite/ProxyBridge
---

ProxyBridge
===========

 

ProxyBridge is a lightweight, open-source universal proxy client (Proxifier alternative) that provides transparent proxy routing for applications on **Windows**, **macOS**, and **Linux**. It redirects TCP and UDP traffic from specific processes through SOCKS5 or HTTP proxies, with the ability to route, block, or allow traffic on a per-application basis. ProxyBridge fully supports both TCP and UDP proxy routing and works at the system level, making it compatible with proxy-unaware applications without requiring any configuration changes.

Tip

**ProxyBridge routes your traffic - InterceptSuite lets you see inside it.** Full MITM proxy with SSL/TLS inspection, live request editing, scripting, and support for TCP, UDP, StartTLS, DTLS and more. Built by the same team. **Try InterceptSuite →**

Table of Contents
-----------------

-   ProxyBridge
    -   Table of Contents
    -   Download
        -   🌐 Official Download Portal
        -   📦 Release Packages
            -   Linux One-Command Quick Install:
    -   Features
    -   Documentation
    -   Screenshots
        -   macOS
        -   Windows
            -   GUI
            -   CLI
        -   Linux
            -   GUI
            -   CLI
    -   Use Cases
    -   InterceptSuite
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

### 🌐 Official Download Portal

Visit our **Official Download Page** for the latest automated builds and platform detection.

### 📦 Release Packages

Platform

Download Link

Package Type

System Requirements

**Windows**

**Download Installer**

`.exe`

Windows 10+ (64-bit), Admin privileges

**macOS**

**Download Installer**

`.pkg` (Universal)

macOS 13.0+ ARM/x64 (Ventura or later)

**Linux**

**Download Tarball**

`.tar.gz` (x64 and arm64)

x64 or arm64, kernel 5.11+ with BTF and cgroup v2, root to install

#### Linux One-Command Quick Install:

curl -Lo deploy.sh https://raw.githubusercontent.com/InterceptSuite/ProxyBridge/refs/heads/master/Linux/deploy.sh && sudo bash deploy.sh

#### macOS via Homebrew (official):

brew install --cask proxybridge

#### Windows via winget:

winget install InterceptSuite.ProxyBridge

Warning

The winget package is **community-maintained and not official**. It may lag behind releases or be unverified. For guaranteed-latest, verified builds always use the Official Download Page.

Note

For historical versions, change logs, and direct access to raw assets, visit the GitHub Releases page.

Features
--------

-   **Cross-platform** - Available for Windows, macOS and Linux
-   **Dual interface** - Feature-rich GUI and powerful CLI for all use cases
-   **Process-based traffic control** - Route, block, or allow traffic for specific applications
-   **Universal compatibility** - Works with proxy-unaware applications
-   **Multiple proxy protocols** - Supports SOCKS5 and HTTP proxies
-   **System-level interception** - Reliable packet capture at kernel/network extension level
-   **No configuration needed** - Applications work without any modifications
-   **Protocol agnostic** - Compatible with TCP and UDP protocols (HTTP/HTTPS, HTTP/3, databases, RDP, SSH, games, DTLS, DNS, etc.)
-   **Traffic blocking** - Block specific applications from accessing the internet or any network (LAN, localhost, etc.)
-   **Flexible rules** - Direct connection, proxy routing, or complete blocking per process
-   **Advanced rule configuration** - Target specific processes, IPs, ports, protocols (TCP/UDP), and hostnames with wildcard support - full IPv4 and IPv6 support on Windows
-   **Process exclusion** - Prevent proxy loops by excluding proxy applications
-   **Import/Export rules** - Share rule configurations across systems with JSON-based import/export

Caution

**Beware of Fake ProxyBridge Downloads**

Multiple **fake ProxyBridge download sources** have been identified. Some of these sources distribute **unwanted binaries** and **malicious software**.

❌ **Do NOT download ProxyBridge from any third-party or unofficial sources.**

✅ **Official ProxyBridge sources (only):**

-   GitHub Repository: https://github.com/InterceptSuite/ProxyBridge/
-   Official Website: https://interceptsuite.com/download/proxybridge

If you prefer not to use prebuilt binaries, you may safely build ProxyBridge yourself by following the **Contribution Guide** and compiling directly from the **official source code**.

ProxyBridge does not communicate with any external servers except its own update feed at `https://download.interceptsuite.com/proxybridge.json` for update checks (triggered only on app launch or manual update checks);

Documentation
-------------

Important

**📖 Full Documentation**

Everything you need to get started and go deep:

-   Installation and setup guides
-   Proxy rules and rule configuration
-   CLI reference
-   UDP, IPv6, HTTP/3, DTLS setup
-   Troubleshooting and advanced usage

**interceptsuite.com/docs/proxybridge**

Screenshots
-----------

### macOS

  
_ProxyBridge GUI - Main Interface_

  
_Proxy Settings Configuration_

  
_Proxy Rules Management_

  
_Add/Edit Proxy Rule_

### Windows

#### GUI

  
_ProxyBridge GUI - Main Interface_

  
_Proxy Settings Configuration_

  
_Proxy Rules Management_

  
_Live Connections - proxied connections and UDP flows right now_

#### CLI

  
_ProxyBridge CLI Interface_

### Linux

#### GUI

  
_ProxyBridge GUI - Main Interface_

  
_Proxy Settings Configuration and the five-step proxy test_

  
_Proxy Rules Management_

  
_Add/Edit Proxy Rule - IP networks and domain names in one list_

  
_Live Connections - proxied connections and UDP flows right now_

#### CLI

  
_ProxyBridge CLI running a profile_

Use Cases
---------

-   Redirect proxy-unaware applications (games, desktop apps) through InterceptSuite/Burp Suite for security testing
-   Route specific applications through Tor, SOCKS5 or HTTP proxies
-   Intercept and analyze traffic from applications that don't support proxy configuration
-   Test application behavior under different network conditions
-   Analyze protocols and communication patterns

InterceptSuite
--------------

ProxyBridge is a **proxy client** - it routes your application traffic through any SOCKS5 or HTTP proxy. It does not inspect or modify the traffic itself.

**InterceptSuite** is a **MITM SOCKS5 proxy server** built for traffic interception and analysis. Point ProxyBridge at InterceptSuite and you can inspect everything:

-   Full TLS/SSL interception and certificate spoofing
-   TCP, UDP, StartTLS, DTLS traffic analysis
-   Live request and response editing
-   Scripting and automation

ProxyBridge routes the traffic in. InterceptSuite sees inside it.

**Try InterceptSuite →**

License
-------

MIT License - See LICENSE file for details

Author
------

Sourav Kalal / InterceptSuite

Credits
-------

**Windows Implementation:** This project is built on top of WinDivert by basil00. WinDivert is a powerful Windows packet capture and manipulation library that makes kernel-level packet interception possible. Special thanks to the WinDivert project for providing such a robust foundation.

Based on the StreamDump example from WinDivert: https://reqrypt.org/samples/streamdump.html

The Windows GUI and CLI are written in native C using the Win32 API, keeping the footprint small and startup instant.

**macOS Implementation:** Built using Apple's Network Extension framework for transparent proxy capabilities on macOS.

**Linux Implementation:** Built on eBPF: programs attached to the root cgroup hook the socket calls of applications (`connect`, `sendmsg`, `recvmsg`) and send only the connections your rules select to a local relay, which talks SOCKS5 or HTTP to your proxy. No packets are queued and no iptables rules are added; if ProxyBridge stops, traffic simply goes direct. A root service owns the engine and the window runs as the normal user. The GUI uses GTK3 for native Linux desktop integration. See Linux/README.md.
