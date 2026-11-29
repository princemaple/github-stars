---
project: VaultS3
stars: 1745
description: Lightweight, S3-compatible object storage server with built-in web dashboard. Single binary, low memory, encryption at rest.
url: https://github.com/Kodiqa-Solutions/VaultS3
---

**Lightweight S3-compatible object storage. Single binary, idles in 17 MB of RAM, built-in dashboard.**

Quick start · Features · Docs · S3 API · Dashboard · Docker

* * *

* * *

Why VaultS3?
------------

Note

**This is a one-person project, and you should know that before you trust it with your data.**

I built VaultS3 for myself. I was running MinIO, the pieces I depended on moved behind a paid tier, and I did not want to rent back something I already had. So I wrote my own.

It is on GitHub because I doubt I was the only one in that position. What you get is a maintainer who runs this in production himself and fixes things because he runs into them too. What you do not get is a company standing behind it. That is the trade, and I would rather you made the call with your eyes open.

If something breaks, open an issue. If you would rather fix it yourself, pull requests are welcome.

Object storage has several good open-source options, and which one fits depends on what you are optimising for. Here are the facts, measured or taken from each project's own documentation, and below them an honest answer about when to pick something else.

VaultS3

MinIO

Silo

RustFS

SeaweedFS

Garage

GitHub stars³

1.7k

61k¹

4.8k

36k

36k

4.9k

License

AGPL-3.0

AGPL-3.0

AGPL-3.0

Apache-2.0

Apache-2.0

AGPL-3.0

Maintained in the open

**Yes**

Archived¹

Yes

Yes

Yes

Yes

RAM, idle²

**17 MiB**

184 MiB

101 MiB

70 MiB

98 MiB

23 MiB

Components to run

**1**

1

1

1

3

1

> ¹ MinIO removed the admin console from its Community Edition in 2025 and archived the open-source repository in February 2026, so its star count reflects a project that is no longer developed in the open. Full management now requires the paid AIStor product. ² Measured August 2026 on one host, all six idle with no traffic, Docker working set after a 110 second settle, second reading taken to confirm the figures had stopped moving. **Memory under load is higher for every one of them**: VaultS3 peaks around 185 MiB writing 64 MiB objects at concurrency 16. Reproduce it with `docker stats --no-stream`.

> ³ Star counts read from each project's repository on 23 November 2026, checked automatically every week. Garage is developed on its own Forgejo instance, so its figure comes from the official GitHub mirror at `deuxfleurs-org/garage`.

### When to pick something else

-   **You already run MinIO** and want it to keep working: **Silo**. A community fork by Pigsty that keeps the line maintained and restores the console MinIO cut. Same on-disk format, same API, same `MINIO_*` variables, so an existing deployment carries on unchanged.
-   **AGPL is a problem for you**: **RustFS** or **SeaweedFS**, both Apache-2.0. RustFS is also the largest of these by adoption, though its own README still marks distributed mode, lifecycle and KMS as under testing.
-   **You need a distributed filesystem**, not only object storage: **SeaweedFS**, with a mature FUSE mount and a filer layer. It runs as master, volume and filer rather than one process.
-   **You want the smallest possible replicated store** and do not need erasure coding or versioning: **Garage**, which idles in 23 MiB and is deliberately narrow in scope.

### When VaultS3 is the answer

One binary, the smallest footprint of the six, and the things you would otherwise assemble or pay for already in the box: a full dashboard, IAM with policies and OIDC, versioning with diff and rollback, per-bucket encryption with rotation and crypto-shredding, erasure coding, Raft clustering, active-active replication, lifecycle, notifications, a FUSE mount, full-text and vector search, virus scanning and scheduled backups. No paid tier holds any of it back, and there is no telemetry.

### How this compares to Amazon S3

S3 is the API VaultS3 implements, not a competitor you would swap it for. If you are weighing self-hosting against S3 itself, these are the trade-offs, and most of them favour S3:

VaultS3

Amazon S3

Durability

Your disks and configuration

11 nines, across 3+ availability zones by default

Scale

~10M objects per node, a billion needs ~30 nodes

Effectively unlimited

Operations & compliance

Yours, including any certification

No infrastructure to run. AWS is certified, your configuration still isn't

Cost

Hardware. **No per-request or egress charges**

Per GB, per request, per GB egressed

Exit path

Ordinary files and a BoltDB index behind the S3 API

S3 API

**Self-hosting wins when** egress or request charges dominate your bill, when the data has to stay on hardware you control, when clients are on the same network as the storage, or when you need a cost that does not move with traffic. **S3 wins** when you want durability and availability you do not have to engineer, scale you do not have to plan for, or an audit whose scope stops at your own configuration instead of reaching all the way down to the disks.

> S3 figures reflect publicly available AWS information as of **August 2026**, please open an issue if a cell is out of date. AWS changes storage classes and pricing more often than the projects in the table above change features.

Quick start
-----------

docker run -d --name vaults3 -p 9000:9000 --stop-timeout 35 \\
  -e VAULTS3\_ACCESS\_KEY=myadmin \\
  -e VAULTS3\_SECRET\_KEY=mysupersecret \\
  -v vaults3-data:/data -v vaults3-meta:/metadata \\
  eniz1806/vaults3

The S3 API and the dashboard both listen on port 9000:

aws --endpoint-url http://localhost:9000 s3 mb s3://my-bucket
aws --endpoint-url http://localhost:9000 s3 cp ./file.txt s3://my-bucket/
open http://localhost:9000/dashboard/

No config file is needed. VaultS3 starts on its built-in defaults, creates the directories it needs, and generates an admin secret that it prints once on first start. Set `VAULTS3_ACCESS_KEY` and `VAULTS3_SECRET_KEY` before the first start to use your own.

The image also carries `vaults3-cli`, built from the same commit as the server, so day-2 work needs nothing else installed:

docker exec vaults3 vaults3-cli user create alice
docker exec vaults3 vaults3-cli key create alice --bucket my-bucket   # prints the key pair once

Prefer a package or a plain binary? Every release ships `.deb`, `.rpm` and `.apk` packages, static binaries for Linux, macOS and Windows, a `checksums.txt` signed with the project's release key, an SPDX SBOM per platform, and a Sigstore provenance bundle you can verify offline:

sudo apt install ./vaults3\_5.0.16\_amd64.deb
sudo systemctl enable --now vaults3
gh attestation verify vaults3\_5.0.16\_amd64.deb --repo Kodiqa-Solutions/VaultS3

Building from source is `make build`. Kubernetes is a Helm chart (`helm install vaults3 oci://ghcr.io/kodiqa-solutions/charts/vaults3`) or a single manifest. Unraid has a template, and on any NAS whose folders are owned by root, `PUID`/`PGID` let the container take them over. All of it, plus the disk layout to use in production, is in the **installation guide**.

Features
--------

The short version. Each row links to the guide that covers it, and the full list has everything else.

**S3 API**

80+ operations, SigV4, multipart, range requests, conditional requests, checksums, presigned URLs and presigned POST. Operation list

**Web dashboard**

File browser, drag-and-drop upload, stats, IAM, audit, search, backups, in English, German, French, Russian and Chinese, light and dark theme. Settings shows how to turn each feature on. Guide

**Access control**

IAM users, groups and policies, OIDC/JWT SSO, STS, external authorization webhook, per-bucket CORS including exposed response headers for browser uploads, IP allowlists, audit trail. Guide

**Encryption**

AES-256-GCM at rest, SSE-S3, SSE-KMS, SSE-C, and per-bucket keys with rotation and crypto-shredding. Guide

**Durability**

Reed-Solomon erasure coding with a background healer, per-bucket replica counts with automatic repair after a node is lost, orphan reclaim. Guide

**Clustering**

Raft-replicated metadata, consistent-hash placement, failover routing, optional metadata sharding. Guide

**Replication**

One-way async and bidirectional active-active with vector-clock conflict resolution, including buckets with versioning. Guide

**Data management**

Versioning with diff and rollback, object lock, lifecycle, compression, cold tiering, scheduled backups. Guide

**Integrations**

Webhook, Kafka, NATS, Redis, AMQP, PostgreSQL and Elasticsearch notifications, lambda triggers, virus scanning. Guide

**Search**

Full-text over metadata and tags, plus optional semantic search and RAG retrieval with no external vector database. Guide

**Migrate in**

Import buckets from MinIO, SeaweedFS, Garage, Ceph, AWS, R2, Wasabi or B2, preserving dates, metadata, policies and tags

**Operations**

Prometheus metrics, structured logs, health and readiness endpoints, pprof, `vaults3 diagnose` for bug reports, `vaults3-cli` for day-2 work. Guide

Production Readiness
--------------------

VaultS3 is honest about what's battle-tested versus still maturing. Pick the lane that matches your risk tolerance:

Path

Maturity

Notes

**Single-node** (S3 API, versioning, IAM, dashboard)

✅ Stable

The default deployment. Broad test coverage. Runs in production today.

**Erasure coding** (single-node, multi-disk)

✅ Stable

Reed-Solomon encode/reconstruct and the background healer have fault-injection tests (lose disks → reconstruct → heal). Reads and writes both stream as of 4.4.60, so neither holds an object in memory: a PUT costs a fixed number of stripe buffers rather than the object plus its parity, and a degraded read rebuilds one aligned stripe at a time instead of the whole object up front. That is what makes large objects at high concurrency safe here.

**Tiering & backup**

🟡 Beta

Full/incremental backup is tested; restore is a manual file copy. Tiering moves objects to a cold directory and reads them from there (from 5.0.12); single node only, not with erasure coding or packing, and not for versioned objects.

**Multi-node Raft clustering**

🟡 Beta

Metadata writes replicate via Raft consensus (writes accepted on any node via leader-forwarding), object data is placed/served by a live-membership hash ring, inter-node calls are authenticated, and on Kubernetes the cluster auto-forms (leader bootstrap + auto-join + self-heal). Validated end-to-end on a real 3-node cluster: leader election & failover, node recovery with catch-up, cross-node reads, and concurrent load, including a 10,000-write list-then-write-then-read workload behind a gateway with a node restarted mid-run. Overwriting a key and reading it straight back used to be able to return the _previous_ bytes under the _new_ object's `ETag`, because a data file already present on the serving node was handed back without checking that it was still current. A node now compares what it holds against the authoritative metadata and routes the read to a holder that has the current bytes, answering `503 SlowDown` only if none can be reached yet, which every S3 SDK retries. Measured on a real three-node cluster: 24 of 40 immediate cross-node reads returned stale bytes before, 0 of 40 after, converging in a median of 2 ms. Still operationally newer, not yet stress/scale/multi-region hardened, so validate against your workload before trusting it as the only copy of critical data.

**Sharded metadata** (`cluster.metadata_shards > 1`)

🟠 Opt-in, since 4.4.54

Splits object metadata across independent Raft groups so metadata capacity grows with the cluster instead of every node holding the whole index. Validated on real three-node clusters, local and in containers: shard assignment, group membership reconciliation, routed reads and writes from a node holding no copy of a shard, and an unreachable shard reporting `503` rather than a phantom `404`. Newer than everything above it, and the shard count is fixed when the cluster first commits its assignment, so treat it as opt-in for new clusters you can validate. Off by default.

**Active-active replication**

🟡 Beta

Vector-clock conflict resolution is unit-tested. The cross-site sync was refused on every version from 4.4.56 to 5.0.10; since 5.0.11 the endpoint and the worker are tested, and two sites were checked syncing in Docker before release. Buckets with versioning replicate from 5.0.12.

**Security:** VaultS3 was reviewed by an external white-box security assessment in August 2026, which reported 14 findings. All are fixed in 4.4.56. See SECURITY.md for the summary and CHANGELOG.md for each finding. If you run an earlier version, upgrade and read the upgrade notes. Container images for versions before 4.4.56 have been withdrawn from Docker Hub, so those tags no longer pull.

Defaults are chosen to be safe on a public network: authentication is required, policy evaluation is default-deny, and as of 4.4.65 rate limiting is on out of the box, at a ceiling far above real client traffic so it bounds a flood without throttling legitimate use. As of 5.0.9 the body of every signed upload is checked against its signature and checksums before anything is stored (signed chunks, trailers and CRC64NVME included), every `x-amz-*` header must be signed, and clients that send their headers too slowly are cut off. 5.0.11 closes a Deny bypass in policy matching (keys containing `*`), public buckets exposing tags and old versions, and keys with `./` or `//` reaching another object past object lock and IAM Deny. See the hardening guide.

**S3 compatibility:** VaultS3 is measured against ceph/s3-tests, the suite the rest of the object-storage world is tested with, rather than only against its own idea of the spec. CI gates on the tests it is expected to pass, and a weekly sweep runs the whole suite to find more to promote. The harness and the current baseline are in scripts/s3-tests/.

**Recommendation:** run single-node (optionally with erasure coding across local disks) for production data you care about, and treat clustering/active-active as advanced opt-in features you validate first. Always keep an independent backup. See the **Scaling & Operations Guide** for redundancy layering and recovery runbooks, and the **Benchmarks guide** for a reproducible way to measure throughput and RAM on your own hardware.

Documentation
-------------

Full documentation lives in **docs/**, versioned with the code so a checked-out tag carries the docs for that release.

Install and deploy

Configure

Dashboard

S3 operations

Access control

Data management

Integrations

CLI

Full feature list

Scaling and operations

Benchmarks

Upgrading

Security hardening

Architecture

Roadmap

Security
--------

An external white-box security assessment in August 2026 reported 14 findings. All are fixed in 4.4.56, and the advisory is published as GHSA-3786-qcjv-9h84.

The hardening measures built into the server are listed in **docs/HARDENING.md**. To report a vulnerability, or for deployment best practices, see **SECURITY.md**.

Project and support
-------------------

VaultS3 is a Kodiqa Solutions project. Copyright (C) 2026 Kodiqa Solutions, licensed under the GNU Affero General Public License v3.0.

### What VaultS3 will never do

I built this because MinIO moved features I was already using behind a paid tier. So here is what I am committing to, in public, with a date on it.

-   **Nothing that is free today ever moves behind a paid tier.** Not the dashboard, not clustering, not erasure coding, not encryption, not versioning, not search. If it is in the box now, it stays in the box.
-   **The core stays AGPL-3.0.** It does not get relicensed to something proprietary.
-   **No telemetry.** VaultS3 never phones home. There is nothing to switch off, because there is nothing there to begin with.
-   **No account to download**, and **no licence key to run the server**.
-   **A public advisory for every security fix**, including the embarrassing ones.

**What is commercial, so this is not evasive.** There are paid add-ons for organisations running VaultS3 at scale, listed at vaults3.com/enterprise: a multi-cluster Fleet Console, a Kubernetes Operator, a multi-tenant Gateway and a Compliance Pack. They solve problems a single server does not have, they are built as separate programs that talk to the core over its API, and they are how this project gets funded. That is the arrangement, stated plainly: the storage engine is free and stays free, and I sell tools around it. New paid products may be built. Nothing is ever removed from the core to create one. Commercial enquiries: **support@vaults3.com**.

**On the CLA.** Contributors sign one, which means I hold enough copyright to relicense the core if I chose to. I am telling you that rather than hoping you do not check. The first promise on this list is the one that matters, and it is the one to hold me to.

**If ownership ever changes.** These promises are mine. If I ever transfer VaultS3 to someone else, I will say so publicly and in advance, and I will not pretend my promises bind a new owner. You would get to make your own decision with notice, which is more than I got.

_Last updated: 23 August 2026. This section is in git, so every change to it is in the history._

### What happens if this project stops

A fair question to ask of any storage software before you put data in it, and it deserves a concrete answer rather than reassurance:

-   **The licence cannot be revoked.** VaultS3 is AGPL-3.0. Every release stays available, forkable and buildable by anyone, whatever happens to the people who wrote it.
-   **There is nothing around it to go stale.** One static binary, no control plane, no external services, no account to keep, nothing that phones home. It keeps running on the machine you put it on.
-   **Your data is not locked in a format anyone has to reverse-engineer.** Objects are ordinary files on disk and the index is a BoltDB file, served over the S3 API. Migrating away is `rclone sync` or `aws s3 sync` to anything else that speaks S3, at whatever pace you like, with the source still serving reads the whole time.

That exit path is the reason to be comfortable adopting it, and it is worth checking for any storage product you evaluate, including this one.

Contributing
------------

Contributions are welcome! See **CONTRIBUTING.md** for build, test, and PR guidelines, and **CHANGELOG.md** for release notes.

make build                      # React dashboard + server + CLI binaries
go test ./...                   # run the Go test suite
go test -race ./internal/erasure/ ./internal/cluster/ ./internal/replication/

The data-durability subsystems (`erasure`, `cluster`, `replication`) carry fault-injection tests, corrupt a shard and heal it, lose a node and re-route, partition two sites and resolve the conflict. New logic there should keep that bar.

**Thank you to everyone who has contributed code:** @virgoone (CORS exposed headers for browser multipart uploads), @tyronecai (gzip and deflate for the dashboard and its API), @zhyc9de (streaming reads for encrypted and compressed objects, faster startup, dashboard fixes), @sweet0dream (Russian translation) and @idpcks (file browser grid view, login page). Issue reporters are credited in the CHANGELOG.

License
-------

Copyright (C) 2026 Kodiqa Solutions.

VaultS3 is free software, licensed under the **GNU Affero General Public License v3.0**. You may use, modify and redistribute it, including commercially, provided you preserve the licence and copyright notices, state your changes, and release the source of anything you derive from it under the same licence. The AGPL adds one condition the GPL does not: if you run a modified version as a network service, the users of that service are entitled to its source.

The full text is in LICENSE, and NOTICE carries the copyright statement. Separate paid add-ons are described under Project and support and are not covered by this licence.
