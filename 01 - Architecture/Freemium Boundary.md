---
title: Freemium Boundary & Pricing Policy
status: active-policy
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, business, freemium, licensing, open-source]
---

# Freemium Boundary & Pricing Policy

> **Core Rule:** *Freeborn never paywalls local code. No feature is blocked unless it actually costs Freeborn hardware, bandwidth, or managed operations to run.*

## 1. Enforcement Architecture
* **Zero Client-Side DRM:** The open-source AGPLv3 clients never gate local features, never limit device counts, and never phone home in Direct P2P or self-hosted modes.
* **Server-Side Gate Only:** Paid subscriptions authenticate strictly to Freeborn's managed infrastructure (high-speed relays, cloud storage, managed sync). Forking the client never breaks the business model because Freeborn's servers drop unauthenticated requests.

## 2. Product Tiers

| Tier | Target Audience | What It Covers |
| :--- | :--- | :--- |
| **Free (OSS / Self-Hosted)** | Everyone | Full clients for [[Freeborn Mesh]], [[Freeborn Remote]], [[Freeborn Drive]], and [[Freeborn Tracker]]; unlimited Direct P2P; Community Onion P2P; self-hosted servers. |
| **Single-Product Plus** | Single-app users | Managed infrastructure for one product (e.g., Mesh Plus relays, Drive Plus storage quota, Tracker Plus sync). |
| **Freeborn Unlimited** | Individuals | All managed Plus infrastructure bundled under one account/key (including [[Freeborn Mail]] when launched). |
| **Freeborn Business** | Teams & organizations | Per-seat billing, admin console, custom domains, pooled Drive storage, and managed Mesh + Remote + Tracker + Mail. |

## 3. Infrastructure Quota Trigger
Subscriptions directly fund the transition from Stage 1 bootstrapped VPS relays to Stage 3 self-owned bare-metal colocation running [[OAR Protocol]].

## Related Notes
- [[00 - Index & Status]]
- [[Air-Gapped Billing]]
- [[OAR Protocol]]
- [[Freeborn Mesh]]
- [[Freeborn Remote]]
- [[Freeborn Drive]]
- [[Freeborn Tracker]]
