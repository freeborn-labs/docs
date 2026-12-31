---
title: Mobile Networking, Root Mode & Multi-App Sharing
status: proposal
stage: stage-1-to-3
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-30
tags: [freeborn, weave, mobile, ios, android, nat, root]
---

# Mobile Networking, Root Mode & Multi-App Sharing

> **Proposal only.** The local proof is Linux-only and does not demonstrate iOS or Android support, an OS VPN extension, a mobile memory budget, background reliability, or app-to-app sharing. All platform APIs and limits below require platform-specific prototypes and current review.

> **Applies to (proposed):** `weave-transport`, `weave-tun`, and `weave-proto`; extends [[Transport Layer]].

## 1. OS VPN API and Userspace Split

- **Freeborn Mesh:** Explore the iOS `NEPacketTunnelProvider` and Android `VpnService` APIs for system-wide `.weave` routing. The local Linux TUN proof does not establish either mobile integration. Routing policy and coexistence with other VPN apps vary by operating system.
- **Other apps:** Drive, Remote, Tracker, and Chat could embed `weave-transport` in their own processes without claiming the system VPN slot. This is a design target, not demonstrated behavior.

### Rust core work to evaluate

1. Measure memory and lifecycle behavior in actual iOS packet-tunnel extensions before setting budgets or runtime constraints.
2. Consider an Android socket-protection callback so a `VpnService` can protect outer transport sockets from routing loops.
3. Test QUIC path changes and keepalive behavior across Wi-Fi/cellular transitions and background suspension. Do not promise seamless handoff until measured on supported devices.

## 2. P2P and NAT Traversal Experiments

The existing local evidence demonstrates Linux peers and relay/TUN traffic on isolated container networks. It does not demonstrate mobile networks, cellular NAT traversal, public-internet reachability, or the strategies below.

More specifically, the isolated multi-peer live TUN run used explicit IPv4 peer routes on Linux. The core also has automatic IPv4/IPv6 address mapping and validation tests, but those do not establish an iOS or Android implementation. See [[Transport Layer]] for the transport and packet-delivery limits.

For the wider proof and closure dependencies, see [[Status Matrix#Evidence and Open-Item Map]].

- **Relay mode:** A configured operator relay can forward authenticated encrypted peer traffic in the local proof. Automatic relay-to-direct upgrade is not implemented; current code does not silently fall back from an explicitly selected relay path.
- **Address discovery:** Explore parallel IPv4/IPv6 candidates with explicit user and operator policy.
- **Home-node mapping:** Evaluate PCP, NAT-PMP, or UPnP only with clear opt-in and threat review.
- **Experimental research:** Symmetric-NAT probing, low-TTL probes, local proximity transports, and multipath QUIC are unvalidated ideas. Do not ship them without abuse, battery, privacy, and interoperability tests.

## 3. Multi-App P2P Multiplexing

- **Desktop:** A shared local daemon is a possible architecture. The desktop app and CLI remain separate products over a shared core; repository placement is unresolved.
- **Mobile:** App Groups, Keychain, or an Android bound service could support shared identity or transport state, subject to platform entitlements and lifecycle constraints.
- **Standalone mode:** An app could run the transport in-process when no shared service exists.
- **Service identifiers:** A service tag in a future protocol could separate app traffic. No such shared mobile protocol is established by current proof.

## 4. Opt-In Root Mode

A separately distributed, user-installed privileged build could expose direct TUN and routing controls on supported Android or jailbroken iOS systems. This is a proposal only. Root builds, app-store policy, signing, update safety, and kernel compatibility require separate review. Do not imply that this mode bypasses specific OS limits until verified on named devices and versions.

## 5. Future Data-Only eSIM Research

A wholesale data-only eSIM and private APN could be explored if regional gateways are built. It would not hide tower location or device and subscriber identifiers from radio access networks and roaming partners. No provider, gateway, or eSIM capability is selected or demonstrated.

## Related Notes

- [[00 - Index & Status]]
- [[Transport Layer]]
- [[Freeborn Weave]]
- [[Packaging & Release Matrix]]
- [[Freeborn Chat]]
