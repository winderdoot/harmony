# Harmony — Repository Structure & Engineering Blueprint

Harmony is organized as a **monorepo** containing the Rust workspace (shared protocol, cryptography, client core, FFI bridge, and self-hosted server), the Flutter cross-platform client, deployment templates, and living engineering documentation.

Keeping server, shared protocol, client core, and UI in one repository ensures wire protocol changes, crypto upgrades, and FFI bindings evolve atomically with zero version drift.

---

## 1. Directory Layout

```text
harmony/
├── AGENTS.md                        # Consistent rules for AI coding assistants (Claude & Gemini)
├── LICENSE                          # Apache License 2.0
├── README.md                        # Project overview & quick links
├── Cargo.toml                       # [Phase 1] Root Rust workspace manifest
├── Cargo.lock                       # [Phase 1] Committed for reproducible builds
├── .editorconfig                    # Cross-editor formatting defaults
├── .gitattributes                   # LF normalization & binary handling
├── .gitignore                       # Rust, Flutter, Android, secrets & local DB ignores
│
├── crates/                          # Rust workspace crates
│   ├── harmony-protocol/            # Pure wire types, envelopes, versioning, serialization
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── ids.rs               # Strongly-typed UserId, DeviceId, RoomId, ChannelId, MessageId
│   │       ├── envelope.rs          # Versioned wire envelopes & WS frames
│   │       ├── payload.rs           # Decrypted message payloads (text, media, voice note, reaction, edit)
│   │       ├── api.rs               # REST request/response DTOs
│   │       └── signaling.rs         # WebRTC SDP/ICE & voice state signaling DTOs
│   │
│   ├── harmony-crypto/              # Zero-I/O E2EE engine
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── identity.rs          # Ed25519 device/user keys & fingerprints
│   │       ├── mls.rs               # OpenMLS (RFC 9420) group/DM state machine wrapper
│   │       ├── blob.rs              # XChaCha20-Poly1305 streaming/chunked attachment AEAD + SHA-256
│   │       ├── sframe.rs            # SFrame media frame encryption keyed from MLS epoch
│   │       └── error.rs             # Structured CryptoError (thiserror)
│   │
│   ├── harmony-core/                # Shared client domain engine (used by Android/Windows/Linux)
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── client.rs            # Top-level HarmonyClient facade & lifecycle
│   │       ├── storage/             # Encrypted local SQLite (SQLCipher) DB & migrations
│   │       ├── transport/           # HTTP REST client + auto-reconnecting WebSocket client
│   │       ├── sync/                # Message outbox, MLS commit ordering, offline catch-up
│   │       ├── media/               # Encrypted upload/download, thumbnail/blurhash, Opus voice pipeline
│   │       ├── voice/               # Client WebRTC + SFrame voice session manager
│   │       └── events.rs            # Reactive UI event stream
│   │
│   ├── harmony-ffi/                 # Thin flutter_rust_bridge adapter (Rust -> Dart)
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       └── api/                 # Clean, UI-oriented FFI functions & stream structs
│   │
│   └── harmony-server/              # Self-hosted Rust server binary
│       ├── Cargo.toml
│       ├── migrations/              # SQLite (sqlx) schema migrations
│       └── src/
│           ├── main.rs              # Entrypoint, config loading, graceful shutdown
│           ├── config.rs            # Env / TOML server configuration
│           ├── auth/                # Invite codes, device auth, session/JWT verification
│           ├── api/                 # Axum REST routers (accounts, rooms, channels, blobs, key packages)
│           ├── ws/                  # WebSocket gateway, presence, fan-out hub
│           ├── storage/             # ServerStore trait + SqliteStore implementation
│           ├── blobs/               # Content-addressed local encrypted blob store
│           └── sfu/                 # Embedded WebRTC SFU (str0m) for voice channels
│
├── clients/
│   └── flutter/                     # Cross-platform Flutter/Dart client (Android, Windows, Linux)
│       ├── pubspec.yaml
│       ├── lib/
│       │   ├── main.dart
│       │   ├── app/                 # Theme, routing (go_router), adaptive shell
│       │   ├── bridge/              # Generated flutter_rust_bridge Dart bindings
│       │   ├── state/               # Riverpod providers wrapping harmony-ffi streams
│       │   └── features/
│       │       ├── onboarding/      # Server URL, invite signup, device setup
│       │       ├── home/            # Adaptive mobile/desktop navigation (DMs + Rooms)
│       │       ├── chat/            # Shared timeline, composer, replies, reactions, search
│       │       ├── rooms/           # Group-chat default view, channel drawer, room settings
│       │       ├── media/           # Image grid, lightbox viewer, video player, file cards
│       │       ├── voice_notes/     # Hold/lock recorder & inline waveform player
│       │       ├── voice_call/      # Voice channel stage, mini bar, device picker
│       │       └── settings/        # Profile, encrypted avatar, device fingerprint, theme
│       ├── android/                 # Android manifest, foreground service for voice calls
│       ├── linux/                   # Linux desktop runner & packaging
│       └── windows/                 # Windows desktop runner & packaging
│
├── deploy/                          # Self-hosting deployment templates (old laptop / home server)
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── harmony-server.service       # systemd unit file
│   ├── Caddyfile.example            # Automatic HTTPS reverse proxy example
│   └── harmony.example.toml         # Annotated server configuration template
│
├── docs/                            # Living engineering & product documentation
│   ├── requirements.md
│   ├── repository-structure.md
│   ├── architecture.md
│   ├── cryptography.md
│   ├── tech-stack.md
│   └── adr/
│       └── 0001-architecture-and-stack.md
│
└── .github/
    └── workflows/                   # [Phase 1] CI pipelines (Rust fmt/clippy/test, Flutter analyze/test)
```

---

## 2. Crate Dependency Graph

Strict unidirectional dependencies prevent circular coupling and guarantee that the server can never accidentally link client crypto keys or UI concerns.

```mermaid
flowchart TD
    FLUTTER["clients/flutter (Dart UI)"] --> FFI["harmony-ffi"]
    FFI --> CORE["harmony-core"]
    CORE --> CRYPTO["harmony-crypto"]
    CORE --> PROTO["harmony-protocol"]
    CRYPTO --> PROTO
    SERVER["harmony-server"] --> PROTO

    style PROTO fill:#2d5a27,color:#fff
    style CRYPTO fill:#7a2e2e,color:#fff
    style SERVER fill:#2c4a70,color:#fff
    style FLUTTER fill:#1f6f8b,color:#fff
```

### Boundary Rules
- **`harmony-protocol`** has **zero** internal crate dependencies and **zero** I/O dependencies.
- **`harmony-crypto`** depends **only** on `harmony-protocol` and audited cryptography crates. It performs no network or filesystem I/O directly (storage is injected via traits).
- **`harmony-server`** depends **only** on `harmony-protocol`. It never imports `harmony-crypto`'s client decryption logic—it only stores and routes opaque MLS/AEAD ciphertexts and verifies authentication signatures.
- **`harmony-ffi`** is a thin translation layer converting `harmony-core` types into `flutter_rust_bridge`-friendly DTOs and streams.

---

## 3. Testing Pyramid

| Layer | Scope | Tooling |
| :--- | :--- | :--- |
| **Protocol Unit Tests** | Serialization round-trips, backward-compatible envelope parsing, ID validation. | `cargo test -p harmony-protocol` |
| **Crypto Unit & Property Tests** | MLS group creation, add/remove member epoch isolation, AEAD tamper detection, SFrame encrypt/decrypt, zeroization checks. | `cargo test -p harmony-crypto` |
| **Server Integration Tests** | Ephemeral SQLite DB per test; tests invite flow, auth, WS fan-out, MLS delivery ordering, blob upload/download limits. | `cargo test -p harmony-server` |
| **End-to-End Rust Tests** | Spins up an in-process `harmony-server` + multiple `harmony-core` clients exchanging E2EE DMs, Room messages, and encrypted files. | `cargo test --workspace` |
| **Flutter Widget & State Tests** | Adaptive mobile/desktop layout checks, chat timeline rendering, voice note player state transitions (mocked FFI). | `flutter test` |

---

## 4. CI/CD Blueprint (Phase 1 Setup)

Every pull request and push to `main` will enforce:
1. **Rust:** `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, and `cargo deny check` (license & advisory auditing).
2. **Flutter / Dart:** `dart format --output=none --set-exit-if-changed .`, `flutter analyze`, `flutter test`.
3. **Cross-Platform Builds:** Compile checks for Linux, Windows, and Android targets to catch platform-specific FFI or plugin regressions early.
