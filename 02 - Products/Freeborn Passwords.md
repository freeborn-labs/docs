---
title: Freeborn Passwords
status: planned
stage: stage-2
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-29
tags: [freeborn, product, passwords, vault, passkeys, e2ee, weave]
---

# Freeborn Passwords

**Freeborn Passwords** is a local-first, zero-knowledge password, passkey, and secrets manager built in Rust and powered by [[Freeborn Weave]].

## 1. Cryptographic & Vault Architecture
* **Zero-Knowledge Local Vault:** All entries (logins, passkeys/FIDO2, TOTP 2FA secrets, SSH keys, secure notes, and payment cards) are encrypted locally on the device using **Argon2id** key derivation and authenticated encryption (**XChaCha20-Poly1305** / **AES-256-GCM**) with `zeroize` memory scrubbing.
* **Key Separation:** The vault master key is strictly separated from any `account.freeborn.me` website login password. Freeborn servers can never decrypt or reset a user's vault; recovery relies on a client-side Emergency Recovery Kit.
* **No Browser-Exposed Secrets:** Browser extensions communicate with the local Rust daemon over Native Messaging / local IPC so raw vault keys never sit inside webpage JavaScript contexts.
* **CRDT / Delta Sync:** Vault items are individually encrypted and synced as compact, conflict-free encrypted deltas so concurrent edits across phone and laptop merge cleanly without data loss.

## 2. Sync Modes (Free vs. Managed)

| Sync Mode | How It Works | Cost |
| :--- | :--- | :--- |
| **Local-Only** | Encrypted vault file stored solely on-device; zero network activity. | **Free forever** |
| **Weavenet P2P Sync** | Devices in your [[Weavenet]] sync encrypted vault deltas directly over [[Freeborn Weave]] ([[Noise E2EE]]) with zero cloud server. | **Free forever** |
| **Self-Hosted Sync Server** | Host your own open-source sync relay on a Raspberry Pi or home NAS via `<pubkey>.weave`. | **Free forever** |
| **Managed Encrypted Cloud Sync** | Always-on zero-knowledge ciphertext sync (for devices not online simultaneously), encrypted version history, and [[OAR Protocol]]-hardened sync endpoints in Stage 3. | **Passwords Plus / Unlimited / Business** |

## 3. Core Features & Ecosystem Integration
* **Universal Credentials:** Passwords, **Passkeys (WebAuthn / FIDO2)**, built-in TOTP authenticator, SSH agent integration, and CLI secret injection for developers.
* **Email Aliases (with [[Freeborn Mail]]):** One-click unique hide-my-email aliases generated directly from the autofill prompt once Mail launches.
* **Business Shared Vaults:** Team admins manage shared credential vaults client-side via cryptographic group keys; revoking a former employee rotates vault keys on-device while [[Air-Gapped Billing]] cuts off managed sync at the next epoch rollover.
* **UI Stack:** Cross-platform desktop app (starting on `Freeborn Field` / Electron thin client, migrating to `field-gpui`), CLI, and browser extensions.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Weavenet]]
- [[Freeborn Mail]]
- [[Freemium Boundary]]
- [[Air-Gapped Billing]]
- [[Threat Model]]
