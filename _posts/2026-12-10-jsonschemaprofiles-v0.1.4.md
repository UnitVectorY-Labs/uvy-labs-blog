---
layout: post
title: "jsonschemaprofiles v0.1.4: Same Reliable Validation, Stronger Foundations"
date: 2026-12-10 09:00:00 -0500
tags: ["jsonschemaprofiles", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

If you build LLM-powered applications that need predictable, structured JSON output, you've probably run into the moment where a schema that works perfectly with one provider gets rejected by another. [jsonschemaprofiles](https://github.com/UnitVectorY-Labs/jsonschemaprofiles) exists to solve exactly that: it's a Go library and CLI that validates your JSON Schemas against the structured-output restrictions providers like OpenAI and Gemini actually enforce, and it can gently coerce a schema toward compliance so your integrations stay portable.

On **December 10, 2026**, we released **v0.1.4**. This is a maintenance-focused release, and that's very much the point. The validation engine, the built-in profiles, the library API, and the CLI are unchanged — so the behavior you depend on stays exactly the same. What *has* changed is the groundwork underneath: stronger automated vulnerability monitoring, a refreshed dependency baseline, and a new look for the documentation site. If your application trusts this library to tell you whether a schema will be accepted, this release is about continuity and confidence.

## What's new

The headline for v0.1.4 is stability, but there are several concrete improvements worth calling out:

- **Stronger vulnerability monitoring.** The project has replaced its previous `govulncheck`-based scanning with [Google's OSV-Scanner](https://google.github.io/osv-scanner/). Vulnerability scans now run on a weekly schedule *and* on every pull request, with results reported to GitHub code scanning. The new scans start in a report-only mode, so they surface findings without blocking merges.
- **An updated dependency and toolchain baseline.** The runtime dependency `golang.org/x/text` — which the validation engine genuinely uses — moved from 0.42.0 to 0.44.0, and the CI Go toolchain advanced to 1.27.5. Importantly, the module's minimum Go requirement is unchanged (`go 1.27.0`), so no new minimum version is imposed on consumers.
- **A refreshed documentation site.** The docs now use UnitVectorY-Labs' own `uvy-docs-theme` (replacing the previous `just-the-docs` theme), and the Mermaid diagram engine was upgraded, so the diagrams render with the latest tooling. The content itself is unchanged — it's a visual and rendering refresh.

Just as important: **nothing about how the tool behaves has changed.** The profiles (`OPENAI_202602`, `GEMINI_202602`, `GEMINI_202503`, and `MINIMAL_202602`), the `ValidateSchema` and `CoerceSchema` APIs, and the CLI commands are all identical to the previous release.

## Why it matters

For a tool whose entire job is to give you confidence that a schema will be accepted by a provider, **stability is a feature**. v0.1.4 is a drop-in upgrade: validation and coercion results are the same as before, so you can adopt it without re-testing or re-validating your existing integrations. There are no breaking changes and no new minimum Go version to manage.

The new OSV-Scanner monitoring is a meaningful defensive investment. Known vulnerabilities in the dependency graph are now surfaced automatically on a regular cadence and on every change, which gives the project — and the people who rely on it — earlier visibility into the health of what they're building on. (To be clear: this release ships no specific vulnerability fixes; the value is the ongoing monitoring that catches issues early.)

The `golang.org/x/text` update also flows through to you automatically if you consume the module, since Go's tooling picks up the newer version transitively. And if you read the docs regularly, the refreshed theme and updated diagram rendering make the experience a little more pleasant without changing a word of the guidance.

## Upgrading to v0.1.4

Because this is a maintenance release, upgrading is frictionless:

- **As a library:** run `go get github.com/UnitVectorY-Labs/jsonschemaprofiles` (or bump your existing requirement to `v0.1.4`). Your `go.mod` minimum stays at `go 1.27.0`.
- **As a CLI:** install with `go install github.com/UnitVectorY-Labs/jsonschemaprofiles/cmd/jsonschemaprofiles@latest`, or grab a prebuilt cross-platform binary from the [GitHub Releases page](https://github.com/UnitVectorY-Labs/jsonschemaprofiles/releases/tag/v0.1.4), which publishes builds with checksums and build attestations.
- **Docs:** the documentation site now uses the new theme; the guidance you know is all still there, just with a fresh look.

If you're already using jsonschemaprofiles, v0.1.4 is a safe, zero-effort upgrade. If you're evaluating the project for the first time, this is a great moment to start — the full feature set landed in the initial release, and every release since has been about keeping it reliable and well-maintained.

---

*This post was AI-generated using the model `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It describes the [jsonschemaprofiles v0.1.4 release](https://github.com/UnitVectorY-Labs/jsonschemaprofiles/releases/tag/v0.1.4) and was generated on December 11, 2026. Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*