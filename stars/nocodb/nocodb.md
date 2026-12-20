---
project: nocodb
stars: 65761
description: 🔥 🔥 🔥 A Free & Self-hostable Airtable Alternative
url: https://github.com/nocodb/nocodb
---

NocoDB
======

The no-code platform for databases, internal apps, automations and AI agents.  
Run it in our cloud or on your own servers.

**Website** • **Discord** • **Community** • **Twitter** • **Reddit** • **Documentation**

**See other languages »**

What is NocoDB?
===============

Most internal tools start as a spreadsheet somebody outgrew. NocoDB is where teams build the replacement, one layer at a time:

-   **A database.** Start with a table, link it to others, and look at the same records as a grid, kanban board, calendar, gallery or form. Change the view, not the data.
-   **Internal apps.** Put pages and dashboards on top of the tables for the people who use them, with charts that read live from the records.
-   **Automations.** Decide what happens to each record: webhooks, workflows and scripts take care of the busywork.
-   **AI.** Describe what you need in plain words and NocoAI builds the tables, workflows and dashboards, asking before anything destructive. Your own agents reach the same data through the built-in MCP server.

Already run PostgreSQL or MySQL? Skip the import: connect the database and build on the real tables. It stays the source of truth.

65k stars on GitHub. Trusted by 40,000+ companies.

Join Our Community
==================

Installation
============

To try NocoDB without installing anything, start for free on NocoDB Cloud.

One command, your servers
-------------------------

Auto-upstall sets up NocoDB on a Linux server for production use. It installs Docker if it is missing and generates a Docker Compose stack with PostgreSQL and Redis.

bash <(curl -sSL https://install.nocodb.com/noco.sh) --quick

That starts NocoDB on port 8080 with no questions asked. For HTTPS on your own domain, with a Let's Encrypt certificate that renews itself:

bash <(curl -sSL https://install.nocodb.com/noco.sh) --quick \\
  --domain=nocodb.example.com --acme-email=ops@example.com

Leave out `--quick` and the installer asks for a domain and whether to use the bundled PostgreSQL and Redis or ones you already run. Run the command again later to upgrade. The script and all of its flags are in docker-compose/1\_Auto\_Upstall, and ready-made Compose files for managed databases, custom certificates and private CAs are in docker-compose/examples.

Docker with SQLite
------------------

docker run -d \\
  --name noco \\
  -v "$(pwd)"/nocodb:/usr/app/data/ \\
  -p 8080:8080 \\
  nocodb/nocodb:latest

Docker with PostgreSQL
----------------------

docker run -d \\
  --name noco \\
  -v "$(pwd)"/nocodb:/usr/app/data/ \\
  -p 8080:8080 \\
  -e NC\_DB="pg://host.docker.internal:5432?u=root&p=password&d=d1" \\
  -e NC\_AUTH\_JWT\_SECRET="569a1821-0a93-45e8-87ab-eb857f20a010" \\
  nocodb/nocodb:latest

Other Methods
-------------

> Prebuilt binaries are no longer published. The `get.nocodb.com` download links have been discontinued; please use one of the Docker based methods above instead.

For more installation methods such as Docker Compose, Kubernetes and Helm, please refer to our docs

> When running locally access nocodb by visiting: http://localhost:8080/dashboard

Screenshots
===========

  
**Kanban**

  
**Calendar**

  
**Gallery**

  
**Form**

  
**Dashboard**

  
**Gantt**

Features
========

### Database

-   **Views.** Grid, gallery, form, kanban, calendar, map, list, timeline and Gantt, each with its own filters, sorts, grouping and hidden fields. Lock a view, or share it publicly with an optional password.
-   **Field types.** Text, long and rich text, numbers, currency, percent, duration, rating, dates, single and multi select, attachments, users, checkbox, email, phone, URL, JSON, barcode and QR code.
-   **Relations.** Link records across tables, then pull values through with lookups and summarise them with rollups and formulas.
-   **Computed fields.** Formulas with a library of functions, buttons that open a URL or fire a webhook, and created and last-modified stamps on every record.
-   **Spreadsheet editing.** Copy and paste ranges, drag to fill, update many records at once, undo and redo, and see totals at the foot of every column.
-   **Forms.** Share a form to collect records, prefill it from a link, or switch to survey mode to ask one question at a time.
-   **Roles.** Owner, creator, editor, commenter and viewer, set per base.
-   **Collaboration.** Comments on records, a history of who changed what, and notifications.
-   **Sharing.** Share a whole base or a single view with a public link, and download any view as CSV or Excel.
-   **Import.** Bring data in from Airtable, CSV, Excel or JSON.
-   **Schema tools.** A relationship diagram of every table, and one-click duplication of tables and bases.
-   **Everyday comfort.** Search within a view, jump anywhere with the command palette, and work in light or dark mode in 40 languages.

### Internal apps

-   **Interfaces.** Build pages on top of your tables for each team that uses them, and choose who sees what.
-   **Dashboards.** Number tiles and bar, line, pie and donut charts that read live from your records.
-   **Docs.** Write documents alongside the tables they describe.

### Your own database

-   Connect PostgreSQL, MySQL, SQL Server or Oracle as a data source and work on the live tables alongside the ones NocoDB manages.

### Automations and integrations

-   **Workflows and scripts.** Chain triggers and actions without code, or write a script when you need more control.
-   **Webhooks** on record insert, update and delete.
-   **Chat:** Slack, Discord, Mattermost, Microsoft Teams, Twilio and WhatsApp.
-   **Email:** SMTP, AWS SES and MailerSend.
-   **Storage:** AWS S3, Google Cloud Storage, MinIO, Cloudflare R2, Backblaze B2 and other S3-compatible services.

### APIs and AI agents

-   **NocoAI.** Describe what you need in plain words and it builds the tables, workflows and dashboards, asking before anything destructive.
-   **MCP server** so Claude, Cursor and other AI agents can read and write your bases.
-   **REST APIs** for every table, with generated Swagger documentation and API tokens.
-   **NocoDB SDK** for JavaScript and TypeScript.

### Security and administration

-   **Permissions.** Table, field and row-level permissions on top of roles.
-   **SSO and audit logs.** Single sign-on, and a log of who did what.

### Mobile apps (coming soon)

NocoDB is coming soon to iOS and Android: every view, every record and NocoAI in your pocket, on NocoDB Cloud or your own server.

Contributing
============

Please refer to Contribution Guide.

Why are we building this?
=========================

Most internet businesses equip themselves with either spreadsheet or a database to solve their business needs. Spreadsheets are used by Billion+ humans collaboratively every single day. However, we are way off working at similar speeds on databases which are way more powerful tools when it comes to computing. Attempts to solve this with SaaS offerings have meant horrible access controls, vendor lock-in, data lock-in, abrupt price changes & most importantly a glass ceiling on what's possible in the future.

Our Mission
===========

Our mission is to provide the most powerful no-code interface for databases, accessible to every internet business across the world. By making this capability broadly available under a fair and sustainable model, we aim to democratise access to powerful computing tools and enable a billion-plus people to develop radical tinkering and building abilities on the internet.

License
=======

This project is licensed under Sustainable Use License.

Contributors
============

Thank you for your contributions! We appreciate all the contributions from the community.
