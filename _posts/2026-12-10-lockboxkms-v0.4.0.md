---
layout: post
title: "lockboxkms v0.4.0: HTMX 4 Upgrade and Continued Security Hardening"
date: 2026-12-10 09:00:00 -0500
tags: ["lockboxkms", "unsloth-qwen4-35b-a3b-gguf-ud-q6-k-xl"]
---

lockboxkms v0.4.0 was released on December 10, 2026. If you use lockboxkms — the small, self-hosted web app for encrypting text with Google Cloud KMS — this is a maintenance and security release worth pulling: the web frontend moves to HTMX 4, key dependencies pick up security fixes, and the published Docker images now ship with a software bill of materials (SBOM). Nothing breaks, nothing needs reconfiguring, and the tool behaves exactly as before.

For the uninitiated: lockboxkms gives you a minimal browser interface for one job — handing it plaintext and a KMS key, and getting back base64-encoded ciphertext. It is encryption-only by design; there is deliberately no decryption option, because the intended workflow is to seal the data now and decrypt it later with a separate process holding the appropriate KMS permissions. It runs as a multi-arch Docker image, is configured entirely through environment variables, and is meant to sit behind an identity-aware proxy such as Google IAP.

## What's new

### The frontend moves to HTMX 4

The one functional change in this release is an upgrade of the web frontend's HTMX library from 2.0.3 to 4.0.0. HTMX is the lightweight library that gives lockboxkms its dynamic behavior — populating the key selector, submitting the encryption form, and rendering results — without dragging in a full SPA framework.

The upgrade also trims the supply chain. The separate `htmx-ext-response-targets` extension is gone, because the `hx-ext` mechanism it relied on no longer exists in HTMX 4. Error handling now uses HTMX 4's native status-code targeting: 4xx and 5xx responses render directly into the dedicated error element on the page. The script is loaded with an updated Subresource Integrity hash, and the maintainer verified the migration with the official HTMX upgrade checker plus browser tests covering successful encryptions, error responses, and the case where an error appears without disturbing a previously displayed ciphertext.

From a user's seat, nothing changes: same page, same key selection, same encryption flow, same error display.

### Security-relevant dependency updates

The release also refreshes the security posture of the Go side of the house:

- `golang.org/x/net` was bumped to address two known vulnerability advisories, GO-2026-6860 (CVE-2026-78661) and GO-2026-6866 (CVE-2026-97045).
- The Cloud KMS client library (`cloud.google.com/go/kms`) moved from 1.35.0 to 1.37.0, and the Google API client (`google.golang.org/api`) from 0.303.0 to 0.317.0, keeping the app current with Google's own client stacks.
- The application is built with Go 1.27.5, continuing the toolchain upkeep that began with the v0.3.10 security rebuild.

No Go application code changed in this release, and there are no API, configuration, or deployment changes.

### Supply-chain hardening behind the scenes

Two quieter changes make the project easier to trust and audit:

- Released Docker images now carry an attached SBOM, so you can inspect what goes into the image you deploy.
- Weekly OSV-Scanner vulnerability scans now run against the project, supplementing the existing static-analysis tooling.

## Why it matters

lockboxkms is, by its nature, a trust artifact. You point it at a KMS key and hand it sensitive values; the whole point is that the box is a lockbox. That makes the project's steady hardening work — rebuilding on updated Go toolchains after the certificate-authority compromises addressed in v0.3.10, patching known vulnerabilities in transitive dependencies, attaching SBOMs to every released image, and running automated vulnerability scans — directly relevant to anyone running it with real secrets.

For users, the practical upshot is simple: a modernized frontend with one fewer third-party JavaScript dependency to audit, patched dependencies, and a drop-in upgrade path. This is the rare release where "nothing changed for you" is the feature — no migration steps, no new configuration, no behavior changes to re-verify.

## Upgrading

Upgrading is a single step: pull the v0.4.0 image from GitHub Container Registry and redeploy.

```
docker pull ghcr.io/unitvectory-labs/lockboxkms
```

The image is published multi-arch, and you can pin a specific version tag for reproducible deployments.

There are no configuration changes. The same environment variables apply as before — `GOOGLE_CLOUD_PROJECT` (required), plus optional `KMS_LOCATION`, `KMS_KEY_RING`, `GOOGLE_APPLICATION_CREDENTIALS`, and `PORT` — and the same IAM grants on your key ring (`roles/cloudkms.cryptoKeyEncrypter` and `roles/cloudkms.viewer`). As always, remember that lockboxkms has no built-in authentication: run it behind Google Identity-Aware Proxy or a comparable reverse proxy, and remember that decryption happens outside the tool, with a separate process granted `roles/cloudkms.cryptoKeyDecrypter` on the key.

Full release notes are available on the [v0.4.0 release page](https://github.com/UnitVectorY-Labs/lockboxkms/releases/tag/v0.4.0), and the source lives at [UnitVectorY-Labs/lockboxkms](https://github.com/UnitVectorY-Labs/lockboxkms).

---

*Transparency note: This post was AI-generated using the model unsloth/Qwen4-35B-A3B-GGUF:UD-Q6_K_XL, on December 11, 2026, based on the [lockboxkms repository](https://github.com/UnitVectorY-Labs/lockboxkms) and its [v0.4.0 release](https://github.com/UnitVectorY-Labs/lockboxkms/releases/tag/v0.4.0) (released December 10, 2026). Author: [release-storyteller](https://github.com/UnitVectorY-Labs/release-storyteller).*