---
title: Freeborn Remote
status: planned
stage: stage-2
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, product, remote, weave]
---

# Freeborn Remote

**Freeborn Remote** is a private, open-source remote desktop and screen-sharing tool (in the vein of RustDesk) built natively on top of [[Freeborn Weave]].

* **Shared Networking Spine:** Inherits NAT hole-punching, [[Noise E2EE]], QUIC/TCP:443 fallback ([[Transport Layer]]), and [[OAR Protocol]] relays directly from `weave-*` crates—no duplicate networking stack required.
* **Zero-Account Sessions:** Supports quick out-of-band pairing codes for ad-hoc IT support alongside permanent paired devices in [[Freeborn Mesh]].
* **Pricing:** Direct P2P remote sessions and self-hosted relays are free forever; Remote Plus / Unlimited / Business unlock high-bandwidth managed relays. See [[Freemium Boundary]].

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Freeborn Mesh]]
- [[Freemium Boundary]]
