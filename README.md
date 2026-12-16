# PASTRY
**Partition & System Entry**

Pre-boot manager and entry picker by **Origamly**.

![Architecture](https://img.shields.io/badge/Architecture-x86__64-000000?style=flat-square)
![Target](https://img.shields.io/badge/Target-UEFI%20%7C%20BIOS%20%7C%20QEMU-000000?style=flat-square)
![Release](https://img.shields.io/badge/Release-v0.00.1%20Snapshot%20A-000000?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary%20%C2%A9%20Origamly-000000?style=flat-square)

---

## Overview

<p align="center">
  <img src="https://raw.githubusercontent.com/origamlydev/Pastry/main/assets/super-x-boot.png" alt="Pastry v0.00.1 Super X Boot Screen" width="900" />
</p>
**Pastry** is a proprietary system image and pre-boot entry picker by **Origamly**. This snapshot ships a boot media image (`pastry-v0.00.1-snapshot-a.iso`) that runs before the main operating system boots so you can choose boot targets from a high-contrast **Sable (`#000000`)** interface with a pure black background, light foreground, and subtle grey accents.

---

## Why Pastry

- **Automatic Path Recovery:** Relocates moved boot targets (`[HEALED]`) and repairs invalid default selections instead of failing immediately when a path changes.
- **Integrity Verification:** Checks headers and digests (`SHA-256` / `FNV-1a`) before handoff and separates enforcement policies so bad or mismatched targets do not silently misbehave.
- **Non-Blocking Fault Reporting:** Displays structured fault details (`code`, `subsystem`, `target`, summary, technical detail, and remediation) and keeps recovery controls accessible without locking up the session.
- **Clean Pre-Boot Display:** Uses a pure `#000000` Sable layout with clear status tags (`[CFG]`, `[AUTO]`, `[HEALED]`, `[LKG]`, `[RECOVERY]`) and zero visual clutter.

---

## System Requirements

### Minimum Requirements

| Component | Specification |
| :--- | :--- |
| **Architecture** | `x86_64` compatible processor |
| **Firmware / Environment** | Standard UEFI, Legacy BIOS, or `QEMU` (`qemu-system-x86_64`) |
| **Memory** | `32 MB` RAM |
| **Storage Media** | `16 MB` free space on bootable ISO, USB volume, or virtual disk image |
| **Display** | Standard text mode (`80x25`) or basic VGA/VESA framebuffer |

### Recommended Requirements

| Component | Specification |
| :--- | :--- |
| **Architecture** | `x86_64` processor with hardware virtualization (`VT-x` / `AMD-V`) for VM testing |
| **Firmware / Environment** | Native UEFI 2.3+ firmware or `QEMU` with OVMF / KVM acceleration |
| **Memory** | `64 MB` to `128 MB` RAM for multi-volume scanning and extended diagnostic logs |
| **Storage Media** | `64 MB+` dedicated FAT32 EFI partition or high-speed USB flash media |
| **Display** | Linear VESA / GOP framebuffer (`1024x768` or higher) for full Sable (`#000000`) clarity |

---

## Boot, Install & Verification

### Boot the Image
1. Save `pastry-v0.00.1-snapshot-a.iso` to your machine (or attach it to a virtual machine).
2. Boot the target device from the image via its boot menu (UEFI or CD/DVD option).
3. Pastry loads with the Sable (`#000000`) theme applied by default.

### Install to a Target Device
When installing to a target drive, choose an explicit, non-system destination and confirm the action before any data is written. Always back up existing data first.

### Verify the Image
Check `pastry-v0.00.1-snapshot-a.iso` against its `.sha256` checksum before booting to confirm it was transferred intact:

```powershell
# Windows (PowerShell)
Get-FileHash .\pastry-v0.00.1-snapshot-a.iso -Algorithm SHA256
Get-Content .\pastry-v0.00.1-snapshot-a.iso.sha256
```

```bash
# Linux / macOS
sha256sum -c pastry-v0.00.1-snapshot-a.iso.sha256
```

Compare the resulting SHA-256 value with the checksum printed in `pastry-v0.00.1-snapshot-a.iso.sha256`. A match confirms the image is complete and unmodified.

Run in QEMU:

```bash
qemu-system-x86_64 -m 32M -cdrom pastry-v0.00.1-snapshot-a.iso -boot d -no-reboot
```

---

## Controls

| Key | Function |
| :--- | :--- |
| `Up` / `Down` | Move selection and stop active countdown |
| `Enter` | Verify and boot selected entry |
| `Space` / `Esc` | Pause or cancel countdown |
| `r` | Rescan storage and run path recovery |
| `e` | Inspect active error details |
| `d` | Toggle diagnostics log |

---

## Development Status, Bug Reporting & Future Roadmap

### 1. Active Development & Current Release Scope

- **Early Architectural Stage:** **Pastry** is currently in active, continuous development under **Origamly**. Releases tagged under the `v0.00.x` series—including **v0.00.1 Snapshot A**—represent foundational engineering builds focused on core pre-boot determinism, configuration parsing, automated target discovery, and self-healing path recovery rather than finished end-user distributions.
- **Controlled Feature Rollout:** Every subsystem in Pastry is introduced incrementally and verified against strict memory, storage, and failure-injection boundaries before reaching public snapshot releases. Because the pre-boot environment operates directly above hardware firmware and storage controllers prior to operating system initialization, stability and predictable fallback behavior take precedence over rapid feature accumulation.
- **Testing & Sandbox Focus:** Current builds are tailored for controlled evaluation across virtualized environments such as QEMU, isolated USB test media, and secondary multi-boot test partitions. Users evaluating this snapshot should expect ongoing refinements to storage enumeration timing, framebuffer scaling, configuration directives, and diagnostic reporting formats across upcoming revisions.
- **Deterministic Behavior Over Cosmetic Complexity:** While the visual layer adheres strictly to the pure black **Sable (`#000000`)** standard, substantial engineering effort beneath the interface is dedicated to ensuring that missing configuration files, relocated kernel binaries, or malformed entries never leave the machine unresponsive during startup.

### 2. Known Limitations in Early Snapshots

- **Hardware & Firmware Variance:** Across real-world physical machines, UEFI implementations, Legacy BIOS compatibility layers, storage controller initialization speeds, and Graphics Output Protocol (GOP) resolution tables differ significantly between motherboard vendors. Behavior verified in virtualized test suites may occasionally encounter timing differences or display scaling quirks on specific physical hardware.
- **Storage Enumeration Boundaries:** Automated volume discovery is intentionally bounded to prevent startup stalls on slow, unresponsive, or degraded removable media. On systems with unusual partition layouts, deeply nested directory structures, or non-standard filesystem drivers, certain bootable targets may still require explicit entry definitions or manual rescanning (`r`).
- **Pre-Boot Handoff Edge Cases:** Transferring execution control from a pre-boot picker to diverse operating system kernels, chainloaded EFI binaries, and custom environments involves strict memory-map and protocol handoff requirements. Edge cases involving specialized kernel command-line parameters or vendor-specific firmware locks remain under active testing and refinement.
- **Evolving Diagnostic & Configuration Schemas:** As new verification rules and recovery heuristics are introduced, configuration keys and diagnostic fault descriptors may undergo structural improvements to keep error reporting clear, concise, and actionable.

### 3. Bug Reporting & Community Feedback Channels

- **Open Channels for Bug Reports:** Because real-world testing across varied hardware configurations is essential to building a dependable pre-boot utility, **Origamly** welcomes bug reports, compatibility notes, and technical observations through our official social media platforms and community channels.
- **What Helps Us Reproduce Issues Faster:** When reporting an anomaly, unexpected halt, display issue, or discovery failure on our social platforms, sharing key context makes diagnosis significantly faster and more accurate:
  - **Release Version:** Confirm the exact ISO or snapshot identifier (for example, `v0.00.1 Snapshot A`) and verify that its `SHA-256` checksum matched the official release digest.
  - **Environment Details:** Specify whether Pastry was booted inside `QEMU` (including the command flags used) or on physical hardware (CPU architecture, UEFI or Legacy BIOS mode, and storage media type).
  - **Diagnostic Output:** Note any status tags (`[CFG]`, `[AUTO]`, `[HEALED]`, `[LKG]`, `[RECOVERY]`) or structured fault details visible inside the Error Detail (`e`) and Diagnostics (`d`) views.
  - **Steps to Reproduce:** Describe the partition setup, target entries, or key sequence (`Up`, `Down`, `Enter`, `r`) that triggered the behavior.
- **Appreciation for Constructive Criticism:** Every critique, usability suggestion, and edge-case report submitted by testers directly informs engineering priorities. Constructive criticism—whether focused on boot speed, keyboard ergonomics, diagnostic clarity, or multi-device compatibility—is genuinely valued and carefully reviewed by the Origamly development team.

### 4. Vision & Future Improvements

- **Broader Multi-Device & Firmware Compatibility:** Upcoming iterations of Pastry will expand hardware verification across a wider matrix of UEFI firmware revisions, hybrid partition tables, removable flash storage controllers, and high-DPI framebuffer displays while maintaining the same minimal `32 MB` memory footprint.
- **Enhanced Remote Pre-Boot Relay Capabilities:** Building on Pastry's core role as a pre-boot entry and control layer, future updates will strengthen remote pre-boot display and keyboard control workflows—allowing operators to inspect boot menus, trigger recovery scans, and read live pre-boot diagnostics from a secondary host machine over standard serial, USB, or local network links.
- **Deeper Integrity & Policy Controls:** Planned refinements include expanded cryptographic verification policies, smoother last-known-good (`[LKG]`) state persistence across reboots, and clearer remediation guidance when unsigned or modified boot artifacts are detected.
- **Long-Term Commitment to Reliability:** **Pastry** is built with a long-term commitment to reliability, restraint, and clarity. Each subsequent release will continue refining startup resilience, tightening failure recovery paths, and delivering a faster, cleaner, and more dependable pre-boot experience for every supported device.

---

## GitHub Topics

`pastry`, `origamly`, `xpilar`, `boot-manager`, `uefi`, `bootloader`, `pre-boot`, `qemu`

---

## License & Support

**Copyright © 2026 Origamly. All rights reserved.**

Pastry is proprietary software owned by **Origamly**. Unauthorized copying, modification, redistribution, reverse engineering, and commercial or public reuse without prior written permission from Origamly are prohibited. See the accompanying [`LICENSE`](LICENSE) file.
