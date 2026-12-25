# Harmony — Cryptography & Security Design

## 1. Threat Model

Harmony is designed under the assumption that **the network is untrusted** and **the self-hosted server could be compromised, misconfigured, or physically accessed by an attacker**.

### What Harmony Protects Against
- **Network eavesdroppers & MITM attackers** (public Wi-Fi, ISP, compromised routers).
- **Compromised server / stolen server disk** (attacker with full read access to the server's SQLite database and `blobs/` folder sees only authenticated ciphertext).
- **Removed or kicked members** (post-compromise security & forward secrecy: kicked members cannot decrypt future messages or voice frames; a compromised key today cannot decrypt past epochs).
- **Tampered messages or corrupted/swapped files** (all messages and blobs are cryptographically authenticated).
- **Unauthorized server signups** (invite-only registration enforced by the server).

### Honest Metadata Boundaries (Non-Goals for MVP)
Even with true E2EE, a self-hosted Delivery Service must know minimal routing metadata to deliver messages:
- Which `UserId`/`DeviceId` is connected, and which `ChannelId`s a device belongs to.
- Ciphertext timestamps, approximate payload sizes, and monotonic sequence numbers.
- *Mitigation:* All user-visible content (message text, reactions, edits, file names, MIME types, thumbnails, voice waveforms, Room/channel titles, avatars) is encrypted inside MLS or AEAD payloads—never stored in plaintext columns on the server.

---

## 2. Plain-English Summary of How Keys Work

1. **Every device generates its own secret identity key** on first launch. That private key never leaves the device.
2. **Every DM and Room channel has an encrypted group state** managed by **MLS (Messaging Layer Security, RFC 9420)**.
3. **Whenever someone joins or is kicked from a Room**, the group automatically rotates to a new **epoch** (a brand-new set of encryption keys) without the server ever learning the keys.
4. **Files, images, videos, and voice messages** are each encrypted with a unique, one-time random key on the sender's device before uploading. That one-time key is sent inside the MLS-encrypted chat message.
5. **Voice calls** are encrypted twice: once for transport (WebRTC DTLS-SRTP) and once end-to-end (**SFrame**) using a key derived from the voice channel's MLS epoch, so even the server's voice relay (SFU) cannot hear the audio.

---

## 3. Cryptographic Primitives & Standards

We strictly use **modern, standardized, audited Rust primitives**—never custom cryptography:

| Purpose | Primitive / Standard | Rust Crate |
| :--- | :--- | :--- |
| **Group & DM E2EE** | **MLS 1.0 (RFC 9420)** (`MLS_128_DHKEMX25519_CHACHA20POLY1305_SHA256_Ed25519`) | `openmls` + `openmls_rust_crypto` |
| **Device Identity & Auth** | **Ed25519** signatures | `ed25519-dalek` |
| **Attachment & Voice Note AEAD** | **XChaCha20-Poly1305** (192-bit random nonce, safe against nonce collisions) | `chacha20poly1305` |
| **Content Integrity** | **SHA-256** (verified before decryption/display) | `sha2` |
| **Voice Channel Media E2EE** | **SFrame (RFC 9605)** keyed via MLS `export_secret` | `harmony-crypto::sframe` (using `aes-gcm` / `chacha20poly1305` + `hkdf`) |
| **Password / Recovery KDF** | **Argon2id** (for optional local passphrase / account recovery key derivation) | `argon2` |
| **Transport Security** | **TLS 1.3** (HTTPS/WSS) & **DTLS-SRTP** (WebRTC) | `rustls` / `str0m` |
| **Local Database Encryption** | **SQLCipher** (AES-256-CBC + HMAC-SHA512) | `rusqlite` (`bundled-sqlcipher`) |
| **Secret Memory Hygiene** | Automatic zeroization on drop | `zeroize` |

---

## 4. Key Hierarchy & Device Lifecycle

```mermaid
flowchart TD
    USER["UserId (Logical Account)"] --> DEV1["Device 1 (Android Phone)"]
    USER --> DEV2["Device 2 (Future: Linux/Windows PC)"]

    DEV1 --> IDKEY["Ed25519 Device Signing Key\n(Stored in OS Keystore / SQLCipher)"]
    DEV1 --> KPS["Pre-uploaded MLS KeyPackages\n(Single-use public init keys on server)"]
    DEV1 --> MLS["MLS Leaf Nodes\n(1 per DM / Channel)"]
    MLS --> MSG["Application Message Keys\n(Per-message ratchet)"]
    MLS --> SFRAME["SFrame Voice Epoch Key\n(MLS export_secret)"]
```

### Onboarding & Key Verification
1. Admin generates a single-use **invite token** on `harmony-server`.
2. Client creates a new account using the invite token, generates an **Ed25519 device keypair**, registers its `DeviceId` + public key, and uploads a batch of single-use **MLS KeyPackages** (replenished automatically when low).
3. Devices authenticate to `harmony-server` via signed Ed25519 challenge-response (yielding short-lived session tokens), eliminating the need to send reusable static passwords over the wire.
4. Users can compare **Safety Numbers / Key Fingerprints** (human-readable hash of both users' Ed25519 identity public keys) out-of-band to verify against a malicious server impersonating a friend.

---

## 5. MLS Group Operations & Consistency

Because MLS is stateful and epoch-based:
- **1:1 DMs** are initialized as a 2-member MLS group (creator + peer's `KeyPackage`).
- **Room Text & Voice Channels** are MLS groups containing all member devices of that Room/Channel.
- **Atomic Commit Ordering:** When a client adds a member, removes a member, or performs a key update, it sends an MLS **Commit** tagged with `expected_epoch`. `harmony-server` accepts the commit **only if** `expected_epoch == current_epoch` inside a single SQLite transaction, increments `current_epoch`, and broadcasts the commit to all members. If another commit raced ahead, the server returns `409 Conflict` and the client re-applies its operation on the new epoch.

---

## 6. Attachment & Voice Message Encryption

To support large files and smooth streaming without loading huge files into RAM:
1. Generate a random 32-byte `file_key` and 24-byte `base_nonce` using the OS CSPRNG.
2. Encrypt the file in fixed-size chunks (e.g., 64 KiB) using `XChaCha20-Poly1305` (or STREAM construction with per-chunk counter + final-chunk flag to prevent truncation or chunk reordering).
3. Compute `ciphertext_sha256` over the encrypted stream.
4. Upload the encrypted blob to `harmony-server` (`POST /v1/blobs`).
5. Include the following descriptor inside the **MLS-encrypted chat message**:
   ```json
   {
     "blob_id": "01J...",
     "file_key_b64": "...",
     "nonce_b64": "...",
     "ciphertext_sha256": "...",
     "plaintext_size": 184320,
     "mime_type": "audio/ogg; codecs=opus",
     "file_name": "voice_note.ogg",
     "media_meta": {
       "duration_ms": 14200,
       "waveform": [12, 34, 78, 91, 45]
     }
   }
   ```
6. **Thumbnails** (for images/videos) are encrypted the same way (or inlined directly inside the MLS payload if <= 8 KiB) so the server never sees image previews.

---

## 7. Local At-Rest Security on Client Devices

- **Local Database:** All decrypted message history, contact lists, and MLS private key material are stored in a **SQLCipher**-encrypted SQLite database inside the app's private data directory.
- **Database Encryption Key (DEK):** A random 256-bit key generated on first run and stored in the platform's hardware-backed/OS secure vault:
  - **Android:** Android Keystore (via secure storage bridge)
  - **Windows:** Windows Credential Manager / DPAPI
  - **Linux:** Secret Service API (`libsecret` / KWallet) with optional passphrase fallback on headless/minimal desktops.
- **Decrypted Media Cache:** Cached thumbnails and downloaded files are kept in app-private storage (encrypted or memory-buffered for rendering) and wiped cleanly on logout.
