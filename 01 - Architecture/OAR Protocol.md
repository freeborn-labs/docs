---
title: OAR — Oblivious Attested Relay Architecture
status: proposed-architecture
stage: stage-3-research
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, oar, tee, attestation, privacy, relay, spec]
---

# OAR — Oblivious Attested Relay Architecture

> **Status:** `v0.1 Proposed Architecture (Stage 3 Research)`. OAR is **not** deployed in Stage 1. Stage 1 relays operate on standard RAM-only VPS instances and are transparently labeled as such on `status.freeborn.me`.

## 1. Problem Statement
Traditional encrypted relays and VPNs rely on policy promises ("no-logs"). Even when payloads are end-to-end encrypted, a single compromised or legally coerced relay operator can:
1. Correlate source and destination IP addresses in RAM.
2. Silently deploy a modified binary that logs connection metadata without clients noticing.
3. Link paid subscription accounts directly to relay sessions.

**OAR (Oblivious Attested Relay)** solves this by combining **oblivious two-hop separation**, **hardware-enforced confidential computing (TEE)**, **fail-closed remote attestation**, and **air-gapped blind credentials** into a sealed forwarding appliance: *a server that can read minimal routing metadata in silicon, but cannot be read out by its operator or host.*

## 2. The Four Sealed-Appliance Constraints
An OAR-compliant relay node MUST enforce all four constraints:
1. **Hardware-Encrypted RAM (TEE):** Runs inside a Confidential VM / enclave (AMD SEV-SNP or Intel TDX). Active routing tables exist only in CPU-encrypted memory, unreadable by the host OS, hypervisor, or colocation provider.
2. **Diskless, RAM-Only Boot:** Boots from a read-only, reproducible image into `tmpfs`. Zero writable persistent storage and zero disk log files. Power loss permanently wipes all state.
3. **Zero Admin Plane:** No SSH daemon, no root shell, no live debugger, and no interactive console. Updates occur strictly by publishing new open-source code, building a reproducible image, logging its measurement hash, and booting a fresh node.
4. **Constricted Output (Data-Diode Telemetry):** Aside from encrypted [[Freeborn Weave]] traffic, the node exposes only a fixed-schema aggregate metrics pipe (uptime, aggregate packet counts) for `status.freeborn.me`—never IPs, peer IDs, or freeform strings.

## 3. Verifiable Blindness (Fail-Closed Attestation Flow)
OAR removes trust in operator promises using RATS (RFC 9334) remote attestation paired with reproducible builds:
1. **Reproducible Build & Transparency Log:** Every official `weave-relay` release is deterministically compiled from public AGPLv3 source, and its expected TEE measurement hash is published to an append-only public Transparency Log.
2. **Live Silicon Quote:** Before sending traffic or credentials, the client requests a cryptographic attestation quote signed by the relay CPU's hardware root of trust, binding the relay's ephemeral session public key to the running binary's exact memory measurement.
3. **Fail-Closed Verification:** The client verifies the CPU signature and confirms the measurement hash exists in the Transparency Log. **If verification fails—or if a coerced operator swaps in a logging build—the client immediately aborts and refuses to connect.**

## 4. Two-Hop Oblivious Separation
To eliminate single-server IP correlation, OAR splits routing across two independent hops (operated by distinct entities / jurisdictions where available):
* **Hop 1 (Ingress):** Sees the client's real IP address and an encrypted envelope for Hop 2; cannot see the destination peer or payload.
* **Hop 2 (Egress / Rendezvous):** Sees Hop 1's IP, the ephemeral routing token, and the destination peer; cannot see the client's real IP or payload.
* **Inner Payload:** Encrypted end-to-end between peers via [[Noise E2EE]]; unreadable to both hops.

## 5. Air-Gapped Monetization (Service-Scoped Blind Tokens)
Paid infrastructure funding is cryptographically decoupled from relay usage (see [[Air-Gapped Billing]]):
1. **Account Plane:** Verifies an active subscription (Plus, Unlimited, or Business) via the user's website License Key and blind-signs a batch of random tokens for the current rotating epoch (e.g., 24h).
2. **Capability-Scoped Keys:** Signing keys are scoped by infrastructure resource (e.g., `weave-relay-epoch`), **not** by subscription tier—preventing plan-based anonymity set splitting.
3. **Relay Verification:** The OAR node verifies the unblinded epoch token signature to authorize bandwidth, with zero mathematical link back to the user's account, email, or billing record.

## 6. Honest Threat-Model Boundaries
OAR does **not** claim to defeat:
* **Hardware vendor backdoors or CPU microarchitectural side-channels** at the silicon manufacturer level.
* **Global passive adversaries** performing end-to-end timing correlation across a small anonymity set.
* **Simultaneous collusion** of both Hop 1 and Hop 2 outside the TEE boundary (mitigated by hardware attestation, not eliminated if silicon itself is compromised).
* **Compromised client endpoints.**

See [[Threat Model]] for the full Stage 1 vs. Stage 3 comparison.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Air-Gapped Billing]]
- [[Threat Model]]
- [[Freemium Boundary]]
