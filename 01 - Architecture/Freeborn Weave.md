---
title: Freeborn Weave Protocol Specification
status: proposed-architecture
stage: stage-1-poc
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, weave, protocol, mesh, overlay, spec]
---

# Freeborn Weave Protocol Specification

> **Status:** `v0.1 Draft — Stage 1 Meshnet in Private POC`. Stages 2 (`.weave` hidden services) and 3 ([[OAR Protocol]] hardware TEE sealing) are **proposed architecture** and are **not** yet implemented or audited.

## 1. Overview
**Freeborn Weave** is a zero-account, Layer 3/4 private overlay network protocol written in Rust. It unifies two models over a single virtual network interface (`TUN`):
1. **Private Device Mesh:** High-speed, direct peer-to-peer connectivity between trusted devices and teams (default), with an optional blind relay toggle.
2. **Private Overlay Network (`.weave`):** Cryptographic, CA-free hidden services reachable via blind Introduction Points without exposing origin IPs or requiring port forwarding.

Weave serves as the shared networking backbone for [[Freeborn Mesh]], [[Freeborn Remote]], [[Freeborn Drive]], and [[Freeborn Tracker]].

## 2. Core Design Guarantees & Non-Goals
* **Zero Clearnet Exit Nodes:** Weave carries only end-to-end encrypted traffic between paired devices and Weave services. It never terminates unencrypted traffic onto the public internet, eliminating exit-node eavesdropping and abuse liability.
* **Client-to-Client E2EE:** Every payload is encrypted end-to-end via [[Noise E2EE]] before touching any transport or relay.
* **Zero Client-Side Paywalls:** Local networking, Direct P2P, and self-hosted relays require no account and never phone home. See [[Freemium Boundary]].
* **Non-Goal (Day 1):** Weave is not a replacement for Tor for high-risk whistleblowing against nation-state traffic analysis until its anonymity set and independent operator base mature. Public Freeborn apps support clearweb + `.onion` mirrors alongside `.weave`. See [[Threat Model]].

## 3. Addressing & Identity
* Every node generates a local Ed25519 / X25519 keypair (`PeerId`). No central account directory is required.
* **Private Mesh:** Devices pair out-of-band (QR code / PAKE / manual public key exchange) and maintain a local allowlist.
* **`.weave` Services (Stage 2):** A service's public key deterministically maps to `<pubkey>.weave`, removing reliance on DNS and Certificate Authorities.

## 4. Transport & Routing Layer
Weave decouples [[Noise E2EE]] from the underlying transport so encrypted frames survive restrictive firewalls without TCP-over-TCP meltdown. See [[Transport Layer]] and [[Wire Format Spec]].

| Mode | Path | Transport | IP Visibility |
| :--- | :--- | :--- | :--- |
| **Direct P2P (Default)** | `Peer A ↔ Peer B` | QUIC/UDP (NAT hole-punched) | Peers see each other's IPs; Freeborn sees nothing. |
| **Relay Mode (Toggle / NAT Fallback)** | `Peer A → Relay(s) → Peer B` | QUIC/UDP primary; TLS 1.3 over TCP:443 fallback | Peers do not see each other's IPs. Hardened by [[OAR Protocol]] in Stage 3. |
| **Source / Anonymous Mode (Stage 2+)** | `Peer A → Multi-Hop → Intro Point → .weave` | Obfuscated QUIC / TCP:443 (Direct P2P hard-disabled) | Neither side learns the other's IP. |

## 5. Staged Implementation Roadmap
1. **Stage 1 (Current — Meshnet POC):** Rust `weave-*` workspace ([[Workspace Layout]]), `TUN` + QUIC + TCP:443 Happy Eyeballs fallback, Noise E2EE, Direct P2P default, and RAM-only VPS relays.
2. **Stage 2 (Private Net):** Cryptographic `.weave` addressing, blind Introduction Points, hard-locked Anonymous Mode, and optional Community Onion P2P.
3. **Stage 3 (Hardware Sealing):** Migration to self-hosted bare metal running [[OAR Protocol]] (AMD SEV-SNP / Intel TDX enclaves, fail-closed attestation, and [[Air-Gapped Billing]]).

## Related Notes
- [[00 - Index & Status]]
- [[OAR Protocol]]
- [[Transport Layer]]
- [[Noise E2EE]]
- [[Threat Model]]
- [[Workspace Layout]]
