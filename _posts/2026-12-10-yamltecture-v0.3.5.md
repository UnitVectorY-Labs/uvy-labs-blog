---
layout: post
title: "YAMLtecture v0.3.5: Keeping Your Architecture-as-Code Tooling Fresh and Trustworthy"
date: 2026-12-10 18:17:00 -0500
tags: ["yamltecture", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [YAMLtecture](https://github.com/UnitVectorY-Labs/YAMLtecture) shipped version 0.3.5, the tenth release in the project's ongoing cadence. YAMLtecture is a lightweight, MIT-licensed CLI for describing system architectures as code: you define your components and their connections in modular YAML files, and the tool validates them, filters them with queries, merges multi-file configurations, and generates Mermaid diagrams you can render anywhere. This release is a maintenance and security-hygiene release — the CLI's behavior, configuration format, and output are unchanged — but it delivers fresher binaries, a stronger vulnerability-scanning setup, and a refreshed documentation site. For anyone who has YAMLtecture in their toolchain, the headline is simple: everything you rely on keeps working, and the project around it got sturdier.

## What's new

**Fresh binaries, built on a newer toolchain.** The v0.3.5 prebuilt binaries are compiled with Go 1.27.5 (up from 1.27.1), and the project's Go dependencies have been brought current — including `go-playground/validator` v10.30.6, `golang.org/x/term` v0.48.0, and refreshed `golang.org/x/crypto`, `x/sys`, and `x/text` modules. These are routine dependency-hygiene updates that keep the tool building on supported, up-to-date foundations.

**A stronger security-scanning posture.** YAMLtecture's CI now runs weekly [OSV-Scanner](https://google.github.io/osv-scanner/) vulnerability scans across the full dependency graph, replacing the previous govulncheck workflow. Scans run on a schedule and on every push, uploading results to GitHub code scanning. On top of that, Semgrep findings marked as suppressed are now filtered out of reports before upload, so the security signal stays clean. Scanning starts in report-only mode, giving the project visibility before any gating is enforced.

**A refreshed documentation site.** The docs at [yamltecture.unitvectorylabs.com](https://yamltecture.unitvectorylabs.com) now use UnitVectorY-Labs' own `uvy-docs-theme` (v0.4.0), which adds a license footer, and diagrams in the docs render with Mermaid 12.3.0. If you've been following the quickstart, command reference, query guide, or example architectures, you'll notice a cleaner look. (Your local rendering pipeline is unaffected — the CLI still emits Mermaid text, and mermaid-cli versions remain your choice.)

**A simplified CI stack.** Codecov coverage reporting has been retired, and the add-to-project workflow was replaced with the organization's shared `ghook4action` — fewer moving parts to maintain, same builds and releases.

## Why it matters

Tools that describe your infrastructure deserve the same supply-chain care you'd apply to the infrastructure itself. YAMLtecture sits in the path between your architecture definitions and the diagrams your team reviews, so its dependency tree and build toolchain are part of your trust surface. Keeping them current — and watching them with scheduled OSV-Scanner scans — means problems surface early rather than at the worst possible moment.

Just as important is what *didn't* change. There were zero changes to the application code between v0.3.4 and v0.3.5: no CLI behavior changes, no configuration schema changes, no deprecations. Your existing YAML configs, query files, and validation workflows work exactly as before. For a project maintained largely by a single maintainer with heavy automation, releases like this are a sign of health — the machinery of updates, scans, and docs refreshes keeps the project alive and current even when there's no headline feature.

## Upgrading

Upgrading is a drop-in replacement:

- **Prebuilt binaries**: download the archive for your platform from the [v0.3.5 release page](https://github.com/UnitVectorY-Labs/YAMLtecture/releases/tag/v0.3.5). Assets are published for macOS (amd64, arm64), Linux (386, amd64, arm64), and Windows (386, amd64), each with MD5 and SHA256 checksums plus GitHub artifact attestations for build provenance.
- **From source**: if you have Go installed, run:

  ```bash
  go install github.com/UnitVectorY-Labs/YAMLtecture@latest
  ```

No migration steps, no config changes, no flags to update. Swap the binary and carry on — your architecture definitions are untouched.

If you haven't tried YAMLtecture yet, the [quickstart](https://yamltecture.unitvectorylabs.com) is a good place to start: define a few nodes and links in YAML, run `--validateConfig`, and generate your first Mermaid diagram in minutes.

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It describes the [YAMLtecture](https://github.com/UnitVectorY-Labs/YAMLtecture) [v0.3.5 release](https://github.com/UnitVectorY-Labs/YAMLtecture/releases/tag/v0.3.5) (published December 10, 2026) and was generated on December 11, 2026. Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*