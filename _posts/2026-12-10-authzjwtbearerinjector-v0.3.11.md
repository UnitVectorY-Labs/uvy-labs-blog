---
layout: post
title: "authzjwtbearerinjector v0.3.11: A Security-Focused Drop-In Upgrade"
date: 2026-12-10 09:00:00 -0500
tags: ["authzjwtbearerinjector", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we published **v0.3.11** of [authzjwtbearerinjector](https://github.com/UnitVectorY-Labs/authzjwtbearerinjector), the gRPC-based Envoy Proxy ExtAuthz sidecar that implements the OAuth 2.0 JWT-bearer flow (RFC 7523). For those running it in front of backend services, this is the release you want to roll out: it patches two dependencies with known security advisories, refreshes the Go toolchain in the container image, and adds supply-chain transparency to every published image — all without changing a single line of application code.

If you have been following the project's recent cadence, the theme is clear. v0.3.9 and v0.3.10 were security-driven releases (including the "security rebuild" for the compromised eMudhra intermediate CA issue), and v0.3.11 continues that hardening while settling back into routine maintenance. The headline fact: **this release contains zero application-code changes**. The ExtAuthz logic, configuration handling, and Envoy integration are byte-for-byte identical to v0.3.10. Everything that changed is in dependencies, the build pipeline, and release infrastructure.

## What's new

### Security-relevant dependency updates

- **`golang.org/x/net` upgraded from v0.61.0 to v0.62.0.** Although it appears as an indirect dependency in the module graph (pulled in via the gRPC/HTTP2 transport stack), this update closes two open advisories that were flagged against the repository: **GO-2026-6860 (CVE-2026-78661)** and **GO-2026-6866 (CVE-2026-97045)**. If your deployments track CVEs in their dependency tree, this is the change that matters most in v0.3.11.
- **`google.golang.org/grpc` upgraded from 1.84.0 to 1.85.0**, a routine bump that includes grpc-go server and transport bug fixes (including HEADERS frame handling refinements and control-buffer throttling improvements).

### Vulnerability scanning overhaul

The project's CI now uses **OSV-Scanner** in place of govulncheck. Scans run on pull requests, on pushes to the main branch, and on a weekly schedule — and the weekly and manual runs also scan the published container image for known vulnerabilities, on both amd64 and arm64. The older govulncheck workflow has been removed as superseded. Findings are uploaded to GitHub code scanning as SARIF, with Semgrep results filtered to suppress known false positives.

### Supply-chain hardening

Published images on GitHub Container Registry now carry **SBOM (Software Bill of Materials) attestations**. Consumers who verify image provenance or audit their dependency inventory can now inspect the composition of the image directly through the registry, rather than taking the maintainers' word for it.

### Updated Go toolchain

The image is now built with **Go 1.27.5** (up from 1.27.3 in v0.3.10), picking up three sequential toolchain updates during the release cycle. The runtime behavior of the service is unaffected.

## Why it matters

For a project like authzjwtbearerinjector, the security posture of the *dependency tree and the build pipeline* is part of the product. This service sits directly in the authentication path of your infrastructure: it signs JWTs with an RSA private key and exchanges them for Bearer tokens that unlock backend services. That makes it a high-value target, and it deserves a supply chain that matches.

v0.3.11 delivers on three fronts:

1. **You stay current on known vulnerabilities.** The two `golang.org/x/net` advisories are closed, and the gRPC runtime picks up upstream fixes. If you scan your own dependency trees, you no longer need to explain those two open alerts.
2. **Upgrades are trivially safe.** Because no application code changed, this is a drop-in replacement for v0.3.10 — no configuration changes, no new required settings, no API changes. You can roll it out like any other patch.
3. **You can verify what you're running.** SBOM attestations on the published images mean your team can independently confirm the composition of the image you deploy. Combined with OSV-Scanner now scanning the published image itself, the project is closing the loop between "what we build" and "what you run."

If your organization requires SBOMs or provenance evidence for software in your authentication path, this release is a meaningful step forward.

## Upgrading

Upgrading is a standard image pull and rollout. The image is published to GitHub Container Registry:

```
ghcr.io/unitvectory-labs/authzjwtbearerinjector:v0.3.11
```

There is nothing to reconfigure: no configuration format changes, no new environment variables, and no breaking changes. As always, review the [release page](https://github.com/UnitVectorY-Labs/authzjwtbearerinjector/releases/tag/v0.3.11) for the full list of changes, and see the [README](https://github.com/UnitVectorY-Labs/authzjwtbearerinjector#readme) for configuration details if you are new to the project.

---

*Transparency note: This post was AI-generated using the model `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It was generated on December 11, 2026, based on the [v0.3.11 release](https://github.com/UnitVectorY-Labs/authzjwtbearerinjector/releases/tag/v0.3.11) of the [UnitVectorY-Labs/authzjwtbearerinjector](https://github.com/UnitVectorY-Labs/authzjwtbearerinjector) repository. Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*