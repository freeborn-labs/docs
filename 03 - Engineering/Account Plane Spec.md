---
title: Account Plane, Licensing & Double-Entry Credit Ledger Spec
status: active-spec
stage: stage-1-to-3
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-29
tags: [freeborn, backend, rust, licensing, billing, ledger, spec]
---

# Account Plane Specification

> **Draft only.** Processor terms, fees, tax treatment and reporting assumptions below are unverified planning inputs. This document does not describe an operating billing service.

The **Account Plane** (`account.freeborn.me`, Rust `axum` + Postgres + SvelteKit/`@freeborn-labs/field` frontend) handles accounts, subscriptions, prepaid vouchers, credit wallets, and capability token minting. It is **strictly air-gapped** from the Product Plane (`weave-relay`, sync servers, AI inference nodes): Product Plane servers never connect to the Account Plane database.

## 1. Anti-Forgery Mint-and-Verify Flow
Because Freeborn clients are open-source (AGPLv3), all license enforcement happens server-side via asymmetric cryptography:
1. **Unguessable License Keys:** Generated with 256 bits of entropy (`fb_live_<32-byte-base64url>`). Only the `SHA-256` hash and a short display prefix are stored in Postgres.
2. **Token Minting (`POST /v1/mint`):** Client sends its License Key + requested `scope` (e.g., `weave_relay`, `ai_compute`). If authorized and within budget, the Account Plane signs a short-lived capability token with its private **Ed25519** key (Stage 1) or **Blind RSA / Privacy Pass** key (Stage 3):
   ```json
   { "scope": "weave_relay", "epoch": 20261229, "exp": 1798675200, "jti": "<16-random-bytes>" }
   ```

3. **Offline Verification:**  Product Plane servers hold only Freeborn's public verifying key. Patched clients with forged keys fail signature checks in microseconds and are dropped before allocating resources.
4. **Unified Anonymity Set:**  Tokens are signed by capability scope, never by plan tier (mesh_plus, unlimited, business, or voucher seats all mint from the same weave-relay-epoch key).

## 2. Anti-Sharing & Zero-Log Rate Limiting

No hardware IDs (HWIDs) or persistent IP logs are used. Enforcement relies on token economics and RAM-only limits:
- **Per-Epoch Mint Budget:**  Enforced per (seat_id, scope)—never per key_id—so generating multiple scoped keys cannot multiply device caps. Clients cache their current epoch token locally so normal restarts cost 0 extra mints.
- **RAM-Only Replay Protection:**  Product Plane servers track active/spent jti values in an in-memory HashSet / Cuckoo filter for the current epoch and reject duplicates, wiping RAM automatically on epoch rollover.
- **Two-Layer Rate Limiting:**
- **Account Plane (/v1/mint):**  Short-TTL in-memory governor buckets + per-key burst detection (flags dashboard to rotate leaked keys).
- **Product Plane (weave-relay / APIs):**  Per-jti bandwidth and request-rate limits in RAM (fair behind CGNAT/shared Wi-Fi).

## 3. Seat & Key Management Matrix

| Plan / Mode | Keys Per Seat | Key Management | Admin Controls |
|---|---|---|---|
| Personal (Plus / Unlimited) | 1 Universal Key (default) + optional Product-Scoped Keys | User views once, copies, rotates anytime | Self only |
| Zero-Account Voucher Seat | 1 standalone License Key (no login required) | Holder only | None; expires automatically at expires_at |
| Duo / Family — Managed | Independent seat per member | Plan Owner generates/rotates keys | Plan Owner manages billing & seats |
| Duo / Family — Self-Managed | Independent seat per member | Each member manages their own keys | Plan Owner manages billing/seats; cannot view claimed keys |
| Business / Organization | Independent seat per employee | Each employee manages their own keys | Customer Org Admin manages seats, scopes, domains, and client-side org Weavenets. Zero Freeborn staff admin access. |

## 4. Payment Rails, Prepaid Vouchers & Tax Hygiene

> **Planning draft only.** No processor selection, rate, tax conclusion, voucher design, or payment flow here has been verified or implemented. Obtain qualified tax and legal advice before relying on this section; processor terms and fees change.

### Payment Processor Strategy (Webhook-Agnostic Account Plane)
Both card processors and crypto nodes simply emit signed settlement webhooks to `account.freeborn.me` to update `seats` and append rows to `credit_ledger`. The Product Plane (`weave-relay`, AI nodes) never knows which payment rail was used.

1. **Primary Card Rail — Paddle (Merchant of Record):**
   * Apply to Paddle first, accurately positioned as a **zero-knowledge mesh networking, encrypted sync, and developer productivity suite** (not a consumer VPN).
   * Paddle acts as Merchant of Record: calculates/remits global US sales tax & EU/UK VAT automatically and absorbs chargeback dispute penalty fees (`$0`).
   * Enforce a **`$10–$15` minimum** on card credit top-ups to offset fixed per-transaction fees.
2. **Fallback Card Rail — Stripe Standard + Radar:**
   * Used if Paddle declines approval or tighter checkout control is required; upgradeable to Stripe Managed Payments (MoR) once international EU/UK volume justifies it.
   * Enable **Stripe Radar** and block high-risk/prepaid cards on voucher/credit top-up checkouts to prevent chargeback abuse.
3. **Uncensorable Privacy Rail — Self-Hosted BTCPay Server (Monero + BTC/Lightning):**
   * `0%` platform fee, final settlement (zero chargebacks), and required funding rail for any future abliterated/uncensored AI tiers to keep core card processors isolated from policy risk.
4. **Unlinkable Vouchers & Closed-Loop Retail Cards:**
   * `gift_vouchers` rows contain **no `buyer_id` foreign key**; ≥128-bit Crockford Base32 codes are stored strictly as `SHA-256` hashes.
   * Time-based vouchers start their clock on **redemption**, never purchase, extending seats via `GREATEST(expires_at, NOW()) + duration`.
   * Physical retail cards carry closed-loop `account_credit` redeemable strictly for Freeborn Labs services (never cash-outable or peer-transferable).

### Cash & Crypto Tax Recordkeeping (Zero Customer PII Required)
* **Strict Wallet Separation:** Business crypto wallets and bank accounts stay strictly separate from personal accounts to satisfy IRS wallet-by-wallet cost-basis rules.
* **Tax Ledger Fields Only:** Exported accounting logs record `Date | Rail | Asset & Amount | USD FMV at Receipt | Product/Voucher SKU | TXID/Deposit Ref` (automated via BTCPay CSVs)—zero customer names, emails, or relay usage links.
* **Dispositions & Cash Thresholds:** Crypto is taxed as ordinary income at USD FMV on receipt and as capital gain/loss on conversion/spend (minimized by regular USD conversion). Physical cash transactions exceeding `$10,000` trigger IRS Form 8300; retail cash and regional VAT are ideally offloaded via B2B wholesale privacy resellers.

## 5. Double-Entry Two-Wallet Credit Ledger

account_credit (denominated in cents) and ai_credit (denominated in AI credits, fixed permanently at 1 cent = 10 AI credits) are isolated wallets in one append-only double-entry ledger:
- **Interconvertible:** Users explicitly convert account_credit → ai_credit (cents * 10) or ai_credit → account_credit (in full 10-credit blocks, leaving any remainder <10 intact in ai_credit).
- **Non-Convertible Allowance:** Included monthly Membership AI Allowance resets each cycle and can never convert into account_credit.

## 6. Core Postgres Schema

```sql
-- Billing ownership (Personal, Duo, Family, Business)
billing_groups (
  id UUID PRIMARY KEY,
  plan_type TEXT NOT NULL,           -- 'personal' | 'duo' | 'family' | 'business'
  status TEXT NOT NULL,              -- 'active' | 'past_due' | 'canceled'
  billing_owner_id UUID NULLABLE     -- NULL for standalone zero-account voucher seats
);

-- Individual seats (every active license belongs to a seat)
seats (
  id UUID PRIMARY KEY,
  billing_group_id UUID NOT NULL REFERENCES billing_groups(id),
  member_account_id UUID NULLABLE,   -- NULL if owner_managed or zero-account voucher
  management_mode TEXT NOT NULL,     -- 'owner_managed' | 'self_managed'
  role TEXT NOT NULL,                -- 'owner' | 'org_admin' | 'member'
  scopes TEXT[] NOT NULL,            -- e.g. ARRAY['weave_relay', 'drive_quota']
  epoch_mint_cap INT NOT NULL,       -- per-scope cap per epoch
  expires_at TIMESTAMPTZ NULLABLE,   -- set for prepaid/voucher time
  status TEXT NOT NULL
);

-- Universal (allowed_scopes IS NULL) or Product-Scoped License Keys
license_keys (
  id UUID PRIMARY KEY,
  seat_id UUID NOT NULL REFERENCES seats(id),
  label TEXT NOT NULL,               -- e.g. 'Universal', 'Pi 5 Mesh'
  allowed_scopes TEXT[] NULLABLE,    -- NULL = inherits all seat.scopes
  key_prefix TEXT NOT NULL,          -- display only, e.g. 'fb_live_9a2f'
  key_hash_sha256 BYTEA UNIQUE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ NULLABLE
);

-- Unlinkable prepaid vouchers & retail gift cards
gift_vouchers (
  code_hash_sha256 BYTEA PRIMARY KEY,
  voucher_type TEXT NOT NULL,        -- 'credit' | 'time_bundle'
  credit_cents INT NULLABLE,
  duration_days INT NULLABLE,
  scopes TEXT[] NULLABLE,
  redeemed_at TIMESTAMPTZ NULLABLE,
  expires_at TIMESTAMPTZ NULLABLE
);

-- Append-only double-entry ledger (account_credit = cents, ai_credit = credits)
credit_ledger (
  id UUID PRIMARY KEY,
  seat_id UUID NOT NULL REFERENCES seats(id),
  wallet TEXT NOT NULL,              -- 'account_credit' | 'ai_credit'
  delta_units BIGINT NOT NULL,       -- signed integer
  reason TEXT NOT NULL,              -- 'gift_card' | 'topup' | 'membership_charge'
                                     -- | 'domain_reg' | 'ai_compute_mint' | 'wallet_conversion'
  transfer_id UUID NULLABLE,         -- links atomic +/- rows during wallet_conversion
  idempotency_key TEXT UNIQUE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL
);

-- Monthly included AI quota (drains before ai_credit; never converts to account_credit)
membership_usage (
  seat_id UUID NOT NULL REFERENCES seats(id),
  cycle_id TEXT NOT NULL,            -- e.g. '2026-12'
  allowance_units BIGINT NOT NULL,
  minted_units BIGINT NOT NULL DEFAULT 0,
  overflow_enabled BOOLEAN NOT NULL DEFAULT FALSE,
  monthly_overflow_cap_units BIGINT NULLABLE,
  PRIMARY KEY (seat_id, cycle_id)
);
```

## 7. Stage 2–3 IP-Blinding on `/v1/mint`
> **Proposal, not implemented or tested.** An independent **OHTTP Relay** could forward `/v1/mint` requests to a **Freeborn-operated OHTTP Gateway** so the gateway does not receive the client's network address from the relay connection. The relay and gateway must not collude for this separation to help; OHTTP does not hide account credentials or request content from the gateway, nor prove that logs are absent. Provider choice and operational design remain open.

## Related Notes
- [[00 - Index & Status]]
- [[Air-Gapped Billing]]
- [[Freemium Boundary]]
- [[OAR Protocol]]
- [[Weave Domains & Gateway]]
