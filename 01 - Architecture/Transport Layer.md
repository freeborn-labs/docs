---
title: Weave Transport Layer
status: local-poc
stage: stage-1-poc
version: 0.2-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-31
tags: [freeborn, weave, transport, quic, tls, networking]
---

# Weave Transport Layer

> **Evidence boundary.** This page describes the local Rust proof of concept. QUIC relay, Linux TUN and direct TLS/TCP behavior were exercised in isolated OrbStack containers. No public-network deployment, mobile support, HTTPS camouflage, NAT hole-punching, or background transport migration has been demonstrated. The latest recorded full workspace gate is documented in [[Status Matrix]].

> **Implementation crates:** `crates/weave-transport` and `crates/weave-tun` (see [[Workspace Layout]]).

## 1. Current Transport Behavior

The daemon establishes a peer-authenticated Noise session over either QUIC or TLS/TCP. The underlying transport is selected before session establishment; an active Noise session is not migrated between transports.

- **QUIC:** `quinn` over UDP. Direct mode uses a configured peer endpoint. Relay mode connects to an operator-configured QUIC relay.
- **TLS/TCP:** TLS 1.3 via `tokio-rustls` and `rustls`, with length-prefixed Weave frames. In direct mode, `happy_eyeballs` tries QUIC and, after a connection error or its probe timeout, attempts TCP on port 443. The daemon uses a 350 ms QUIC probe window. This fallback was exercised in a private Linux container run after the peer's QUIC listener was disabled; it was not a DPI or blocked-network test.
- **Cryptographic policy:** TLS is restricted to `X25519MLKEM768`; a classical-only fallback is not allowed. Noise E2EE is established at the peer session layer.
- **Relay mode:** Uses the authenticated QUIC relay session. It is opt-in and refuses direct endpoint fields and direct fallback when the relay session is unavailable.

TLS on port 443 does not by itself make the connection look like ordinary HTTPS. The proof did not test HTTP framing or DPI resistance.

## 2. Relay Data and TUN Packet Delivery

The relay forwards opaque peer ciphertext using ephemeral in-memory routing slots. The local proof carried encrypted text and TCP echo traffic between peers through the relay. Peer application data, including TUN packets, currently uses reliable QUIC streams so the ordered Noise transport state remains in sequence. TUN packet datagrams, background QUIC upgrade, and transport migration are not implemented.

The local Linux TUN proof used isolated OrbStack containers with no default route. It demonstrated a multi-peer IPv4 route map, packet source/destination checks, and bidirectional delivery through the relay. The Rust code also provides IPv4 automatic addressing and IPv6 automatic address mapping; the result record includes unit coverage for those mapping and validation paths. This does not establish mobile TUN support or physical Raspberry Pi operation.

`weave-tun` sets an MTU of 1,280 bytes for TLS/TCP and 1,400 bytes for QUIC. These values are implementation choices, not proof of optimal MTU across mobile or public networks.

## 3. Open Work

- Test transport selection across real networks, including UDP denial and TCP reachability, while preserving the current certificate and hybrid-group requirements.
- Decide whether any relay-to-direct or transport migration is wanted; specify privacy effects and failure behavior before implementation.
- Design and review a versioned datagram path with end-to-end replay handling before moving TUN data off reliable streams.
- Validate device enrollment, relay lifecycle and public-network operation. Managed relay enrollment and production controls are not implemented.

## Related Notes

- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Noise E2EE]]
- [[Wire Format Spec]]
- [[Workspace Layout]]
- [[Status Matrix]]
- [[Mobile & Multi-App Networking]]
