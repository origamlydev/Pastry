# PASTRY
**Partition & System Entry**

Pre-boot manager and entry picker by **Origamly**.

![Architecture](https://img.shields.io/badge/Architecture-x86__64-000000?style=flat-square)
![Target](https://img.shields.io/badge/Target-UEFI%20%7C%20BIOS%20%7C%20QEMU-000000?style=flat-square)
![Release](https://img.shields.io/badge/Release-v0.00.1%20Snapshot%20A-000000?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary%20%C2%A9%20Origamly-000000?style=flat-square)

---

## Overview

**Pastry** runs before the main operating system boots to let you select partitions, kernels, UEFI applications, disk images, and **X-Pilar** targets from a single high-contrast **Sable (`#000000`)** interface.

---

## Why Pastry

- **Automatic Path Recovery:** Relocates moved boot targets (`[HEALED]`) and repairs invalid default selections instead of failing immediately when a path changes.
- **Integrity Verification:** Checks headers and digests (`SHA-256` / `FNV-1a`) before handoff and separates enforcement policies so bad or mismatched targets do not silently misbehave.
- **Non-Blocking Fault Reporting:** Displays structured fault details (`code`, `subsystem`, `target`, summary, technical detail, and remediation) and keeps recovery controls accessible without locking up the session.
- **Clean Pre-Boot Display:** Uses a pure `#000000` Sable layout with clear status tags (`[CFG]`, `[AUTO]`, `[HEALED]`, `[LKG]`, `[RECOVERY]`) and zero visual clutter.

---

## Minimum Requirements

| Component | Minimum Requirement |
| :--- | :--- |
| **Architecture** | `x86_64` processor |
| **Firmware / Environment** | UEFI / BIOS-compatible target or `QEMU` (`qemu-system-x86_64`) |
| **Memory** | `32 MB` RAM (`64 MB+` recommended for multi-target testing) |
| **Storage Media** | `16 MB` free space on bootable ISO, USB volume, or virtual disk image |
| **Display** | Text/framebuffer display (`80x25` or standard VGA/VESA mode) |

---

## Verification & Quick Run

Verify `pastry-v0.00.1-snapshot-a.iso` against its `.sha256` checksum before use:

```powershell
# Windows (PowerShell)
Get-FileHash .\pastry-v0.00.1-snapshot-a.iso -Algorithm SHA256
Get-Content .\pastry-v0.00.1-snapshot-a.iso.sha256
```

```bash
# Linux / macOS
sha256sum -c pastry-v0.00.1-snapshot-a.iso.sha256
```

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

## GitHub Topics

`pastry`, `origamly`, `xpilar`, `boot-manager`, `uefi`, `bootloader`, `pre-boot`, `qemu`

---

## License

**Copyright © Origamly. All Rights Reserved.**

Proprietary software owned by **Origamly**. Copying, modification, redistribution, or reverse engineering without prior written permission from Origamly is prohibited. See [`LICENSE`](LICENSE).
