---
project: cloudflare_temp_email
stars: 12233
description: Self-host temporary email on your own domain with Cloudflare Workers. Send and receive mail with attachments and use SMTP, IMAP, or Telegram. | 基于 Cloudflare Workers 自建域名临时邮箱，支持收发邮件、附件、SMTP、IMAP 和 Telegram。
url: https://github.com/dreamhunter2333/cloudflare_temp_email
---

Cloudflare Temp Email - Free Temporary Email Service
====================================================

**English** | 简体中文 | 日本語 | Español | Português (Brasil) | Deutsch | العربية | 繁體中文 | Français | Русский | Italiano

> This project is for learning and personal use only. Please do not use it for any illegal activities, or you will be responsible for the consequences.

**A fully-featured temporary email service!**

-   **Completely Free** - Built on Cloudflare's free services with zero cost
-   **High Performance** - Rust WASM email parsing for extremely fast response
-   **Modern UI** - Responsive design with multi-language support and easy operation
-   **Address Password** - Support setting individual passwords for email addresses to enhance security
-   **Agent-friendly** - Built-in mailbox `skill` for AI agents
-   **Mobile admin** - Community client CloudMail for Android admin and mailbox management

Star History Table of Contents

-   Cloudflare Temp Email - Free Temporary Email Service
    -   Deployment Documentation - Quick Start
    -   Live Demo
    -   Core Features
    -   Technical Architecture
    -   Changelog

Deployment Documentation - Quick Start
--------------------------------------

### Deploy with an AI agent

Copy this prompt into your AI agent:

```
Help me deploy Cloudflare Temp Email using this guide: list what I need first, then share the frontend and API URLs and the verification results after deployment.
https://temp-mail-docs.awsl.uk/en/guide/quick-start
```

Documentation | Feature guide

Live Demo
---------

Try it now → https://mail.awsl.uk/

Service Status Monitoring

Live service status

Service

Monitoring

Backend

Frontend

Core Features
-------------

-   **Mail** — Read, search, forward and send mail with attachments. Use AI to extract codes, summarize or translate messages.
-   **Addresses and accounts** — Create mailboxes on your domains, protect them with passwords, and link them to accounts with OAuth2 or passkey sign-in.
-   **Administration** — Manage roles, sending permissions, spam controls and scheduled cleanup.
-   **Integrations** — Use SMTP and IMAP, Telegram, webhooks, S3-compatible storage or an AI agent.
-   Web interface and Worker API messages (11): English, Simplified Chinese, Traditional Chinese, Japanese, Spanish, Brazilian Portuguese, German, Arabic, French, Russian, and Italian.
-   The Worker API returns English messages for an unsupported language code.

Full feature list · Illustrated feature guide

Technical Architecture
----------------------

-   **Web interface** — Vue 3, Vite and TypeScript power the inbox and admin console on Cloudflare Pages. Pages Functions forward API requests to the Worker.
-   **Mail and API** — Cloudflare Email Routing delivers incoming messages to the TypeScript Worker. The Worker handles mailbox operations, user accounts and admin APIs.
-   **Storage** — D1 stores mail and mailbox records. KV holds settings such as global sender filters, and attachment downloads can use S3-compatible storage such as R2 when configured.
-   **Parsing and mail clients** — The Rust WebAssembly module parses MIME messages. An optional Python proxy connects standard SMTP and IMAP clients to the Worker API.

System architecture, tech stack and components

Changelog
---------

See CHANGELOG for the latest updates.
