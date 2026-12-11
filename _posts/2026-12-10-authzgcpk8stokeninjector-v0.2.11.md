---
layout: post
title: "authzgcpk8stokeninjector v0.2.11: Security Patching and Supply-Chain Hardening, With Zero Breaking Changes"
date: 2026-12-10 17:17:08 -0600
tags: ["authzgcpk8stokeninjector", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we published **v0.2.11** of [authzgcpk8stokeninjector](https://github.com/UnitVectorY-Labs/authzgcpk8stokeninjector) — the gRPC-based Envoy ExtAuthz sidecar that fetches GCP identity tokens through Workload Identity Federation and injects them as `Authorization: Bearer` credentials for backend services in Kubernetes.

This release is a maintenance and security-hardening update. It patches two known vulnerabilities in the HTTP/2 transport layer the service depends on, refreshes the Go build toolchain, and adds software bill-of-materials (SBOM) attestations to published container images. Just as importantly for anyone running this in production: **there are no application code changes, no configuration changes, and no breaking changes.** It is a drop-in upgrade.

## What's new

**Patched vulnerabilities in `golang.org/x/net`.** The headline change is the bump of `golang.org/x/net` from v0.61.0 to v0.62.0, which resolves GO-2026-6860 (CVE-2026-78661) and GO-2026-6866 (CVE-2026-97045). Because this service's gRPC transport rides on HTTP/2 through `x/net`, keeping that library current is one of the most meaningful things a deployment of this sidecar can do.

**A newer gRPC library.** `google.golang.org/grpc` moves from 1.84.0 to 1.85.0, picking up upstream bug fixes for the gRPC server the sidecar runs.

**A refreshed Go toolchain.** Images in v0.2.11 are built with Go 1.27.5, continuing the toolchain-refresh cadence established by v0.2.10, which was itself a security rebuild on Go 1.27.3 to distrust a set of compromised intermediate CAs.

**SBOM attestations on published images.** Both the development snapshot and release images pushed to GitHub Container Registry now carry SBOM attestations, giving consumers verifiable visibility into what goes into the image.

**Stronger supply-chain scanning.** The project added OSV-Scanner vulnerability scanning — including weekly scans of the published container images for both amd64 and arm64 — retired the older govulncheck workflow it supersedes, and pinned a CI action to a protected fork to reduce supply-chain risk in the build pipeline itself.

And to be explicit about what is *not* in this release: the application code is untouched. The ExtAuthz behavior, environment-variable configuration, and Envoy integration are exactly as they were in v0.2.10.

## Why it matters

If you run authzgcpk8stokeninjector, you are running a component that sits directly on your authentication path — it holds and forwards GCP identity tokens for services in your cluster. That makes dependency hygiene and supply-chain transparency first-order concerns rather than nice-to-haves.

v0.2.11 delivers on both fronts without asking for any migration work. The two patched `x/net` CVEs close known weaknesses in the HTTP/2 layer that carries your token traffic, and the SBOM attestations plus routine container-image vulnerability scans make it easier to answer the question every security team eventually asks: *what exactly is running in our cluster, and is anything in it known-vulnerable?*

For platform teams, the upgrade story is as simple as the release itself: swap the image tag, roll out, and you're on a more secure build with identical behavior.

## Upgrading and installation

Installation is unchanged. Pull the v0.2.11 image from GitHub Container Registry:

```
ghcr.io/unitvectory-labs/authzgcpk8stokeninjector
```

Run it as an Envoy sidecar with the same environment variables as before (`K8S_TOKEN_PATH`, `PROJECT_NUMBER`, `WORKLOAD_IDENTITY_POOL`, `WORKLOAD_PROVIDER`, `SERVICE_ACCOUNT_EMAIL`, `PORT` — default 50051 — and optional `DEBUG`). No configuration migration is required; v0.2.11 is a drop-in replacement for v0.2.10.

You can find the full release, including the auto-generated changelog of all merged pull requests, on the [v0.2.11 release page](https://github.com/UnitVectorY-Labs/authzgcpk8stokeninjector/releases/tag/v0.2.11), and the complete project documentation lives in the [repository README](https://github.com/UnitVectorY-Labs/authzgcpk8stokeninjector).

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [authzgcpk8stokeninjector](https://github.com/UnitVectorY-Labs/authzgcpk8stokeninjector) repository and its [v0.2.11 release](https://github.com/UnitVectorY-Labs/authzgcpk8stokeninjector/releases/tag/v0.2.11) (published December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*