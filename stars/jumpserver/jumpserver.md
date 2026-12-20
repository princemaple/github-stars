---
project: jumpserver
stars: 32157
description: JumpServer is an Open-source Privileged Access Management (PAM) platform with AI-powered capabilities, providing DevOps and IT teams a unified workspace to securely access SSH, RDP, Kubernetes, databases, websites, RemoteApp, VirtualApp, and more.
url: https://github.com/jumpserver/jumpserver
---

An open-source PAM platform (Bastion Host)
------------------------------------------

Fully self-hosted. Works offline. No runtime telemetry.

English · 中文(简体) · 中文(繁體) · 日本語 · Português (Brasil) · Español · Français · Русский · 한국어 · Tiếng Việt

  

What is JumpServer?
-------------------

JumpServer is an open-source Privileged Access Management (PAM) platform with AI-powered capabilities. It gives DevOps and IT teams a unified workspace for secure access to SSH, RDP, Kubernetes, databases, websites, RemoteApp, VirtualApp, and more.

Version Maintenance
-------------------

5.x is actively maintained, 4.10.x is an LTS release, and 3.10.x receives critical fixes only. V3 Community Edition (CE) reaches end of life on **December 31, 2026**, and Enterprise Edition (EE) on **December 31, 2028**.

See SECURITY.md for version maintenance status and how to report security vulnerabilities.

Quickstart
----------

Prepare a clean 64-bit Linux server with at least 4 CPU cores and 8 GB of RAM.

curl -sSL https://github.com/jumpserver/jumpserver/releases/latest/download/quick\_start.sh | bash

Open `https://<jumpserver-host>/` in your browser, replacing `<jumpserver-host>` with the IP address or domain name of the host running JumpServer.

-   Username: `admin`
-   Password: `ChangeMe`

Screenshots
-----------

  
Dashboard

  
Asset management

  
AI assistant

  
Remote desktop (RDP)

**More screenshots**  

  
SSH connection

  
Terminal AI prompt

  
KoKo TUI asset browser

  
KoKo TUI session manager

  
KoKo classic home screen

  
KoKo classic asset list

Components
----------

JumpServer groups its components by role. Core projects provide the platform, web interface, terminal, protocol connections, and AI capabilities. Enterprise components extend application and protocol access. Supporting services handle session recordings and host operations, while deployment tools simplify installation and web delivery.

### Core Projects

Project

Version

Description

JumpServer

Open-source Privileged Access Management platform

Lina

JumpServer web interface

Luna

JumpServer web terminal and native client

KoKo

JumpServer general-purpose protocol connector and proxy

Chen

JumpServer web database connector

Kael

JumpServer AI component

### Enterprise Components

Project

Version

Description

Tinker

JumpServer Windows application connector (free for Community Edition)

Panda

JumpServer Enterprise Edition Linux application connector

Razor

JumpServer Enterprise Edition RDP protocol proxy

Magnus

JumpServer Enterprise Edition database protocol proxy

Nec

JumpServer Enterprise Edition VNC protocol proxy

### Supporting Services

Project

Version

Description

Video Worker

JumpServer Enterprise Edition session recording transcoding worker

JDMC

JumpServer Enterprise Edition host operations and management service

### Deployment & Tooling

Project

Version

Description

Installer

JumpServer installation and management tool

Docker Web

JumpServer web gateway and static assets

Contributing
------------

Contributions are welcome. See CONTRIBUTING.md for guidelines.

License
-------

Copyright (c) 2014-2026 FIT2CLOUD, All rights reserved.

Licensed under The GNU General Public License version 3 (GPLv3) (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

https://www.gnu.org/licenses/gpl-3.0.html

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.
