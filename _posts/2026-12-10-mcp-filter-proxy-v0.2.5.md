---
layout: post
title: "mcp-filter-proxy v0.2.5: A Quiet Release That Keeps Your MCP Pipeline Hardened"
date: 2026-12-10 18:17:00 -0500
tags: ["mcp-filter-proxy", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we published **mcp-filter-proxy v0.2.5**, the seventh release of the project since its initial launch in July 2026. This one is different from the feature-driven releases that came before it: v0.2.5 contains no new capabilities and no breaking changes — the proxy behaves exactly as it did in v0.2.4. Instead, this release is all about the trustworthiness of what you download and the health of the project behind it. Every release binary is now built with an updated Go toolchain, the documentation site has a fresh new look, and the project's own supply-chain scanning got a significant upgrade. For anyone running mcp-filter-proxy in front of their MCP traffic, that's the kind of quiet, foundational work that matters.

If you're new here: mcp-filter-proxy is an MCP server that bridges a local MCP client — typically a stdio-only client — to a remote MCP server over streamable HTTP. It injects authentication headers (static bearer tokens, API keys, or OAuth 2.0 client-credentials with proactive token refresh) so you don't have to scatter credentials across every client configuration, and it lets you control exactly which remote tools are discoverable and callable through wildcard allow/deny filtering.

## What's new

**Release binaries rebuilt on Go 1.27.5.** Every platform archive in this release is built with Go 1.27.5, up from the 1.27.2 toolchain used for the previous release's workflow. This continues the security-rebuild trajectory that started with v0.2.4, which was rebuilt specifically to distrust the compromised eMudhra intermediate CAs (GO-2026-6809 / CVE-2026-111943). Keeping the build toolchain current means the binaries you run stay aligned with the latest upstream Go improvements and security posture.

**A refreshed documentation site.** The docs at [mcp-filter-proxy.unitvectorylabs.com](https://mcp-filter-proxy.unitvectorylabs.com/) have moved from the just-the-docs theme to UnitVectorY-Labs' own `uvy-docs-theme` (v0.4.0), which now carries an explicit MIT license notice. The Mermaid diagram library was also upgraded from 11.16.1 to 12.3.0, so the architecture diagrams in the docs render with the latest engine. The documentation content itself is unchanged — same guides, same configuration reference.

**Stronger supply-chain scanning.** The project's own CI pipeline now runs weekly OSV-Scanner vulnerability scans, whose results are uploaded to GitHub code scanning as SARIF. (These scans are report-only during their initial rollout.) This replaces the previous govulncheck-based workflow, and the Semgrep scanning step was improved to filter out suppressed findings before reporting. Alongside these, a batch of routine CI action updates keeps the pipeline current.

That's the full story: 25 merged pull requests went into this release, and every single one is build-toolchain, CI, dependency, or documentation-tooling maintenance. There are zero changes to the proxy's application code, dependencies, or user-facing behavior.

## Why it matters

mcp-filter-proxy is, by design, a security-sensitive piece of infrastructure. It sits in the path of your MCP traffic and holds the credentials — bearer tokens, API keys, OAuth client secrets — that authorize access to your remote MCP servers. For a tool like that, *how* the binary was built is not a footnote; it's part of the product. Rebuilding on the latest Go toolchain and overhauling the project's own vulnerability scanning are investments in that trust story: they mean the artifact you download comes from a pipeline that is actively checking itself for problems, week after week.

The other side of that coin is stability. Because nothing in the proxy itself changed, upgrading is a zero-risk proposition. Your configuration, flags, and environment variables all work exactly as before. If you've been waiting for a reason to stay current without any migration work, this is it. And the documentation refresh makes the project a little more inviting for anyone discovering it for the first time.

## Upgrading and installing

Upgrading from v0.2.4 is a drop-in replacement — download the new binary and swap it in. No configuration changes, no migration steps, no breaking changes.

Prebuilt archives are available on the [v0.2.5 release page](https://github.com/UnitVectorY-Labs/mcp-filter-proxy/releases/tag/v0.2.5) for Linux (386, amd64, arm64), Windows (386, amd64), and macOS (amd64, arm64). Each archive ships with `.md5` and `.sha256` checksum files, and the artifacts carry GitHub build attestations, so you can verify both integrity and provenance before running anything. If you'd rather build from source, the module requires Go 1.27.0 or later.

For configuration details and usage guides, the refreshed documentation site is the best starting point: [mcp-filter-proxy.unitvectorylabs.com](https://mcp-filter-proxy.unitvectorylabs.com/).

---

*Transparency note: This post was AI-generated. The model used was unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It references the [UnitVectorY-Labs/mcp-filter-proxy](https://github.com/UnitVectorY-Labs/mcp-filter-proxy) repository and its [v0.2.5 release](https://github.com/UnitVectorY-Labs/mcp-filter-proxy/releases/tag/v0.2.5), and was generated on December 11, 2026. Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*