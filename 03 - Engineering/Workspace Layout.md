---
title: Workspace Layout & Crate Boundaries
status: in-progress
stage: stage-1-poc
version: 0.1-draft
license: AGPL-3.0-only
copyright: Copyright (c) 2026 Freeborn Labs
updated: 2026-12-31
tags: [freeborn, rust, workspace, architecture, engineering]
---

# Workspace Layout & Crate Boundaries

> **Repository:** `freeborn-labs/mesh` (GNU AGPL-3.0, private during v0.1 POC)  
> **Target Hardware (v0.1):** Linux (`aarch64` Raspberry Pi 5 and `x86_64`)

## 1. Repository Split
* **`freeborn-labs/mesh` (Code — AGPL-3.0):** Single multi-crate Cargo workspace so protocol and product changes compile atomically and share one `target/` cache on constrained hardware.
* **`freeborn-labs/docs` (Specs — AGPL-3.0-only):** This Obsidian/Noura vault, published openly under AGPLv3.

## 2. Cargo Workspace Tree

```text
freeborn-labs/mesh/
├── Cargo.toml                  # Workspace root
├── LICENSE                     # GNU AGPL-3.0
├── crates/
│   ├── weave-crypto/           # Noise (snow), Ed25519/X25519, zeroize
│   ├── weave-proto/            # Pure wire framing (serde + postcard), PeerId, scopes
│   ├── weave-transport/        # Transport trait: QuicTransport + TlsTcpTransport
│   ├── weave-tun/              # Linux TUN interface (tun-rs) + MTU/routing loop
│   ├── weave-relay/            # Stage 1 stateless, RAM-only blind relay binary
│   ├── mesh-daemon/            # freeborn-meshd service + local Unix socket IPC
│   └── mesh-cli/               # freeborn-mesh CLI (clap) talking to mesh-daemon
└── apps/
    └── mesh-gui/               # Desktop UI prototype, kept outside the seven-crate workspace
```

The core and CLI have local proof-of-concept evidence. The GUI remains outside the Cargo workspace, and current integration between the GUI and the core is not demonstrated. See [[Status Matrix#Evidence and Open-Item Map]]. The CLI and desktop app remain separate products over the shared core; repository placement is unresolved.

## 3. Crate Invariants

1. **One-way dependencies:** `weave-*` crates never depend on `mesh-*` crates. When [[Freeborn Remote]] begins development, the `weave-*` crates can be extracted without refactoring.
2. **Memory safety:** `#![forbid(unsafe_code)]` is enforced in `weave-proto` and `weave-crypto`. Any unsafe OS FFI stays isolated inside `weave-tun` or its dependency.
3. **Untrusted input:** Packet parsers, Noise handshake handlers, and relay forwarding return errors without panicking.

## Related Notes

- [[00 - Index & Status]]
- [[Freeborn Weave]]
- [[Transport Layer]]
- [[Noise E2EE]]
- [[Wire Format Spec]]
- [[Status Matrix]]
