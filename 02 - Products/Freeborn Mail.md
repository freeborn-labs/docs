---
title: Freeborn Mail
status: planned
stage: stage-3-plus
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, product, mail, openpgp, weave]
---

# Freeborn Mail

**Freeborn Mail** is a future milestone in the Freeborn Unlimited and Business suites, scheduled after [[Freeborn Weave]], [[Freeborn Mesh]], [[Freeborn Remote]], and [[Freeborn Tracker]] establish core infrastructure.

## 4-Tier Security Model
1. **Freeborn ↔ Freeborn:** Native [[Freeborn Weave]] E2EE over `.weave` (zero SMTP metadata).
2. **Freeborn ↔ Proton / Thunderbird / OpenPGP:** Automatic **client-side** OpenPGP (via Rust's `sequoia-pgp`), auto-discovering keys over WKD and DANE `OPENPGPKEY` with protected subjects (RFC 9788)—no server-side decryption bridge required.
3. **Freeborn ↔ Gmail / Outlook (Sensitive Mode):** Client-side encrypted payload delivered via a passphrase-unlocked web viewer.
4. **Freeborn ↔ Gmail / Outlook (Normal Mode):** Enforced TLS 1.3 (MTA-STS + DANE) in transit and immediate zero-access encryption at rest on Freeborn's servers, paired with honest composer security badges.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Freemium Boundary]]
- [[Threat Model]]
