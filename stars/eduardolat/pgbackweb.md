---
project: pgbackweb
stars: 2662
description: 🐘 Effortless PostgreSQL backups with a user-friendly web interface! 🌐💾
url: https://github.com/eduardolat/pgbackweb
---

PG Back Web
===========

🐘 Effortless PostgreSQL backups with a user-friendly web interface! 🌐💾

Note

**We're growing! New name, bigger future**

PG Back Web is becoming **UFO Backup**! The new name reflects a future where the project expands beyond PostgreSQL, making powerful backups simple and accessible for everyone

Sponsors
--------

Thank you to the following sponsors for supporting PG Back Web! Your contributions help keep the project running and growing! 🚀

  
FetchGoat - Simplifying Logistics

Why PG Back Web?
----------------

PG Back Web isn't just another backup tool. It's your trusted ally in ensuring the security and availability of your PostgreSQL data:

-   🎯 **Designed for everyone**: From individual developers to teams.
-   ⏱️ **Save time**: Automate your backups and forget about manual tasks.
-   ⚡ **Plug and play**: Don't waste time with complex configurations.

Features
--------

-   📦 **Intuitive web interface**: Manage your backups with ease, no database expertise required.
-   📅 **Scheduled backups**: Set it and forget it. PG Back Web takes care of the rest.
-   📈 **Backup monitoring**: Visualize the status of your backups with execution logs.
-   📤 **Instant download & restore**: Restore and download your backups when you need them, directly from the web interface.
-   🖥 **Multi-version support**: Compatible with PostgreSQL 13, 14, 15, 16, 17, 18, and 19.
-   📁 **Local & S3 storage**: Store backups locally or add as many S3 buckets as you want for greater flexibility.
-   ❤️‍🩹 **Health checks**: Automatically check the health of your databases and destinations.
-   🔔 **Webhooks**: Get notified when a backup finishes, failed, health check fails, or other events.
-   🔒 **Security first**: PGP encryption to protect your sensitive information.
-   🛡️ **Open-source trust**: Open-source code under AGPL v3 license, backed by the robust pg\_dump tool.
-   🌚 **Dark mode**: Because we all love dark mode.

Installation
------------

PG Back Web is available as a Docker image. You just need to set 3 environment variables and you're good to go!

Here's an example of how you can run PG Back Web with Docker Compose, feel free to adapt it to your needs:

services:
  pgbackweb:
    image: eduardolat/pgbackweb:latest
    ports:
      - "8085:8085" # Access the web interface at http://localhost:8085
    volumes:
      - ./backups:/backups # If you only use S3 destinations, you don't need this volume
    environment:
      # Optional environment variables are ignored, see the configuration section below for more details
      PBW\_ENCRYPTION\_KEY: "my\_secret\_key" # Change this to a strong key
      PBW\_POSTGRES\_CONN\_STRING: "postgresql://postgres:password@postgres:5432/pgbackweb?sslmode=disable"
    depends\_on:
      postgres:
        condition: service\_healthy

  postgres:
    image: postgres:18
    environment:
      POSTGRES\_USER: postgres
      POSTGRES\_DB: pgbackweb
      POSTGRES\_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - ./data:/var/lib/postgresql/data
    healthcheck:
      test: \["CMD-SHELL", "pg\_isready -U postgres"\]
      interval: 5s
      timeout: 5s
      retries: 5

You can watch this youtube video to see how easy it is to set up PG Back Web.

Configuration
-------------

You only need to configure the following environment variables:

-   `PBW_ENCRYPTION_KEY`: Your encryption key. Generate a strong random one and store it in a safe place, as PG Back Web uses it to encrypt sensitive data.
    
-   `PBW_POSTGRES_CONN_STRING`: The connection string for the PostgreSQL database that will store PG Back Web data.
    
-   `PBW_LISTEN_HOST`: Optional. Host for the server to listen on, default 0.0.0.0
    
-   `PBW_LISTEN_PORT`: Optional. Port for the server to listen on, default 8085
    
-   `PBW_PATH_PREFIX`: Optional. Path prefix for the application URL. Use this when you want to serve the application under a subpath (e.g., `/pgbackweb`). Must start with `/` and not end with `/`. Default is empty.
    
-   `PBW_TRUSTED_PROXIES`: Optional. Comma-separated trusted proxy IPs or CIDRs (IPv4/IPv6), e.g. `172.20.0.10,10.50.0.0/24`. Enables client IP detection via `X-Forwarded-For`. Empty by default: forwarded headers are ignored and clients behind the same proxy share a login rate limit. Only trust proxies you control.
    
-   `PBW_WEBHOOK_ALLOWED_CIDRS`: Optional. Comma-separated IPs or CIDRs (IPv4/IPv6) that webhooks can reach besides public addresses, e.g. `10.50.0.25,172.20.0.0/24`. Empty by default. Only allow networks you control.
    
-   `TZ`: Optional. Your timezone. Default is `UTC`. This impacts logging, backup filenames and default timezone in the web interface.
    

Webhooks
--------

-   Webhooks can only reach public addresses by default. To send them to a service on your own network, add its IP or CIDR to `PBW_WEBHOOK_ALLOWED_CIDRS`.
-   Webhooks connect directly to their destination and ignore `HTTP_PROXY` and `HTTPS_PROXY`.
-   Up to 64 KiB of each response body is saved; longer bodies are cut off. Responses with more than 32 KiB of headers are rejected.
-   If a webhook can't be delivered, the reason is written to the logs.

Screenshot
----------

Reset password
--------------

You can reset your PG Back Web password by running the following command in the server where PG Back Web is running:

docker exec -it <container\_name\_or\_id\> sh -c change-password

You should replace `<container_name_or_id>` with the name or ID of the PG Back Web container, then just follow the instructions.

Next steps
----------

In this link you can see a list of features that have been confirmed for future updates:

Next steps ⏭️

Join the Community
------------------

Got ideas to improve PG Back Web? Contribute to the project! Every suggestion and pull request is welcome.

License
-------

This project is 100% open source and is licensed under the AGPL v3 License - see the LICENSE file for details.

* * *

💖 **Love PG Back Web?** Give us a ⭐ on GitHub and share the project with your colleagues. Together, we can make PostgreSQL backups more accessible to everyone!
