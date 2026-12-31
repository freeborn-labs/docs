---
title: Freeborn Transparency Covenant (Draft)
status: draft-for-legal-review
stage: stage-1-to-3
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-30
tags: [freeborn, legal, trust, warden, canary, covenant]
---

# Freeborn Transparency Covenant

> **Draft policy language. Requires qualified privacy and technology counsel review before use as a binding contract. Warden, OAR and public status services described here are proposals and are not represented as operating.**

## 1. Core Principle

**Policies establish. [[OAR Protocol|OAR]] enforces. [[Weave Warden|Warden]] proves.** This is a proposed commitment to external auditability, contingent on implementing the systems described in the architecture notes.

## 2. Proposed Warden Continuity Commitment

1. Operate a read-only Warden responder on production infrastructure only after it is implemented and independently tested.
2. Publish signed advance notice for planned migration, protocol upgrades or service wind-down. The proposed notice window is 30–90 days and requires legal and operational review.
3. Publish a signed incident report after an unplanned outage or security issue, with cause and restoration information when safe to disclose.
4. Treat missing or invalid witness data as unknown or failed verification. Do not imply that absence alone proves compromise or legal compulsion.

## 3. Proposed Contractual Remedy and Technical Enforcement

- Any material-breach language, cancellation right or pro-rata refund requires legal review and must match the final Terms of Service and applicable law.
- Fail-closed clients and hardware-attestation checks remain future work. Current Mesh tests establish paired Noise sessions and hybrid TLS group enforcement. They do not implement Warden or OAR attestation.

## Related Notes

- [[00 - Index & Status]]
- [[Weave Warden]]
- [[Threat Model]]
- [[OAR Protocol]]
