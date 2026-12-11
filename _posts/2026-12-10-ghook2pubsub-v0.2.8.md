---
layout: post
title: "ghook2pubsub v0.2.8: Security Hardening, Supply-Chain Transparency, and a Docs Makeover"
date: 2026-12-10 09:00:00 -0500
tags: ["ghook2pubsub", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we released **ghook2pubsub v0.2.8**. If you're new to the project, ghook2pubsub is a small Go service that accepts signed GitHub webhooks and republishes them to a Google Cloud Pub/Sub topic, attaching routing attributes like `gh_event`, `repository`, and `sender` so downstream systems can filter and react to GitHub activity in real time. This release is a maintenance release with a clear focus: security hardening, supply-chain transparency, and a comprehensive documentation overhaul. There are no breaking changes and no configuration changes, which means upgrading is as simple as pulling the new container image.

## What's new

### Security fixes and a newer Go toolchain

The headline change in v0.2.8 is a security dependency update. The `golang.org/x/net` library was bumped from v0.61.0 to v0.62.0, which fixes two known vulnerabilities: **CVE-2026-78661** (GO-2026-6860) and **CVE-2026-97045** (GO-2026-6866). This update is particularly relevant for ghook2pubsub because the service communicates with Cloud Pub/Sub over gRPC/HTTP2 — the same transport layer that these fixes address.

The service was also rebuilt with **Go 1.27.5** (up from 1.27.3). This continues the hardening arc that began in v0.2.7, which specifically rebuilt the service on a Go toolchain that distrusts the compromised eMudhra intermediate CAs (GO-2026-6809 / CVE-2026-111943). By staying current on the Go 1.27.x line, v0.2.8 carries that protection forward.

### Supply-chain improvements

This release strengthens the project's supply-chain posture in several ways:

- **Weekly OSV-Scanner vulnerability scans** now run automatically, replacing the previous govulncheck-based workflow. These scans check dependencies against the OSV (Open Source Vulnerabilities) database and upload results as SARIF.
- **SBOM generation is enabled for published Docker images.** Every image pushed to the GitHub Container Registry now carries an attached Software Bill of Materials, making it easier to audit what's inside the container you're running.
- **Semgrep findings are filtered** to suppress known-false positives before uploading results to code scanning.
- **GitHub Actions are pinned to protected forks** with hardened SHA pinning, reducing the risk of supply-chain attacks through compromised action versions.

### Documentation overhaul

The most visible user-facing change in v0.2.8 is a complete restructure of the project's documentation. The README has been slimmed down, and a new structured docs set now covers:

- **INSTALL.md** — prerequisites, topic creation, IAM setup, Docker and source builds, and health checks
- **USAGE.md** — connecting GitHub webhooks, verifying deliveries, troubleshooting common errors, and operational notes
- **EXAMPLES.md** — inspecting deliveries with temporary subscriptions, filtering by attributes, and configuring compression
- **CONFIGURATION.md** — all environment variables, credential setup, and downstream compatibility guidance
- **ATTRIBUTES.md** — the full reference for routing attributes attached to published messages

A managed documentation site is now enabled for the project, and the README includes a new "Related Projects" section that positions ghook2pubsub within the broader UnitVectorY-Labs pipeline family: **ghook4action** (adds issues and PRs to GitHub org Projects), **pubsub2postgresaudit** (writes audit history to PostgreSQL), and **pubsub2webhook** (replays Pub/Sub messages as HTTP webhooks). The pattern is a fan-out architecture: one Pub/Sub topic feeds multiple independent consumers via separate subscriptions.

The project's status has also officially moved from **"Work In Progress"** to **"Active"**, reflecting the maturity and ongoing maintenance of the project.

## Why it matters

ghook2pubsub is typically the entry point in a webhook-to-Pub/Sub pipeline. Every downstream system — whether it's adding issues to a project board, writing audit logs, or replaying events as webhooks — depends on this service delivering GitHub events reliably and securely. That makes its security posture and operational clarity especially important.

The security fixes in this release close known vulnerabilities in the transport layer that ghook2pubsub relies on for Pub/Sub communication. The SBOM attachments give security and compliance teams the visibility they need to audit container contents. And the documentation overhaul means new users can go from zero to a working pipeline with clear, step-by-step guides instead of piecing together configuration from a README.

The move to "Active" status is a signal to the community: this project is maintained, documented, and ready for production use.

## Upgrading

Upgrading to v0.2.8 requires **no configuration changes**. Environment variables, HTTP endpoints (`/webhook` and `/healthz`), message attributes, and compression behavior are all unchanged from v0.2.7.

**Docker (recommended):** Images are published to the GitHub Container Registry with semver tags:

```bash
docker pull ghcr.io/unitvectory-labs/ghook2pubsub:v0.2.8
```

Images are built for both `linux/amd64` and `linux/arm64`, and the floating `v0.2` and `v0` tags are also updated to this release. The v0.2.8 images include the new SBOM attachment.

**From source:** The project requires Go 1.27.x. Build with:

```bash
go build -o ghook2pubsub .
```

For the full installation path — including topic creation, IAM permissions, and credential setup — see the new `docs/INSTALL.md` in the repository.

---

*This post was AI-generated. The model used was unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [ghook2pubsub repository](https://github.com/UnitVectorY-Labs/ghook2pubsub) and the [v0.2.8 release](https://github.com/UnitVectorY-Labs/ghook2pubsub/releases/tag/v0.2.8). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*