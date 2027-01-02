<p align="center">
  <img alt="UNAHASH — Open, Verifiable Mining Software &amp; Infrastructure" src="profile/assets/hero-banner.webp" width="100%" />
</p>

<p align="center">
  <a href="https://unahash.com"><img alt="Website" src="https://img.shields.io/badge/web-unahash.com-be3f1c?style=flat-square" /></a>
  <a href="https://docs.unahash.com"><img alt="Documentation" src="https://img.shields.io/badge/docs-docs.unahash.com-16202b?style=flat-square" /></a>
  <a href="https://unahash.com/releases/"><img alt="Releases" src="https://img.shields.io/badge/releases-unahash.com%2Freleases-18322a?style=flat-square" /></a>
  <a href="https://hub.unahash.com"><img alt="OCI Hub" src="https://img.shields.io/badge/hub-hub.unahash.com-252036?style=flat-square" /></a>
  <a href="https://www.reddit.com/r/unahash/"><img alt="Reddit r/unahash" src="https://img.shields.io/badge/reddit-r%2Funahash-ff4500?style=flat-square" /></a>
</p>

<p align="center">
  Open-source mining operating system, cryptographic installers, standalone ESP32-S3 firmware, and shared Rust protocol libraries engineered for auditability, cryptographic integrity, and safe deployment.
</p>

---

## Public Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/unahash/una-os">unahash/una-os</a></h3>
      <p><code>AGPL-3.0-only</code> · <code>Rust 1.100+</code> · <code>Web</code></p>
      <p>On-device Mining OS web interface, loopback telemetry backend, and service supervisor (<code>una-ui</code>, <code>una-backend</code>, <code>una-runtime</code>) with 9 locales (including RTL Arabic) and strict Ed25519 OTA verification.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/unahash/una-flash">unahash/una-flash</a></h3>
      <p><code>AGPL-3.0-only</code> · <code>Rust 1.100+</code> · <code>Desktop / Android</code></p>
      <p>Cross-platform GUI/Android installer and fail-closed Ed25519 release verifier for Antminer Z15 series controllers with pure-Rust SSH, atomic NAND rollback, and safe FAT32 recovery SD preparation.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/unahash/una-libs">unahash/una-libs</a></h3>
      <p><code>MPL-2.0</code> · <code>Rust 1.100+</code> · <code>5 Crates</code></p>
      <p>Shared JSON wire contracts, canonical Stratum V2 framing (<code>ext 0x5343</code>), Equihash <code>(200, 9)</code> proof verifier, Stratum V1/Zcash V2 codecs, and Linux NAND MTD primitives.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/unahash/una-axe">unahash/una-axe</a></h3>
      <p><code>GPL-3.0-or-later</code> · <code>Rust (ESP32-S3)</code> · <code>Web</code></p>
      <p>Bitaxe, NerdAxe, and NerdQAxe++ standalone ESP32-S3 Wi-Fi firmware (fork of <code>dvb-WarpAxe</code>) with BM13xx drivers, native UNA SV2 (<code>ext 0x5343</code>), on-chip hardware safety, and a 42 KB UNA OS Web UI.</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/unahash/una-bitmain-unlock">unahash/una-bitmain-unlock</a></h3>
      <p><code>AGPL-3.0-only</code> · <code>Python / Shell</code> · <code>Utility</code></p>
      <p>SSH unlock utility for Bitmain Antminer Z-series controllers via the <code>upgrade.cgi</code> recovery/unlock workflow.</p>
    </td>
  </tr>
</table>

---

## Ecosystem Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="profile/assets/ecosystem-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="profile/assets/ecosystem-light.svg" />
    <img alt="UNAHASH End-to-End Open-Source Ecosystem Architecture" src="profile/assets/ecosystem-dark.svg" width="100%" />
  </picture>
</p>

---

## Engineering Pillars

- **Memory-safe Rust** — shared protocol and contract crates target Rust `1.100+` with `#![forbid(unsafe_code)]` (isolating platform-specific Linux MTD `ioctl` paths with `#![deny(unsafe_op_in_unsafe_fn)]`).
- **Fail-closed cryptographic verification** — Split Catalog v3 release catalogs (`index.json`, `asic-*.json`, `una-axe.json`, `unaflash.json` on `hub.unahash.com`), OTA board-support bundles, and local `manual-NAND` archives fail closed unless backed by valid Ed25519 signatures and full SHA-256 digests.
- **Atomic NAND rollback safety** — controller flashing backs up live `mtd1` partitions, validates full 32 MiB readback SHA-256 digests, and rolls back automatically on write failure.
- **Open Stratum V2 transport** — canonical binary framing and `ext 0x5343` JSON extension messages with BIP 320 `version-rolling`, shared directly across embedded ESP32-S3 miners and mining infrastructure via `una-sv2-wire`.

---

## Security & Licensing

| License | Applies To | Rationale |
| :--- | :--- | :--- |
| `AGPL-3.0-only` | [`una-os`](https://github.com/unahash/una-os), [`una-flash`](https://github.com/unahash/una-flash), [`una-bitmain-unlock`](https://github.com/unahash/una-bitmain-unlock) | End-user installers, unlock utilities, and network-accessible OS services remain auditable and open. |
| `MPL-2.0` | [`una-libs`](https://github.com/unahash/una-libs) | Permissive file-level copyleft so shared wire contracts and protocol codecs remain easy to integrate across projects. |
| `GPL-3.0-or-later` | [`una-axe`](https://github.com/unahash/una-axe) | Preserves upstream license compatibility with [`dvb-projekt/dvb-WarpAxe`](https://github.com/dvb-projekt/dvb-WarpAxe). |

> [!NOTE]
> All firmware installers and release verifiers fail closed on missing or invalid signatures. Never disable cryptographic verification in production deployments.

---

<p align="center">
  <a href="https://unahash.com">Website</a> ·
  <a href="https://docs.unahash.com">Documentation</a> ·
  <a href="https://unahash.com/releases/">Releases</a> ·
  <a href="https://hub.unahash.com">OCI Hub</a> ·
  <a href="https://www.reddit.com/r/unahash/">r/unahash</a> ·
  <a href="mailto:info@unahash.com">info@unahash.com</a>
</p>
