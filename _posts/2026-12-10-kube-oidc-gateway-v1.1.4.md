---
layout: post
title: "kube-oidc-gateway v1.1.4: A Maintenance Release Focused on Supply-Chain Confidence"
date: 2026-12-10 09:00:00 -0500
tags: ["kube-oidc-gateway", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [kube-oidc-gateway](https://github.com/UnitVectorY-Labs/kube-oidc-gateway) v1.1.4 was released. If you use the gateway to expose your cluster's OIDC discovery and JWKS endpoints to external systems — enabling workload identity federation from clusters that run with `--anonymous-auth=false` — this release is for you, even though the gateway itself behaves exactly as before. v1.1.4 is a maintenance release that concentrates on the build and supply-chain story: images are now compiled with Go 1.27.5, every published image carries a software bill of materials (SBOM), and the project has adopted weekly OSV-Scanner vulnerability scanning. In short: the same reliable gateway, now shipped with more transparency and more automated vigilance behind it.

## What's new

**Images rebuilt with Go 1.27.5, and a consistent toolchain.** The container build has moved from Go 1.27.3 to Go 1.27.5, and — just as importantly — the CI build and the release container build now use the same toolchain version. Previously these could drift apart, which meant the images you pull weren't always built with exactly the same compiler as the one CI validates. Now they are.

**SBOMs attached to published images.** Release and snapshot Docker images pushed to GitHub Container Registry are now built with SBOM generation enabled. Consumers of the image can inspect a software bill of materials alongside the image — a meaningful step for organizations that track what's inside the containers they run.

**Weekly OSV-Scanner vulnerability scanning.** The project has replaced its previous govulncheck-based scanning with [OSV-Scanner](https://github.com/google/osv-scanner), running weekly (plus on pushes to the main branch and on demand). Scans currently run in report-only mode, surfacing findings through GitHub code scanning while the project completes its rollout — vulnerabilities are reported, not silently ignored.

**Hardened CI supply chain.** Routine but worthwhile: the package-cleanup action is now pinned to a protected fork, Semgrep findings are filtered before upload to reduce noise, and a batch of GitHub Actions dependencies received routine version bumps. None of these touch the gateway's application dependencies or behavior.

**Housekeeping.** The Codecov coverage upload step and the add-to-project automation have been retired as part of ongoing repository maintenance. No user impact.

## Why it matters

kube-oidc-gateway exists to solve a specific, trust-sensitive problem: it lets clusters that reject anonymous access still publish their public OIDC documents so that workload identity federation — AWS IRSA, GCP and Azure workload identity, Vault JWT auth, GitHub Actions OIDC, and similar workflows — can keep working. Because the gateway sits in that trust path, *how* it is built and shipped matters as much as *what* it does.

v1.1.4 strengthens exactly that shipping story. SBOM attestations make the image's contents inspectable, the weekly OSV scans turn vulnerability detection into a standing habit rather than an afterthought, and a unified Go toolchain removes a subtle class of "built differently in CI" surprises. For security-conscious teams, these are the kinds of changes that reduce audit friction and increase confidence in the artifact you deploy.

And for everyone else, the message is simple: nothing about the gateway changed. No behavior changes, no configuration changes, no RBAC or manifest changes. If v1.1.3 worked for you, v1.1.4 works the same way — you just get a better-built image.

## Upgrading

This is a drop-in upgrade. No breaking changes, no new required configuration, and no manifest changes — just update the image tag in your existing Deployment:

```
ghcr.io/unitvectory-labs/kube-oidc-gateway:v1.1.4
```

The floating tags `v1.1`, `v1`, and `latest` also point at this release. Images are published for both linux/amd64 and linux/arm64. For a fresh install, the README in the repository walks through the full set of manifests (Namespace, ServiceAccount, ClusterRole/Binding, Deployment, and Service) and the environment variables that control the gateway — all unchanged from previous releases.

If you want to take advantage of the new supply-chain tooling, check the attestations attached to the image in GitHub Container Registry to review its SBOM, and watch the repository's code-scanning tab for OSV-Scanner results.

A particular thanks to everyone who contributed to the maintenance work behind this release, and as always, issues and pull requests are welcome on the [project repository](https://github.com/UnitVectorY-Labs/kube-oidc-gateway).

---

*Transparency note: this post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026 based on the [kube-oidc-gateway repository](https://github.com/UnitVectorY-Labs/kube-oidc-gateway) and its [v1.1.4 release](https://github.com/UnitVectorY-Labs/kube-oidc-gateway/releases/tag/v1.1.4) (published December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*