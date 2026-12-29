---
title: Air-Gapped Billing & Blind Epoch Tokens
status: proposed-architecture
stage: stage-1-to-3
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, billing, privacy, blind-tokens, oar]
---

# Air-Gapped Billing & Blind Epoch Tokens

## 1. The Two-Plane Separation
To accept normal subscriptions without turning billing records into a surveillance graph, Freeborn splits its backend into two isolated planes:
1. **Account & Billing Plane (`account.freeborn.me`):** Manages logins, payments, and the user's permanent website **License Key**. Knows *who paid*; never sees *what they do*.
2. **Product Plane (Weave Relays, Drive, Tracker):** Handles live traffic and encrypted data. Never accepts emails, usernames, or billing IDs in Stage 3.

## 2. Stage 1 vs. Stage 3 Authentication

| Aspect | Stage 1 (MVP Launch) | Stage 3 (Full [[OAR Protocol]]) |
| :--- | :--- | :--- |
| **Website Login** | Google OAuth (labeled honestly) + Email | Username + Password (Argon2id / OPAQUE) + optional random account ID |
| **License Key Role** | Sent directly to managed servers to verify active Plus/Business status | Used **only** to mint blind-signed epoch tokens from Account Plane |
| **Subpoena Linkage** | Billing DB can be linked to active managed sessions (disclosed) | **Mathematically broken** — relays verify token signature with zero account link |
| **Subscription Cutoff** | Instant DB check | Automatic at next rotating epoch rollover (e.g., 24h) |

## 3. Capability-Scoped Signing Keys (Unified Anonymity Set)
In Stage 3, blind-signing keys are scoped by **infrastructure capability** (`weave-relay-epoch`, `drive-quota-epoch`, `tracker-sync-epoch`), **never by subscription tier**. A solo user on Mesh Plus and an engineer on a Business plan spend tokens signed by the exact same key—preventing relays from splitting users into smaller tracking buckets.

## 4. Business Seat Revocation
When a Business admin revokes a former employee:
1. **Managed Servers:** Account Plane stops minting new epoch tokens for that seat's License Key (access expires at next epoch rollover).
2. **Company Data & Devices:** Happens **instantly** client-side via [[Noise E2EE]] allowlist removal and workspace key rotation—Freeborn's servers never need to know who was removed.

## Related Notes
- [[00 - Index & Status]]
- [[Freemium Boundary]]
- [[OAR Protocol]]
- [[Threat Model]]
- [[Wire Format Spec]]
