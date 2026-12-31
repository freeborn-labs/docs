---
title: Implementation Status Matrix
status: active-reference
stage: stage-1-poc
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-31
tags: [freeborn, status, roadmap, transparency]
---

# Implementation Status Matrix

> **Honesty Rule:** Nothing is marked `Live` until it is running in production and verifiable. This repository is a local proof of concept, not a production service.

## Legend

- 🟢 **Working** — Implemented and tested in local POC.
- 🟡 **In Progress** — Actively being built or refactored.
- ⚪ **Planned** — Specced for a future stage; no production code yet.
- 🔬 **Research** — Proposed architecture; depends on Stage 3 hardware or quota.

## Feature Matrix

| Layer / Feature | Stage | Status | Notes | Reference |
| :--- | :--- | :--- | :--- | :--- |
| `weave-*` / `mesh-*` Cargo Workspace | Stage 1 | 🟢 Working (local POC) | Seven Rust crates; the existing desktop GUI remains outside the workspace. This does not indicate a release or deployment. | [[Workspace Layout]] |
| `weave-proto` Binary Wire Framing | Stage 1 | 🟢 Working (local POC) | 12-byte header, size caps, and malformed-input rejection are implemented and tested. | [[Wire Format Spec]] |
| `Noise_IK` / `Noise_XX` E2EE (`snow`) | Stage 1 | 🟢 Working (local POC) | Handshakes and encrypted peer sessions are tested locally; no production security audit is implied. | [[Noise E2EE]] |
| Direct QUIC + TLS/TCP:443 selection | Stage 1 | 🟢 Working (local POC) | Authenticated direct sessions and TCP fallback after QUIC connection failure were exercised in isolated Linux containers. No blocked-network or DPI result. | [[Transport Layer]] |
| Linux `TUN` routing | Stage 1 | 🟢 Working (isolated Linux proof) | Multi-peer IPv4 TUN traffic was validated through a relay in OrbStack containers. This is not Raspberry Pi hardware or mobile validation. | [[Freeborn Mesh]] |
| Operator-configured QUIC relay (`weave-relay`) | Stage 1 | 🟢 Working (local POC) | Encrypted forwarding and Linux TUN traffic passed in internal container networks. No public deployment or managed enrollment. | [[Threat Model]] |
| iOS / Android networking and app sharing | Stage 1+ | ⚪ Planned | No mobile builds, OS VPN integration, or app-to-app sharing are demonstrated. | [[Mobile & Multi-App Networking]] |
| Direct License Key Auth (Managed) | Stage 1 | ⚪ Planned | Server-side only; zero client DRM. | [[Air-Gapped Billing]] |
| `.weave` Hidden Services & Intro Points | Stage 2 | ⚪ Planned | Cryptographic `<pubkey>.weave`. | [[Freeborn Weave]] |
| Hard-Locked Anonymous / Source Mode | Stage 2 | ⚪ Planned | Disables Direct P2P at code level. | [[Threat Model]] |
| Clearweb + `.onion` Mirrors | Stage 2 | ⚪ Planned | One backend, three front doors. | [[Freeborn Weave]] |
| Hardware TEE (SEV-SNP / TDX) Relays | Stage 3 | 🔬 Research | Proposed architecture. | [[OAR Protocol]] |
| RATS Fail-Closed Remote Attestation | Stage 3 | 🔬 Research | Proposed transparency log. | [[OAR Protocol]] |
| Blind-Signed Epoch Capability Tokens | Stage 3 | 🔬 Research | Proposed billing-to-usage separation. | [[Air-Gapped Billing]] |

## Related Notes

- [[00 - Index & Status]]
- [[Workspace Layout]]
- [[Threat Model]]
- [[OAR Protocol]]

## Verification Snapshot

The latest recorded complete Rust workspace gate is at core commit `a33040b`: formatting, locked offline workspace check, 36 tests, strict Clippy, and rustdoc with warnings denied passed. The accompanying result notes also record isolated OrbStack QUIC relay and Linux multi-peer TUN proofs. These are local observations, not production or public-network validation. Subsequent uncommitted changes in the core checkout modify trust-file parsing and session tests; they were not included in that gate and have not been verified here. Check [[Transport Layer]] and the source `RESULT.md` for scope and remaining gaps.
