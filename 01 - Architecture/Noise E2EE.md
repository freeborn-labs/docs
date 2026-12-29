---
title: Weave Noise E2EE Layer
status: in-progress
stage: stage-1-poc
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, weave, crypto, noise, e2ee]
---

# Weave Noise E2EE Layer

> **Implementation Crate:** `crates/weave-crypto` (`#![forbid(unsafe_code)]`, see [[Workspace Layout]])

## 1. Cryptographic Primitives (No Custom Crypto)
Weave relies exclusively on vetted, memory-safe Rust crates:
* **Handshake & Session Encryption:** `snow` implementing the Noise Protocol Framework (`25519` DH, `ChaChaPoly` AEAD, `BLAKE2s` hashing).
* **Identity Keys:** `ed25519-dalek` / `x25519-dalek` for long-term device `PeerId` identities.
* **Memory Hygiene:** `zeroize` to scrub ephemeral private keys and session state from RAM immediately on drop.

## 2. Handshake Patterns
* **Paired Mesh Peers (`Noise_IK_25519_ChaChaPoly_BLAKE2s`):** Used when Peer A already holds Peer B's static public key from out-of-band pairing (QR code / PAKE / manual key allowlist). Provides 1-RTT mutual authentication and forward secrecy.
* **Initial Discovery / Unknown Peer (`Noise_XX_25519_ChaChaPoly_BLAKE2s`):** Used when static keys are exchanged dynamically during an authenticated pairing ceremony.

## 3. Security Properties & Invariants
1. **End-to-End Confidentiality:** Every `TUN` IP packet is encrypted by the sending device's `weave-crypto` session before it touches [[Transport Layer]] or any relay. Even a compromised relay (Stage 1 VPS or Stage 3 [[OAR Protocol]] node) only observes opaque ciphertext.
2. **Zero Exit-Node Decryption:** Because Weave never terminates traffic to the clearnet, there is no "exit node" capable of inspecting plaintext payloads.
3. **Replay Protection:** Each Noise transport session enforces a monotonic nonce counter with a sliding replay window; duplicate or out-of-window packets are silently dropped.
4. **Session Rekeying:** Ephemeral symmetric keys rotate automatically based on time or byte volume (e.g., every 2 minutes or $2^{24}$ frames) to limit blast radius and preserve post-compromise security.
5. **Fail-Closed Parsing:** Any decryption failure, invalid MAC tag, or malformed handshake message returns a typed `Result` error and drops the packet without panicking (`.unwrap()` / `.expect()` strictly forbidden).

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Transport Layer]]
- [[Wire Format Spec]]
- [[OAR Protocol]]
- [[Threat Model]]
