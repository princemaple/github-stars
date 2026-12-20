---
project: browserless
stars: 14037
description: Self-hosted headless browsers in Docker for Puppeteer, Playwright and AI agents. Or use our cloud.
url: https://github.com/browserless/browserless
---

### You write the script. We run the browsers, on your servers.

Real browsers for AI agents and automation, in our cloud or yours.

     

  

📋 Table of Contents
--------------------

-   Get Started in Seconds
-   BrowserQL
-   Features
-   Customisable Deployment Options
-   Why Browserless?
-   More from Browserless
-   Licensing

🚀 Get Started in Seconds!
--------------------------

Get up and running in three simple steps:

### Step 1: Run the Docker image

docker run -p 3000:3000 ghcr.io/browserless/chromium

### Step 2: Open the docs in your browser

Visit http://localhost:3000/docs

**✅ Success!** Your browser service is live at `ws://localhost:3000`

### Step 3: Connect your script with Puppeteer or Playwright

**📘 Puppeteer Example**

import puppeteer from 'puppeteer-core';

const browser \= await puppeteer.connect({
  browserWSEndpoint: 'ws://localhost:3000',
});

const page \= await browser.newPage();
await page.goto('https://example.com');
console.log(await page.title());
await browser.close();

**🎭 Playwright Example**

import pw from 'playwright-core';

const browser \= await pw.chromium.connect(
  'ws://localhost:3000/chromium/playwright',
);

const page \= await browser.newPage();
await page.goto('https://example.com');
console.log(await page.title());
await browser.close();

**Note:** For Firefox or WebKit, run `ghcr.io/browserless/firefox`, `ghcr.io/browserless/webkit` or `ghcr.io/browserless/multi` and connect with `pw.firefox` or `pw.webkit` to `/firefox/playwright` or `/webkit/playwright`.

  

### Output:

```
Example Domain
```

BrowserQL
---------

The open-source image includes primitive browser actions through BrowserQL over HTTP or WebSocket. Detector avoidance and captcha solving are premium capabilities, not part of this API.

curl 'http://localhost:3000/chromium/bql?token=YOUR\_TOKEN' \\
  -H 'Content-Type: application/json' \\
  --data '{"query":"mutation { goto(url: \\"https://example.com\\") { status } title { title } }"}'

For a persistent session, connect to the same path over WebSocket with the `graphql-transport-ws` subprotocol, send `connection_init`, then send a `subscribe` operation after receiving `connection_ack`. The acknowledgement includes the server's capabilities. Chrome and Edge use `/chrome/bql` and `/edge/bql` when installed.

See BrowserQL usage for both WebSocket modes, subscriptions, export chaining and errors, and module extensions for adding fields through standard GraphQL SDL and dependency injection.

✨ Features
----------

### General Features

-   **Parallelism and queueing** — Handle multiple sessions with configurable concurrency limits
-   **Debug Viewer** — Actively view and debug running browser sessions in real-time
-   **Unforked libraries** — Works seamlessly with standard Puppeteer and Playwright
-   **Fonts & emoji** — All system fonts and emoji support out-of-the-box
-   **Configurable timeouts** — Set session timers and health-checks to keep things running smoothly
-   **Error tolerant** — If Chrome crashes, Browserless won't
-   **ARM64 architecture support** — Full support for ARM64 platforms including Apple Silicon; Edge is the one exception and remains amd64-only

### Premium Features

Our Self-serve cloud and Enterprise offerings include all the general features plus extras, such as:

-   **BrowserQL** for avoiding detectors and solving captchas
-   **Hybrid automations** for streaming live browser sessions during scripts
-   **Persistent Sessions** for persisting browser state (cookies, cache, localStorage) across multiple sessions with configurable data retention up to 90 days
-   **Session Replay** for recording and debugging browser sessions with event capture and video playback
-   **Chrome Extensions Support** for loading custom extensions including ad blockers, captcha solvers, etc.
-   **Advanced Captcha/Stealth Routes** for enhanced anti-detection with Captcha solving, fingerprint randomization, and residential proxy rotation
-   **REST APIs** for tasks such as retrieving HTML, PDFs or Screenshot etc.
-   **Inbuilt residential proxy** for automatic IP rotation and geo-targeting with residential proxy networks
-   **/smart-scrape API** for intelligently scraping any URL using cascading strategies (HTTP fetch, proxy, headless browser, captcha solving)
-   **/crawl API** for asynchronously crawling entire websites and scraping every discovered page into structured, LLM-ready data
-   **/map API** for discovering all URLs on a website via sitemaps and link extraction, with search-based relevance ranking
-   **/search API** for searching the web and optionally scraping each result page into structured formats (markdown, HTML, links, or screenshots)
-   **MCP Server** for connecting AI assistants (Claude Desktop, Cursor, VS Code, Windsurf) directly to Browserless browser automation
-   **Webhook Integrations** for queue alerts, rejections, timeouts, errors, and health failures

🚢 Customisable Deployment Options
----------------------------------

Select the deployment model that best fits your needs:

### 🔓 Open Source (Self-Hosted)

Free, self-hosted solution with core browser automation capabilities.

**Best for:** Testing, development, and small projects

↓ Quickstart above · Docs

### 🏢 Enterprise Docker (Self-Hosted)

Full Enterprise features in a self-hosted container.

**Best for:** Production workloads requiring data sovereignty

→ Learn More · Docs

### ☁️ Cloud (Self-Serve)

Fully managed, pay-as-you-go service with automatic scaling.

**Best for:** Quick starts and rapid prototyping

→ Start Free · Docs

### 🔒 Private Deployment

Custom Enterprise infrastructure across major cloud providers.

**Best for:** Large-scale enterprise deployments

→ Contact Sales · Docs

### 🚀 One-Click Deploy

Deploy the open source image to your own server with a hosting provider template.

> **Want to dive deeper?** Check out this detailed guide for advanced stuff including Docker configuration, hosting providers, SDK extensions, and more.
> 
> Moving from our cloud to self-hosting? See cloud to self-hosted. Still running `browserless/chrome` (v1)? See the v1 migration guide.

### Protected browser egress (Linux)

Protected egress is opt-in. With `BROWSER_EGRESS_NAMESPACE` unset, browser launches do not require network isolation, including for SDK configurations that already configure URL-level network ranges.

1.  Provision a dedicated Linux network namespace and apply your destination policy before starting Browserless. Enforce the configured IPv4 and IPv6 ranges on outbound connections. Allow only the required local services, including the Browserless self-origin on its configured port. If you allow an upstream proxy, enforce the same policy at that proxy and disallow traffic through untrusted forwarders.
2.  Start the Browserless service in that namespace as an unprivileged user. Keep namespace handles and firewall management outside the control of browser sessions. The launch check is opt-in: it only runs when `BROWSER_EGRESS_NAMESPACE` is set. Set `BROWSER_EGRESS_NAMESPACE` to the absolute path of the operator-pinned namespace handle as seen by the service (for example, `/run/netns/browserless`). Do not use `/proc/self/ns/net` as the handle.
3.  In that namespace, review and test the policy, including allowed and denied connections. Set `BROWSER_EGRESS_RULESET_SHA256` to the SHA-256 digest of `/usr/sbin/nft --stateless list ruleset` output for that approved policy. Grant the service user passwordless sudo for that exact read-only command only, with no extra arguments. Do not grant firewall write access. At each protected launch Browserless checks the namespace and compares the live ruleset to the pinned digest. Update the pin only after reviewing and testing a policy change. Browserless does not install rules or validate policy on an external proxy.

### Page creation with `/json/new`

With `TOKEN` set, opening a new page through the Chrome or Edge page WebSocket requires either the token or the `webSocketDebuggerUrl` returned by `PUT /json/new`. That URL is signed and works for one minute, so clients that call `/json/new` with the token and then connect to the returned URL keep working unchanged. Connecting to an existing page, installs without `TOKEN`, and `STRICT_TOKEN_USE` behave as before.

The signing key is derived from `TOKEN`, so every worker that shares the token accepts URLs issued by any of them. For a key that does not depend on the token's strength, set the optional `BROWSER_PAGE_SIGNING_KEY` to the same random value on every worker. Nothing needs to be set to upgrade.

💡 Why Browserless?
-------------------

**Running Chrome in the cloud or CI sucks.**

Missing fonts. Random crashes. Dependency hell. Lambda limits. You know the drill.

**Browserless solves this** by handling browsers as a managed service — locally or in our cloud — so you can focus on automation, not infrastructure. We've taken care of the hard parts: system packages, font libraries, security patches, scaling strategies, and CVEs.

You still own your script. You still control your code. We just make sure the Browser runs smoothly, every time.

🧭 More from Browserless
------------------------

-   `browserless-mcp`: give any AI agent a real browser through the Model Context Protocol.
-   `browserless-cli`: turn logins from your local browser into reusable cloud profiles, from your terminal.
-   `bap-py`: Python client for the Browser Automation Protocol (BAP).
-   Plugins: Claude Code, Cursor, Gemini CLI, n8n, Dify.
-   Framework examples: LangChain, LlamaIndex, Agno, Mastra.
-   All repositories

YouTube · Blog · Changelog · Status · X · LinkedIn

📜 Licensing
------------

SPDX-License-Identifier: SSPL-1.0 OR Browserless Commercial License.

If you want to use Browserless to build commercial sites, applications, or in a continuous-integration system that's closed-source then you'll need to purchase a commercial license. This allows you to keep your software proprietary whilst still using browserless. You can purchase a commercial license here.

**What a commercial license grants you**

-   Priority support on issues and features.
-   On-premise running as well as running on public cloud providers for commercial/CI purposes for proprietary systems.
-   Ability to modify the source (forking) for your own purposes.
-   A new admin user-interface.

Not only does it grant you a license to run such a critical piece of infrastructure, but you are also supporting further innovation in this space and our ability to contribute to it.

If you are creating an open source application under a license compatible with the Server Side License 1.0, you may use Browserless under those terms.

Need help? Reach out to us at **support@browserless.io**
