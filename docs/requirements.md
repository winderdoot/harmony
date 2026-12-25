# Harmony — Product & Functional Requirements

## 1. Vision & Product Philosophy

**Harmony** is a personal, self-hosted, end-to-end encrypted (E2EE) communication platform built for small-to-medium private communities, friend groups, and families.

- **Privacy by Architecture:** Every user-generated payload—messages, DMs, Room channels, images, videos, files, voice notes, profile avatars, and voice calls—is encrypted end-to-end on the user's device. The self-hosted server is a zero-knowledge relay and ciphertext store.
- **Lighter & More Intuitive on Mobile than Discord:** Discord's multi-layered server/category/channel chrome feels heavy on a phone. Harmony's **Rooms** default to a clean, immediate group chat and only reveal extra channels when a Room actually uses them.
- **Cross-Platform Parity:** Runs natively on **Android**, **Windows**, and **Linux**, adapting cleanly from a thumb-friendly mobile layout to a fast multi-pane desktop layout.
- **Evolving Product, Not a Throwaway Demo:** Architecture, schemas, and protocol versioning are designed from day one to grow cleanly into multi-device synchronization, video/screen sharing, and custom community features without rewrites.

---

## 2. Target Environment & Personas

- **Host / Admin:** Runs `harmony-server` on personal hardware (initially tested on an **old laptop**; also suited for a mini PC, Raspberry Pi, or home server). Wants simple setup, low RAM/CPU overhead, zero external database daemons by default, and easy backups.
- **Everyday Member (Mobile & Desktop):** Uses Harmony on an Android phone on the go and on a Windows or Linux PC at home for chatting, sharing media, sending voice notes, and hopping into voice channels.

---

## 3. MVP Functional Requirements

### 3.1 Personal Direct Messages (Signal-like DMs)
- **1:1 E2EE Conversations:** Start a private, end-to-end encrypted direct message with any member on the server.
- **Chat UX:**
  - Clean, fast message timeline with date dividers and message grouping.
  - Replies (quoting a specific message), emoji reactions, message editing (with edited indicator), and message deletion (propagated as an encrypted tombstone).
  - Real-time typing indicators and online/offline presence (optional/toggleable).
  - Unread badge counts and last-read scroll markers.
  - Local, instant full-text search across decrypted history stored on-device.

### 3.2 Basic Account & Server Configuration
- **Invite-Only Onboarding:** Server admin generates single-use or time-limited invite codes; new users register using an invite code so strangers cannot join a private server.
- **Server Connection Config:** Configure and switch the target self-hosted server URL (supporting HTTPS/WSS or private mesh addresses like Tailscale/WireGuard).
- **Account Profile:**
  - Display name, optional handle/username, optional short bio/status.
  - Profile avatar (uploaded as an encrypted blob).
- **Device & Security Settings:**
  - View current device name and identity key fingerprint (for out-of-band verification with friends).
  - Basic notification, audio input/output device selection (desktop), and theme (light/dark/system) preferences.
  - Clean account/device model separating `UserId` from `DeviceId` so multi-device linking can be added cleanly post-MVP.

### 3.3 Rooms (Lighter, Mobile-First Discord Servers)
- **Progressive Complexity (Group Chat by Default):**
  - Creating a **Room** immediately creates a single implicit primary text channel.
  - When a Room only has its default text channel, the UI presents it like a **clean group chat**—no empty channel list or cluttered sidebar on mobile.
  - As soon as additional text channels or voice channels are added, a lightweight channel switcher (slide-over drawer/sheet on mobile, compact sidebar on desktop) appears smoothly.
- **Text Channels:**
  - Create, rename, reorder, and delete text channels inside a Room.
  - Full E2EE messaging with the same rich features as DMs (replies, reactions, media, voice messages, edits/deletes).
- **Voice Channels:**
  - Create and join low-latency E2EE voice channels inside a Room.
  - Clear active-speaker indicators, mute/unmute, deafen, and quick leave controls.
  - Mobile-friendly persistent mini voice bar (allowing you to browse text chats while staying in a voice channel) + Android foreground service so calls stay alive when the screen locks.
  - Desktop audio device picker (microphone/output) and push-to-talk / voice-activity detection.
- **Room Administration (MVP):**
  - Invite members to a Room (from server members or via Room invite).
  - Basic roles: **Owner**, **Admin**, **Member**.
  - Kick/remove member (automatically triggers MLS key rotation so the removed member cannot decrypt future messages or voice frames).

### 3.4 Rich Chat Conveniences & Media Experience
- **Encrypted File Uploads:**
  - Upload and download arbitrary files with client-side streaming/chunked encryption (`XChaCha20-Poly1305`) and progress indicators.
  - Configurable server-side max upload size (e.g., 50–100 MB default, tunable by host).
  - Safe local caching (decrypted files stay in app-private storage or memory unless explicitly exported/saved by the user).
- **Pretty Image & Video Display:**
  - Inline image rendering with rounded corners, responsive grids for multi-image messages, and smooth zoomable full-screen lightbox viewer.
  - Encrypted low-res thumbnail + image dimensions + BlurHash carried inside the encrypted message metadata so timelines render with **zero layout jump** before full media downloads.
  - Inline video preview card with thumbnail, duration badge, and smooth in-app video player (play/pause, seek, mute, fullscreen).
- **Voice Messages & Polished Player:**
  - Intuitive recording UX: press-and-hold or lock-to-record, slide-to-cancel, live recording timer and amplitude meter.
  - Compressed with **Opus** for tiny file sizes and crisp voice quality.
  - Precomputed waveform amplitude bars (~32–64 samples) and duration stored inside the encrypted message metadata.
  - Clean inline voice message player: play/pause button, interactive scrubbing along the waveform, elapsed/total duration, and playback speed toggle (`1x`, `1.5x`, `2x`).

---

## 4. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Security & Privacy** | Zero-knowledge server for all message contents, attachments, voice notes, and voice media. Forward secrecy and post-compromise security via MLS (RFC 9420). Secrets zeroized in memory; never logged. |
| **Self-Hosting Footprint** | `harmony-server` must run comfortably on an **old laptop** (e.g., 2 CPU cores, 2–4 GB RAM, spinning HDD or SSD) with low idle CPU (<2%) and modest RAM (<150 MB idle). Zero external DB setup required (embedded SQLite WAL). |
| **Offline-First & Resilience** | Local encrypted message & metadata cache on client devices. Instant startup showing cached chats, automatic WebSocket reconnection with exponential backoff, and outbox retry queue for messages composed offline. |
| **Platform Parity** | First-class support for **Android**, **Windows**, and **Linux** from a single Flutter UI + shared Rust core codebase. |
| **Maintainability** | Strict crate boundaries, versioned wire protocol (`v1`), automated lint/test gates, and living ADRs in `docs/adr/`. |

---

## 5. Out of Scope for MVP (Planned Post-MVP Roadmap)

These features are explicitly deferred from MVP, while being accounted for in the architecture so they do not require rewrites:

1. **Multi-Device Synchronization (Phase 2 Priority):**
   - QR-code device linking & cryptographic device verification.
   - Automatic addition of a user's new device as a new MLS leaf node across all DMs and Rooms.
   - Encrypted history transfer between devices (device-to-device or ephemeral encrypted server transfer blob).
2. **Video Calling & Screen Sharing:** Extending the embedded `str0m` SFU + SFrame pipeline from voice-only to camera video and desktop screen share.
3. **Privacy-Preserving Push Notifications:** Wake-up-only pings via UnifiedPush / FCM (zero message content in push payload; client wakes up, fetches, and decrypts locally).
4. **Custom Community Widgets:** Encrypted structured message extensions (polls, shared to-do lists, watch-party sync, custom soundboards).
5. **Multi-Server Client Support:** Connecting a single client app to multiple independent self-hosted Harmony servers.
6. **Optional PostgreSQL Backend:** Plugging a `PostgresStore` implementation into `harmony-server`'s `ServerStore` trait for larger deployments.
