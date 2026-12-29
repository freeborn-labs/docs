---
title: Freeborn Mesh
status: in-progress
stage: stage-1-poc
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, product, mesh, weave]
---

# Freeborn Mesh

**Freeborn Mesh** is Freeborn Labs' flagship networking app built directly on [[Freeborn Weave]]. It connects personal devices, home servers, and team infrastructure over an end-to-end encrypted virtual network (`TUN`).

* **Default Mode:** Direct P2P over QUIC/UDP (full ISP speed, zero server involvement).
* **Privacy / Firewall Mode:** Toggleable Relay Mode using [[Transport Layer]] (QUIC + automatic TCP:443 fallback), upgrading to hardware-sealed [[OAR Protocol]] relays in Stage 3.
* **Pairing:** Zero-account QR/PAKE or manual public key pairing; optional License Key for managed Plus relays.
* **Architecture:** Headless `mesh-daemon` (`freeborn-meshd`) controlled by `mesh-cli` and a future desktop GUI over a local Unix socket. See [[Workspace Layout]].
* **Pricing:** Local P2P, unlimited devices, and self-hosted relays are free forever. See [[Freemium Boundary]].

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Workspace Layout]]
- [[Freemium Boundary]]
