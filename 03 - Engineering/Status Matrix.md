---
title: Implementation Status Matrix
status: active-reference
stage: stage-1-poc
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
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
| `weave-*` / `mesh-*` Cargo Workspace | Stage 1 | 🟡 In Progress | Seven crates defined; integration work remains. | [[Workspace Layout]] |
| `weave-proto` Binary Wire Framing | Stage 1 | 🟡 In Progress | 12-byte header, size caps, malformed input tests. | [[Wire Format Spec]] |
| `Noise_IK` / `Noise_XX` E2EE (`snow`) | Stage 1 | 🟡 In Progress | Handshake primitives and packet encryption are tested locally. | [[Noise E2EE]] |
| QUIC Primary + TCP:443 Fallback | Stage 1 | 🟡 In Progress | Transport types and fallback probe test exist; end-to-end setup remains. | [[Transport Layer]] |
| Linux `TUN` Routing (Raspberry Pi 5) | Stage 1 | 🟡 In Progress | Device and packet routing loop exist; privileged Linux validation remains. | [[Freeborn Mesh]] |
| RAM-Only VPS Relay (`weave-relay`) | Stage 1 | 🟡 In Progress | In-memory slot forwarding; no production deployment. | [[Threat Model]] |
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
