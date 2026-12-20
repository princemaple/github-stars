---
project: crush
stars: 29780
description: Glamourous agentic coding for all 💘
url: https://github.com/charmbracelet/crush
---

Crush
=====

  

Your new coding bestie, now available in your favourite terminal.  
Your tools, your code, and your workflows, wired into your LLM of choice.

终端里的编程新搭档，  
无缝接入你的工具、代码与工作流，全面兼容主流 LLM 模型。

Features
--------

-   **Multi-Model:** choose from a wide range of LLMs or add your own via OpenAI- or Anthropic-compatible APIs
-   **Flexible:** switch LLMs mid-session while preserving context
-   **Session-Based:** maintain multiple work sessions and contexts per project
-   **LSP-Enhanced:** Crush uses LSPs for additional context, just like you do
-   **Extensible:** add capabilities via MCPs (`http`, `stdio`, and `sse`)
-   **Channel-Ready:** MCP servers can push real-time events into your session via Claude Channels — CI failures, webhooks, and more, acting on them without you typing a thing
-   **Works Everywhere:** first-class support in every terminal on macOS, Linux, Windows (PowerShell and WSL), Android, FreeBSD, OpenBSD, and NetBSD
-   **Industrial Grade:** built on the Charm ecosystem, powering 40k+ applications, from leading open source projects to business-critical infrastructure

Installation
------------

# Homebrew
brew install charmbracelet/tap/crush

# NPM (macOS, Linux, and Windows)
npm install -g @charmland/crush

# Arch Linux (btw)
yay -S crush

# Windows (Winget)
winget install charmbracelet.crush

# FreeBSD
pkg install crush

# Go
go install github.com/charmbracelet/crush@latest

Nix, Debian/Ubuntu, Fedora/RHEL, Scoop, FreeBSD, binaries, and more are covered in the installation guide.

Warning

Productivity may increase when using Crush and you may find yourself nerd sniped when first using the application. If the symptoms persist, join the Slack or Discord and nerd snipe the rest of us.

Getting Started
---------------

The quickest way to get started is to choose a Hyper model from the little model picker. Follow the steps to authenticate and you're ready to go.

Hyper, from Charm, is the official model provider for Crush. It’s built on open-weight models and is optimized for Crush, with an emphasis on high-quality inference. There are subscription and prepaid options, including zero data retention (ZDR). It's also GDPR compliant!

You can also use Crush with Anthropic, OpenAI, Gemini, OpenRouter, Bedrock, local models, and many more. Press ctrl+l to open the model picker and paste your API key, or see Providers.

Documentation
-------------

Everything else lives at crush.charm.land:

-   Configuration: `crushrc`, permissions, themes, notifications, and options
-   Providers: API keys, custom providers, Bedrock, Vertex AI, and local models
-   Integrations: MCPs, LSPs, skills, and hooks
-   Plugins: add providers and tools with a Bash script
-   Advanced: sessions, logging, metrics, provider updates, and secret redaction
-   Server: client/server mode and its HTTP API
-   Reference: CLI and environment variables

Crush also ships with a builtin skill for configuring itself, so most of the time you can just tell it what you want.

### By the Way

Is there a provider you’d like to see in Crush? Is there an existing model that needs an update?

Crush’s default model listing is managed in Catwalk, a community-supported, open source repository of Crush-compatible models, and you’re welcome to contribute. You can browse the catalog online on catwalk.charm.land.

Contributing
------------

See the contributing guide.

Whatcha think?
--------------

We’d love to hear your thoughts on this project. Need help? We gotchu. You can find us on:

-   Twitter
-   Slack
-   Discord
-   The Fediverse
-   Bluesky

License
-------

FSL-1.1-MIT

* * *

Part of Charm.

Charm热爱开源 • Charm loves open source
