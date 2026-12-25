# Harmony — Technology Stack & Crate Plan

This document details the approved libraries, Rust crates, Flutter packages, and deployment tools for Harmony, along with the engineering rationale behind each choice.

---

## 1. Rust Workspace Crates (`crates/`)

### 1.1 Shared Protocol (`harmony-protocol`)
| Crate | Purpose | Rationale |
| :--- | :--- | :--- |
| `serde` | Serialization framework | Universal Rust standard across JSON and binary formats. |
| `serde_json` | REST DTOs & readable debug payloads | Easy debugging and forward-compatible optional fields. |
| `postcard` or `prost` | Compact binary framing for encrypted MLS payloads | Small wire overhead for mobile data and voice/chat framing. |
| `uuid` (v7) / `ulid` | Time-ordered globally unique IDs | Sortable IDs (`MessageId`, `RoomId`, `ChannelId`, `BlobId`) with great SQLite B-tree locality. |
| `thiserror` | Structured protocol errors | Clean, typed error enums with zero boilerplate. |

### 1.2 Cryptography (`harmony-crypto`)
| Crate | Purpose | Rationale |
| :--- | :--- | :--- |
| `openmls` + `openmls_rust_crypto` | MLS 1.0 (RFC 9420) E2EE engine | Mature, spec-compliant Rust implementation for scalable group & DM E2EE with forward secrecy and post-compromise security. |
| `chacha20poly1305` | `XChaCha20-Poly1305` AEAD for blobs & voice notes | Fast in software (great on ARM phones & old laptops without AES-NI) and 192-bit nonces eliminate nonce-reuse hazards. |
| `ed25519-dalek` | Device identity & auth signatures | Fast, audited, small keys & signatures. |
| `argon2` | Argon2id password/recovery KDF | Modern memory-hard KDF for optional passphrases/backups. |
| `sha2` + `hkdf` | Content hashing & SFrame key derivation | Standard RustCrypto primitives. |
| `zeroize` | Memory wiping for secrets | Prevents key material lingering in RAM after drop. |
| `subtle` | Constant-time equality checks | Prevents timing side channels on auth/MAC checks. |
| `rand` / `rand_core` | OS CSPRNG (`OsRng`) | Cryptographically secure randomness. |

### 1.3 Shared Client Core (`harmony-core`) & Bridge (`harmony-ffi`)
| Crate | Purpose | Rationale |
| :--- | :--- | :--- |
| `tokio` | Async runtime | Powers networking, sync loops, and media tasks seamlessly across Android, Windows, and Linux. |
| `reqwest` + `rustls` | HTTPS REST & chunked blob upload/download | Pure-Rust TLS 1.3 (`rustls`) avoids painful OpenSSL cross-compilation for Android NDK and Windows. |
| `tokio-tungstenite` (`rustls`) | Persistent WebSocket client | Real-time message delivery, presence, and voice signaling. |
| `rusqlite` (`bundled-sqlcipher`) | Encrypted local SQLite DB + FTS5 local search | Battle-tested encrypted on-device storage with instant offline full-text search. |
| `image` + `blurhash` | Local thumbnail & BlurHash generation | Generates encrypted previews on-device before upload—server never sees plaintext images. |
| `audiopus` / `opus` | Opus voice message & voice call audio codec | Industry-standard low-bitrate, high-clarity voice codec. |
| `str0m` | Client WebRTC stack (sans-IO) | Clean, pure-Rust WebRTC engine that integrates directly with our SFrame E2EE layer without heavy C++ libwebrtc builds. |
| `flutter_rust_bridge` | Rust ↔ Dart FFI codegen | First-class async Rust-to-Dart bindings, zero-copy byte buffers, and reactive `StreamSink` support across Android, Windows, and Linux. |
| `tracing` | Structured diagnostics | Unified logging across core and server (with strict redaction of sensitive fields). |

### 1.4 Self-Hosted Server (`harmony-server`)
| Crate | Purpose | Rationale |
| :--- | :--- | :--- |
| `axum` | HTTP REST + WebSocket framework | Ergonomic, fast, modular, backed by the Tokio/Tower ecosystem. |
| `tower` + `tower-http` | Middleware (rate limits, request size limits, tracing, timeouts) | Production hardening out of the box. |
| `sqlx` (`sqlite`, `runtime-tokio`) | Async SQLite (WAL) with compile-time checked SQL & migrations | Zero external DB daemon on an old laptop; easy to add a `postgres` backend behind `ServerStore` later. |
| `str0m` | Embedded WebRTC SFU | Lightweight, single-binary voice routing directly inside `harmony-server` with tiny memory footprint. |
| `figment` or `config` | TOML + environment variable config | Clean self-hosting configuration for systemd and Docker. |
| `tracing-subscriber` | Structured JSON / pretty server logs | Easy troubleshooting on a home server. |
| `anyhow` | Binary-level error reporting | Clean top-level startup/shutdown error context. |

---

## 2. Flutter / Dart Client Stack (`clients/flutter/`)

| Package / Tool | Target Platforms | Purpose & Rationale |
| :--- | :--- | :--- |
| **Flutter 3.x (Dart 3.x)** | Android, Windows, Linux | Single codebase compiling to native ARM/x86 machine code with smooth 60/120fps rendering and smaller desktop footprint than Electron/JVM. |
| `flutter_rust_bridge` | Android, Windows, Linux | Generated Dart bindings calling `harmony-ffi` (async futures + reactive event streams). |
| `flutter_riverpod` | All | Predictable, testable state management consuming Rust event streams. |
| `go_router` | All | Declarative, deep-linkable navigation supporting adaptive mobile/desktop layouts. |
| `flutter_secure_storage` | Android, Windows, Linux | Stores the local SQLCipher database key in Android Keystore, Windows Credential Manager, or Linux Secret Service. |
| `media_kit` + `media_kit_video` | Android, Windows, Linux | Consistent cross-platform video & audio playback across Android, Windows, and Linux (avoids fragmented desktop video plugins). |
| `record` | Android, Windows, Linux | Cross-platform microphone capture for voice messages (feeds PCM/Opus to `harmony-core` for waveform & encryption). |
| `file_picker` / `image_picker` | Android, Windows, Linux | Native file and gallery selection for encrypted uploads. |
| `flutter_blurhash` | All | Smooth placeholder rendering while encrypted images decrypt/download. |

> [!NOTE]
> **Audio/Voice Architecture Choice:** Real-time voice channel audio I/O (microphone capture + speaker playback) can be driven natively in Rust (`cpal` on Windows/Linux + Oboe/AudioRecord on Android via `harmony-core`) so the entire WebRTC + Opus + SFrame pipeline lives in one place without Dart GC jitter. We will validate Android foreground-service audio integration early in the voice milestone.

---

## 3. Self-Hosting & Deployment Stack (Old Laptop / Home Server)

- **Runtime Options:**
  - **Native Linux binary + `systemd` unit** (lowest overhead on an old laptop running Debian/Ubuntu/Fedora/Arch).
  - **Docker / `docker-compose.yml`** (optional single-container setup with a mounted `./data` volume for SQLite + `blobs/`).
- **Networking & TLS:**
  - **Tailscale / WireGuard** (recommended for personal/friend servers: zero public ports exposed, effortless NAT traversal even on home ISP networks).
  - **Caddy** reverse proxy (if exposing via a custom domain: automatic HTTPS/TLS 1.3 renewal in 5 lines of config).
- **Backups:**
  - Single `./data` folder containing `harmony.db` (SQLite) and `blobs/`—easily backed up via `rsync`, `restic`, or `borg` (and everything inside is already end-to-end encrypted!).
