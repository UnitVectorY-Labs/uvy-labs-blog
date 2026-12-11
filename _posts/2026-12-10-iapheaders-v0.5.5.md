---
layout: post
title: "iapheaders v0.5.5: A Maintenance Release You Can Feel Safer About"
date: 2026-12-10 23:17:16 +0000
tags: ["iapheaders", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [iapheaders v0.5.5](https://github.com/UnitVectorY-Labs/iapheaders/releases/tag/v0.5.5) was released. If you use iapheaders to inspect what Google Identity-Aware Proxy (IAP) sends — the authenticated-user headers and the decoded IAP JWT behind your IAP-protected load balancer — this release is for you, even though nothing about the app itself changed. v0.5.5 is a maintenance and supply-chain security release: the application code, configuration, and behavior are untouched, but the pipeline that builds and ships the project just got noticeably stronger. Published Docker images now carry a Software Bill of Materials (SBOM), the project runs automated vulnerability scans on a schedule and on every pull request, and the build toolchain has been updated to Go 1.27.5.

## What's new

**Continuous vulnerability scanning.** iapheaders now runs [OSV-Scanner](https://google.github.io/osv-scanner/), Google's open-source vulnerability scanner, on a weekly schedule and on every pull request. Results are uploaded as SARIF so findings show up alongside other code-scanning results. The scans start in report-only mode — surfacing known vulnerabilities without blocking builds — and the older govulncheck-based workflow has been retired in favor of this setup.

**SBOMs for published images.** Every image published to GitHub Container Registry — both release and development snapshots — is now generated with an attached Software Bill of Materials. If you consume the image, you can now audit exactly what went into it.

**Newer Go toolchain.** The CI build and the Docker builder image have been moved to Go 1.27.5, keeping the shipped binary on a current, patched runtime.

**Pipeline hygiene.** A steady stream of Dependabot updates keeps the project's GitHub Actions current, and static analysis was tightened so that findings intentionally suppressed in code no longer clutter uploaded results.

## Why it matters

iapheaders exists to help developers and operators see and verify the identity assertions IAP attaches to requests — it's a tool you reach for precisely when you're thinking about authentication and trust. That makes the provenance of the tool itself matter: if you're inspecting JWTs for a living, you probably want to know that the image you're running was built from a current toolchain, is continuously checked against known vulnerability databases, and comes with a bill of materials you can inspect.

Just as important is what *didn't* change. There are no new features to learn, no configuration to adjust, and no breaking changes. The app behaves exactly as it did in v0.5.4 — the upgrade is a drop-in replacement that improves the security posture of the project without asking anything of you.

## Upgrading

Upgrading is as simple as pulling the latest image:

```bash
docker pull ghcr.io/unitvectory-labs/iapheaders
```

The image is published for both `linux/amd64` and `linux/arm64`, and all existing configuration — including the `HIDE_SIGNATURE` and `PORT` environment variables — works exactly as before. No migration steps are required.

For the full list of changes, see the [v0.5.5 release notes](https://github.com/UnitVectorY-Labs/iapheaders/releases/tag/v0.5.5) and the [complete changelog](https://github.com/UnitVectorY-Labs/iapheaders/compare/v0.5.4...v0.5.5).

---

*Transparency note: this post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026 from the [UnitVectorY-Labs/iapheaders](https://github.com/UnitVectorY-Labs/iapheaders) repository and its [v0.5.5 release](https://github.com/UnitVectorY-Labs/iapheaders/releases/tag/v0.5.5). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*