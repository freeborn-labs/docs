---
title: Freeborn Weave Threat Model & Anti-Censorship
status: active-reference
stage: stage-1-to-3
version: 0.2-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-29
tags: [freeborn, weave, security, threat-model, oar, anti-censorship, privacy]
---

# Freeborn Weave Threat Model

> **Scope and evidence.** This is a threat-model proposal, not a deployment inventory. The local Linux proof covers paired Noise traffic, private relay forwarding and a TLS/TCP direct connection. It does not demonstrate HTTPS camouflage, two-hop separation, diskless hosting, mirrors, billing isolation, Warden, hardware attestation, or mobile support. Availability and traffic analysis remain separate risks.

> **Transparency Rule:** Freeborn Labs publishes exact security boundaries for every stage on `status.freeborn.me`. Unbuilt Stage 3 protections are never advertised as active during Stage 1.

## 1. Stage 1 vs. Stage 3 Security Guarantees

| Security Layer | Stage 1: Bootstrapped VPS (Current POC) | Stage 3: [[OAR Protocol]] Sealed Bare Metal |
| :--- | :--- | :--- |
| **Message / Traffic Payload** | **E2EE ([[Noise E2EE]]).** Unreadable by Freeborn or VPS host. | **Identical.** |
| **OS & Admin Access** | **Target: read-only RAM OS (`tmpfs`), no SSH/root shell.** Not established by the local proof. | **Proposal:** zero admin plane; updates only via image replacement. |
| **Server RAM Protection** | **Unencrypted RAM.** A coerced VPS hypervisor could theoretically inspect active routing state. | **Proposal:** hardware memory protection (AMD SEV-SNP / Intel TDX), subject to platform and implementation limits. |
| **Binary Verification** | **Reproducible builds + Lightweight [[Weave Warden]]** (auditable, not runtime-proven). | **Hardware Remote Attestation (RATS) + Full [[Weave Warden]] + Fail-Closed Clients.** Modified binaries are rejected automatically. |
| **Billing Isolation** | Short-lived Ed25519 capability tokens minted by Account Plane (see [[Account Plane Spec]]). | **[[Air-Gapped Billing]]** via blind-signed epoch tokens (mathematically unlinkable). |

## 2. Mitigating the "Court-Ordered Middleman"
Freeborn separates server-side compulsion into three distinct threats:
1. **Coerced CA / Network MITM:** Defeated by out-of-band peer key pairing + inner [[Noise E2EE]] + [[Weave Warden]] key/cert pinning.
2. **Compelled Logging at a Relay:** Mitigated by diskless RAM-only operation, zero user/IP tables, ephemeral routing IDs, and two-hop oblivious separation (Hop 1 sees client IP, Hop 2 sees destination).
3. **Compelled Backdoor / Silent Wiretap:** *Vulnerable at the hypervisor layer in Stage 1.* Defeated in Stage 3 by [[OAR Protocol]] hardware attestation + external [[Weave Warden]] witnesses—any altered binary changes the CPU-signed measurement hash, forcing clients to fail closed and independent Wardens to publish signed red alerts even under a gag order.

## 3. Anti-Censorship, Blocking & Infrastructure Resilience

| Threat / Block Vector | Freeborn Countermeasure |
| :--- | :--- |
| **Website VPN-IP Blacklists** | **Avoided by design.** Freeborn Weave has **no public clearnet exit nodes**, so relay IPs never generate shared scraper/bot traffic against third-party sites. |
| **UDP / QUIC Blocking & DPI** | **Proposed TLS/TCP fallback:** The local proof established a direct TLS/TCP connection on port 443. It did not test UDP-blocked fallback, HTTPS framing, or resistance to DPI; camouflage is not established. |
| **DNS / SNI Blocking of `freeborn.me`** | **Alternative Routing:** Clients automatically fall back to `.onion` mirrors (via Tor/Arti) or rotating neutral relay domains to reach `account.freeborn.me` and `status.freeborn.me`. |
| **Relay IP Scraping & Blocking** | **Unlisted Bridge Relays *(Deferred / Optional)* & Self-Hosting:** Rate-limited unlisted bridge relays forward encrypted packets into Warden-audited core relays; users can also re-enter via self-hosted relays (e.g., Raspberry Pi 5). |
| **HTTP Bot / AI Scraper Floods** | **Anubis + DNS-Only Cloudflare:** Domain registration and authoritative DNS run on Cloudflare in **DNS-Only ("grey cloud")** mode—never orange-cloud TLS MITM proxying. Public web surfaces (`freeborn.me`, docs, git, `status.freeborn.me`) use **Anubis** (zero-tracking SHA-256 PoW). APIs (`/v1/mint`) use native Rust `governor` rate limits + optional stateless PoW; relays rely on upstream L3/L4 scrubbing. |
| **HTTP API IP Correlation** | **Proposed Oblivious HTTP (OHTTP, RFC 9458) *(Stage 2–3)*:** Pair an independent OHTTP Relay with a Freeborn-operated OHTTP Gateway for `/v1/mint`, AI service calls, and WNS snapshots. Provider choice, non-collusion assumptions, and operation are unverified. |
| **App Store / Registrar / Processor Deplatforming** | Direct signed downloads (GitHub Releases, F-Droid, signed APKs, sideloadable IPAs, Linux/macOS/Windows binaries) with reproducible build hashes; `.onion` + `.weave` + backup clearweb domain; self-hosted BTCPay (XMR/BTC) + prepaid vouchers alongside card processors. |

## 4. Honest Gaps & Out-of-Scope Threats
Freeborn Weave explicitly does **not** claim to defend against:
* **Small Anonymity Set (The "Crowd Problem"):** Early-stage networks have low concurrent traffic, making coarse timing correlation easier for a global passive adversary. High-risk users should use Freeborn's **`.onion` mirrors over Tor** until Weave's user base and independent operator set mature.
* **Direct P2P IP Disclosure:** In default Direct P2P mode, paired peers see each other's IP addresses by definition. Users requiring IP privacy must enable Relay Mode (or Stage 2's hard-locked Source Mode).
* **Compromised Client Devices:** Malware, keyloggers, or OS-level compromise on Peer A or Peer B bypasses all network encryption.
* **Silicon Vendor Compromise:** Stage 3 [[OAR Protocol]] shifts trust from hosting providers and Freeborn staff to the CPU hardware root of trust (AMD/Intel); a backdoored CPU or unpatched microarchitectural side-channel remains outside protocol control.
* **Server Shutdown / Seizure (Availability):** Fail-closed attestation stops *silent* wiretapping, not a court physically unplugging managed servers. Self-hosted relays, Direct P2P Weavenets, and `<pubkey>.weave` continue operating independently.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[OAR Protocol]]
- [[Weave Warden]]
- [[Noise E2EE]]
- [[Air-Gapped Billing]]
- [[Account Plane Spec]]
- [[Freemium Boundary]]
