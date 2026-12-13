---
project: netdata
stars: 81887
description: Full-stack observability · Metrics · Logs · Traces · Flows · Topology · Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI SRE · OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2000+ integrations
url: https://github.com/netdata/netdata
---

### Full-stack observability: the AI SRE that learns your stack!

**Metrics · Logs · Traces · Flows · Topology**  
Infrastructure · APM · NPM · DBM · RUM · Synthetics · Cloud · AI  
OpenTelemetry · SNMP · NetFlow/IPFIX/sFlow · IPMI · Redfish · 2,000+ integrations

  

  
  
  

**Visit our Home Page**

* * *

MENU: **WHO WE ARE** | **KEY FEATURES** | **GETTING STARTED** | **HOW IT WORKS** | **FAQ** | **DOCS** | **COMMUNITY** | **CONTRIBUTE** | **LICENSE**

Warning

People **get addicted to Netdata.** Once you use it on your systems, _there's no going back._

Important

**Netdata finds the root cause for you.** Machine learning scores every metric as it is collected, so when something breaks the evidence is already ranked. One click on an alert, an anomaly or any time range returns the cause, the impact and the timeline in about two minutes, with the evidence behind every conclusion. The AI SRE does the same on its own, day and night. See how it works.

* * *

WHO WE ARE
----------

Netdata is a full-stack observability platform with automated, evidence-first root cause analysis: infrastructure, application performance monitoring (OpenTelemetry traces, service maps, RED), digital experience (real user monitoring, synthetic monitoring), network performance monitoring (SNMP, topology, NetFlow/IPFIX/sFlow, traps, BGP), databases, logs (monitoring and management) and cloud, with an AI SRE that investigates across all of it.

Netdata is distributed and real-time. Netdata Agents collect, store and analyze data where it is generated, per second, with machine learning anomaly detection on every metric. Netdata Parents and Netdata Cloud combine them into one view, without centralizing the data. Netdata scales to 100,000+ nodes, and its Agent is open source.

**Netdata Design:**

-   **Understanding over traffic lights** – Monitoring tells you that something is wrong; observability tells you why. Netdata gives you both, from the same data.
-   **Everything, every second** – Netdata collects everything, every second, and engineers the cost down (about 0.6 bytes per sample) until choosing what to watch is no longer necessary.
-   **Independent hubs, not a central database** – Data stays close to where it is created, in independent hubs you place where they make sense. Netdata Cloud unifies and correlates them, and Netdata scales to 100,000+ nodes.
-   **Meaning at collection time** – Every piece of data gets its meaning when it is collected, so dashboards build themselves and every chart is correct.
-   **Machine learning that models your entire stack** – Every metric is scored for anomalies every second. Clusters of anomalies reveal hidden dependencies, show how problems cascade across systems, networks and applications, can identify issues before they become outages, steer root cause analysis with data, and surface the actual impact of failures.
-   **AI at the core** – Machine learning, a scoring engine and AI work together to deliver automated root-cause and impact analysis: ask for it on any alert or time range, or let the AI SRE run it for you. MCP servers give any AI assistant the same evidence.
-   **Expertise built in** – No query language and nothing to administer: the expertise is built into the product, so the whole team can investigate.
-   **Configured your way** – Automatic first, then as code, from the dashboard, or both.
-   **Open, and yours** – The engine is open source, speaks open standards and runs on your infrastructure.

Read Netdata Design for the reasoning behind each decision, and the Complete Product Description for every capability.

### Most Energy-Efficient Monitoring Tool

According to the University of Amsterdam study, Netdata is the most energy-efficient tool for monitoring Docker-based systems. The study also shows Netdata excels in CPU usage, RAM usage, and execution time compared to other monitoring solutions.

* * *

Key Features
------------

Area

What you get

**Root cause analysis and AI SRE**

Anomaly detection on every metric, Findings that show where to look, AI investigations that return cause, impact and timeline, an autonomous AI SRE, MCP servers for any AI assistant

**Infrastructure monitoring**

Systems, containers, Kubernetes, virtualization and hardware through 2,000+ integrations, per second

**Application performance monitoring**

Find any trace by ID, filter traces by any attribute, and see latency percentiles and errors for any slice of traffic, with service maps and browser sessions linked to backend traces. Traces stay on your infrastructure.

**Digital experience monitoring**

Real user monitoring with Core Web Vitals and JavaScript errors, Playwright journeys, Lighthouse audits, uptime

**Network performance monitoring**

Zero-configuration SNMP with 1,750+ device profiles, L2/L3 topology, NetFlow/IPFIX/sFlow, SNMP traps, BGP

**Database monitoring**

50+ databases and managed services, with live top-query views on 12 engines

**Logs monitoring**

systemd-journal, Windows Event Log and macOS unified logs queried in place on every node, with no shipping or extra storage

**Logs management**

Collect logs from any source through OpenTelemetry and syslog, search every field, and explore with facets and histograms. Logs are acknowledged only once safely on disk and are searchable as they arrive, with retention and offload to your own S3 storage.

**Cloud monitoring**

31 AWS services through CloudWatch, 38 Azure services through Azure Monitor, and Google Cloud

**Endpoint and edge monitoring**

Windows, macOS, IoT and embedded devices with the same Agent

**Alerting**

1,100+ stock alerts, your own alerts as code, from the UI or generated by AI, 30+ notification integrations

**Long-term retention**

About 0.6 bytes per sample, with tiered storage that keeps per-second, per-minute and per-hour history

**Scalability**

Independent hubs (Parents for metrics; Agents for devices, logs, traces and flows) unified by Netdata Cloud, 100,000+ nodes

* * *

Netdata Ecosystem
-----------------

This three-part architecture scales from a single node to fleets of 100,000+ nodes:

Component

Description

License

**Netdata Agent**

• Core engine: collection, storage, machine learning, alerting, streaming, export  
• Also a hub: Parents for metrics; Agents for SNMP, flows, traps, logs and traces  
• Runs on servers, cloud, Kubernetes, Windows, macOS and edge devices  
• MCP server built in

GPL v3+

**Netdata Cloud**

• Unifies and correlates all hubs in one view  
• Automated root cause analysis (Netdata AI) and the AI SRE  
• Traces explorer, Network Monitor, digital experience and uptime views  
• RBAC, SSO, SCIM  
• SaaS or Enterprise On-Prem  
• Free community tier  
• Data stays on your infrastructure

**Netdata UI**

• Dashboards and visualizations  
• Free to use  
• Included in standard packages  
• Latest version via CDN

NCUL1

What You Can Monitor
--------------------

With Netdata you can monitor all these components across platforms:

Component

Linux

FreeBSD

macOS

Windows

**System Resources**  
CPU, Memory and system shared resources

Full

Yes

Yes

Yes

**Storage**  
Disks, Mount points, Filesystems, RAID arrays

Full

Yes

Yes

Yes

**Network**  
Interfaces, Protocols, Firewall, etc

Full

Yes

Yes

Yes

**Hardware & Sensors**  
Fans, Temperatures, Controllers, GPUs, etc

Full

Some

Some

Some

**O/S Services**  
Resources, Performance and Status

Yes  
`systemd`

\-

\-

Yes  
`Windows Services`

**Processes**  
Resources, Performance, OOM, and more

Yes

Yes

Yes

Yes

**Logs Monitoring**  
Logs queried where the OS stores them

Yes  
`systemd`\-journal

\-

Yes  
unified logs

Yes  
`Windows Event Log`, `ETW`

**Logs Management**  
OpenTelemetry logs and syslog, collected and indexed

Yes

\-

Yes

\-

**Network Connections**  
Live TCP and UDP sockets per PID

Yes

Yes

Yes

Yes

**Network Performance Monitoring**  
SNMP devices, Topology, Traps, BGP

Full

Full

Full

Full

**Network Flows**  
NetFlow, IPFIX, sFlow

Yes

\-

\-

\-

**Containers**  
Docker/containerd, LXC/LXD, Kubernetes, etc

Yes

\-

\-

\-

**VMs** (from the host)  
KVM, qemu, libvirt, Proxmox, etc

Yes  
`cgroups`

\-

\-

Yes  
`Hyper-V`

**Synthetic Checks**  
Test APIs, TCP ports, Ping, Certificates, etc

Yes

Yes

Yes

Yes

**Packaged Applications**  
nginx, apache, postgres, redis, mongodb,  
and hundreds more

Yes

Yes

Yes

Yes

**Cloud Services**  
AWS, Azure and Google Cloud

Yes

Yes

Yes

Yes

**Custom Applications**  
OpenMetrics and StatsD

Yes

Yes

Yes

Yes

**OpenTelemetry (OTLP)**  
Metrics, logs and traces over gRPC and HTTP

Yes

\-

Yes

\-

On Linux, you can continuously monitor all kernel features and hardware sensors for errors, including Intel/AMD/Nvidia GPUs, PCI AER, RAM EDAC, IPMI, S.M.A.R.T, Intel RAPL, NVMe, fans, power supplies, and voltage readings.

* * *

Getting Started
---------------

You can install Netdata on all major operating systems. To begin:

### 1\. Install Netdata

Choose your platform and follow the installation guide:

-   Linux Installation
-   macOS
-   FreeBSD
-   Windows
-   Docker Guide
-   Kubernetes Setup

Note

You can access the Netdata UI at `http://localhost:19999` (or `http://NODE:19999` if remote).

### 2\. Configure Collectors

Netdata auto-discovers most metrics, but you can manually configure some collectors:

-   All collectors
-   SNMP monitoring

### 3\. Configure Alerts

You can use 1,100+ stock alerts, add your own, and send notifications to:

`email`, `Slack`, `Telegram`, `PagerDuty`, `Discord`, `Microsoft Teams`, and more.

Note

Email alerts work by default if there's a configured MTA.

### 4\. Configure Parents

You can centralize dashboards, alerts, and storage with Netdata Parents:

-   Streaming Reference

Note

You can use Netdata Parents for central dashboards, longer retention, and alert configuration.

### 5\. Connect to Netdata Cloud

Sign in to Netdata Cloud and connect your nodes for:

-   Root cause analysis of any alert, anomaly or time range, with Netdata AI
-   Access from anywhere
-   Horizontal scalability and multi-node dashboards
-   UI configuration for alerts and data collection
-   Role-based access control
-   Free tier available

Note

Netdata Cloud is optional. Your data stays in your infrastructure.

Live Demo Sites
---------------

**See Netdata in action**  
**FRANKFURT** | **NEWYORK** | **ATLANTA** | **SANFRANCISCO** | **TORONTO** | **SINGAPORE** | **BANGALORE**  
_These demo clusters run with default configuration and show real monitoring data._  
_Choose the instance closest to you for the best performance._

* * *

How It Works
------------

Netdata Agents collect, store, analyze and alert where data is created. Hubs concentrate each kind of data where you choose, and Netdata Cloud unifies them into one view.

flowchart LR
  subgraph Sources\[What you monitor\]
    S1\[Servers, VMs, containers, Kubernetes\]
    S2\[Network devices: SNMP, flows, traps\]
    S3\[Hardware: IPMI, Redfish\]
    S4\[Applications: OpenTelemetry traces and logs\]
    S5\[Browsers and synthetic checks\]
  end
  subgraph Hubs\[Hubs you place per site, region or team\]
    H1\[Agents and Parents: metrics\]
    H2\[Agents: network devices and hardware\]
    H3\[Agents: logs, traces, flows, RUM\]
  end
  C\[Netdata Cloud: one view, correlated\]:::mainNode
  S1 --> H1
  S2 --> H2
  S3 --> H2
  S4 --> H3
  S5 --> H3
  H1 <--> C
  H2 <--> C
  H3 <--> C

  classDef mainNode fill:#f0f0f0,stroke:#333,stroke-width:1px,color:#333

Loading

-   **Agents** run on every system and collect, store, analyze and alert where the data is created.
-   **Hubs** concentrate each kind of data where you choose. They are independent: capacity grows by adding hubs, and a problem in one hub stays in that hub.
-   **Netdata Cloud** routes every query to the hubs that hold the answer and correlates the results into one view. It is not in the data path.

### Inside every Agent

flowchart TB
  A\[Netdata Agent\]
  A1(Collect) --> A
  A2(Store) --> A
  A3(Learn) --> A
  A4(Detect) --> A
  A5(Check) --> A
  A6(Stream) --> A
  A7(Archive) --> A
  A8(Query) --> A
  A9(Score) --> A

Loading

With each Agent you can:

1.  **Collect** – Gather metrics from systems, containers, apps, logs, APIs, and synthetic checks.
2.  **Store** – Save metrics to a high-efficiency, tiered time-series database.
3.  **Learn** – Train ML models per metric using recent behavior.
4.  **Detect** – Identify anomalies using trained ML models.
5.  **Check** – Evaluate metrics against pre-set or custom alert rules.
6.  **Stream** – Send metrics to Netdata Parents in real time.
7.  **Archive** – Export metrics to Prometheus, InfluxDB, OpenTSDB, Graphite, and others.
8.  **Query** – Access metrics via an API for dashboards or third-party tools.
9.  **Score** – Use a scoring engine to find patterns and correlations across metrics.

Note

Learn more: Netdata's architecture

Agent Capabilities
------------------

With the Netdata Agent, you can use these core capabilities out-of-the-box:

Capability

Description

**Collection**

• 2,000+ integrations  
• Systems, containers, VMs, hardware sensors  
• SNMP devices, NetFlow/IPFIX/sFlow, SNMP traps  
• OpenMetrics, StatsD, and OpenTelemetry (OTLP metrics, logs and traces)  
• Real user monitoring and synthetic checks

**Resolution**

• Per-second collection  
• Real-time visualization with 1-second latency  
• High-resolution metrics

**Machine Learning**

• ML models trained at the edge  
• Automatic anomaly detection per metric  
• Scoring engine that ranks what changed in any time window

**Logs Monitoring**

• systemd-journal, Windows Event Log and macOS unified logs queried in place  
• No log shipping, pipelines or extra storage  
• Rich log visualization

**Logs Management**

• OpenTelemetry logs and syslog from any source  
• Every field searchable, with facets and histograms  
• Acknowledged only once safely on disk  
• Searchable as logs arrive  
• Retention by size, age and count; offload to your own S3 storage

**APM and Traces**

• Find any trace by ID  
• Filter by any attribute  
• Latency percentiles and errors for any slice of traffic  
• Per-service request rate, errors and duration  
• Service map

**Streaming and Replication**

• Parent-Child relationships  
• Flexible centralization  
• Multi-level replication and retention

**Visualization**

• NIDL data model  
• Auto-generated dashboards  
• No query language needed

**Alerting**

• 1,100+ stock alerts and your own  
• Multiple notification methods  
• Evaluated on every Agent, without Netdata Cloud

**AI and MCP**

• MCP server on every Agent and Parent  
• Any AI assistant can query metrics, logs, alerts and live views

**Operations**

• Auto-detection  
• Zero-touch ML  
• Scales to 100,000+ nodes  
• CI/CD friendly

**Extensibility**

• Modular architecture  
• Configurable as code, from the UI, or both  
• Integrates with existing tools

* * *

CNCF Membership
---------------

  
Netdata actively supports and is a member of the Cloud Native Computing Foundation (CNCF).  
It is one of the most starred projects in the CNCF landscape.

* * *

Our Story
---------

**All heroes have a great origin story. Click to discover ours.**  

In 2013, at the company where Costa Tsaousis was COO, a significant percentage of their cloud-based transactions failed silently, severely impacting business performance.

Costa and his team tried every troubleshooting tool available at the time. None could identify the root cause. As Costa later wrote:

“_I couldn’t believe that monitoring systems provide so few metrics and with such low resolution, scale so badly, and cost so much to run._”

Frustrated, he decided to build his own monitoring tool, starting from scratch.

That decision led to countless late nights and weekends. It also sparked a fundamental shift in how infrastructure monitoring and troubleshooting are approached, both in method and in cost.

* * *

FAQ
---

**Is Netdata secure?**  

Yes. Netdata follows OpenSSF best practices, has a security-first design, and is regularly audited by the community.

-   Security design
-   Security policies and advisories

**Does Netdata use a lot of resources?**  

No. Even with ML and per-second metrics, Netdata uses minimal resources.

-   Under 5% of one CPU core and about 200 MB of RAM on a typical server, with machine learning enabled
-   About 30 MiB of RAM on edge devices configured as a lightweight Child
-   A Parent handles about 500 nodes or 2 million metrics per second; add Parents to grow

> You can use the **Netdata Monitoring** section in the dashboard to inspect its resource usage.

**How much data retention is possible?**  

As much as your disk allows.

With Netdata you can use tiered retention:

-   Tier 0: per-second resolution
-   Tier 1: per-minute resolution
-   Tier 2: per-hour resolution

These are queried automatically based on the zoom level.

**Can Netdata scale to many servers?**  

Yes. With Netdata you can:

-   Scale out with independent hubs: Parents for metrics, and Agents for network devices, logs, traces and flows
-   Add capacity by adding hubs; queries run in parallel where the data is
-   Scale to 100,000+ nodes; Netdata Cloud SaaS serves more than 100,000 reachable nodes

> Netdata Cloud unifies and correlates all hubs into one view.

**Is disk I/O a concern?**  

No. Netdata minimizes disk usage:

-   Metrics are flushed to disk every 17 minutes, spread out evenly
-   Uses direct I/O and compression (ZSTD)
-   Can run entirely in RAM or stream to a Parent

> You can use `alloc` or `ram` mode for no disk writes.

**Can Netdata replace my current monitoring stack?**  

Yes. Netdata is one product for infrastructure, applications, digital experience, networks, databases, logs and cloud.

-   No manual setup or dashboards needed
-   Built-in machine learning, alerts, dashboards, correlations and automated root cause analysis
-   Takes in Prometheus, OpenTelemetry, Nagios and StatsD data, so existing exporters and instrumentation keep working

**How is Netdata different from commercial SaaS tools?**  

With Netdata you can store all metrics on your infrastructure—no sampling, no aggregation, no loss.

-   High-resolution metrics by default
-   ML per metric, not shared models
-   Root cause analysis that starts from evidence ranked by machine learning, not from a blank prompt
-   Scales to 100,000+ nodes without skyrocketing cost

**What if I feel overwhelmed?**  

You can start small:

-   Use the dashboard's table of contents and search
-   Explore anomaly scoring ("AR" toggle)
-   Open the Anomalies tab: it lists the periods worth looking at
-   Create custom dashboards in Netdata Cloud

> Docs and guides

**Do I have to use Netdata Cloud?**  

No. Netdata Cloud is optional.

Netdata works without it, but with Cloud you can:

-   Access remotely with SSO
-   Save dashboard customizations
-   Configure alerts centrally
-   Collaborate with role-based access

**What telemetry does Netdata collect?**  

Anonymous telemetry helps improve the product. You can disable it:

-   Add `--disable-telemetry` to the installer, or
-   Create `/etc/netdata/.opt-out-from-anonymous-statistics` and restart Netdata

> Telemetry helps us understand usage, not track users. No private data is collected.

**Who uses Netdata?**  

You'll join users including:

-   Major companies (Amazon, ABN AMRO Bank, Facebook, Google, IBM, Intel, Netflix, Samsung)
-   Universities (NYU, Columbia, Seoul National, UCL)
-   Government organizations worldwide
-   Infrastructure-intensive organizations
-   Technology operators
-   Startups and freelancers
-   SysAdmins and DevOps professionals

* * *

📖 Documentation
----------------

Visit Netdata Learn for full documentation and guides. Start with the core documents:

-   Welcome to Netdata: what Netdata is and the outcomes it delivers
-   Netdata Design: what Netdata believes about observability and how its design delivers it
-   Complete Product Description: every capability

Note

Includes deployment, configuration, alerting, exporting, troubleshooting, and more.

* * *

🎉 Community
------------

Join the Netdata community:

-   Discord
-   Forum
-   GitHub Discussions

Note

Code of Conduct

Follow us on: Twitter | Reddit | YouTube | LinkedIn

* * *

🙏 Contribute
-------------

We welcome your contributions.

Ways you help us stay sharp:

-   Share best practices and monitoring insights
-   Report issues or missing features
-   Improve documentation
-   Develop new integrations or collectors
-   Help users in forums and chats

Note

Contribution guide

* * *

📜 License
----------

The Netdata ecosystem includes:

-   **Netdata Agent** – Open-source core (GPLv3+). **Includes** data collection, storage, ML, alerting, APIs and **redistributes** several other open-source tools and libraries.
    -   Netdata Agent License
    -   Netdata Agent Redistributed
-   **Netdata UI** – Closed-source but free to use with Netdata Agent and Cloud. Delivered via CDN. It integrates third-party open-source components.
    -   Netdata Cloud UI License
    -   Netdata UI third-party licenses
-   **Netdata Cloud** – Closed-source, with free and paid tiers. Adds remote access, SSO, scalability.
