---
title: Packaging & Release Automation Matrix
status: proposal
stage: stage-1-to-2
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-30
tags: [freeborn, packaging, ci, release, reproducible-builds]
---

# Packaging & Release Automation Matrix

> **Proposal only.** This packaging plan is not implemented. The current local workspace contains Rust crates, a CLI, daemon, and an existing desktop GUI; it does not establish the mobile targets, packaging scripts, release workflow, reproducibility, signing, or distribution channels listed here. Desktop app and CLI are separate products over a shared core; their repository placement remains undecided.

> **Design target:** shared Rust core plus declarative release configuration and reproducible build steps. Select the actual release process only after platform prototypes and signing requirements are understood.

## 1. Candidate Release Targets

| Platform / target | Candidate format | Distribution idea | Open work |
| --- | --- | --- | --- |
| Linux / Raspberry Pi | Binary archive, `.deb`, systemd unit | GitHub Releases | Verify supported architectures, service hardening, and package metadata. |
| iOS stock | App Store package and signed IPA | App Store or supported sideloading | Implement and test packet-tunnel extension, entitlements, signing, and store review. |
| iOS alternate/root builds | Platform-specific package | Explicitly supported independent channel, if viable | Compatibility, signing, policy, and security review; no release commitment. |
| Android stock | `.aab` / `.apk` | Play, F-Droid, or GitHub Releases | Implement `VpnService`, signing, privacy disclosures, and distribution-specific checks. |
| Android privileged build | APK or module package | Independent channel only, if viable | Root framework compatibility and safe updates; not established. |

## 2. Proposed Repository and Automation Shape

```text
freeborn-labs/mesh/       # candidate location; repository layout is not decided
├── Cargo.toml
├── crates/
├── packaging/            # target-specific metadata and templates
└── scripts/              # release tooling, if adopted
```

Candidate automation requirements:

- Pin toolchain versions and build from declared inputs.
- Normalize archive timestamps, ordering, and permissions where formats permit.
- Emit checksums and provenance for generated artifacts.
- Keep signing credentials in protected release infrastructure; local unsigned builds should remain possible where supported.
- Verify reproducibility independently before making reproducible-build claims.

The proposed Python packager, Python version, package formats, signing setup, and CI workflow have not been created or tested. File this plan as an engineering proposal, not a release promise.

## Related Notes

- [[00 - Index & Status]]
- [[Mobile & Multi-App Networking]]
- [[Workspace Layout]]
