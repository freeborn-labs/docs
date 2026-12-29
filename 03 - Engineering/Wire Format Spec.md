---
title: Weave Wire Format Specification
status: in-progress
stage: stage-1-poc
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, weave, wire-format, protocol, engineering]
---

# Weave Wire Format Specification

> **Implementation Crate:** `crates/weave-proto` (`#![forbid(unsafe_code)]`, zero OS/network I/O)

## 1. Framing Overview
All Weave messages use a compact binary envelope designed for zero-copy forwarding on relays and deterministic parsing on constrained devices (such as Raspberry Pi 5).

* **Over `QuicTransport` (UDP Datagrams):** Each QUIC datagram carries exactly one Weave frame.
* **Over `TlsTcpTransport` (TCP:443 Stream):** Each frame is prefixed with a **2-byte big-endian `u16` length header** (`len`), immediately followed by `len` bytes of frame payload.

## 2. Common Frame Header (12 Bytes)

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Version    |   Msg Type    |     Flags     |   Reserved    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                 Ephemeral Routing ID (8 bytes)                +
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Payload (Variable Length)                  |
...

| Field | Size | Description |
| :--- | :--- | :--- |
| Version | 1 byte (`u8`) | Protocol version. Draft version is `0x01`; unknown versions are dropped. |
| Msg Type | 1 byte (`u8`) | Identifies the frame type. |
| Flags | 1 byte (`u8`) | `0x01` padded, `0x02` relay-bound; unused bits must be zero. |
| Reserved | 1 byte (`u8`) | Must be `0x00` in v0.1. |
| Ephemeral Routing ID | 8 bytes (`[u8; 8]`) | Per-session random relay identifier. |
| Payload | Variable | Noise ciphertext or postcard-encoded control struct. |

## 3. Message Types (Msg Type)

| Code | Name | Serialization | Description |
| :--- | :--- | :--- | :--- |
| `0x01` | HandshakeInit | Raw Noise bytes | Noise initiator message. |
| `0x02` | HandshakeResp | Raw Noise bytes | Noise responder message. |
| `0x03` | Data | Raw Noise AEAD | Encrypted TUN IP packet. |
| `0x04` | Keepalive | Empty / AEAD | Maintains NAT mappings. |
| `0x10` | RelayAuth | postcard | Optional managed relay credential. |
| `0x11` | RelayBind | postcard | Registers an ephemeral relay slot. |
| `0x12` | RelayForward | Raw bytes | Ciphertext frame forwarded between bound slots. |

## 4. Strict Parsing & Safety Invariants

- **Maximum frame size:** Data frames are capped at 2,048 bytes; control and handshake frames at 4,096 bytes. A TCP length prefix above the cap closes the connection.
- **Zero panics:** `weave-proto` must not call `.unwrap()` or `.expect()` or perform unchecked indexing on untrusted input.
- **No persistent identifiers on the wire:** Relays route with ephemeral IDs, never account emails, usernames, or long-term device names.

## Related Notes

- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Transport Layer]]
- [[Noise E2EE]]
- [[Workspace Layout]]
- [[Air-Gapped Billing]]
---
