---
layout: post
title: "mcp-tf-provider-docs v0.4.5: Same Server, Stronger Supply Chain"
date: 2026-12-10 18:17:19 -0500
tags: ["mcp-tf-provider-docs", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [mcp-tf-provider-docs](https://github.com/UnitVectorY-Labs/mcp-tf-provider-docs) v0.4.5 was released — the project's twelfth release since its first in June 2025. This is a maintenance and supply-chain-security release: the server itself is unchanged, but the pipeline that builds, scans, and verifies it just got meaningfully stronger. If you rely on this MCP server to ground AI agents in current Terraform provider documentation, v0.4.5 is about trust and provenance rather than new capabilities — and it's a drop-in upgrade.

For context, mcp-tf-provider-docs is a configurable Model Context Protocol server that indexes Terraform and OpenTofu provider documentation from a local checkout of a provider's repository and serves it to AI coding agents through a lookup tool (`lookup_provider_docs` by default). Terraform provider APIs move quickly and model training data goes stale; this server lets agents pull the current docs on demand, so the generated HCL matches reality.

## What's new

The honest headline first: **there are no changes to the server itself.** No new tools, no configuration changes, no bug fixes, no behavioral differences — the application code is identical to v0.4.4. The substance of this release lives in how the project is built and verified:

- **Vulnerability scanning now runs on OSV-Scanner.** The project has replaced govulncheck with Google's OSV-Scanner, which scans the codebase on pushes to the main branch, on a weekly schedule, and on every pull request. Findings are uploaded to GitHub code scanning as SARIF, putting known vulnerabilities directly where developers review code.
- **The CI toolchain moved forward.** The build-and-test pipeline now runs on Go 1.27.5, up from 1.27.2, and core CI actions — including CodeQL and setup-go — received routine updates.
- **Cleaner security signal.** The Codecov coverage upload has been retired, and Semgrep results are now filtered so suppressed findings no longer clutter code scanning reports.

Every one of these changes strengthens the project's software supply chain without touching the binary you run.

## Why it matters

MCP servers are more than convenience plugins — they run on developer machines and feed context directly into AI coding agents. That makes the integrity of what they serve, and of how they're built, genuinely important. A docs server that's only as trustworthy as its build pipeline isn't much use to anyone.

This release continues the security investment started with v0.4.4, which was a full "security rebuild" in response to a compromised intermediate certificate authority (tracked as GO-2026-6809 / CVE-2026-111943). v0.4.5 keeps that momentum going: a modern vulnerability scanner with broader coverage than the tool it replaces, a current build toolchain, and cleaner scanning output that makes real findings easier to spot.

For users, the practical upshot is simple:

- **Zero-effort upgrade.** v0.4.5 behaves identically to v0.4.4 — same `TF_CONFIG`, same tool, same behavior.
- **Verifiable provenance.** Every release binary ships with md5/sha256 checksums and GitHub build attestations, so you can verify exactly what you're running.
- **An actively maintained project.** Twelve releases in roughly eighteen months, with security tooling deliberately upgraded rather than left to drift.

## Upgrading

Upgrading is drop-in. Download pre-built binaries for macOS, Linux, and Windows from the [v0.4.5 release page](https://github.com/UnitVectorY-Labs/mcp-tf-provider-docs/releases/tag/v0.4.5) — each archive comes with checksums and an attestation — or install from source:

```
go install github.com/UnitVectorY-Labs/mcp-tf-provider-docs@latest
```

No configuration changes, no migration steps. Point your MCP client at the new binary and carry on.

---

*This post was AI-generated using the model `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It describes [mcp-tf-provider-docs](https://github.com/UnitVectorY-Labs/mcp-tf-provider-docs) [release v0.4.5](https://github.com/UnitVectorY-Labs/mcp-tf-provider-docs/releases/tag/v0.4.5) and was generated on December 11, 2026. Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*