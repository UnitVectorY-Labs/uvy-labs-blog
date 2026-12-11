---
layout: post
title: "mcp-graphql-forge v0.11.5: A Security-Focused Maintenance Release"
date: 2026-12-10 18:17:17 -0500
tags: ["mcp-graphql-forge", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we shipped **mcp-graphql-forge v0.11.5**. This is a maintenance release: the server itself is functionally identical to v0.11.4 — no new features, no behavior changes, and no breaking changes. What changed instead is how the project is built, scanned, and hardened. For users, that translates into a drop-in upgrade and continued confidence in the security posture of a tool that sits directly between your AI agents and your GraphQL APIs.

If you're new here: mcp-graphql-forge is a configuration-driven MCP (Model Context Protocol) server that turns any GraphQL endpoint into an MCP server. Tools are declared as YAML files — each one specifying a GraphQL query, its inputs, and an output format (`raw`, `json`, or the token-efficient `toon`) — so you can expose a curated, read-oriented API surface to agents like VS Code or Claude without writing any application code.

## What's New

This release is deliberately quiet on the feature front. The work went into the project's own supply chain and security tooling instead:

- **Weekly vulnerability scans with OSV-Scanner.** The project now runs scheduled OSV-Scanner scans — weekly, plus on pushes to `main` and on every pull request — and reports findings as SARIF to GitHub code scanning. This replaces the older `govulncheck` workflow, with the goal of continuously monitoring known dependency vulnerabilities across the OSV database.
- **Quieter Semgrep results.** A new filtering step removes suppressed findings before Semgrep results are uploaded, so code scanning reports surface only actionable issues.
- **Current build tooling in CI.** The Go toolchain used by the CI build/test workflow was kept up to date across the release cycle.
- **Housekeeping.** Codecov uploads were retired, the `add-to-project` workflow was replaced by external automation, and a batch of GitHub Actions dependencies were bumped. All of these are CI-only changes.

What did *not* change is just as important: no application code, no Go module dependencies, no new CLI flags, no configuration format changes, no example config changes, and no documentation changes. The diff from v0.11.4 to v0.11.5 touches only `.github/` workflows and project metadata.

## Why It Matters

A release with no code changes might sound like a non-event, but it isn't.

First, **it's a drop-in upgrade.** If you're running v0.11.4, swapping in the v0.11.5 binary requires no config changes, no migration, and no new flags. Behavior is identical, so you can upgrade whenever it's convenient.

Second, **the security tooling is real and ongoing.** mcp-graphql-forge often runs with credentials — for example, a `token_command` that fetches a bearer token for your GraphQL backend — which makes supply chain hygiene especially important. The project already pins every GitHub Action to a full commit SHA, ships release artifacts with MD5 and SHA-256 checksums plus build-provenance attestations, and configures Dependabot with a 3-day cooldown window. This release extends that posture with continuous OSV-Scanner vulnerability monitoring, so known CVEs in the dependency tree are caught early rather than discovered later.

To be fully transparent: the shipped server binary is functionally identical to v0.11.4, and the new scanning is CI tooling rather than a fix to the server code itself. The value here is confidence — the project stays actively maintained, its build pipeline stays current, and its security monitoring gets stronger with every release.

## Upgrading

Because nothing about the interface changed, upgrading is as simple as replacing the binary:

- **Pre-built binaries** are available on the [v0.11.5 release page](https://github.com/UnitVectorY-Labs/mcp-graphql-forge/releases/tag/v0.11.5) for macOS, Linux, and Windows (amd64, arm64, and 386), each accompanied by MD5/SHA-256 checksums and provenance attestations.
- **From source:** `go install github.com/UnitVectorY-Labs/mcp-graphql-forge@v0.11.5`

Your existing `forge.yaml` and per-tool YAML files work as-is. After upgrading, you can confirm the installed version from the server's version output, which reports the version alongside the Go runtime and platform.

The full changelog is available on [GitHub](https://github.com/UnitVectorY-Labs/mcp-graphql-forge/compare/v0.11.4...v0.11.5).

---

*This post was AI-generated. The model used was `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It was generated on December 11, 2026, based on the [mcp-graphql-forge](https://github.com/UnitVectorY-Labs/mcp-graphql-forge) repository and its [v0.11.5 release](https://github.com/UnitVectorY-Labs/mcp-graphql-forge/releases/tag/v0.11.5). Written by [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*