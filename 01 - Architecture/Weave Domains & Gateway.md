---
title: Weave Domains (WNS) & Opt-In Clearweb Gateway
status: proposed-architecture
stage: stage-2-to-3
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-29
tags: [freeborn, weave, domains, gateway, wns, academic, spec]
---

# Weave Domains (WNS) & Opt-In Clearweb Gateway

> **Status:** `v0.1 Proposed Architecture (Stage 2–3)`. Raw `<pubkey>.weave` addressing is free and permissionless forever; human-readable domains and the managed Clearweb Gateway are optional layers built on top of [[Freeborn Weave]].

## 1. Three-Tier `.weave` Addressing Model

| Tier | Format | Cost | Authority & Control |
| :--- | :--- | :--- | :--- |
| **1. Raw Cryptographic** | `<pubkey>.weave` | **Free forever** | Pure math; permissionless and unrevokable. |
| **2. Local Petnames** | `nas.local.weave` (custom aliases) | **Free forever** | Stored strictly in the user's local client or [[Weavenet]] allowlist. |
| **3. Global Registry Domains** | `freeborn.weave`, `org.weave`, `*.org.weave` | **Annual fee** *(or Free via Non-Profit / Academic grant)* | Registered in Freeborn's signed Transparency Log; subdomains are free and cryptographically self-managed by the owner's root key. |

## 2. Privacy & Anti-Hijack Invariants (WNS)
To prevent the registry from spying on browsing history or silently redirecting traffic under legal compulsion, the Weave Naming System enforces three hard rules:
1. **Zero-Leakage Local Lookups:** Clients never send live domain queries to Freeborn. Instead, clients download a compact, signed Merkle snapshot (plus periodic deltas) and resolve `.weave` names **100% locally in RAM**.
2. **Client-Side Pinning & Owner-Signed Rotation:** Once a client resolves `example.weave → pubkey_A`, it pins that key locally. Any registry update pointing `example.weave → pubkey_B` **without a valid cryptographic transfer signature from `pubkey_A`** causes the client to **fail closed** with a security warning.
3. **Public Append-Only Transparency Log:** Every registration, renewal, key rotation, and expiration is logged publicly so silent tampering is immediately detectable.
4. **Anonymous Registration (Stage 3):** High-sensitivity organizations can register human-readable `.weave` names using blind-signed domain voucher tokens (see [[Air-Gapped Billing]]), storing only `name → pubkey + expiration_epoch`.
5. **Anti-Squatting & Impersonation Shield:** Standard annual renewals deter bulk squatting; major trademarks and high-risk impersonation targets follow a documented reservation/dispute policy.

## 3. Opt-In Clearweb Reverse Proxy ("Weave Gateway")
**Weave Gateway** is an opt-in ingress reverse proxy (conceptually similar to Cloudflare Tunnel / Tailscale Funnel) that lets a `.weave` service owner expose their site to standard clearweb browsers without port forwarding or exposing their origin IP.

### How It Works
1. The service owner explicitly enables Clearweb Publishing, signs an `allow_clearweb_gateway` capability flag, and points a Freeborn subdomain (`site.weave.freeborn.me`) or custom clearweb domain (`example.com` via CNAME) to the gateway.
2. The gateway terminates public HTTPS from standard browsers and tunnels traffic over [[Freeborn Weave]] to the origin server behind NAT.
3. The gateway injects a `Weave-Location: http://<name>.weave` response header so visitors running [[Freeborn Mesh]] can upgrade to the native `.weave` connection.

### Hard Boundaries & Honest Trade-Offs
* **Strict Opt-In Only:** Unlike wildcard proxies (e.g., Tor2Web), Weave Gateway refuses to proxy any `.weave` address that has not cryptographically signed gateway consent.
* **No End-to-End Browser Encryption on the Clearweb Leg:** Because standard browsers require public HTTPS, the gateway terminates TLS before re-encrypting over Weave (hardened by TEE enclaves in Stage 3). Native `.weave` remains the gold standard for full [[Noise E2EE]].
* **Hard Infrastructure Isolation:** Clearweb Gateways run on completely separate servers, IP ranges, and Terms of Service from core [[OAR Protocol]] relays. Valid clearweb abuse/DMCA takedowns unpublish the clearweb proxy without impacting the underlying `.weave` network.
* **Freemium Fit:** The gateway binary is open source (AGPLv3) for anyone to self-host on their own VPS; Freeborn's managed gateway tier is a paid feature covering public bandwidth, TLS ops, and abuse handling (see [[Freemium Boundary]]).

## 4. Academic, Non-Profit & Research Programs
* **Non-Profit & Public-Interest Grants:** Registered non-profits, independent newsrooms, and open-source projects can apply via a verification form for free `.weave` domains.
* **Academic Benefits:** Verified `.edu` students, educators, and university labs receive free Plus/Unlimited access, a free `.weave` domain, and reproducible Raspberry Pi / container lab exercises for studying Noise handshakes, QUIC fallback, and blind-token cryptography.
* **University & Partner Ecosystem:** Independent universities and aligned infrastructure partners (e.g., research collaborations on OHTTP, RATS attestation, or Privacy Pass) are prime candidates to operate non-colluding **Stage 3 [[OAR Protocol]] Hop 2 relays**. Any commercial product bundles must use **air-gapped single-use voucher codes**—never shared user emails or billing databases.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Weavenet]]
- [[OAR Protocol]]
- [[Freemium Boundary]]
- [[Air-Gapped Billing]]
- [[Threat Model]]
