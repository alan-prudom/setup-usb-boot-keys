# Session Technical Notes — Ventoy USB Boot Diagnosis, Repair & QEMU Verification

**Date Range:** 2026-12-27 23:31 UTC – 2026-12-28 08:42 UTC  
**Host Machine:** `HP EliteBook 8470p` (Ubuntu 20.04 `focal`, Legacy BIOS boot mode)  
**Target Device:** `/dev/sdb` — Samsung Flash Drive (64 GB, Silicon Motion `090c:1000`, MBR / `dos`, UUID `7bb13ec1`, Ventoy `1.1.10`)  
**Repository:** `devices/setup-usb-boot-keys/`  
**Companion Report:** [usb_key_audit_and_bootability_report_2026-12-27.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/usb_key_audit_and_bootability_report_2026-12-27.md)

---

## 1. Executive Summary

Following an earlier Windows read-only audit that judged the 64 GB Samsung Ventoy key structurally bootable, the user reported that the key **would not boot** and asked to repair it. Clarification established that the drive **did not appear in the Legacy BIOS / CSM boot menu at all**.

Linux-side inspection confirmed both partitions and Ventoy files were intact, and identified that the drive was attached to a **USB 3.0 (`xhci_hcd`)** port on an **HP EliteBook 8470p** booted in **Legacy BIOS** mode—a classic cause of pre-boot non-enumeration in the F9 Boot Device Options menu.

After verifying/installing `qemu-system-x86` and `ovmf`, downloading Ventoy `1.1.10` into `/home/alan/Dropbox/Install/Ventoy/`, and running a non-destructive update (`sudo ./Ventoy2Disk.sh -u /dev/sdb`), a live **QEMU Legacy BIOS boot test (`-snapshot`) succeeded**, proving the USB key's MBR, post-MBR gap, and Ventoy bootloader are healthy. The only snag during testing was a trapped mouse cursor in the QEMU window (documented below with the `Ctrl + Alt + G` escape hotkey and `-usb -device usb-tablet` fix).

---

## 2. Chronological Discussion Points & Technical Findings

### 2.1 Initial Request & Workspace Review
- **User request:** *"the USBkey isnt booting. Can you repaair?"*
- Reviewed repository contents and read [usb_key_audit_and_bootability_report_2026-12-27.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/usb_key_audit_and_bootability_report_2026-12-27.md), [ventoy_boot_repair_guide.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/ventoy_boot_repair_guide.md), and [troubleshooting_persistence_and_usb_boot_hang.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/ventoy-2-key/troubleshooting_persistence_and_usb_boot_hang.md).
- Confirmed `/dev/sdb` (59.8 GiB, `sdb1` 59.7 GiB + `sdb2` 32 MiB) matched the Windows audit:
  - `ID_PART_TABLE_TYPE=dos` (MBR), `ID_PART_TABLE_UUID=7bb13ec1`
  - `/dev/sdb1`: `exfat`, label `Ventoy`, UUID `4E21-0000`, `22.8G` free (`62%` used), mounted at `/media/alan/Ventoy` (18 ISOs + non-ISO directories intact)
  - `/dev/sdb2`: `vfat`, label `VTOYEFI`, UUID `E039-AD96`

### 2.2 Permission Boundaries & `VTOYEFI` Check
- Current user `alan` belongs to `alan adm cdrom sudo dip plugdev lpadmin sambashare` (not `disk`).
- `sudo` prompts for a password, so raw block-device reads (`sectors 1–2047`), `fdisk -l`, and `Ventoy2Disk.sh` could not be executed non-interactively by the assistant.
- Used `udisksctl mount -b /dev/sdb2` to inspect `/media/alan/VTOYEFI` without `sudo`:
  - Confirmed `EFI/BOOT/` contains all 10 `.EFI` binaries, `grub/`, `ventoy/`, `tool/`, and `ENROLL_THIS_KEY_IN_MOKMANAGER.cer`.
  - Cleanly unmounted afterward with `udisksctl unmount -b /dev/sdb2`.
- Checked `/home/alan/Dropbox/Install/Ventoy` — existed, but was empty (`0` installer files).

### 2.3 Boot Symptom Clarification & USB Topology Diagnosis
- Asked the user two clarifying multiple-choice questions. User answered:
  - **Symptom:** *Not listed in the BIOS/UEFI boot menu at all*
  - **Firmware / boot mode:** *Legacy BIOS / CSM mode*
- Checked host DMI and USB controller topology (`lsusb`, `lsusb -t`, `/sys/firmware/efi`, `/sys/class/dmi/id/product_name`):
  - **Host:** `HP EliteBook 8470p`, booted in **Legacy BIOS** mode (`/sys/firmware/efi` absent).
  - **USB Device:** `Bus 004 Device 002: ID 090c:1000 Silicon Motion, Inc. - Taiwan (formerly Feiya Technology Corp.) Flash Drive` (`Samsung Flash_Drive`, `usb-storage`, interface `:080650:`).
  - **Topology (`lsusb -t`):**
    - `Bus 04` (`xhci_hcd/4p`, `5000M`) → `Port 3: Dev 2` (`usb-storage`, `5000M`) — **USB 3.0 SuperSpeed**
    - `Bus 03` (`xhci_hcd/4p`, `480M`) — USB 3.0
    - `Bus 01` & `Bus 02` (`ehci-pci/3p`, `480M`) — **USB 2.0 EHCI**
- **Diagnosis:**
  - Legacy BIOS enumerates USB mass storage during POST *before* reading Sector 0 (MBR), sectors `1–2047`, or `VTOYEFI`. Even a damaged bootloader still shows the drive in the F9 menu.
  - On 2012-era Intel 7-series / Ivy Bridge laptops (`HP EliteBook 8470p`), Legacy BIOS / CSM commonly lacks pre-boot `xHCI` USB 3.0 mass-storage enumeration.
  - Additional F10 BIOS factors: `USB Device Boot` disabled, `Fast Boot` enabled, or `USB 3.0` mode setting.

### 2.4 First Documentation Update
- User requested: *"update the usb analysis doc in fine detail"*
- Updated [usb_key_audit_and_bootability_report_2026-12-27.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/usb_key_audit_and_bootability_report_2026-12-27.md) with:
  - Revised Overall Verdict & Verification Matrix
  - New **Section 7: Linux Host Follow-Up Inspection & Boot-Failure Diagnosis (2026-12-27)** covering environment, block devices, USB topology, root-cause analysis, and remediation steps.

### 2.5 VM Boot Testing Feasibility & Tooling Check
- User asked: *"can you boot a vm from the usb jey?"*
- Checked VirtualBox and QEMU:
  - `VBoxManage` present (existing VM `"IE11 - Win10"`), but `/dev/vboxdrv` is `crw------- root:root` and `/dev/sdb` is `brw-rw---- root:disk` (`alan` not in `disk`).
  - `qemu-system-x86_64` (used by [run_test_vm.sh](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/run_test_vm.sh)) was initially absent.
- Provided user commands to install `qemu-system-x86` + `ovmf` and run safe `-snapshot` Legacy BIOS and UEFI QEMU boot tests.
- User ran `sudo apt update && sudo apt install -y qemu-system-x86 ovmf`, confirming:
  - `qemu-system-x86`: `1:4.2-3ubuntu6.30` (`/usr/bin/qemu-system-x86_64`)
  - `ovmf`: `0~20191122.bd85bf54-2ubuntu3.6` (`/usr/share/ovmf/OVMF.fd`, plus `/usr/share/OVMF/*`)

### 2.6 Missing `Ventoy2Disk.sh` & Non-Destructive Repair Setup
- User attempted `/Ventoy2Disk.sh -u /dev/sdb` and hit `bash: /Ventoy2Disk.sh: No such file or directory`.
- Searched `/home/alan`, `/tmp`, and `/opt` (maxdepth 4) — `Ventoy2Disk.sh` was not present on the host.
- Downloaded and extracted Ventoy `1.1.10` into `/home/alan/Dropbox/Install/Ventoy/`:
  - `ventoy-1.1.10-linux.tar.gz` (`19.43 MiB`)
  - `/home/alan/Dropbox/Install/Ventoy/ventoy-1.1.10/Ventoy2Disk.sh` (`-rwxr-xr-x`, `2,007` bytes)
- Provided the exact sequence to unmount `/dev/sdb1` and `/dev/sdb2`, run non-destructive update (`sudo ./Ventoy2Disk.sh -u /dev/sdb`), and launch the safe QEMU Legacy BIOS test.

### 2.7 Successful Live QEMU Boot & Trapped Mouse Incident
- **User feedback:** *"That worked and was a really interesting way of testing the boot and it showed the problem straight away. Please write up a very detailed description of the actions we took there. The boot was successful. The only small issue was that the mouse got stuck trapped in the launch queue window and I had to power down to get out."*
  - *(Note: "launch queue window" refers to the QEMU window.)*
- **Key outcome:** Legacy BIOS boot of `/dev/sdb` in QEMU (`-snapshot`) **succeeded**, confirming the USB key's MBR, post-MBR `core.img` (`sectors 1–2047`), and Ventoy `1.1.10` bootloader are valid and functional.
- **Mouse-grab issue & fix:**
  - **Cause:** QEMU defaults to a relative PS/2 mouse and grabs both mouse and keyboard when you click inside the guest window.
  - **Instant escape (no power-down needed):** Press **`Ctrl + Alt + G`** to release input grab, then close the QEMU window or press `Ctrl + C` in the launching terminal.
  - **Prevention for future runs:** Add `-usb -device usb-tablet` for absolute pointer positioning:

    ```bash
    # Legacy BIOS (safe -snapshot, no mouse trap)
    sudo qemu-system-x86_64 -enable-kvm -m 2048 \
      -usb -device usb-tablet \
      -drive file=/dev/sdb,format=raw -snapshot

    # UEFI (safe -snapshot, no mouse trap)
    sudo qemu-system-x86_64 -enable-kvm -m 2048 \
      -usb -device usb-tablet \
      -bios /usr/share/ovmf/OVMF.fd \
      -drive file=/dev/sdb,format=raw -snapshot
    ```

### 2.8 Second Documentation Update
- Updated [usb_key_audit_and_bootability_report_2026-12-27.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/usb_key_audit_and_bootability_report_2026-12-27.md) again:
  - Updated Overall Verdict to **Bootable & Verified in QEMU (Legacy BIOS)**.
  - Updated Verification Matrix rows for QEMU test, physical host F9 test, and post-MBR gap.
  - Added **Section 8: Ventoy 1.1.10 Non-Destructive Repair & Live QEMU Boot Verification (2026-12-28)** including tooling versions, Ventoy download/extraction, `-u` update command, QEMU `-snapshot` result, mouse-grab explanation, `Ctrl + Alt + G` escape key, and updated `-usb -device usb-tablet` commands.

---

## 3. Inventory of File & System Changes

### 3.1 Repository File Changes (`devices/setup-usb-boot-keys/`)

| Action | File | Summary |
| --- | --- | --- |
| Modified | [usb_key_audit_and_bootability_report_2026-12-27.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/usb_key_audit_and_bootability_report_2026-12-27.md) | `+145 / -3` lines across two edits: updated Overall Verdict & Verification Matrix, added Section 7 (Linux host inspection, USB 3.0 `xhci_hcd` topology, F9 non-enumeration diagnosis) and Section 8 (Ventoy `1.1.10` `-u` repair, successful QEMU Legacy BIOS `-snapshot` boot, mouse-grab issue & fixes). |
| Added | [session_technical_notes_2026-12-28.md](file:///home/alan/ap-devices-and-pcs/devices/setup-usb-boot-keys/Ventoy/session_technical_notes_2026-12-28.md) | This comprehensive session record of all discussion points, findings, commands, and changes. |

### 3.2 Host Filesystem & Device Changes (Outside Repository)

| Location / Target | Change |
| --- | --- |
| `/home/alan/Dropbox/Install/Ventoy/ventoy-1.1.10-linux.tar.gz` | Downloaded official Ventoy `1.1.10` Linux release archive (`19.43 MiB`). |
| `/home/alan/Dropbox/Install/Ventoy/ventoy-1.1.10/` | Extracted Ventoy `1.1.10` directory containing executable `Ventoy2Disk.sh`. |
| System packages (`qemu-system-x86`, `ovmf`) | Confirmed installed and up-to-date (`1:4.2-3ubuntu6.30` and `0~20191122.bd85bf54-2ubuntu3.6`). |
| `/dev/sdb` (MBR, sectors `1–2047`, `VTOYEFI`) | Updated non-destructively in place via `sudo ./Ventoy2Disk.sh -u /dev/sdb` (data partition `/dev/sdb1` and ISOs untouched). |
| `/dev/sdb2` (`VTOYEFI`) | Temporarily mounted at `/media/alan/VTOYEFI` for read inspection, then cleanly unmounted. |

---

## 4. Open Follow-Up Items

1. **Physical Boot Confirmation on `HP EliteBook 8470p`:** Plug the USB key into a **USB 2.0 (`ehci-pci`)** port (e.g., eSATA/USB 2.0 combo port or USB 2.0 port) and press **F9** at startup. If still missing, verify **F10 BIOS Setup → System Configuration → Boot Options** (`USB Device Boot` enabled, `Fast Boot` disabled) and **Device Configurations** (`USB 3.0` mode).
2. **Optional UEFI QEMU Test:** Run the documented UEFI command with `-usb -device usb-tablet -bios /usr/share/ovmf/OVMF.fd -snapshot` if you want to verify UEFI boot in emulation as well.
3. **Housekeeping from Initial Audit:** Ensure non-ISO personal/work folders on `/dev/sdb1` (`From Zbook track to file/` and `temp/`) are backed up elsewhere, and verify SHA-256 checksums for critical ISOs (`rescuezilla-2.6.1-64bit.oracular.iso`, `ubuntu-24.04.3-live-server-amd64.iso`, `MX-25_Xfce_ahs_x64.iso`) before relying on them.
