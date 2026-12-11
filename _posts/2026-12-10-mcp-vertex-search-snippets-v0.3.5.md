---
layout: post
title: "mcp-vertex-search-snippets v0.3.5: A Security-Focused Maintenance Release"
date: 2026-12-10 23:17:19 +0000
tags: ["mcp-vertex-search-snippets", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [mcp-vertex-search-snippets](https://github.com/UnitVectorY-Labs/mcp-vertex-search-snippets) v0.3.5 was released. This project is a lightweight MCP (Model Context Protocol) server, written in Go, that connects AI clients and agents to Google Cloud Vertex AI Search (Discovery Engine) — exposing your indexed document corpus as a `search` tool that returns high-quality snippets and extractive segments.

v0.3.5 is a different kind of release than the feature drops that came before it. It ships **no new tools, no new flags, and no behavior changes** — the application code is untouched. Instead, this is a **security and supply-chain maintenance release**: a pass focused on making the project more trustworthy from the inside out. If you run this server in front of your organization's documents, this is the kind of release you can adopt with confidence — the surface you depend on stays exactly the same, while the build, dependencies, and vulnerability scanning all get an upgrade.

## What's new

Let's be upfront: there are no new user-facing features in v0.3.5. The `search` MCP tool and its inputs (`query` and the optional `maxExtractiveSegmentCount`), the CLI flags, the environment variables, and the `vertex.yaml` configuration are all identical to the previous release. What changed is everything *around* the shipped binary:

- **Vulnerability scanning now runs through OSV-Scanner.** The project replaced its custom `govulncheck` workflow with Google's OSV-Scanner reusable workflows. Full scans run weekly and on pushes to the main branch, and every pull request gets its own scan, with findings reported to GitHub code scanning via SARIF. The rollout begins in report-only mode, so findings are surfaced without blocking merges.
- **Release binaries are built with a newer Go toolchain.** Official release binaries are now compiled with **Go 1.27.5**, up from Go 1.27.2 in the previous release. The minimum Go version needed to build from source is unchanged.
- **The one runtime dependency was refreshed.** `golang.org/x/oauth2` — the library behind the Google authentication flows used to reach Vertex AI Search — moved from v0.37.0 to v0.38.0. This is a routine dependency update with no configuration or behavioral changes attached.
- **Cleaner security reporting.** The Semgrep workflow now filters out suppressed findings before uploading results, keeping code-scanning output focused on actionable issues.
- **CI housekeeping.** The Codecov upload step was removed and the add-to-project workflow was retired in favor of an external automation tool. None of this affects running the server.

## Why it matters

For a server that sits between AI agents and a searchable document corpus — and that handles Google Cloud credentials along the way — supply-chain posture isn't a detail; it's part of the product. A small, well-maintained binary is easier to trust than a sprawling one, and v0.3.5 keeps that binary small while strengthening the controls around it.

Concretely, moving to v0.3.5 means:

- Your binaries are built with a **current Go toolchain**, reducing the chance of shipping known toolchain-level issues.
- The project now **monitors its dependencies for known vulnerabilities continuously** — on every pull request and weekly — rather than relying on a single periodic check.
- The **authentication dependency is up to date**, keeping the path to Vertex AI Search current.

And because nothing functional changed, there's nothing to relearn and nothing to reconfigure. This release is a quiet investment in trust: the kind of maintenance that doesn't make for a flashy changelog, but keeps the project solid for everyone who depends on it.

## Upgrading to v0.3.5

Upgrading is a drop-in replacement — no breaking changes, no migration steps, no configuration edits. You have two options:

**Download a prebuilt binary.** Grab the archive for your platform from the [v0.3.5 GitHub release](https://github.com/UnitVectorY-Labs/mcp-vertex-search-snippets/releases/tag/v0.3.5). Binaries are published for macOS (amd64 and arm64), Linux (386, amd64, and arm64), and Windows (386 and amd64), and each asset ships with `.md5` and `.sha256` checksums so you can verify exactly what you download.

**Install from source.** If you prefer Go's tooling:

```bash
go install github.com/UnitVectorY-Labs/mcp-vertex-search-snippets@latest
```

mcp-vertex-search-snippets is MIT-licensed and actively maintained. Questions, feedback, or bug reports are all welcome in the [project's GitHub repository](https://github.com/UnitVectorY-Labs/mcp-vertex-search-snippets).

---

*Transparency note: This post was AI-generated using the model `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It was generated on December 11, 2026, from the [mcp-vertex-search-snippets](https://github.com/UnitVectorY-Labs/mcp-vertex-search-snippets) repository and its [v0.3.5 release](https://github.com/UnitVectorY-Labs/mcp-vertex-search-snippets/releases/tag/v0.3.5). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*