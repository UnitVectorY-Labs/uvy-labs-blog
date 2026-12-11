---
layout: post
title: "firestore-batch-incrementer v0.1.9: Fresh Dependencies and Stronger Supply-Chain Guarantees"
date: 2026-12-10 18:17:08 -0500
tags: ["firestore-batch-incrementer", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we published **firestore-batch-incrementer v0.1.9**, the tenth release of this small Go utility for Google Cloud Firestore. If you use this tool to walk a collection and atomically bump a field so your downstream Eventarc triggers fire on every document, this release is for you — though perhaps not in the way you might expect. v0.1.9 contains **no application behavior changes at all**. Instead, it refreshes the underlying Google Cloud client libraries, moves to a newer Go toolchain, and hardens the project's supply chain. For operators who run this as a Cloud Run Job, that combination means a more current, more verifiable build with nothing new to relearn.

## What's new

The headline fact about v0.1.9 is also its most reassuring: the application code is unchanged. Every change in this release lives in dependency manifests, the container build, and CI/CD workflows. Concretely, the release delivers three things:

- **Updated Google Cloud client libraries.** The core Firestore client moves from v1.26.0 to **v1.29.2**, the Google API client from v0.303.0 to **v0.317.0**, and gRPC from v1.84.0 to **v1.85.0**, with supporting libraries (including `golang.org/x/net` at v0.63.0 and OpenTelemetry components) refreshed alongside them.
- **A newer Go toolchain.** The build and CI pipelines now use **Go 1.27.5**, keeping the compiled binary on a current, supported language version.
- **Supply-chain transparency.** Published container images on GitHub Container Registry now carry **SBOM attestations** (a Software Bill of Materials attached to the image), and the project adds **weekly OSV-Scanner vulnerability scans**, replacing the previous govulncheck setup.

None of these changes alter how the tool behaves. The same environment variables (`PROJECT_ID`, `COLLECTION`, `FIELD_KEY`, `BATCH_SIZE`, `RATE_LIMIT`, and friends) work exactly as before, and the run-to-completion model — scan, update, exit — is untouched.

## Why it matters

firestore-batch-incrementer exists for a specific, high-stakes job: touching every document in a Firestore collection so that event-driven pipelines wake up and process each record. When a tool is the mechanism that re-triggers your automations, predictability matters more than novelty. A release that changes nothing about behavior but refreshes the ground beneath it is exactly what a dependable utility should ship.

The practical value breaks down like this:

- **You stay current without re-testing logic.** Upgraded client libraries and a newer Go toolchain mean the binary benefits from upstream fixes and improvements, while the code you already validated stays identical. There is no new configuration to review and no changed defaults to chase down.
- **You can verify what you're running.** SBOM attestations on the published images give you a machine-readable inventory of what's inside each container, alongside the build provenance attestations the project already provided. That's a meaningful upgrade for teams with supply-chain and compliance requirements.
- **Vulnerability monitoring is now continuous.** Weekly OSV-Scanner scans mean known vulnerabilities in dependencies are surfaced on a regular cadence rather than ad hoc, extending the security-focused direction the project has taken in recent releases.

In short: same tool, fresher foundation, better transparency.

## Upgrading

Upgrading to v0.1.9 is a drop-in replacement — there are no breaking changes, no schema changes, and no configuration changes. Because the tool is distributed as a container image and runs to completion as a Cloud Run Job, the simplest path is to pull the new image and redeploy:

```
ghcr.io/unitvectory-labs/firestore-batch-incrementer:v0.1.9
```

The image is published for both `linux/amd64` and `linux/arm64`. If you pin the moving `v0.1` or `v0` tags, you'll pick up this release automatically; pinning `v0.1.9` gets you the SBOM-attested image explicitly. Your existing environment variables carry over unchanged, so a redeploy of your Cloud Run Job is all that's required.

For the full release, source, and image details, visit the [repository](https://github.com/UnitVectorY-Labs/firestore-batch-incrementer) and the [v0.1.9 release page](https://github.com/UnitVectorY-Labs/firestore-batch-incrementer/releases/tag/v0.1.9).

---

*Transparency note: This post was AI-generated. The model used was unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [firestore-batch-incrementer](https://github.com/UnitVectorY-Labs/firestore-batch-incrementer) repository and its [v0.1.9 release](https://github.com/UnitVectorY-Labs/firestore-batch-incrementer/releases/tag/v0.1.9) (released December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*