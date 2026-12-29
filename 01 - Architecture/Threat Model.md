---
title: Freeborn Weave Threat Model
status: active-reference
stage: stage-1-to-3
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-28
tags: [freeborn, weave, security, threat-model, oar, privacy]
---

# Freeborn Weave Threat Model

> **Transparency Rule:** Freeborn Labs publishes exact security boundaries for every stage on `status.freeborn.me`. Unbuilt Stage 3 protections are never advertised as active during Stage 1.

## 1. Stage 1 vs. Stage 3 Security Guarantees

| Security Layer | Stage 1: Bootstrapped VPS (Current POC) | Stage 3: [[OAR Protocol]] Sealed Bare Metal |
| :--- | :--- | :--- |
| **Message / Traffic Payload** | **E2EE ([[Noise E2EE]]).** Unreadable by Freeborn or VPS host. | **Identical.** |
| **OS & Admin Access** | **Read-only RAM OS (`tmpfs`), no SSH/root shell.** | **Identical.** Zero admin plane; updates only via image replacement. |
| **Server RAM Protection** | **Unencrypted RAM.** Coerced VPS hypervisor could theoretically inspect active routing tables. | **Hardware-Encrypted RAM (AMD SEV-SNP / Intel TDX).** Hypervisor/host sees ciphertext only. |
| **Binary Verification** | **Reproducible builds + Transparency Log** (auditable, not runtime-proven). | **Hardware Remote Attestation (RATS) + Fail-Closed Clients.** Modified binaries are automatically rejected. |
| **Billing Isolation** | License Key checked directly by managed servers (billing DB linkable to active Plus sessions). | **[[Air-Gapped Billing]]** via service-scoped blind-signed epoch tokens (mathematically unlinkable). |

## 2. Mitigating the "Court-Ordered Middleman"
Freeborn separates server-side compulsion into three distinct threats:
1. **Coerced CA / Network MITM:** Defeated by out-of-band peer key pairing + inner [[Noise E2EE]]. A compromised TLS Certificate Authority cannot decrypt Weave traffic.
2. **Compelled Logging at a Relay:** Mitigated by diskless RAM-only operation, ephemeral routing IDs, and two-hop oblivious separation (Hop 1 sees client IP, Hop 2 sees destination).
3. **Compelled Backdoor / Silent Wiretap:** *Vulnerable at the hypervisor layer in Stage 1.* Defeated in Stage 3 by [[OAR Protocol]] hardware attestation—any altered binary changes the CPU-signed measurement hash, forcing clients to fail closed.

## 3. Honest Gaps & Out-of-Scope Threats
Freeborn Weave explicitly does **not** claim to defend against:
* **Small Anonymity Set (The "Crowd Problem"):** Early-stage networks have low concurrent traffic, making coarse timing correlation easier for a global passive adversary. High-risk users (e.g., whistleblowers under state ISP surveillance) should use Freeborn's **`.onion` mirrors over Tor** until Weave's user base and independent operator set mature.
* **Direct P2P IP Disclosure:** In default Direct P2P mode, paired peers see each other's IP addresses by definition. Users requiring IP privacy must enable Relay Mode (or Stage 2's hard-locked Source Mode).
* **Compromised Client Devices:** Malware, keyloggers, or OS-level compromise on Peer A or Peer B bypasses all network encryption.
* **Silicon Vendor Compromise:** Stage 3 [[OAR Protocol]] shifts trust from hosting providers and Freeborn staff to the CPU hardware root of trust (AMD/Intel); a backdoored CPU or unpatched microarchitectural side-channel remains outside protocol control.

## Related Notes
- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[OAR Protocol]]
- [[Noise E2EE]]
- [[Air-Gapped Billing]]
- [[Freemium Boundary]]
