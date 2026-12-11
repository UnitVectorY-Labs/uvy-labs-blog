---
layout: post
title: "gowebshot v0.3.0: The Reliability Release"
date: 2026-12-07 09:00:00 -0500
tags: ["gowebshot", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

On December 7, 2026, [gowebshot](https://github.com/UnitVectorY-Labs/gowebshot) v0.3.0 was released. If you use gowebshot to capture webpage screenshots from the command line — whether through its flag-driven CLI or its interactive terminal UI — this release is for you. v0.3.0 isn't about adding new capture capabilities; it's about making the captures you already take more trustworthy, the failures easier to diagnose, and the whole experience smoother. In short: the screenshots you get are now the screenshots you asked for, and when something goes wrong, gowebshot now tells you instead of quietly handing you a picture of Chrome's error page.

## What's new

### Captures you can trust

The heart of this release goes to capture-engine reliability. Previously, gowebshot polled page readiness in a way that could race with `about:blank`, and navigation failures could result in a screenshot of Chrome's error page being saved as if it were your capture. Now gowebshot waits on the proper page-load event, and any navigation error — a DNS failure, an unreachable host — exits with a clear error instead. Rendering correctness got attention too: Canvas and WebGL content now renders properly even in `--disable-gpu` environments, and JavaScript evaluation exceptions are detected rather than silently ignored.

### Failures that fail fast

If Chrome crashes at startup, you'll get an immediate, informative error instead of a generic 15-second timeout. Corporate proxy settings no longer interfere with gowebshot's local DevTools connections, so captures work in environments where proxies have historically caused trouble. And the `--delay` option now plays nicely with the capture timeout budget — a long post-load delay no longer eats into the time available for the capture itself.

### Clean exits, no leftovers

Interrupting a capture with `Ctrl+C`, `SIGINT`, or `SIGTERM` now cancels cleanly. Headless Chrome processes and temporary profiles are shut down instead of being left orphaned in the background. If you've ever had to hunt down stray Chrome processes after killing a gowebshot run, that chapter of your life is over.

### A sharper interactive mode

The TUI received a substantial polish pass. Pressing `Esc` while editing a field now truly cancels, restoring the original value instead of letting half-typed edits stick. Invalid input in numeric and duration fields is rejected with errors routed to the right field, rather than silently falling back to defaults. The Generate tab now shows the effective **Output Size** after cropping, an animated spinner signals that a capture is in progress, and new shortcuts — `Ctrl+A` (start of line), `Ctrl+E` (end of line), `Ctrl+U` (clear field) — speed up editing. The interface fits standard 80×24 terminals, adapts its colors to light and dark terminals, and `Ctrl+C` cancels any in-progress capture and quits immediately.

### Small quality-of-life wins

- `--dir` now expands a leading `~` to your home directory.
- Filenames with dots like `slide..1.png` are no longer rejected, while directory separators in `--filename` are caught early with a helpful message pointing you to `--dir`.
- Chrome auto-discovery is smarter: it rejects directories with a hint for macOS users pointing at the `.app` bundle layout, and falls back to `PATH` lookup for bare binary names.
- Stricter validation catches malformed URLs, `NaN`/`Inf` zoom values, and other bad inputs before a capture ever starts.

Under the hood, gowebshot's DevTools Protocol JSON handling was migrated to Go 1.27's `encoding/json/v2` with stricter parsing defaults, and the release is built with Go 1.27.4 — continuing the project's supply-chain security posture, which includes checksums and build attestations for every release artifact.

## Why it matters

For a tool whose entire job is producing one image, the difference between v0.2.5 and v0.3.0 is the difference between "mostly works" and "works, and tells you when it can't." A screenshot utility that silently saves an error page is worse than useless — it's a trap for automation pipelines that never inspect their outputs. By turning navigation failures into hard errors and page-load races into deterministic waits, v0.3.0 makes gowebshot safe to put in scripts and CI jobs without babysitting.

The reliability work also compounds. Clean cancellation means long-running or scripted usage won't accumulate zombie Chrome processes. Corporate-proxy resilience means it works on locked-down networks. Fail-fast Chrome startup errors turn a mysterious timeout into a two-word diagnosis. And the TUI improvements make the interactive mode genuinely pleasant: what you type is what you get, `Esc` means no, and you can see the final output size before you commit to a capture.

None of this changes how you use gowebshot day to day — which is exactly the point. v0.3.0 is a drop-in upgrade that makes the tool you already know more dependable.

## Upgrading

v0.3.0 is a drop-in replacement: no flags were removed or renamed, and output formats are unchanged. Existing command lines keep working as-is.

Two ways to get it:

- **Download a binary** from the [v0.3.0 release page](https://github.com/UnitVectorY-Labs/gowebshot/releases/tag/v0.3.0) — builds for Linux, Windows, and macOS across amd64, arm64, and 386, with checksums and GitHub build attestations.
- **Install with Go** (requires Go 1.27+):
  ```
  go install github.com/UnitVectorY-Labs/gowebshot@v0.3.0
  ```

The only prerequisite, as before, is a local Chrome or Chromium installation (or an explicit binary via `--chrome`) — a requirement now spelled out in the install docs.

One heads-up for scripted users: because validation is stricter, inputs that were previously tolerated — malformed URLs, `NaN` zoom values — now produce a clear error instead of being coerced, and navigation failures exit non-zero. If your scripts relied on the old forgiving behavior, this is the moment to let them fail loudly and correctly.

Full documentation lives in the repo's `docs/` directory, including `USAGE.md`, `TUI.md`, and `INSTALL.md`.

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL. It was generated on December 11, 2026, based on the [UnitVectorY-Labs/gowebshot](https://github.com/UnitVectorY-Labs/gowebshot) repository and its [v0.3.0 release](https://github.com/UnitVectorY-Labs/gowebshot/releases/tag/v0.3.0). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*