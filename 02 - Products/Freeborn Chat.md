---
title: Freeborn Chat (Post-Stage 3 Product Spec)
status: concept-roadmap
stage: stage-3-plus
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-30
tags: [freeborn, chat, messaging, oar, bridges, voip, webrtc]
---

# Freeborn Chat

> **Concept only.** This post-Stage 3 roadmap is unimplemented and unvalidated. Hardware-backed mailbox privacy, mobile background behavior, bridge compatibility, and legal obligations need separate technical and legal review. No hardware attestation or privacy guarantee is implied by this proposal.

> **Sequencing target:** Deferred until after [[OAR Protocol]] and [[Weave Warden]] are implemented and independently evaluated. Mobile operating systems can suspend background work, so reliable delivery needs an explicit design and testing plan.

## 1. Core Architecture (Native `.weave`)

- **No phone numbers by default:** Identity is proposed to use cryptographic peer identifiers (`PeerId` / `<pubkey>.weave`).
- **Offline delivery:** A future design could queue fixed-size ciphertext in separately reviewed, hardware-attested mailboxes. [[Weave Warden]] would provide external observations only to the extent its protocol and evidence support them; it cannot by itself prove that relays do not log social graphs or timestamps.
- **Multi-device sync:** Paired devices could sync state over private [[Weavenet]] without a hosted cloud history backup. Device loss and recovery need a documented design.
- **Voice and video:** Explore E2EE audio/video over `weave-transport` and browser-compatible WebRTC or WebTransport. Browser and native paths need independent review.

## 2. Optional User-Operated Bridges

The concept is for users to connect their own hardware or accounts through a local plugin API over private [[Weavenet]]. A bridge still exposes metadata to the external service or carrier, and its security depends on the user's device and provider. No bridge implementation or legal classification has been established.

| Proposed bridge | Concept | Limitation to show in the UI |
| --- | --- | --- |
| iMessage-compatible bridge | User-operated Mac or spare device connected over Weavenet | Apple account and service metadata remain subject to Apple; compatibility and policy are unverified. |
| RCS / SMS bridge | User-operated Android device connected over Weavenet | Carrier and platform metadata apply; rooted-device requirements need security review. |
| BYO SIP dialer | User supplies a SIP provider for web or mobile calling | Calls to the public telephone network are not end-to-end encrypted across that network. Provider terms and emergency-call behavior require review. |
| Home SIM bridge | User-operated phone or modem bridges a prepaid SIM over Weavenet | Carrier metadata and physical-device security remain; bank verification support is not guaranteed. |

If a turnkey telephone number service is considered, evaluate carrier, emergency calling, tax, and regulatory requirements with qualified counsel before offering it. Clearly distinguish telephone-network calls from Weave E2EE.

## Related Notes

- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Weavenet]]
- [[OAR Protocol]]
- [[Weave Warden]]
- [[Mobile & Multi-App Networking]]
