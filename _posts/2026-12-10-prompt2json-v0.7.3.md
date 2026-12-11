---
layout: post
title: "prompt2json v0.7.3: The Quiet Release That Keeps Your Pipelines Healthy"
date: 2026-12-10 18:17:19 -0500
tags: ["prompt2json", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [prompt2json](https://github.com/UnitVectorY-Labs/prompt2json) v0.7.3 was released — the fifteenth release since the project first shipped in December 2025. If you use prompt2json to turn prompts into schema-validated JSON inside shell pipelines, this one won't change how you work, and that's exactly the point: it's a maintenance release that refreshes dependencies, updates the build toolchain, and gives the documentation site a new look, all while staying fully drop-in compatible.

For those new to the project: prompt2json is a Unix-style command-line tool, written in Go, that sends your prompt along with a JSON Schema to an LLM — Vertex AI Gemini, any OpenAI-compatible endpoint, or the native System One API — and returns JSON that is validated against your schema. The result is deterministic, pipeline-friendly output you can feed straight into `jq`, scripts, and batch jobs, instead of wrestling with free-text model responses.

## What's new

This release is best described as spring cleaning. There are no new features, no behavior changes, and no breaking changes — the application code itself is untouched. What v0.7.3 delivers is a healthier foundation:

- **Fresh dependencies.** Core Go libraries were updated, including `golang.org/x/oauth2` (0.37.0 → 0.38.0), `golang.org/x/term` (0.47.0 → 0.48.0), and `x/sys` (0.49.0 → 0.50.0), keeping authentication, terminal handling, and system-level code on current versions.
- **A current toolchain.** CI now builds with Go 1.27.5, so released binaries benefit from the latest compiler and runtime improvements.
- **A new docs site theme.** The documentation migrated from just-the-docs to UnitVectorY Labs' own `uvy-docs-theme` (v0.4.0), and the Mermaid diagram library was updated to 12.3.0 — same content, refreshed presentation.
- **Tightened security scanning.** The project's CI pipeline gained smarter Semgrep handling (suppressed findings are filtered out of SARIF reports), plus routine updates to CodeQL, OSV-Scanner, and other scanning actions. Release binaries continue to ship with checksums and GitHub artifact attestations.

## Why it matters

It's easy to skim past a release like this, but for a tool that sits inside automation pipelines, maintenance releases are a feature in themselves.

First, supply-chain hygiene. prompt2json handles API credentials and talks to your LLM providers, so keeping its dependencies current and its build toolchain fresh directly reduces the surface area for problems. The project's automated pipeline — Dependabot with cooldowns, multiple independent scanners, and attestations on every release binary — means what you download has been continuously checked, not just once.

Second, predictability. The most recent feature work landed in v0.7.0, which introduced decisions mode for structured Q&A workflows. A release like v0.7.3 is the calm between feature waves: you can upgrade without re-reading flags, re-testing integrations, or worrying about changed behavior. Your existing scripts, schemas, and pipelines keep working exactly as before.

Finally, cadence is a signal. Fifteen releases in about a year — many of them small, automated maintenance drops — tells you the project is actively looked after. That's the kind of repository you want depending on when LLM output is part of your production path.

## Upgrading

There is nothing to migrate. v0.7.3 is a drop-in replacement for v0.7.2: same flags, same behavior, same output.

If you install with Go:

```
go install github.com/UnitVectorY-Labs/prompt2json@latest
```

Pre-built binaries for Linux, macOS, and Windows (386, amd64, and arm64 as applicable) are attached to the [v0.7.3 release page](https://github.com/UnitVectorY-Labs/prompt2json/releases/tag/v0.7.3), each accompanied by MD5/SHA256 checksums and artifact attestations. You can also build from source; prompt2json is MIT licensed.

Whether you're already piping schema-validated JSON through your scripts or evaluating prompt2json for the first time, v0.7.3 is a low-effort, high-confidence upgrade — and a good moment to try it out.

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [prompt2json](https://github.com/UnitVectorY-Labs/prompt2json) repository and its [v0.7.3 release](https://github.com/UnitVectorY-Labs/prompt2json/releases/tag/v0.7.3). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*