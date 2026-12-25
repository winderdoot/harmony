# Harmony

**Harmony** is a personal, self-hosted, end-to-end encrypted (E2EE) communication platform built for **Android, Windows, and Linux**.

It combines the privacy of Signal with the structured community spaces of Discord—designed to feel **lighter, faster, and more intuitive on mobile**, while running effortlessly on your own hardware (such as an old laptop, mini PC, or home server).

---

## Core Goals

- **True End-to-End Encryption:** All messages, DMs, Room channels, voice notes, images, files, and voice calls are encrypted on-device before reaching your server. The server acts as a zero-knowledge relay and encrypted store.
- **Mobile-First Rooms:** Rooms start out feeling like a clean, effortless group chat by default, and expand smoothly with additional text and voice channels when needed.
- **Rich Chat Experience:** Signal-style personal DMs, convenient file uploads, pretty inline image/video display, and a polished voice message player.
- **Built to Evolve:** Architected from day one as a maintainable product with strict crate boundaries, per-device identity separation (ready for future multi-device synchronization), and a single shared Rust core.

---

## Technology Stack

- **Backend Server (`harmony-server`):** Rust, `axum`, `tokio`, `sqlx` (SQLite WAL mode by default, repository-trait abstracted for future PostgreSQL), embedded WebRTC SFU (`str0m`).
- **Shared Client Core (`harmony-core`, `harmony-crypto`, `harmony-protocol`):** Rust, `openmls` (RFC 9420), `XChaCha20-Poly1305`, `ed25519-dalek`, SQLCipher local store.
- **Cross-Platform Client UI (`clients/flutter`):** Flutter / Dart (Android, Windows, Linux) connected to Rust via `flutter_rust_bridge`.

---

## Documentation

| Document | Description |
| :--- | :--- |
| [Product Requirements](docs/requirements.md) | MVP features (DMs, Account Config, Rooms, Media & Voice Messages), non-functional requirements, and post-MVP roadmap. |
| [System Architecture](docs/architecture.md) | End-to-end system topology, shared Rust core design, Room/DM data model, server architecture, and multi-device readiness. |
| [Cryptography & Security](docs/cryptography.md) | Threat model, OpenMLS group/DM encryption, AEAD media encryption, voice SFrame E2EE, and local device storage security. |
| [Technology Stack & Crates](docs/tech-stack.md) | Detailed Rust crate and Flutter package plan with rationale and tradeoffs. |
| [Repository Structure](docs/repository-structure.md) | Monorepo layout, crate dependency graph, testing pyramid, and CI blueprint. |
| [ADR 0001](docs/adr/0001-architecture-and-stack.md) | Foundational Architecture Decision Record. |
| [AGENTS.md](AGENTS.md) | Engineering, security, and workflow rules for AI coding assistants (Claude & Gemini). |

---

## Project Status

**Phase 0 — Architecture & Specification Complete.**  
Next milestone: **Phase 1 — Cargo Workspace, Server Skeleton & Flutter Bridge Scaffolding**.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
