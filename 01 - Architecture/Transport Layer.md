---
title: Weave Transport Layer
status: in-progress
stage: stage-1-poc
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, weave, transport, quic, tls, networking]
---

# Weave Transport Layer

> **Implementation Crate:** `crates/weave-transport` (see [[Workspace Layout]])

## 1. Core Principle: Decoupled Transport
[[Freeborn Weave]] decouples end-to-end encryption ([[Noise E2EE]]) from the underlying network transport via a single Rust `Transport` trait. This allows encrypted Weave frames to seamlessly switch between UDP and TCP without changing the encryption layer or triggering **TCP-over-TCP meltdown**.

> **Hard Rule:** Weave **never** tunnels QUIC inside TCP. When UDP is blocked or throttled, `weave-transport` drops QUIC entirely and sends raw length-prefixed Noise frames over standard TLS 1.3 on TCP port 443.

## 2. Transport Implementations

| Transport | Rust Crate | Port / Protocol | Role |
| :--- | :--- | :--- | :--- |
| **`QuicTransport`** | `quinn` | UDP (ephemeral / 443) | **Primary.** Native multiplexing, zero cross-stream head-of-line blocking, fast Wi-Fi/5G roaming. |
| **`TlsTcpTransport`** | `tokio-rustls` + `rustls` | TCP:443 (TLS 1.3) | **Fallback.** Blends with standard HTTPS traffic to bypass corporate, hotel, and restrictive ISP firewalls. |

## 3. Connection Probing ("Happy Eyeballs")
1. **Prefer QUIC:** On connection startup, the client attempts `QuicTransport` first (Direct P2P via NAT hole-punching by default, or to a configured relay if Relay Mode is enabled).
2. **Automatic Fallback:** If UDP handshake fails or times out within the probe window (e.g., 1.5–2 seconds), the client falls back cleanly to `TlsTcpTransport` over TCP:443.
3. **Background Upgrade:** While operating on TCP:443, the client periodically probes UDP in the background. If UDP becomes reachable, it migrates the session back to `QuicTransport` without dropping the virtual `TUN` interface.

## 4. Routing Modes & MTU Tuning
* **Direct P2P (Default):** `Peer A ↔ Peer B` over UDP. Zero Freeborn server involvement after initial signaling.
* **Relay Mode (Toggle / NAT Fallback):** `Peer A → Relay → Peer B`. Required when symmetric NATs block hole-punching or when the user wants to hide their IP from the remote peer.
* **Source / Anonymous Mode (Stage 2+):** Hard-disables Direct P2P at the code level—zero fallback to direct connections—to prevent accidental IP leaks for high-risk users.
* **MTU Adjustment:** `weave-tun` lowers the virtual interface MTU to **1280–1350 bytes** when active on `TlsTcpTransport` to accommodate TLS + Noise framing overhead without IP fragmentation.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Noise E2EE]]
- [[Wire Format Spec]]
- [[Workspace Layout]]
