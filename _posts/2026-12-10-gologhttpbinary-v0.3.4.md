---
layout: post
title: "gologhttpbinary v0.3.4: A Drop-In Upgrade With a Better Supply-Chain Posture"
date: 2026-12-10 18:17:00 -0500
tags: ["gologhttpbinary", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

If you use [gologhttpbinary](https://github.com/UnitVectorY-Labs/gologhttpbinary) — the tiny, zero-dependency Go server that captures every incoming HTTP request and logs its path, headers, and base64-encoded body as JSON — then v0.3.4, released on December 10, 2026, is one of the easiest upgrades you'll ever do. The server itself hasn't changed at all. What has changed is how the image is built and shipped: v0.3.4 is a supply-chain hardening release that adds a Software Bill of Materials (SBOM) to every published Docker image, upgrades the build toolchain to Go 1.27.5, and modernizes the project's vulnerability scanning.

## What's New

**Every image now ships with an SBOM.** This is the most tangible change for anyone pulling the image. Published release and development snapshot images now have an attached Software Bill of Materials, so consumers can inspect exactly what went into the container. For a project like this — where the whole point is trusting a debug tool that logs whatever you send it — knowing the contents of the image is a meaningful improvement in transparency.

**Built with Go 1.27.5.** The Docker builder and CI pipelines have been bumped to Go 1.27.5, continuing the cadence of keeping the toolchain current. This follows v0.3.3's "security rebuild," which re-built the image with a Go toolchain that distrusted a set of compromised intermediate CAs; v0.3.4 carries that discipline forward with a routine toolchain update.

**Vulnerability scanning moved to OSV-Scanner.** The previous govulncheck-based scanning has been replaced by Google's OSV-Scanner, now running weekly full scans on the main branch plus scans on every pull request, with results uploaded to GitHub code scanning. The scans are currently advisory (non-blocking) as the project rolls them out, giving maintainers early visibility into known vulnerabilities without breaking builds.

**Housekeeping, so you don't have to think about it.** Codecov coverage uploads were retired, Semgrep now filters out suppressed findings to reduce code-scanning noise, and a batch of CI actions received routine Dependabot updates. None of this touches runtime behavior.

And just as important — what's *not* in this release: the application code is byte-identical to v0.3.3. No API changes, no configuration changes, no logging-format changes, no breaking changes. Same single `PORT` environment variable (default `8080`), same single-line JSON request logs, same `X-App-Version` response header.

## Why It Matters

gologhttpbinary exists for one job: letting you point a client at it and see exactly what's on the wire — path, headers, and the full body, even when that body is binary or protobuf garbage that other tools render useless. It's a debugging tool by design; the README is refreshingly blunt that you should absolutely *not* run it in production, because it logs everything you send it.

That blunt honesty extends to the supply chain, too. A tool that happily ingests and records arbitrary payloads should be one you can trust down to its foundations, and v0.3.4 is another step in that direction: an SBOM you can audit, a current Go toolchain, and broader, more standard vulnerability scanning. Because the runtime is unchanged, you get all of that without touching a single line of your own code or workflows.

## Upgrading

Upgrading is a drop-in replacement — pull the new image and redeploy:

```bash
docker pull ghcr.io/unitvectory-labs/gologhttpbinary:v0.3.4
```

The image is also tagged `v0.3` and `v0` for floating updates, with multi-arch manifests available. If you're verifying what's inside the container you're running, the attached SBOM is now available alongside the image on [GitHub Container Registry](https://ghcr.io).

As always with this project: point it at the traffic you're debugging, read the JSON logs, and keep it out of production.

---

*Transparency note: this post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL, on December 11, 2026, based on the [gologhttpbinary repository](https://github.com/UnitVectorY-Labs/gologhttpbinary) and its [v0.3.4 release](https://github.com/UnitVectorY-Labs/gologhttpbinary/releases/tag/v0.3.4). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*