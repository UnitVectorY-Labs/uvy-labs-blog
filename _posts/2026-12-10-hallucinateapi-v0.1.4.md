---
layout: post
title: "hallucinateapi v0.1.4: Keeping the Foundation Solid"
date: 2026-12-10 09:00:00 -0500
tags: ["hallucinateapi", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, [hallucinateapi](https://github.com/UnitVectorY-Labs/hallucinateapi) v0.1.4 was released. If you're new to the project, hallucinateapi is a Go tool that takes an OpenAPI 3.0 specification and stands up a working HTTP API from it — every GET and POST operation is implemented by using the operation's description as an instruction to a language model, with requests and responses validated against the schema so the results behave like a real API. Version 0.1.4 is a maintenance and supply-chain hardening release: no new features, no breaking changes, and no changes to how the tool behaves at runtime. Instead, it refreshes the dependencies, toolchain, and security practices underneath the tool — and gives users of the Docker image a new level of transparency.

## What's new

**Updated dependencies.** The headline change in the shipped binary is an update to `libopenapi`, the library hallucinateapi uses to parse and validate OpenAPI specifications, from 0.41.4 to 0.42.4. The OAuth2 library used for authenticating against LLM providers (`golang.org/x/oauth2`) was also bumped, along with a few indirect dependencies.

**A current Go toolchain.** Builds now use Go 1.27.5. This continues the trajectory set by v0.1.3, which was rebuilt on a current Go toolchain to keep certificate trust current — v0.1.4 keeps that work moving forward.

**Stronger supply-chain security in CI.** Two changes are worth highlighting for anyone who cares about how the software gets built:

- The project's vulnerability scanning moved to OSV-Scanner, which now runs on every pull request and on a weekly schedule.
- Docker images published to GitHub Container Registry now ship with an attached Software Bill of Materials (SBOM), so you can inspect exactly what's inside the image you pull.

**A refreshed docs site.** The documentation site has moved to the UnitVectorY-Labs house theme (`uvy-docs-theme`), which also displays the project's MIT license, and diagram rendering was upgraded to a newer Mermaid release.

## Why it matters

Maintenance releases rarely make headlines, but they're where trust in a project is built. hallucinateapi sits at an interesting intersection: it parses OpenAPI contracts precisely, validates LLM output against schemas, and talks to hosted AI providers — so the health of its parsing libraries, its TLS trust story, and its build pipeline all matter directly to people running it in real environments.

v0.1.4 delivers on all three fronts. The updated `libopenapi` keeps the spec-parsing core current. The move to Go 1.27.5 continues the project's commitment to building with a current, trusted toolchain. And the addition of SBOMs to the Docker images plus weekly OSV-Scanner coverage means users and their security teams can verify what's inside the image and catch known vulnerabilities faster.

Just as important for anyone evaluating the project: v0.1.4 changes nothing about how hallucinateapi works. There are no breaking changes, no migration steps, and no new configuration. If you're on v0.1.3 or earlier, this is a drop-in upgrade.

## Upgrading

Because there are no functional changes, upgrading is straightforward. The two supported installation methods are:

- **Go install:** `go install github.com/UnitVectorY-Labs/hallucinateapi@latest`
- **Docker:** pull the multi-arch image from GitHub Container Registry at `ghcr.io/unitvectorylabs/hallucinateapi` (the `v0.1.4` tag, or the rolling `v0.1` tag). Release images now include an attached SBOM.

Everything else is unchanged: point the tool at your OpenAPI spec with `--provider gemini` (Vertex AI) or `--provider openai` (any OpenAI-compatible Chat Completions API), and it will serve your API along with Swagger UI at `/`. Your existing Google Cloud credentials or API keys carry over as-is.

The full changelog for v0.1.4 — 33 pull requests covering dependency bumps, CI improvements, and docs updates — is available on the [GitHub release page](https://github.com/UnitVectorY-Labs/hallucinateapi/releases/tag/v0.1.4).

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [UnitVectorY-Labs/hallucinateapi](https://github.com/UnitVectorY-Labs/hallucinateapi) repository and its [v0.1.4 release](https://github.com/UnitVectorY-Labs/hallucinateapi/releases/tag/v0.1.4) (published December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*