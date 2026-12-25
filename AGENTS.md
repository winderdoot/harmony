# AGENTS.md — Engineering Guidelines for AI Coding Assistants

This file defines consistent, non-negotiable rules for AI agents (Claude, Gemini, and others) collaborating on **Harmony**. Treat Harmony as a **long-lived, security-critical, evolving product**—never as a throwaway demo or prototype.

---

## 1. Project Overview & Core Invariants

Harmony is a personal, self-hosted, **end-to-end encrypted (E2EE)** communication platform (Rust backend + shared Rust client core + Flutter/Dart UI for Android, Windows, and Linux).

Before proposing or writing code, consult the living specifications in `docs/`:
- `docs/requirements.md` — Product & functional requirements
- `docs/architecture.md` — System topology, data flows, and Room/DM model
- `docs/cryptography.md` — Threat model, OpenMLS, AEAD, and SFrame design
- `docs/tech-stack.md` — Approved crates, packages, and tradeoffs
- `docs/repository-structure.md` — Monorepo layout and crate dependency rules
- `docs/adr/` — Architecture Decision Records

### Non-Negotiable Invariants
1. **Zero-Knowledge Server:** `harmony-server` must **never** possess decryption keys, inspect message plaintext, or store unencrypted user content (messages, attachments, voice notes, avatars, room names/topics where E2EE applies).
2. **Single Source of Truth for Logic:** Cryptography, wire protocol types, sync state machines, and local encrypted persistence live in **Rust** (`crates/`). The Flutter/Dart layer (`clients/flutter/`) is strictly for presentation, navigation, platform UX, and calling `harmony-ffi`.
3. **Multi-Device Readiness from Day One:** Always distinguish `UserId` from `DeviceId`. Every MLS leaf node, key package, and authentication token is bound to a specific device so multi-device sync slots in cleanly later without schema or protocol rewrites.
4. **No Demo Shortcuts:** Do not hardcode secrets, disable TLS verification, bypass E2EE "for now", or skip error handling.

---

## 2. Crate & Layer Boundaries

Respect the strict dependency DAG defined in `docs/repository-structure.md`:

- `harmony-protocol` — Pure data types, wire envelopes, versioning, and serialization. **No I/O, no database, no async runtime, no crypto state.**
- `harmony-crypto` — OpenMLS group/DM state machine, AEAD blob encryption, SFrame key derivation, Ed25519 identity/device keys. **No network I/O, no UI dependencies.**
- `harmony-core` — Client engine: local SQLCipher database, WebSocket/HTTP sync client, chunked encrypted media pipeline, WebRTC/voice engine. Depends on `harmony-protocol` and `harmony-crypto`.
- `harmony-ffi` — Thin `flutter_rust_bridge` adapter exposing clean, ergonomic, UI-friendly commands and event streams from `harmony-core` to Dart. **No business logic here.**
- `harmony-server` — Self-hosted Rust server (`axum`, `sqlx`/SQLite behind a storage trait, encrypted blob store, embedded `str0m` SFU). Depends **only** on `harmony-protocol` (never on `harmony-core`, `harmony-ffi`, or client crypto keys).
- `clients/flutter` — Flutter/Dart UI for Android, Windows, and Linux. Talks to Rust exclusively via generated `flutter_rust_bridge` bindings.

---

## 3. Security & Cryptography Rules

1. **Never roll your own crypto.** Use audited crates specified in `docs/tech-stack.md` (`openmls`, `chacha20poly1305`, `ed25519-dalek`, `argon2`, `sha2`, `rand_core` with OS CSPRNG).
2. **Zeroize secrets.** All key material, passphrases, and intermediate secrets in Rust must use `zeroize` / `ZeroizeOnDrop`.
3. **Never log sensitive data.** Do not log private keys, auth tokens, MLS secrets, decrypted message text, file keys, or raw PII in `tracing` logs, error messages, or Dart `debugPrint`.
4. **Authenticate everything.** Use AEAD (`XChaCha20-Poly1305`) for all blob/attachment encryption and verify SHA-256 content hashes before decrypting/displaying attachments.
5. **Constant-time comparisons.** Use `subtle` for comparing MACs, tokens, or secret bytes.
6. **Least privilege on the server.** Validate invite tokens, channel membership permissions, and payload size limits on every server endpoint.

---

## 4. Rust Coding Standards

- **Error Handling:**
  - Use `thiserror` for structured domain errors in all library crates (`harmony-protocol`, `harmony-crypto`, `harmony-core`, `harmony-ffi`).
  - Use `anyhow` **only** at binary entrypoints (e.g., `harmony-server` `main.rs`, CLI tools).
  - **Never** use `.unwrap()` or `.expect()` in production code paths. (Allowed only in `#[cfg(test)]` modules.)
- **Async & Concurrency:**
  - Use `tokio` consistently; avoid blocking the async runtime (offload heavy crypto, SQLite sync calls, or media encoding via `spawn_blocking`).
  - Design storage behind async traits (e.g., `ServerStore`) so SQLite is default and PostgreSQL remains cleanly pluggable.
- **Observability:** Use `tracing` macros (`info!`, `warn!`, `error!`, `debug!`) with structured fields—never `println!` in production code.
- **Quality Gates (run before finishing any Rust task):**
  ```bash
  cargo fmt --all -- --check
  cargo clippy --workspace --all-targets -- -D warnings
  cargo test --workspace
  ```

---

## 5. Flutter / Dart Coding Standards

- **Separation of Concerns:** Keep widgets small, composable, and declarative. Business logic, encryption, and network retries belong in `harmony-core`, not Dart.
- **State Management:** Use Riverpod providers consuming reactive streams/snapshots from `harmony-ffi`.
- **Responsive Cross-Platform UX:** Every screen must work smoothly on **Android** (mobile-first, thumb-friendly, light chrome—Rooms feel like group chats by default) and **Windows/Linux** (adaptive multi-pane desktop layout, keyboard shortcuts, drag-and-drop).
- **Encrypted Media Handling:** Never write unencrypted attachments to shared/public temp folders without explicit user export; stream or decrypt into app-private cache/memory.
- **Quality Gates (run before finishing any Flutter task):**
  ```bash
  dart format --output=none --set-exit-if-changed .
  flutter analyze
  flutter test
  ```

---

## 6. Testing & Verification Expectations

- **Crypto & Protocol:** Every protocol message type needs round-trip serialization tests; every crypto primitive/flow needs unit tests including tamper/failure cases (wrong key, modified ciphertext, removed member cannot decrypt next epoch).
- **Server:** Integration tests against an in-memory or temporary SQLite database covering auth, invites, WebSocket fan-out, and blob upload/download.
- **Client Core:** End-to-end Rust tests spinning up `harmony-server` + two `harmony-core` instances exchanging E2EE DMs, Room messages, and encrypted files.
- **Never claim a task is done** until the relevant build, lint, and test commands actually pass and their output has been verified.

---

## 7. Documentation, ADRs & Git Hygiene

- **Keep docs alive:** When changing architecture, wire formats, crypto flows, or dependencies, update the corresponding `docs/*.md` file in the same change.
- **Record major decisions:** Significant architectural or stack changes require a new numbered ADR in `docs/adr/NNNN-short-title.md`.
- **Commits:** Use Conventional Commits (`feat(core): ...`, `fix(server): ...`, `docs(crypto): ...`, `chore(repo): ...`).
- **Never commit secrets:** Double-check `git status` and `git diff` to ensure `.env`, `*.db`, `*.keystore`, or private keys are never staged.
