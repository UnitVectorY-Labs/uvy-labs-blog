---
layout: post
title: "ghrelgrab v0.2.3: Hardening the Supply Chain Behind Your Builds"
date: 2026-12-10 23:17:10 +0000
tags: ["ghrelgrab", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [ghrelgrab](https://github.com/UnitVectorY-Labs/ghrelgrab) shipped [v0.2.3](https://github.com/UnitVectorY-Labs/ghrelgrab/releases/tag/v0.2.3), the sixth release of the project. If you use ghrelgrab — the small, single-binary CLI that fetches and auto-extracts pinned GitHub release assets for your CI pipelines and Docker builds — this release is worth a minute of your time, even though it doesn't change a single line of the tool's behavior. v0.2.3 is a supply-chain hardening release: an updated Go toolchain, software bill of materials (SBOMs) for the Docker images, weekly vulnerability scanning, and a round of CI improvements. For a tool whose entire job is placing third-party binaries into your builds, the trustworthiness of the build pipeline is a feature — and this release is almost entirely about that.

## What's new

The honest headline first: the tool itself didn't change. The application code in v0.2.3 is identical to v0.2.2 — no new flags, no changed defaults, no breaking changes, and no migration steps. What's new is everything around the binary: how it's built, shipped, and monitored.

- **An updated Go toolchain.** The Docker builder image now compiles with Go 1.27.5, and the project's build and test workflows were updated to match. This continues the security rebuild started in v0.2.2, which re-built ghrelgrab specifically to distrust the compromised eMudhra intermediate CA certificates (GO-2026-6809 / CVE-2026-111943) that affected Go's trusted root set.
- **SBOMs for the Docker images.** Images published to GitHub Container Registry now carry a software bill of materials, so you can inspect what goes into `ghcr.io/unitvectory-labs/ghrelgrab` without taking the image apart.
- **Weekly vulnerability scans.** Two new workflows run Google's OSV-Scanner against the project on a weekly schedule and on every pull request, reporting findings as SARIF. ghrelgrab has no third-party runtime dependencies, but the toolchain and workflow surface around it are now monitored continuously rather than only at release time.
- **CI hardening.** Workflow permissions are now declared least-privilege, actions are pinned by commit SHA, Semgrep output is filtered for suppressed findings, and a batch of dependency bumps keeps CodeQL and the GitHub Actions in current shape.

## Why it matters

ghrelgrab exists to sit on the path between a GitHub release and your build: it downloads a pinned release asset, sorts out the OS- and architecture-specific naming, extracts the archive, and hands you a file path. That makes it a supply-chain component in its own right — if the tool or its build were compromised, every pipeline and container image that trusted it would inherit the problem.

This release treats that responsibility seriously, and the pieces fit together into a story you can verify rather than take on faith:

- **Proactive response to a real incident.** The Go toolchain refreshes in v0.2.2 and v0.2.3 were driven by an actual compromise of intermediate CAs in Go's trust store, not a routine version bump.
- **Verifiable artifacts.** Every v0.2.3 binary archive ships with MD5 and SHA-256 checksums plus GitHub build attestations, and the Docker images now include SBOMs — provenance you can check before the binary ever runs in your pipeline.
- **Monitoring between releases.** Weekly OSV-Scanner runs, CodeQL, Semgrep, and workflow linting mean the project's own attack surface keeps getting watched, not just audited at release time.
- **Nothing for you to change.** None of this hardening comes with a cost on your side. The CLI behaves exactly as before, so the upgrade is free.

## Upgrading to v0.2.3

If you're on v0.2.2 or earlier, upgrading is as simple as replacing the binary or pulling the new image tag. Your scripts, flags, and Dockerfiles need no changes.

- **Binaries:** prebuilt archives are attached to the [release page](https://github.com/UnitVectorY-Labs/ghrelgrab/releases/tag/v0.2.3) for Linux (386, amd64, arm64), macOS (amd64, arm64), and Windows (386, amd64), each with checksums and a build attestation.
- **Docker:** pull `ghcr.io/unitvectory-labs/ghrelgrab` — built for linux/amd64 and linux/arm64 on a distroless base, running as non-root. The release is tagged `v0.2.3` (along with the `v0.2`, `v0`, and `latest` tags), so you can pin exactly or track the rolling tag as the README's fetcher-stage example shows.

For a quick refresher on what ghrelgrab does in one command:

```bash
ghrelgrab --repo owner/repo --version v1.2.3 --file "asset-{version}-{os}-{arch}.tar.gz"
```

v0.2.3 is a quiet release by design — no new commands to learn, no flags to memorize. And that's rather the point: for the infrastructure that fetches your infrastructure, boring and verifiable is exactly what you want.

---

*Transparency note: this post was AI-generated. The model used was unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [UnitVectorY-Labs/ghrelgrab](https://github.com/UnitVectorY-Labs/ghrelgrab) repository and its [v0.2.3 release](https://github.com/UnitVectorY-Labs/ghrelgrab/releases/tag/v0.2.3) (released December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*