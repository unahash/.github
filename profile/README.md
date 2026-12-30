# UNAHASH — Open, Verifiable Mining Software & Infrastructure

Open-source firmware, flashing tools, fleet companions, and protocol libraries engineered for auditability, cryptographic integrity, and safe deployment.

[![Website](https://img.shields.io/badge/web-unahash.com-18181b.svg)](https://unahash.com)
[![Docs](https://img.shields.io/badge/docs-docs.unahash.com-18181b.svg)](https://docs.unahash.com)
[![Releases](https://img.shields.io/badge/releases-releases.unahash.com-18181b.svg)](https://releases.unahash.com)
[![OCI Hub](https://img.shields.io/badge/hub-hub.unahash.com-18181b.svg)](https://hub.unahash.com)

---

## Engineering Principles

- **Memory-safe Rust** — shared protocol and contract crates target Rust `1.100+` with `#![forbid(unsafe_code)]` (isolating platform-specific Linux MTD `ioctl` paths with `#![deny(unsafe_op_in_unsafe_fn)]`).
- **Cryptographic release verification** — release catalogs (`catalog-v1.json`, `catalog-v2.json`, `unaflash.json`) and local `manual-NAND` archives fail closed unless backed by valid Ed25519 signatures and full SHA-256 digests.
- **Atomic NAND rollback safety** — controller flashing backs up live `mtd1` partitions, validates full readback SHA-256 digests, and rolls back automatically on write failure.
- **Open Stratum V2 transport** — canonical binary framing and `ext 0x5343` JSON extension messages with BIP 320 `version-rolling`, shared across embedded miners and LAN companion services.

## Ecosystem Architecture

```mermaid
flowchart LR
    REL["Signed Releases + Hub (releases.unahash.com / hub.unahash.com)"]
    FLASH["una-flash (Desktop / CLI / Android Installer)"]
    OS["una-os (Web UI, Backend, Runtime)"]
    AXE["una-axe (ESP32-S3 Firmware)"]
    CTL["una-control (LAN Fleet + SV2 Proxy)"]
    LIBS["una-libs (Contracts, SV2 ext 0x5343, MTD)"]

    REL -->|"Ed25519 signed catalog"| FLASH
    FLASH -->|"SSH atomic NAND / SD"| OS
    AXE <-->|"SV2 / HTTP LAN"| CTL
    LIBS -->|"una-libs crate"| OS
    LIBS -->|"una-sv2-wire crate"| AXE
    LIBS -->|"una-sv2-wire crate"| CTL
```

## Public Repositories

| Repository | Stack | License | Summary |
| --- | --- | --- | --- |
| [`unahash/una-os`](https://github.com/unahash/una-os) | Rust, Web | `AGPL-3.0-only` | Mining OS Web UI, telemetry backend, and on-device service supervisor (`una-ui`, `una-backend`, `una-runtime`). |
| [`unahash/una-flash`](https://github.com/unahash/una-flash) | Rust, Android | `AGPL-3.0-only` | Cross-platform installer and Ed25519 release verifier with pure-Rust SSH, atomic NAND flashing, and FAT32 SD recovery. |
| [`unahash/una-libs`](https://github.com/unahash/una-libs) | Rust | `MPL-2.0` | Shared JSON wire contracts, Stratum V2 (`ext 0x5343`), Equihash `(200, 9)` verifier, Stratum codecs, and Linux NAND MTD primitives. |
| [`unahash/una-axe`](https://github.com/unahash/una-axe) | Rust (ESP32-S3), Web | `GPL-3.0-or-later` | Bitaxe, NerdAxe, and NerdQAxe++ ESP32-S3 firmware plus the `una-control` LAN fleet and SV2 companion service. |

## Security & Licensing

| License | Applies To | Rationale |
| --- | --- | --- |
| `AGPL-3.0-only` | `una-os`, `una-flash` | End-user products and network-accessible OS services remain auditable and open. |
| `MPL-2.0` | `una-libs` | Permissive file-level copyleft so shared contracts and protocol codecs remain easy to integrate across projects. |
| `GPL-3.0-or-later` | `una-axe` | Preserves upstream license compatibility with `dvb-WarpAxe` (`dvb-projekt`). |

> [!NOTE]
> All firmware installers and release verifiers fail closed on missing or invalid signatures. Never disable verification in production deployments.

## Links

[Website](https://unahash.com) · [Documentation](https://docs.unahash.com) · [Releases](https://releases.unahash.com) · [OCI Hub](https://hub.unahash.com)
