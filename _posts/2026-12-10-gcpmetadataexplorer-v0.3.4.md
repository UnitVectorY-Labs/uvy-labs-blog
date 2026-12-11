---
layout: post
title: "gcpmetadataexplorer v0.3.4: Supply-Chain Hardening with a Drop-In Upgrade"
date: 2026-12-10 18:17:10 -0500
tags: ["gcpmetadataexplorer", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we published **v0.3.4** of [gcpmetadataexplorer](https://github.com/UnitVectorY-Labs/gcpmetadataexplorer), the open-source web tool for browsing and inspecting the Google Cloud metadata server. This is a maintenance release: no new features, no behavior changes, and no breaking changes. Instead, v0.3.4 focuses on the supply chain behind the container image you run — a fresher Go toolchain, software bills of materials (SBOMs) attached to published images, and continuous vulnerability scanning. If you already run gcpmetadataexplorer, this is a free, drop-in upgrade that makes the image more transparent and better monitored.

## What's new

**Rebuilt with Go 1.27.5.** The container image is now built with an updated Go toolchain, continuing the security rebuild introduced in v0.3.3 (which moved to Go 1.27.3 to distrust the compromised eMudhra intermediate certificate authorities). The application code itself is unchanged between v0.3.3 and v0.3.4 — the only difference in the shipped binary is the toolchain underneath it.

**SBOMs for published images.** Docker images published to GitHub Container Registry now have SBOM generation enabled, for both release tags and development snapshots. If your organization audits container dependencies, you can now inspect a bill of materials for each published image.

**OSV-Scanner vulnerability scanning.** The project's dependency vulnerability scanning has moved to Google's OSV-Scanner, with weekly full scans and per-pull-request scans, and results reported to GitHub code scanning. That gives the project continuous visibility into known vulnerabilities in its dependency tree, rather than occasional point-in-time checks.

Rounding out the release are routine CI hygiene updates — GitHub Actions dependency bumps and workflow cleanups — none of which touch the application itself.

## Why it matters

The GCP metadata server is a sensitive surface: it exposes instance, project, and service account information and — when enabled — access tokens. A tool whose whole job is to explore that server should itself be trustworthy and auditable.

v0.3.4 is a small release, but it strengthens exactly that trust story. SBOMs give users and security teams a verifiable view of what goes into the image; OSV-Scanner keeps known-vulnerability monitoring continuous; and the toolchain refresh carries forward the hardening work started in v0.3.3. For anyone evaluating or running gcpmetadataexplorer, these are the kinds of supply-chain guarantees that matter when deciding how much to trust a container that can see your metadata.

And because nothing functional changed, there is no cost to adopting these improvements.

## Upgrading

Upgrading is a simple image pull — v0.3.4 is a drop-in replacement for v0.3.3:

```
docker pull ghcr.io/unitvectory-labs/gcpmetadataexplorer:v0.3.4
```

The release image is published for both `linux/amd64` and `linux/arm64`, and is also available under the `v0.3` and `v0` tags. There are no configuration changes or migration steps: the app still listens on port 8080, still runs as a non-root user in a distroless image, and token exposure remains disabled by default behind the `ALLOW_TOKENS` environment variable.

A quick reminder from the README: gcpmetadataexplorer is a developer and learning tool for exploring the metadata server, and is not intended for production use. If you do expose it, the project recommends restricting access with Identity-Aware Proxy (IAP).

You can find the full release notes on the [v0.3.4 release page](https://github.com/UnitVectorY-Labs/gcpmetadataexplorer/releases/tag/v0.3.4) and the source in the [repository](https://github.com/UnitVectorY-Labs/gcpmetadataexplorer).

---

**Transparency note:** This post was AI-generated. The model used was `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It was generated on December 11, 2026, based on the [UnitVectorY-Labs/gcpmetadataexplorer](https://github.com/UnitVectorY-Labs/gcpmetadataexplorer) repository and its [v0.3.4 release](https://github.com/UnitVectorY-Labs/gcpmetadataexplorer/releases/tag/v0.3.4) (released December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).