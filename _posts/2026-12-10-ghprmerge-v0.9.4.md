---
layout: post
title: "ghprmerge v0.9.4: A Maintenance Release for Dependable PR Automation"
date: 2026-12-10 09:00:00 -0500
tags: ["ghprmerge", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 10, 2026, we published **ghprmerge v0.9.4**. If you're new here, ghprmerge is a command-line tool that automatically evaluates, merges, rebases, and closes GitHub pull requests that share the same source branch across an entire organization. It's built for the everyday reality of managing fleets of automated dependency updates — the Dependabot (and similar) PRs that pile up across dozens or hundreds of repositories — so you can handle them in one pass instead of clicking through each repo by hand.

This release is a maintenance release. There are no new features, no behavior changes, and nothing to migrate. What v0.9.4 does is keep ghprmerge current: refreshed dependencies, an up-to-date Go build toolchain, a tighter security-scanning pipeline, and a visual refresh of the documentation site. For a tool whose whole job is touching other people's code at scale, staying current and well-maintained isn't optional — it's the product.

## What's new

Because v0.9.4 is a maintenance release, "what's new" here is about health and currency rather than headline features. Concretely, this release includes:

- **Refreshed dependencies.** Routine updates to the Go modules ghprmerge relies on (including `golang.org/x/oauth2` and `golang.org/x/term`) and to the GitHub Actions used in its build and release pipeline. These keep the tool aligned with current, supported library versions.
- **A current Go toolchain.** Release binaries are now compiled with Go 1.27.5, continuing the project's practice of building on an up-to-date, trusted toolchain.
- **A cleaner security-scanning pipeline.** The Semgrep workflow now filters out suppressed findings before uploading results to GitHub code scanning, and the OSV-Scanner workflows were updated. These improvements are behind the scenes — they affect how the project is scanned, not how the CLI behaves.
- **A documentation site refresh.** The docs now use the organization's own `uvy-docs-theme`, with an updated Mermaid diagram engine and a license footer. The visual presentation is improved; the documentation content is unchanged.

Most importantly for anyone running ghprmerge today: **nothing about the command-line experience changed.** The `merge`, `rebase`, `close`, and `report` subcommands, their flags, the environment variables, and the output formats all work exactly as they did in v0.9.3. If a script or a cron job calls ghprmerge, it will keep working without adjustment.

## Why it matters

It's easy to skim past a release with no new features, but maintenance releases are quietly where trust is built. ghprmerge is designed to merge code across an organization automatically — a powerful capability that only stays safe if the tool itself is kept in good shape.

Staying current reduces exposure. Every dependency bump and toolchain update is a chance to pick up upstream fixes, stay compatible with supported versions, and avoid drifting onto software that's no longer maintained. ghprmerge has a history of taking supply-chain security seriously — an earlier release was rebuilt specifically to address a compromised-certificate concern — so keeping the build toolchain and dependencies current is part of that same discipline, not an afterthought.

For users, the practical takeaway is simple: this is a zero-effort upgrade that keeps your automation running on a healthier foundation, with no changes to your workflows, scripts, or configuration.

## Upgrading

Upgrading to v0.9.4 is a straightforward drop-in replacement:

- **Download a prebuilt binary.** Grab the archive for your platform from the [v0.9.4 release page](https://github.com/UnitVectorY-Labs/ghprmerge/releases/tag/v0.9.4). Builds are provided for Linux, macOS, and Windows across amd64, arm64, and 386, and each asset is published with MD5 and SHA-256 checksums so you can verify what you downloaded.
- **Or install with Go.** If you'd rather build from source, run `go install github.com/UnitVectorY-Labs/ghprmerge@latest`.

There are no configuration changes, no migration steps, and no compatibility caveats. Replace your existing binary (or reinstall) and you're running v0.9.4.

As always, the full source, issue tracker, and documentation are available in the [ghprmerge repository](https://github.com/UnitVectorY-Labs/ghprmerge). If you run ghprmerge in your organization and have feedback or hit a rough edge, please open an issue — maintenance releases are a great moment to tell us what would make the next feature release more valuable.

---

*This post was AI-generated. The model used was `unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL`. It was generated on December 11, 2026 from the [ghprmerge](https://github.com/UnitVectorY-Labs/ghprmerge) repository and its [v0.9.4](https://github.com/UnitVectorY-Labs/ghprmerge/releases/tag/v0.9.4) release. Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*