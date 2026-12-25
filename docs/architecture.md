# Harmony — System Architecture

## 1. Architectural Overview

Harmony uses a **Shared Rust Core + Thin Cross-Platform UI** architecture paired with a **Zero-Knowledge Self-Hosted Rust Server**.

- **All security-critical and stateful logic lives in Rust** (`harmony-protocol`, `harmony-crypto`, `harmony-core`).
- **Flutter / Dart** (`clients/flutter`) focuses exclusively on delivering a smooth, native-feeling UI across **Android, Windows, and Linux**, communicating with Rust via `flutter_rust_bridge` (`harmony-ffi`).
- **`harmony-server`** is a lightweight, single-binary Rust service designed to run comfortably on an **old laptop** or home server with embedded SQLite (WAL mode) and local encrypted blob storage.

```mermaid
flowchart LR
    subgraph Client["Client App (Android / Windows / Linux)"]
        UI["Flutter UI (Riverpod + Adaptive Shell)"]
        FFI["harmony-ffi (flutter_rust_bridge)"]
        CORE["harmony-core"]
        LOCALDB[("SQLCipher Local DB\n(Decrypted History + MLS State)")]
        CACHE[("App-Private Encrypted\nMedia Cache")]
        CRYPTO["harmony-crypto\n(OpenMLS + AEAD + SFrame)"]

        UI <-->|"Commands & Event Streams"| FFI
        FFI <--> CORE
        CORE <--> CRYPTO
        CORE <--> LOCALDB
        CORE <--> CACHE
    end

    subgraph Server["Self-Hosted harmony-server (Old Laptop / Home Server)"]
        GW["Axum HTTP + WebSocket Gateway"]
        AUTH["Invite & Device Auth"]
        HUB["Realtime Event & Presence Hub"]
        SFU["Embedded WebRTC SFU (str0m)"]
        DB[("SQLite (WAL)\nCiphertext & Routing Only")]
        BLOBS[("Content-Addressed\nEncrypted Blob Store")]

        GW --> AUTH
        GW --> HUB
        GW --> DB
        GW --> BLOBS
    end

    CORE <-->|"HTTPS / WSS (TLS 1.3)"| GW
    CORE <-->|"WebRTC DTLS-SRTP + SFrame"| SFU
```

---

## 2. Domain Model: DMs & Progressive Rooms

A core UX goal of Harmony is feeling **lighter and more intuitive on mobile than Discord**, while supporting structured text and voice channels when a group grows.

### Unified Conversation Abstraction
Under the hood, every encrypted chat surface is backed by an **MLS Group** (`MlsGroupId`):

| User-Facing Concept | Underlying Model | UI Presentation |
| :--- | :--- | :--- |
| **Personal DM** | `Conversation::Direct` — 1:1 MLS group between User A's device(s) and User B's device(s). | Appears in the primary DMs / Chats list (Signal-like). |
| **Simple Room (Default)** | `Room` containing **1 implicit default `Channel::Text`** (backed by an MLS group). | Opens directly into the chat timeline like a **group chat**—no heavy channel sidebar. |
| **Expanded Room** | `Room` containing **2+ channels** (`Channel::Text` and/or `Channel::Voice`). | Smoothly reveals a lightweight channel drawer/sheet on mobile (or compact sidebar on desktop). |

- **Metadata Privacy:** Room names, icons, channel names, and topics are stored as encrypted Room metadata (using a Room-level MLS group or encrypted state message) so the server only needs opaque IDs (`RoomId`, `ChannelId`), membership routing tables, and role permissions to enforce access control.

---

## 3. Key Data Flows

### 3.1 Sending & Receiving an E2EE Message

```mermaid
sequenceDiagram
    participant AliceUI as Alice (Flutter)
    participant AliceCore as Alice (harmony-core)
    participant Server as harmony-server (Zero-Knowledge)
    participant BobCore as Bob (harmony-core)
    participant BobUI as Bob (Flutter)

    AliceUI->>AliceCore: sendMessage(channel_id, text)
    AliceCore->>AliceCore: Serialize MessagePayload & encrypt via OpenMLS
    AliceCore->>AliceCore: Persist optimistically in local SQLCipher DB
    AliceCore->>Server: WS SendEnvelope(channel_id, epoch, ciphertext)
    Server->>Server: Verify device auth & channel membership
    Server->>Server: Assign monotonic sequence_id & store ciphertext in SQLite
    Server-->>AliceCore: WS Ack(message_id, sequence_id)
    Server-->>BobCore: WS DeliverEnvelope(channel_id, sequence_id, ciphertext)
    BobCore->>BobCore: OpenMLS decrypt & verify sender leaf
    BobCore->>BobCore: Persist plaintext in Bob's local SQLCipher DB
    BobCore-->>BobUI: EventStream(MessageReceived)
```

### 3.2 Encrypted Image, Video, or Voice Message Upload

Attachments and voice notes are **never** uploaded in plaintext and **never** rely on server-side thumbnailing or transcoding:

1. **Client Pre-Processing (`harmony-core`):**
   - For **images/videos**: compute dimensions, BlurHash, and a compact preview thumbnail locally.
   - For **voice messages**: encode audio to **Opus** and compute ~48 normalized waveform amplitude bars + duration locally.
2. **Client-Side Encryption:**
   - Generate a fresh random 256-bit key (`file_key`) and nonce.
   - Stream-encrypt the file (and thumbnail, if present) using `XChaCha20-Poly1305` and compute the `sha256` hash of the ciphertext.
3. **Upload Ciphertext Blob:**
   - Upload ciphertext chunks via HTTPS `POST /v1/blobs` (resumable/chunked for large files). Server returns `blob_id` and stores only opaque encrypted bytes on disk.
4. **Send Encrypted Reference:**
   - Pack `blob_id`, `file_key`, `nonce`, `sha256`, `mime_type`, `size_bytes`, plus thumbnail/BlurHash/waveform metadata inside an **MLS-encrypted `MessagePayload`** and send it through the normal chat flow.
5. **Receive & Render:**
   - Recipient decrypts the message, immediately renders the placeholder/BlurHash/waveform with zero layout shift, fetches the ciphertext blob on demand, verifies `sha256`, decrypts in Rust, and streams/renders it in Flutter.

### 3.3 Voice Channel Flow (Embedded SFU + SFrame E2EE)

```mermaid
sequenceDiagram
    participant ClientA as Client A (harmony-core)
    participant Server as harmony-server (WS + str0m SFU)
    participant ClientB as Client B (harmony-core)

    ClientA->>Server: WS VoiceJoin(channel_id)
    Server-->>ClientA: WS VoicePeers + SDP Offer/Answer via str0m
    ClientA->>ClientA: Derive SFrame media key from Channel MLS epoch
    ClientA->>Server: WebRTC Audio (DTLS-SRTP wrapping SFrame-encrypted Opus frames)
    Server->>ClientB: Forward SFrame-encrypted Opus frames (SFU cannot decrypt audio)
    ClientB->>ClientB: Unwrap SFrame using Channel MLS epoch key & play audio
```

- **Why an embedded SFU (`str0m`)?** Running a lightweight Selective Forwarding Unit directly inside `harmony-server` keeps deployment to a **single binary** on an old laptop—no external LiveKit/mediasoup cluster required—while scaling far better than peer-to-peer mesh for rooms with 3–20+ voice participants.

---

## 4. Self-Hosted Server Architecture (`harmony-server`)

Designed specifically for reliable operation on an **old laptop** or home server:

- **Single Binary & Low Footprint:** Written in Rust (`axum` + `tokio`), idling at minimal RAM/CPU.
- **SQLite (WAL Mode) behind `ServerStore` Trait:**
  - Zero external database daemon to install or tune.
  - Easy single-file backups (`sqlite3 .backup` or copying WAL-checkpointed DB + `blobs/` directory).
  - All queries sit behind an async `ServerStore` trait so a `PostgresStore` can be swapped in later without touching business logic.
- **Content-Addressed Encrypted Blob Store:**
  - Blobs stored under `data/blobs/<xx>/<yy>/<blob_id>` to avoid filesystem directory bloat.
  - Reference-counted with periodic garbage collection for deleted/expired blobs.
- **Strict Ordering for MLS Commits:**
  - MLS requires all members of a group to process group state changes (Commits: adding/removing members, key updates) in the **exact same order**.
  - `harmony-server` acts as the **Delivery Service (DS)**, assigning a strictly monotonic `epoch` / `sequence_id` per channel using a lightweight SQLite transaction, rejecting stale-epoch commits so clients cleanly retry against the latest epoch.
- **Networking Options for Personal Hardware:**
  - **Option A (Zero Open Ports — Recommended for Home/Old Laptop):** Run behind **Tailscale** or **WireGuard** so only your private mesh devices can even reach the server.
  - **Option B (Public Domain):** Run behind **Caddy** for automatic Let's Encrypt TLS 1.3 certificates.

---

## 5. Multi-Device Readiness (Designed In From Day One)

Although multi-device synchronization is scheduled for Phase 2, the MVP architecture avoids every classic single-device trap:

1. **Identity Separation:** Every account has a logical `UserId` and one or more registered `DeviceId`s, each with its own Ed25519 signing keypair and MLS credential.
2. **Per-Device MLS Leaf Nodes:** Each device joins MLS groups as its own leaf node. Adding a second device (e.g., linking a Windows PC to an Android phone) simply adds the new device's `KeyPackage` to the user's existing MLS groups—no shared private key copying across devices is required for live messaging.
3. **Clean Phase 2 History Transfer Hook:** Because local history is stored in structured SQLCipher tables indexed by `(channel_id, sequence_id)`, Phase 2 QR-code device linking will simply establish an ephemeral E2EE transfer channel between the existing device and new device to export/import historical messages.
