# Ventoy 1 USB Key — Specification, Architecture & Operational Runbook

**Device Node:** `/dev/sdb` (128 GB / 119.1 GiB USB Flash Storage)  
**Target Architecture:** HP ZBook 15u G5 (Legacy MBR / Hybrid BIOS)  
**Disk Identifier (MBR):** `4e210000` / `223cf3f8`  
**Working Identifier:** **Ventoy 1** (Primary Master Rescue Key)  
**Installed Ventoy Core:** `v1.0.99` (x86_64)  
**Status Date:** September 5, 2026 (Common Core & Device Profiles Baseline)  

---

## 1. Executive Summary

This physical USB drive (`/dev/sdb`) serves as the primary master recovery and live boot key for the HP ZBook 15u G5 and multi-machine fleet maintenance.

Following the September 5, 2026 consolidation, this environment incorporates the **Decoupled Common Core Architecture**:
1. **Dynamic Hardware Detection (`lib/lib_hardware_detect.sh`)**: Automatically abstracts block devices, filesystems (`ntfs-3g` vs `vfat`), and mount flags.
2. **Dedicated Device Profile (`profiles/key1_ntfs.conf`)**: Isolates the NTFS Partition 4 UUID (`2C95D29B2DF0500E`), Casper persistence label (`casper-rw`), and target ISO (`rescuezilla-2.6.2-64bit.noble.iso`).
3. **Unified Rescue Suite (`rescue_suite_launcher.sh`)**: Turnkey 5-function menu for Backup, Restore, Clone, Verify, and loopback Image Exploration.
4. **QEMU VM Test Harness (`run_test_vm.sh`)**: Host-level virtualization lab using non-destructive copy-on-write snapshots (`qcow2`) with kernel-enforced read-only storage safety.

---

## 2. Partition Geometry & Usage Matrix

*Audited via `lsblk -f` and `df -hT` on `/dev/sdb`:*

| Partition | Device Node | Filesystem | Volume Label | UUID | Total Size | Used | Avail | Use% | Role & Mount Target |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **P1** | `/dev/sdb1` | `exfat` | `Ventoy` | `4E21-0000` | 19.0 GB | 17.5 GB | 1.5 GB | 92% | Ventoy Bootloader, ISOs & persistence container |
| **P2** | `/dev/sdb2` | `vfat` (FAT16) | `VTOYEFI` | `223C-F3F8` | 32 MB | 27.4 MB | 4.6 MB | 86% | Ventoy Core EFI Bootloader binaries |
| **P3** | `/dev/sdb3` | `ext4` | `UbuntuUSB-Ventoy` | `e0d8ad1a-410b-4245-9192-66d2a16077b9` | 19.0 GB | 11.9 GB | 7.1 GB | 61% | Installed Ubuntu 22.04.5 LTS Rootfs (`/home/alan`) |
| **P4** | `/dev/sdb4` | `ntfs` | *(none)* | `2C95D29B2DF0500E` | 81.0 GB | 36.0 GB | 45.0 GB | 45% | High-capacity NTFS data partition & backup staging |

---

## 3. Storage Inventory & System Containers

### 3.1 Partition 1 Bootable Assets (`/dev/sdb1`)
* `rescuezilla-2.6.2-64bit.noble.iso` (Ubuntu 24.04 LTS Noble basis) — **Primary Live Rescue GUI**
* `rescuezilla-persistence.dat` — 512 MB `ext4` overlay loopback container (label: `casper-rw`). Verified headroom: **196 MB free (57% used)**.
* `supergrub2-classic-2.06s4-multiarch-CD.iso` — Multi-OS bootloader fallback.

### 3.2 Partition 4 Tooling & Staging (`/dev/sdb4`)
* Located at: `/media/devmon/sdb4-usb-Generic-_SD_MMC_` (symlinked at `~/ntfs_usb`).
* Houses pre-authenticated SSH credentials (`id_rsa`, `0600`), baseline diagnostic bundles, and local scripts.

---

## 4. Key Tooling & Script Directory

| Script / File | Role & Capabilities |
| :--- | :--- |
| **`host_support_hub.sh`** | **Host Master Hub**: Interactive orchestrator on Ubuntu for launching QEMU, running automated Expect test suites, and extracting coverage from Partition 4. |
| **`live_rescue_hub.sh`** | **Live Rescue Hub**: Interactive orchestrator in Rescuezilla Live for running backup assistants, wizards, OBD checks, and coverage submenu. |
| **`rescue_suite_launcher.sh`** | Unified Rescue Suite (Backup, Restore, Clone, Verify, Image Explorer, Diagnostics) with multi-path self-healing script discovery. |
| **`run_rescuezilla_backup_cli.sh`** | Dynamic drive and partition scanner invoking Clonezilla `ocs-sr` over SSHFS with interactive Rescue Mode (`--rescue`) and token pre-validation. |
| **`post-backup-wizard.sh`** | Telemetry parser, error analyzer, bad sector triage, and diagnostic bundle extractor. |
| **`run_test_vm.sh`** | QEMU virtual machine test harness with TigerVNC dynamic auto-fit (`-RemoteResize=1`), X11 root display authorization, and pre-snapshot buffer syncing. |
| **`deploy_four_tier_persistence.sh`** | Synchronizes tools, helper libraries (`lib/`), desktop launchers, `terminalrc` font & zoom shortcuts, and `sync_and_launch.sh` into `rescuezilla-persistence.dat`. |
| **`persistence_startup/sync_and_launch.sh`** | Self-healing launcher ensuring fresh scripts from Partition 4/USB are synchronized into `/scripts/` before execution. |
| **`export_diagnostic_bundle.sh`** | Universal diagnostic harvester collecting Clonezilla/Partclone logs, dmesg, SMART telemetry, and OS state to USB data storage. |
| **`lib/lib_hardware_detect.sh`** | Hardware Abstraction Layer library for dynamic USB device, partition, driver, and machine DMI model detection. |
| **`tests/harness/run_cumulative_suite.sh`** | Master test runner executing all Expect regression test cases (12 suites, dynamically discovered) with line & branch coverage via `bash_trace_lcov.py`. |
| **`tests/cases/test_corrupt_binary_regression.exp`** | Automated regression test asserting status 126 prevention and corrupt binary rejection. |
| **`tests/cases/test_desktop_exec_validation.exp`** | Automated regression test validating all `.desktop` launcher files against XDG / GIO parsing specifications. |
| **`tests/cases/test_persistence_device_exclusion.exp`** | Automated regression test asserting live persistence / casper-rw disk exclusion from backup targets. |
| **`tests/cases/test_partclone_bitmap_mismatch_regression.exp`** | Automated regression test validating Partclone bitmap mismatch error triage and remediation guidance. |
| **`profiles/key1_ntfs.conf`** | Geometric and hardware configuration profile for Key 1. |

---

## 5. Operations & Quick Reference

### Launch QEMU Emulation Lab
```bash
# Option A: Full Ventoy CoW snapshot with TigerVNC on :1 (localhost:5901)
sudo ./run_test_vm.sh --boot 1 --display 2 --storage 1

# Option A: Full Ventoy CoW snapshot with Native GTK Window
sudo ./run_test_vm.sh --boot 1 --display 1 --storage 1

# Option B: Direct Rescuezilla ISO Boot with Persistent Overlay
sudo ./run_test_vm.sh --boot 2 --display 1 --storage 1
```

### Deploy Updates to Live Persistence
```bash
sudo ./deploy_four_tier_persistence.sh
```

### Launch Unified Rescue Suite (Live Environment)
```bash
sudo /scripts/rescue_suite_launcher.sh
```

---

## 6. Additional Audited USB Keys & Recent Documentation (December 2026)

In addition to the 128 GB **Ventoy 1** baseline documented above, the following documents and checksums track the **64 GB Samsung Flash Drive** (`Id.txt`: `A37451CD-AB99-4AAB-849F-D664447397C4`, MBR `7bb13ec1`, Ventoy `1.1.10`) and Rescuezilla `2.6.2` verification assets:

* [`usb_key_audit_and_bootability_report_2026-12-27.md`](./usb_key_audit_and_bootability_report_2026-12-27.md) — Windows read-only audit, Linux `HP EliteBook 8470p` USB 3.0 (`xhci_hcd`) enumeration diagnosis, non-destructive `Ventoy2Disk.sh -u /dev/sdb` update, and verified QEMU Legacy BIOS (`-snapshot`) boot test.
* [`session_technical_notes_2026-12-28.md`](./session_technical_notes_2026-12-28.md) — Complete chronological record of the 2026-12-27/28 diagnosis, repair, QEMU mouse-grab escape (`Ctrl + Alt + G` / `-usb -device usb-tablet`), and file changes.
* [`rescuezilla-2.6.2-md5sums.txt`](./rescuezilla-2.6.2-md5sums.txt) — Archived MD5 checksums for Rescuezilla `2.6.2` `.deb` and 64-bit ISO releases.
* [`../docs/artifact_archive_manifest_2026-12-28.md`](../docs/artifact_archive_manifest_2026-12-28.md) — Full manifest of conversational artifacts scanned, copied, and deduplicated across `devices/`.
