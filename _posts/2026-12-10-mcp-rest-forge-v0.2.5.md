---
layout: post
title: "mcp-rest-forge v0.2.5: Sharpening the Forge's Own Tools"
date: 2026-12-10 18:17:19 -0500
tags: ["mcp-rest-forge", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [mcp-rest-forge v0.2.5](https://github.com/UnitVectorY-Labs/mcp-rest-forge/releases/tag/v0.2.5) was released. If you're using mcp-rest-forge to expose a REST API to AI agents as Model Context Protocol tools, this is a release worth knowing about — though perhaps not for the reasons a typical release announcement would suggest.

For context: mcp-rest-forge is a lightweight, configuration-driven MCP server written in Go. You describe your API's endpoints in YAML — method, path, headers, query parameters, body templates — and the server turns them into MCP tools, with template substitution, bearer-token authentication, and stdio or streamable HTTP transports. No application code required.

Version 0.2.5 is a maintenance release, and it wears that label honestly: the server's behavior is unchanged from v0.2.4, down to the last byte of intent. What did change is the machinery around the code — the project's supply-chain security tooling and build pipeline received a substantial overhaul. For a project whose whole job is bridging AI agents to your APIs, that's not a footnote. It's the point.

## What's new

The headline change is a new **weekly OSV-Scanner vulnerability scanning** regime. The project now runs full dependency scans on every push to the main branch, on a weekly schedule, and on demand — plus scans on every pull request. Results are uploaded to GitHub code scanning as SARIF. Notably, the scans are deliberately report-only during this initial rollout: they surface known vulnerabilities without failing builds, letting the maintainers establish a baseline before tightening enforcement. The new setup replaces the project's previous govulncheck-based workflow.

Beneath that, the release binaries themselves got a refresh. CI now builds with **Go 1.27.5**, up from 1.27.2, so the downloads on the release page are compiled with a newer toolchain. The minimum Go version declared by the module is unchanged, so nothing is forced on anyone building from source.

The release also trims noise and tidies the pipeline. The Semgrep workflow now filters out suppressed findings before uploading results, so code-scanning alerts reflect genuine issues rather than acknowledged exceptions. A batch of Dependabot updates keeps the CI actions current — CodeQL, setup-go, setup-uv, and the OSV-Scanner action itself. And two pieces of legacy plumbing were retired: the Codecov coverage upload step and the add-to-project workflow.

Just as important is what *isn't* in this release: no changes to the Go source, no dependency updates in `go.mod`, no new features, no bug fixes, and no breaking changes. The server you run from v0.2.5 behaves exactly like the one you ran from v0.2.4.

## Why it matters

mcp-rest-forge earns its place in a stack by being trustworthy — it sits between AI agents and the APIs those agents can call, which makes the security of its own dependency chain a first-order concern for everyone downstream. Continuous OSV-Scanner monitoring means known vulnerabilities in the project's dependencies are caught on a weekly cadence (and at pull-request time) rather than surfacing only when a release ships. The report-only rollout is a sensible way to introduce that monitoring: see what's there first, enforce later.

For users, the practical upshot is quiet reassurance. The binaries you download are built with a newer Go toolchain, the project is actively hardening its supply chain, and — because nothing about the server changed — you get all of that with zero migration cost. A maintenance release that says "we checked, and here's what we checked with" is a healthy signal from a project you're depending on.

## Upgrading

Upgrading is a non-event, in the best possible sense. Grab the pre-built binaries for your platform (Linux, macOS, and Windows, with MD5/SHA-256 checksums) from the [v0.2.5 release page](https://github.com/UnitVectorY-Labs/mcp-rest-forge/releases/tag/v0.2.5), or install straight from source:

```
go install github.com/UnitVectorY-Labs/mcp-rest-forge@latest
```

No configuration changes are needed. Your `forge.yaml`, your tool YAML files, your CLI flags, and your environment variables all carry over exactly as they were — v0.2.5 is a drop-in replacement for v0.2.4. If you're already running mcp-rest-forge, point it at the new binary and carry on.

---

*Transparency note: this post was AI-generated. The model used was unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [mcp-rest-forge repository](https://github.com/UnitVectorY-Labs/mcp-rest-forge) and its [v0.2.5 release](https://github.com/UnitVectorY-Labs/mcp-rest-forge/releases/tag/v0.2.5). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*