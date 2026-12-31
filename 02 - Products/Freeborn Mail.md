---
title: Freeborn Mail
status: planned
stage: stage-3-plus
version: 0.2-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-29
tags: [freeborn, product, mail, openpgp, weave, anti-blocking]
---

# Freeborn Mail

> **Scope.** Planned product. The following tiers and delivery targets have not been implemented or tested. External mail depends on recipient capabilities and can expose routing metadata.

**Freeborn Mail** is a future milestone in the Freeborn Unlimited and Business suites, scheduled after [[Freeborn Weave]], [[Freeborn Mesh]], [[Freeborn Remote]], and [[Freeborn Tracker]] establish core infrastructure.

## 1. 4-Tier Security Model
1. **Freeborn ↔ Freeborn:** Native [[Freeborn Weave]] E2EE over `.weave` (zero SMTP metadata).
2. **Freeborn ↔ Proton / Thunderbird / OpenPGP:** Automatic **client-side** OpenPGP (via Rust's `sequoia-pgp`), auto-discovering keys over WKD and DANE `OPENPGPKEY` with protected subjects (RFC 9788)—no server-side decryption bridge required.
3. **Freeborn ↔ Gmail / Outlook (Sensitive Mode):** Client-side encrypted payload delivered via a passphrase-unlocked web viewer.
4. **Freeborn ↔ Gmail / Outlook (Normal Mode):** Enforced TLS 1.3 (MTA-STS + DANE) in transit and immediate zero-access encryption at rest on Freeborn's servers, paired with honest composer security badges.

## 2. Anti-Blocking & Deliverability Strategy
Privacy email providers are frequently blocked on third-party signup forms as "temp/disposable email" or due to brand blacklists. Freeborn Mail counters this at three layers:
* **Custom Domains (BYOD):** Full support for sending and receiving on user-owned domains (`you@yourdomain.com`).
* **Neutral Alias Domains:** Unbranded, boring alias domains (without "freeborn" or "privacy" in the name) for everyday signups without exposing the user's primary address.
* **Gated Outbound Anti-Spam:** Never allow unverified free accounts to blast outbound SMTP; preserving clean IP/domain reputation prevents legitimate Freeborn Mail domains from landing on disposable-email blocklists.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Freemium Boundary]]
- [[Threat Model]]
