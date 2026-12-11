---
layout: post
title: "gologhttpjson v0.2.3: A Maintenance Release with Sharper Supply-Chain Hygiene"
date: 2026-12-10 18:17:14 -0500
tags: ["gologhttpjson", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [gologhttpjson](https://github.com/UnitVectorY-Labs/gologhttpjson) v0.2.3 was released — the sixth release of this lightweight Go HTTP server that captures incoming POST requests with JSON payloads and logs them as structured JSON to stdout. If you use gologhttpjson as a quick debugging companion for your services — pointing an HTTP client at a container and watching the request bodies roll by — this release is for you, even though the application itself didn't change. v0.2.3 is a maintenance and supply-chain hygiene release: the runtime behavior is exactly what you know and expect, while the published Docker images and the project's build pipeline got a meaningful upgrade in transparency and vulnerability monitoring.

## What's new

The headline is that nothing about the app changed. The Go source, the HTTP interface, and the configuration are untouched since v0.2.2. What did change is everything around the binary you ship:

- **Go build toolchain bumped to 1.27.5.** The Docker build now compiles gologhttpjson with Go 1.27.5, up from 1.27.2, keeping the shipped binary on a current toolchain.
- **SBOMs for published images.** Every container image published to GitHub Container Registry now includes a Software Bill of Materials, so you can inspect exactly what went into the image you're running.
- **Weekly vulnerability scans.** The project added weekly OSV-Scanner scans of its dependencies (initially report-only), replacing the older govulncheck workflow.
- **Routine CI hardening.** Pinned third-party actions, tightened scan output, and a batch of GitHub Actions dependency updates.

That's it — and that's the point. There are no new features and no behavior changes, because sometimes the right release is the quiet one.

## Why it matters

gologhttpjson exists for one job: giving developers a dead-simple way to see the JSON their tools are sending. It's explicitly a debugging and development utility, not a production component, and its value comes from being boring and predictable. A release that leaves `main.go` alone is exactly what you want from a tool in that role.

The supply-chain work is where the real story is. A tiny utility still pulls in a build toolchain, a base image, and a CI pipeline — and each of those is a place software can be compromised. By generating SBOMs, attesting build provenance, and scanning dependencies weekly, the project is making the container you pull more auditable than ever, without asking you to change a single line of configuration. And to be precise about it: this is a hygiene release, not a vulnerability fix — no specific CVE is being addressed, and no security incident prompted it.

## Upgrading

Upgrading is as simple as pulling a new image. There are no breaking changes, no configuration migration, and no API differences:

```bash
docker pull ghcr.io/unitvectory-labs/gologhttpjson:v0.2.3
```

Or run it directly:

```bash
docker run -p 8080:8080 ghcr.io/unitvectory-labs/gologhttpjson:latest
```

The familiar knobs are all unchanged: set `PORT` (default `8080`) to move the server, set `LOG_HEADERS` to include request headers in the log output, and add any `METADATA_*` environment variables to have them logged alongside each request body. The image remains a statically-linked binary on a distroless base, running as non-root — so the upgrade is a drop-in replacement for anything running v0.2.2 today.

If you haven't tried gologhttpjson yet, v0.2.3 is a great moment to: point it at the JSON your application emits and watch exactly what leaves the process.

---

*Transparency note: this post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [gologhttpjson repository](https://github.com/UnitVectorY-Labs/gologhttpjson) and the [v0.2.3 release](https://github.com/UnitVectorY-Labs/gologhttpjson/releases/tag/v0.2.3) (released December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*