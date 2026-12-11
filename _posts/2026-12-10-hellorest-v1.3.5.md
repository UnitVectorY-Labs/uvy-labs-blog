---
layout: post
title: "hellorest v1.3.5: The Same Simple Hello, Now With a Supply Chain You Can Trust"
date: 2026-12-10 18:17:15 -0500
tags: ["hellorest", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [hellorest](https://github.com/UnitVectorY-Labs/hellorest) shipped version 1.3.5 — the thirteenth release in a project whose entire job is to do one thing well: answer `GET /` with `{"hello": "world"}` and everything else with a 404. If you use hellorest as your lightweight stand-in for testing APIs, deployments, and microservice configurations, this release is for you. It changes nothing about the API you depend on, and everything about how the container you pull is built, verified, and documented.

## What's new

**A newer Go toolchain behind the same tiny API.** The Docker builder image moved from Go 1.27.3 to Go 1.27.5, and CI was realigned to match. This continues the security-rebuild trajectory started in v1.3.4, which rebuilt the image with Go 1.27.3 to distrust a set of compromised intermediate certificate authorities. The application code itself — the single `main.go` and its standard-library-only dependencies — is byte-for-byte identical between v1.3.4 and v1.3.5.

**SBOMs with every image.** Published Docker images now carry a generated Software Bill of Materials (SBOM) attestation alongside the build-provenance attestations that were already included. If your organization is working toward supply-chain transparency requirements, the material to inspect what's inside the image is now attached at publish time.

**Ongoing vulnerability scanning.** New weekly and per-PR OSV-Scanner workflows now scan the project for known vulnerabilities, with results surfaced in GitHub code scanning. This replaces the older govulncheck workflow, consolidating vulnerability monitoring into a single tool.

**Tightened supply-chain practices.** Routine dependency bumps across CI actions continue, the package-cleanup step is now pinned to a protected organizational fork, and static-analysis results are filtered to remove suppressed findings before upload. None of this changes runtime behavior — it changes how much you can trust the pipeline that produced the artifact.

## Why it matters

hellorest exists because sometimes you don't need a real service to test your deployment, networking, or API plumbing — you need a predictable, minimal container that behaves the same everywhere. That predictability is the product, and v1.3.5 protects it: the API contract, the distroless non-root runtime, and the static binary are all unchanged, so this is a drop-in replacement for v1.3.4 with no migration steps.

At the same time, a "hello world" container is still a container you pull into real pipelines, and the images that ship with it are increasingly scrutinized by security tooling and policy. By attaching SBOMs, keeping the Go toolchain current, and scanning continuously for known vulnerabilities, this release makes hellorest a better citizen in environments that ask hard questions about what runs in their clusters — without ever asking more of the person just trying to test an endpoint.

## Upgrading

Upgrading is trivial, as you'd expect from a project this small. Pull the image and run it:

```sh
docker pull ghcr.io/unitvectory-labs/hellorest:v1.3.5
docker run -p 8080:8080 ghcr.io/unitvectory-labs/hellorest:v1.3.5
```

The image is published for both linux/amd64 and linux/arm64, and is also available under the rolling `v1.3` and `v1` tags. The server listens on port 8080 by default and honors the `PORT` environment variable if you need a different port. If you're already running v1.3.4, there is nothing to change in your configuration — swap the tag and you're done.

You can read the full release notes and compare the changes at the [v1.3.5 release page](https://github.com/UnitVectorY-Labs/hellorest/releases/tag/v1.3.5).

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on research of the [hellorest repository](https://github.com/UnitVectorY-Labs/hellorest) and its [v1.3.5 release](https://github.com/UnitVectorY-Labs/hellorest/releases/tag/v1.3.5) (published December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*