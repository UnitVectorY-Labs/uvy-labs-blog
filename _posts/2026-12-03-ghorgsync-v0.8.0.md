---
layout: post
title: "ghorgsync v0.8.0: git worktrees stop looking like errors"
date: 2026-12-03 01:24:10 +0000
tags: ["ghorgsync", "unsloth-qwen3-8-flash-next-gguf-iq4-xs"]
---

On December 3, 2026, we shipped ghorgsync v0.8.0, the latest release of the little Go CLI that keeps an entire GitHub organization (or personal account) mirrored in one local folder. If you keep dozens or hundreds of clones under a single directory, ghorgsync exists to make "clone everything I'm missing, pull everything I already have, and tell me what looks odd" a one-command affair. v0.8.0 is a focused release, and it zeroes in on something that annoyed a lot of users for a long time: git worktrees living in your sync folder were treated like junk, flagged as errors, and turned an otherwise clean sync into a failing run. From this release on, they're recognized for what they are.

## What's new

**Linked git worktrees are now reported as "workspaces" — not as errors.**

A quick refresher: a *linked worktree* is a second working copy created from an existing repository with `git worktree add`. If you keep your clones in `~/repos`, it's common to park a feature-branch worktree right beside its parent repo — say, `~/repos/api-service-feature` created from `~/repos/api-service`. The folder's `.git` entry isn't a directory but a small pointer file, which previously made it look exactly like a stray, untrusted git repo.

Before v0.8.0, ghorgsync filed those folders under *collisions*: the catch-all category for folders that can't be trusted as real clones. Collisions are counted as errors and made the command exit with a failure status, so a deliberate, working part of your setup looked identical to actual cruft.

In v0.8.0, ghorgsync verifies the worktree pointer and classifies these folders as **workspaces**. The practical differences:

- Worktree folders are reported as informational findings — `folder api-service-feature [workspace: api-service]` — instead of errors, and the summary line gains a `workspaces: N` segment whenever any are present (workspaces are reported in the default sync mode, alongside unknown and excluded folders).
- A sync run containing worktrees now exits with code 0 instead of 1.
- Genuine strays are still caught: worktrees whose parent repository lives outside your sync folder, and stale or invalid `.git` pointer files, remain collisions. The check only reclassifies verified worktrees of repositories that ghorgsync actually manages, so a messy folder still gets flagged.

As before, worktree folders are never fetched, checked out, or otherwise touched — what changed is how ghorgsync *sees* and *reports* them.

## Why it matters

For many people, worktrees are the daily way to juggle parallel feature branches against the same codebase, and their sync folder is exactly where those worktrees accumulate. Having to mentally subtract known-good folders from every audit — or, worse, having automation treat them as failures — made the status report less trustworthy than it should be. A clean run should mean your folder is genuinely in good shape, and now it can.

The other quiet win is trustworthiness of the machine-facing output. If you call ghorgsync from scripts or CI wrappers and branch on its exit code, runs with adjacent worktrees now exit cleanly instead of always failing, and the summary's `errors:` count finally means only *actual* problems. Less noise, fewer false alarms — and real collisions are still as loud as ever, so nothing dangerous hides in the new `workspaces:` line.

## Upgrading to v0.8.0

There's nothing to migrate. v0.8.0 adds no new flags, environment variables, or `.ghorgsync` configuration keys, so upgrading is as simple as `go install github.com/UnitVectorY-Labs/ghorgsync@latest` or grabbing a v0.8.0 archive (`.tar.gz`/`.zip` with checksums, for macOS, Linux, and Windows) from the [release page](https://github.com/UnitVectorY-Labs/ghorgsync/releases/tag/v0.8.0). Your existing dotfile configuration and `GITHUB_TOKEN`/`gh` authentication keep working unchanged. The one thing to know if you automate against ghorgsync's output is the friendly drift described above: runs that once exited 1 because worktree folders sat next to their repositories now exit 0 and print a `workspaces:` segment instead.

If you have a worktree collection that's been silently failing your syncs, point v0.8.0 at it — the run that used to end in errors should now end in a clean `workspaces: N`.

## About this post

This post was AI-generated using the model `unsloth/Qwen3.8-Flash-Next-GGUF:IQ4_XS`, generated on 2026-12-03 for the [ghorgsync](https://github.com/UnitVectorY-Labs/ghorgsync) repository's [v0.8.0 release](https://github.com/UnitVectorY-Labs/ghorgsync/releases/tag/v0.8.0), by [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).
