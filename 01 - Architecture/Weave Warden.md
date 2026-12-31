---
title: Weave Warden — External Cryptographic Witness & Status Engine
status: proposed-architecture
stage: stage-1-to-3
version: 0.2-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-29
tags: [freeborn, weave, warden, attestation, transparency, status, spec]
---

# Weave Warden

> **Scope.** Proposed design. All “On” labels are targets. The local relay has no deployed witness, published Noise identity, hardware quote or quorum. A server response is self-reported. Only an independent external observer can report what it observed. A hardware measurement alone cannot establish access parity or exclude every bypass.

> **Three-Pillar Guarantee:** **Policies establish** the rules. **[[OAR Protocol|OAR]] enforces** them in hardware. **Weave Warden proves** them from the outside.

**Weave Warden** (`weave-warden`) is an open-source, strictly external integrity auditor, cryptographic witness, and the unified backend engine powering `status.freeborn.me` (and optional private [[Weavenet]] monitoring).

> **Core Invariant:** A server is never allowed to audit itself. Warden always runs **outside** the infrastructure it monitors—operated both by Freeborn Labs (on out-of-band infrastructure) and by independent third parties (community members, universities, privacy organizations).

## 1. One-Way Glass Architecture & Zero-Privilege Parity
Warden splits into two sides linked by an open, unauthenticated **Warden Wire Protocol**:
* **Server Side (Read-Only Warden Responder):** A tiny built-in endpoint on `weave-relay`, AI nodes, and gateways that answers standardized public queries (Noise key, fresh-nonce hardware attestation quote, build hash, coarse aggregate health counters).
* **External Side (`weave-warden` or any compatible verifier):** Anyone can run `weave-warden --network mainnet`—or write their own independent verifier speaking the same open protocol—with **zero API keys, zero IP allowlists, and zero insider credentials**.
* **Abuse Protection Without Gatekeeping:** Attestation endpoints use short-TTL in-memory per-subnet rate limits and optional stateless Proof-of-Work under flood—never privileged API keys.
* **Proving Freeborn Sees Nothing More:** In Stage 3, reproducible enclave images contain **no `sshd`, no shell, no `/admin` routes, and no privileged bypasses**. Whole-image CPU measurement (AMD SEV-SNP / Intel TDX) mathematically proves the running server exposes the exact same data to Freeborn Labs as it does to any external Warden.

## 2. Lightweight Warden (Stage 1) vs. Full Warden (Stage 3)
Because Freeborn deploys **clearweb-first** (`freeborn.me`, `account.freeborn.me`, `status.freeborn.me`) before native `.weave` services, Warden is modular and speaks standard HTTPS/QUIC on day one.

| Planned Check (not implemented) | Stage 1 — Lightweight Warden (Clearweb + VPS Relays) | Stage 3 — Full Warden (OAR TEE + Weavenet) |
| :--- | :--- | :--- |
| **User / Peer Inspection** | **Target:** publish only reviewed, coarse data; validate claims against source and operation. | **Target:** evaluate hardware evidence; it cannot prove that no alternate access path exists. |
| **Network Load** | **Target:** coarse aggregates with a documented minimum aggregation policy. | **Target:** coarse aggregates with independent review. |
| **Uptime & Region Latency** | **Target:** externally observed measurements with stated methodology. | **Target:** externally observed measurements with stated methodology. |
| **Key & TLS Cert Pinning** | **Target:** publish observed keys and certificate changes. | **Target:** evaluate cross-witness gossip; no WNS gossip is implemented. |
| **Build & Binary Integrity** | **Target:** publish self-reported build identifiers, clearly labeled. | **Target:** evaluate fresh-nonce hardware quotes and reproducible-build comparison; no hardware quote or verification is implemented. |
| **Private Weavenet Watcher** | **Deferred.** | **Proposal:** opt-in structural alerts; no watcher is implemented. |

### Stage 1 Transparency Box (Displayed on `status.freeborn.me`)
1. **Why sites are clearweb first:** Zero-friction access for everyday users; native `.weave` and `.onion` mirrors arrive in Stage 2 via "one backend, three front doors."
2. **Why Warden is lightweight in Stage 1:** Hardware attestation is never faked before OAR enclaves exist, and relays deliberately avoid real-time per-second user tickers to prevent small-crowd traffic correlation.
3. **What unlocks Full Warden:** Hitting the Stage 3 hardware quota moves relays and AI nodes onto OAR TEEs, enabling fail-closed hardware quotes and independent M-of-N witness quorums.

## 3. Unified `status.freeborn.me` Architecture
`status.freeborn.me` is a thin static frontend (SvelteKit + `@freeborn-labs/field`) rendering signed JSON feeds from Freeborn's out-of-band Warden alongside independent third-party Wardens:
* **Witness Consensus Bar:** Live M-of-N agreement across independent external Wardens (e.g., `12/12 Independent Wardens Verified · Log Root #8492`).
* **Public Change Ledger:** Every legitimate infrastructure event (image rebuild, key rotation, node addition, WNS root update) is timestamped and linked to its reproducible build hash.
* **Automated Canary Banner:** Failed attestation quotes, unsigned key swaps, or lost witness quorum automatically trigger a public cryptographic warning—immune to gag orders.
* **Separate Human Notices:** Planned maintenance and incident explanations live in a separate signed git feed displayed *next to* Warden verdicts—never able to override or silence an automated alert.

## 4. Warden vs. Unlisted Bridge Relays
Public relays are listed and continuously audited by Warden. Optional **Bridge Relays** (see [[Threat Model]]) remain unlisted to resist censor IP scraping, forwarding encrypted packets into Warden-audited core relays so core attestation remains intact.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Weavenet]]
- [[OAR Protocol]]
- [[Weave Domains & Gateway]]
- [[Threat Model]]
