---
title: Mesh Closure Decision Brief
status: proposal-for-review
stage: stage-1-to-3
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-31
tags: [freeborn, mesh, decisions, transport, enrollment, validation]
---

# Mesh Closure Decision Brief

> **Proposal for review. No product or protocol decisions are adopted here.** These options and staged defaults organize the open items in [[Status Matrix]] and Mesh `RESULT.md`. They do not describe implemented services or approved roadmap commitments.

## Evidence Baseline

The latest Mesh `RESULT.md` at `f9cf0a6` reports a local workspace run passing formatting, all 40 tests, strict Clippy, rustdoc, and `git diff --check`. It also records a locked offline Linux Rust 1.91 build and isolated OrbStack IPv4/IPv6 relay/TUN reruns passing for `9129198` and `47a802c`; the revisions share identical `Cargo.toml`, lockfile, and `crates/` tree, with only `RESULT.md` differing. Both address-family runs verified authenticated QUIC relay acknowledgements with observed `X25519MLKEM768`, direct endpoint and certificate field refusal in relay mode, and routed TUN TCP echoes. IPv4 multi-peer traffic survived peer replacement and an unpaired send was refused; IPv6 policy removal refused the former peer. Negative checks pinned to `9129198` showed no direct fallback when the relay was absent but the peer listener was reachable, and rejected an empty trust file at startup. A same-hostname relay replacement check then used trusted relay A, followed by relay B at the same IP and SAN but with a different fingerprint while trust stayed pinned to A. No session became active, TCP was reachable, and the send refused direct fallback. This supports fail-closed behavior on changed trust material, but the specific TLS rejection reason is inferred because verifier diagnostics were unavailable. A subsequent core commit `2082d72` updates `transport_session` to distinguish active authenticated session data, inactive last-authenticated data explicitly marked historical, and `not_started` when no session has been established. A three-state regression test covers those outputs. The core owner reports the post-change gate passed with 41 workspace tests, formatting, strict Clippy, rustdoc warnings denied, and `git diff --check`. This addresses status-output ambiguity; it does not claim live status integration testing. The local `RESULT.md` at `f9cf0a6` has not yet recorded the status fix. These results establish Linux container behavior only. They do not establish public-network operation, production certificates/services, Raspberry Pi hardware, GUI integration, or iOS/Android support. See [[Transport Layer]], [[Mobile & Multi-App Networking]], and [[Status Matrix]].

## 1. Enrollment Authority, Credentials, and Policy Distribution

| Approach | Benefits | Costs and risks |
| --- | --- | --- |
| **Self-hosted only** | Preserves operator independence and avoids a Freeborn control-plane dependency. | Each operator must provision, rotate, revoke, and recover credentials and policy across their own devices. |
| **Freeborn-managed only** | Central service could simplify enrollment, policy updates, and revocation. | Concentrates authority and availability; requires a secure enrollment channel, account-to-device authorization, credential storage, revocation, recovery, and production operations. |
| **Self-hosted baseline with optional managed service** | Keeps independent operation while allowing a later managed path with explicit boundaries. | Requires separate policy and credential formats or profiles, and careful prevention of managed-service assumptions leaking into self-hosting. |

**Proposed staged default:** Keep self-hosting independent and operator-configured. Defer managed enrollment until service authority, device authorization, signed policy distribution, rollback/expiry behavior, revocation, offline recovery, and incident response are specified and reviewed. Consider a maintained signed-update framework, but select no framework or trust-root quorum in this note. Separate policy-signing authority from relay access tokens. Treat certificates, peer identities, and policy authorization as related but distinct checks.

**Decision still needed:** Who may enroll devices, who can authorize and revoke them, how users recover from lost trust roots, and whether managed policy failure suspends networking or permits a bounded offline period.

## 2. Versioned Datagrams and Replay Protection

| Approach | Benefits | Costs and risks |
| --- | --- | --- |
| **Keep reliable stream delivery** | Preserves ordered Noise counter behavior and existing v1 interoperability. Lowest protocol change risk. | Head-of-line delay can affect packet traffic; it does not provide a datagram performance path. |
| **Add a versioned end-to-end packet channel** | Could allow loss-tolerant packet delivery with explicit replay and size rules. | Requires authenticated capability negotiation, session binding/reset, relay support, MTU budgeting, downgrade rules, and loss/reorder/replay testing. |
| **Use only the outer QUIC relay datagrams** | Reuses a transport feature and may reduce stream head-of-line delay. | Protects only each client-to-relay hop; it cannot prevent a relay from replaying peer ciphertext on a new hop. It is not end-to-end replay protection. |

**Proposed staged default:** Keep v1 application and TUN traffic on ordered reliable streams. For a future version, evaluate a reviewed end-to-end packet protocol with library-managed replay protection; do not select a library or invent a nonce scheme here. Bind negotiation to both paired identities and the active Noise session. Require an explicit packet budget, session reset behavior, old-peer behavior, and live loss, duplication, reorder, replay-across-reconnect, and MTU-shrink tests before enabling it. Existing stream replay/reorder unit coverage is not evidence that a datagram protocol works.

**Decision still needed:** Wire version and capability negotiation, packet security library, replay window/reset semantics, maximum encapsulated packet size, and compatibility policy.

## 3. Direct Transport Upgrade Policy

| Approach | Benefits | Costs and risks |
| --- | --- | --- |
| **Select transport per connection; no background migration** | Matches current behavior and keeps reconnection rules simple. Direct QUIC can fall back to direct TLS/TCP during connection setup; explicit relay mode remains relay-only. | A connection stays on its selected transport until it ends. No demonstrated background upgrade or comparative performance. |
| **Re-probe QUIC and migrate an active direct session** | Could move a direct TLS/TCP session to QUIC after UDP becomes available. | Requires session handoff, ordering/replay handling, failure recovery, resource limits, and measurements under path changes. Could create surprising network transitions. |
| **Automatically move between direct and relay routes** | Could improve reachability in some cases. | Changes who can observe peer addresses and which operator carries traffic; silently changing the privacy route would violate the current explicit relay boundary. |

**Proposed staged default:** Keep transport selection at connection setup. Preserve the existing direct QUIC-to-TLS/TCP fallback behavior. Do not add background migration in the current stage. Keep explicit relay mode fail-closed without direct fallback. If direct-only transport upgrades are later explored, specify them separately from route changes and keep relay-to-direct transition explicit and user/operator controlled.

**Decision still needed:** Whether to add same-route direct migration, what user-visible controls it needs, and what connection metrics and loss/path-change tests justify it.

## 4. Platform Validation, Certificates, and Public Services

| Area | Approach | Benefits | Costs and risks |
| --- | --- | --- | --- |
| **Platform validation** | Linux-only proof, then expand by platform | Keeps claims tied to the evidence and exposes OS-specific constraints before broad commitments. | Slower platform coverage; Linux container success cannot validate mobile lifecycle or device behavior. |
| **Platform validation** | Declare broad support from shared Rust code | May reduce duplicated implementation. | Shared core does not supply iOS packet-tunnel entitlements, Android VPN integration, background behavior, app sharing, or hardware-specific validation. |
| **Server trust** | Operator-provisioned pinned trust for self-hosting | Fits current self-hosted operation and keeps authority with the operator. | Secure provisioning, rotation, revocation, and recovery remain operator responsibilities. |
| **Server trust** | Public CA or Freeborn-managed certificate service | Could simplify hostname validation or managed provisioning. | Public TLS issuance does not itself authorize a peer or relay. Managed issuance adds central trust, availability, revocation, recovery, and production security duties. |

**Proposed staged default:** Keep support claims Linux-PoC-specific until repeatable tests run on named hardware and operating-system versions. Validate Linux release builds and route behavior first, then Raspberry Pi hardware if it remains a target, followed by separate Android and iOS implementations and lifecycle tests. Treat each platform as its own support decision.

For the current proof, retain operator-provisioned trust anchors and peer identity checks. Do not describe temporary certificates or private OrbStack networks as production certificate or public-network validation. Before a managed or public service is offered, define certificate issuance, rotation, compromise revocation, recovery trust, device enrollment, external reachability, monitoring, incident response, and abuse/availability controls. A public CA may help authenticate a hostname but does not replace peer identity or policy authorization.

The empty-file startup check and changed-fingerprint relay replacement are distinct. The replacement test had no verifier diagnostics, so treat it as evidence of fail-closed behavior, not as an observed TLS error classification. Core commit `2082d72` subsequently made status semantics explicit: active authenticated session, inactive with historical last-authenticated metadata, or `not_started`. Its regression test covers all three output states. This is separate from the certificate replacement result and does not expose the TLS verifier reason.


**Decision still needed:** Supported platform/version matrix; production certificate authority and trust model; enrollment and recovery path; service operator, monitoring, and incident responsibilities; and what evidence is required before marking any service production-ready.

## 5. Adjacent Engineering Closures

Two closure-map items need engineering follow-up rather than a product commitment:

- **GUI integration:** The core and CLI are in the workspace; the GUI is separate and has no current integration proof. A possible next step is to document the GUI-to-daemon contract, then validate it independently from transport and enrollment work. Keep the desktop app and CLI distinct products over the shared core; repository placement remains unresolved.
- **Quinn negotiated-group reporting:** Current evidence uses Quinn 0.11.12's internal `__rustls-post-quantum-test` accessor. Keep the pinned dependency until an upgrade is reviewed; for each upgrade, verify accessor behavior and handshake evidence at both ends. This accessor is not a durable API guarantee.

## Review Links

- [[Status Matrix]] — current evidence and open-item summary.
- [[Transport Layer]] — implemented connection selection and packet delivery limits.
- [[Mobile & Multi-App Networking]] — platform-specific proposals and validation gaps.
- [[Workspace Layout]] — core, CLI, and separate GUI boundary.
- [[Threat Model]] — stated trust boundaries and out-of-scope threats.
- [[Account Plane Spec]] — proposed account-plane and policy distribution context.
