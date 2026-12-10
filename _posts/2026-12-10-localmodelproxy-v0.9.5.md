---
layout: post
title: "localmodelproxy v0.9.5: The Quiet Release That Keeps Your Proxy Trustworthy"
date: 2026-12-10 18:17:17 -0500
tags: ["localmodelproxy", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [localmodelproxy](https://github.com/UnitVectorY-Labs/localmodelproxy) v0.9.5 was released. If you were hoping for flashy new features, this isn't that release — and that's exactly the point. v0.9.5 is a maintenance and supply-chain-hardening release: not a single line of application code changed, but the toolchain, dependencies, and automated security scanning standing behind your proxy were all refreshed. For anyone running a local, OpenAI-compatible proxy between their tools and their model backends, that quiet investment is a meaningful upgrade.

For context, localmodelproxy is a small Go proxy that gives any OpenAI-compatible client a single local endpoint (`http://127.0.0.1:8080/v1`) and routes chat-completion requests to your configured backends — a local Ollama-style server, OpenAI, or Google Vertex AI's OpenAI-compatible endpoint. It keeps upstream credentials in its own configuration, supports model-name aliasing, tracks token usage (and optionally cost) per request and model, listens only on loopback, and ships prebuilt binaries for Linux, macOS, and Windows.

## What's new

**A newer Go toolchain.** Release binaries are now built with Go 1.27.5, up from Go 1.27.3 in v0.9.4. Source builds remain compatible with Go 1.27.0 and later, as declared in `go.mod`.

**Routine dependency updates.** `golang.org/x/oauth2` moved from 0.37 to 0.38 and `golang.org/x/term` from 0.47 to 0.48, with a matching indirect update to `golang.org/x/sys`. No security advisories are attached to these bumps — they are hygiene updates that keep the dependency tree current.

**A revamped vulnerability-scanning setup.** Behind the scenes, the project's old `govulncheck` workflow was retired in favor of OSV-Scanner: full scans run weekly, every pull request is scanned as it arrives, and results feed GitHub's code scanning. This is the kind of change you never see from the client seat — it simply means future releases get checked against known vulnerabilities more continuously.

**A refreshed docs site.** The documentation at localmodelproxy.unitvectorylabs.com now uses UnitVectorY-Labs' `uvy-docs-theme` instead of just-the-docs, with an updated Mermaid diagram library. Same content, new look.

And to be completely clear about what is *not* in this release: no new features, no application bug fixes, no breaking changes, no deprecations, and no configuration-format changes. The runtime behavior of the proxy is identical to v0.9.4.

## Why it matters

localmodelproxy exists to hold the credentials and routing decisions for the models you use, so a supply-chain incident in its build or dependency chain would matter far more than it would for an average tool. That's why the project made v0.9.4 a security rebuild, and why v0.9.5 continues that trajectory: a newer, patched Go toolchain, current dependencies, and continuous vulnerability scanning wired into every change that lands in the repository.

For you, the practical takeaway is simple. Your proxy keeps behaving exactly the way it always did — same endpoint, same configuration, same small API surface (`/healthz`, `/v1/models`, `/v1/chat/completions`) — but the binaries you download are now built on fresher foundations, and the process that produces them is under closer security scrutiny going forward. A release like this is a signal of a maintained project, not a stagnant one.

## Upgrading

Upgrading to v0.9.5 is a drop-in binary replacement with no migration steps:

1. Download the prebuilt binary for your platform from the [v0.9.5 release page](https://github.com/UnitVectorY-Labs/localmodelproxy/releases/tag/v0.9.5) (Linux, macOS, and Windows; amd64, arm64, and 386). Each asset ships with checksums and GitHub artifact attestations if you want to verify it.
2. Replace your existing `localmodelproxy` binary and restart it. Your `~/.localmodelproxy` YAML configuration is untouched and works as-is.

Prefer to build from source? Run `go install github.com/UnitVectorY-Labs/localmodelproxy@latest` (requires Go 1.27.0 or later). Either way, `localmodelproxy --version` will confirm you're on v0.9.5.

---

*Transparency note: This post was AI-generated. The model used was `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It was generated on December 10, 2026, based on the [localmodelproxy repository](https://github.com/UnitVectorY-Labs/localmodelproxy) and its [v0.9.5 release](https://github.com/UnitVectorY-Labs/localmodelproxy/releases/tag/v0.9.5). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*