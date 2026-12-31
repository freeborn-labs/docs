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

The latest Mesh `RESULT.md` reports a local workspace run passing formatting, all 40 tests, strict Clippy, rustdoc with warnings denied, and `git diff --check`, including trust-material and ordered-session replay/reorder tests. The earlier complete gate at `a33040b` had 36 tests. A follow-up relay/TUN report supersedes the stale pending-rerun note in the local `RESULT.md`: registry-only, locked offline Linux Rust 1.91 builds and isolated OrbStack reruns passed for `9129198` and `47a802c`. Those revisions have identical `Cargo.toml`, lockfile, and `crates/` trees; only `RESULT.md` differs. Each revision's IPv4 and IPv6 runs verified authenticated QUIC relay acknowledgements with observed `X25519MLKEM768`, refusal of direct endpoint/certificate fields in relay mode, and routed TUN TCP echo. IPv4 multi-peer traffic survived peer replacement and an unpaired send was refused; IPv6 policy removal refused the former peer. Additional negative checks pinned to `9129198` showed no direct fallback when the relay was absent despite the peer listener being reachable, and startup rejection of an empty trust file (`empty trust set`). The valid-but-untrusted certificate test is in progress; no outcome is confirmed. These are isolated Linux results and do not establish mobile, Raspberry Pi hardware, public-network, or production operation. See [[Mesh Closure Decision Brief]] for staged options and proposed defaults; none are adopted decisions.

## Evidence and Open-Item Map

| Area | Proven or recorded | Still open | Reference |
| --- | --- | --- | --- |
| Linux relay and TUN | Follow-up report: registry-only locked offline Rust 1.91 builds and OrbStack reruns passed for `9129198` and `47a802c`; both IPv4 and IPv6 paths returned authenticated QUIC relay acknowledgements with observed `X25519MLKEM768` and routed TUN TCP echoes. IPv4 also tested peer replacement and unpaired-send refusal; IPv6 tested refusal after policy removal. Separate negative checks pinned to `9129198` refused direct fallback with the relay absent and rejected an empty trust file at startup. | Still isolated Linux evidence: no public-network, Raspberry Pi hardware, mobile, or production service proof. The valid-but-untrusted certificate test is in progress without a confirmed outcome. The pending-rerun sentence in checked-in Mesh `RESULT.md` is stale; its correction was requested but is not confirmed complete. | [[Transport Layer]], [[Freeborn Mesh]] |
| Mobile platforms | No iOS or Android implementation or validation is recorded. | OS VPN APIs, lifecycle, background behavior, and app sharing need device-specific implementation and tests. | [[Mobile & Multi-App Networking]] |
| Managed relay and credentials | Local self-hosted relay operation and operator-supplied optional token are recorded; Freeborn service enrollment is absent. | Enrollment, credential issuance, persistence, revocation, and production lifecycle need product design and security review. | [[Transport Layer]], [[Account Plane Spec]] |
| Policy distribution | Local policy replacement and active-session revocation have been exercised. | Cross-device distribution needs an authorization, trust, and recovery model. | [[Threat Model]], [[Transport Layer]] |
| Peer datagrams | Current peer traffic uses ordered reliable QUIC streams; `RESULT.md` records stream replay/reorder unit coverage. | Versioned negotiation, end-to-end replay protection, relay handling, MTU rules, and live loss/reorder tests. | [[Transport Layer]], [[Wire Format Spec]] |
| Upgrade and performance | Direct transport selection and configured relay paths have isolated Linux evidence. | Background QUIC upgrade, migration policy, and comparative performance are not demonstrated. | [[Transport Layer]], [[Mobile & Multi-App Networking]] |
| GUI integration | Core and CLI are in the Rust workspace; the desktop GUI is outside it. | No current GUI-to-core integration proof or platform testing is recorded. | [[Workspace Layout]] |
| Production operations | Tests used temporary certificates and private container networks. | Production certificate lifecycle, external reachability, deployment, and service operations remain unverified. | [[Transport Layer]], [[Threat Model]] |
| Quinn group reporting | Current code uses the Quinn 0.11.12 internal `__rustls-post-quantum-test` accessor; earlier handshake tests recorded the hybrid group. | Recheck the accessor and both-end handshake evidence on every Quinn upgrade. | [[Transport Layer]] |
