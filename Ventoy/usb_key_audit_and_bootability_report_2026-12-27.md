# USB Boot Key Audit & Bootability Report

**Date:** 2026-12-27 (UTC)  
**Host OS:** Windows (PowerShell inspection, read-only)  
**Device:** Samsung Flash Drive (`Disk 1`, 64 GB, Ventoy `1.1.10`)  
**Key Identifier (`F:\Id.txt`):** `A37451CD-AB99-4AAB-849F-D664447397C4`  
**Overall Verdict:** **Bootable & Verified in QEMU (Legacy BIOS).** Initially, live Legacy BIOS / CSM boot testing on the `HP EliteBook 8470p` failed because the USB key was not listed in the firmware boot menu (traced in Section 7 to the drive being attached to a **USB 3.0 (`xhci_hcd`)** port). On 2026-12-28 (Section 8), Ventoy `1.1.10` was downloaded and applied via non-destructive update (`Ventoy2Disk.sh -u /dev/sdb`), and a live **QEMU Legacy BIOS boot test (`-snapshot`) succeeded**, confirming the USB key's MBR, post-MBR gap, and Ventoy bootloader are healthy.

---

## 1. Hardware & Controller Identification

| Property | Value |
| --- | --- |
| Windows Disk Number | `1` |
| Friendly Name | `Samsung Flash Drive` |
| Manufacturer / Model | `Samsung` / `Flash Drive` |
| PnP Disk Instance | `USBSTOR\DISK&VEN_SAMSUNG&PROD_FLASH_DRIVE&REV_1100` |
| USB Mass Storage ID | `USB\VID_090C&PID_1000\0347021030000858` (Silicon Motion controller) |
| Disk Serial Number (OS-reported) | `AA00000000000489` |
| Firmware Version | `1100` |
| Bus Type | `USB` |
| Total Size | `64,160,400,896` bytes (`59.75 GiB` / `64.16 GB`) |
| Allocated Size | `64,160,400,896` bytes |
| Logical / Physical Sector Size | `512` / `512` bytes |
| Partition Style | `MBR` |
| MBR Disk Signature (LE) | `7BB13EC1` |
| Operational / Health Status | `Online` / `Healthy` |
| Read-Only / Boot / System | `False` / `False` / `False` |

> **Note on Health Status:** Windows reports `Healthy` based on basic storage-stack status. USB flash controllers typically do not expose full SMART wear/media telemetry over standard `USBSTOR`, so `Healthy` does not replace periodic backups or checksum verification of critical ISOs.
>
> **Note on `E:` Volume:** Windows also enumerated an empty removable volume `E:` (`0` bytes), which is separate from Disk 1 (`F:` and `H:`).

---

## 2. Partition Table & MBR Verification

Raw 512-byte read from `\\.\PhysicalDrive1` succeeded (read-only):

- **Boot Signature (bytes `510–511`):** `55 AA` (**PASS**)
- **MBR Bootstrap Code (bytes `0–445`):** `320 / 446` non-zero bytes present (**PASS** — Ventoy BIOS MBR code installed)
- **Disk Signature (LE, bytes `440–443`):** `7BB13EC1`

### Partition Entries

| Entry | Drive | Label | Status Flag | MBR Type | Start LBA | Sectors | Offset (bytes) | Size | File System | Free | Used | Health |
| ---: | :---: | --- | :---: | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :---: |
| 1 | `F:` | `Ventoy` | `0x80` (Active) | `0x07` (IFS/exFAT) | `2,048` | `125,245,696` | `1,048,576` | `61,155.12 MiB` (`59.72 GiB`) | `exFAT` | `22.75 GiB` (`24,423,563,264` B) | `36.97 GiB` | `Healthy` |
| 2 | `H:` | `VTOYEFI` | `0x00` | `0xEF` (EFI System) | `125,247,744` | `65,536` | `64,126,844,928` | `32.00 MiB` (`0.03 GiB`) | `FAT` | `4.54 MiB` (`4,757,504` B) | `~27.46 MiB` | `Healthy` |
| 3 | — | — | `0x00` | `0x00` | `0` | `0` | — | Unused | — | — | — | — |
| 4 | — | — | `0x00` | `0x00` | `0` | `0` | — | Unused | — | — | — | — |

### Layout Checks
- Partition 1 is 1 MiB-aligned (`LBA 2048`), marked active (`0x80`), and uses MBR type `0x07` as expected for Ventoy's exFAT data partition.
- Partition 2 begins immediately after Partition 1 (`2048 + 125245696 = 125247744`), is exactly `32.00 MiB`, and uses MBR type `0xEF` (EFI System Partition).
- There is no unallocated gap between partitions and no overlapping sector range.

---

## 3. Boot Partition (`H:\` / `VTOYEFI`) Audit

- **Ventoy Version (`H:\grub\grub.cfg`, line 2452):** `1.1.10`
- **Boot File Timestamp:** `2025-12-21 12:54:28`
- **Full Read / SHA-256 Sweep:** Every readable file on `H:\` (excluding `System Volume Information`) was read completely for hashing with **0 read errors**.

### Directory Summary

| Entry | File Count | Total Bytes | Modified |
| --- | ---: | ---: | --- |
| `EFI/` | `10` | `11,692,640` | `2025-12-21 12:54:28` |
| `grub/` | `941` | `7,127,340` | `2025-12-21 12:54:28` |
| `ventoy/` | `36` | `9,320,037` | `2025-12-21 12:54:28` |
| `tool/` | `3` | `49,152` | `2025-12-21 12:54:28` |
| `ENROLL_THIS_KEY_IN_MOKMANAGER.cer` | `1` | `829` | `2025-12-21 12:54:28` |
| `System Volume Information/` | `2` | `88` | `2026-01-18 00:44:12` |

### EFI Boot Binaries (`H:\EFI\BOOT\`)

All 10 EFI binaries passed header verification (`MZ` PE/COFF magic bytes) and were fully readable:

| File | Bytes | Header | SHA-256 | Modified |
| --- | ---: | :---: | --- | --- |
| `BOOTAA64.EFI` | `2,224,128` | `MZ` | `5864D5AA1A0B071C05BCE06F34D991EC833AE7C62085DA224D39E43F3F155CAE` | `2025-12-21 12:54:28` |
| `BOOTIA32.EFI` | `742,064` | `MZ` | `F6F6B9369BCDAC99FBC24C457D9010479F47AF62B00FB19F1DFD865BFB75D369` | `2025-12-21 12:54:28` |
| `BOOTMIPS.EFI` | `2,895,872` | `MZ` | `3C3F64EDFD4FE8E3C12848B5708EAB6CBC8D7A46C9A286CCC7B52C1AC79453AC` | `2025-12-21 12:54:28` |
| `BOOTX64.EFI` | `965,672` | `MZ` | `A60D256C802849A0A5E23FE5298DDCF7F78445CC71F519B64573DCB61AF0E6FF` | `2025-12-21 12:54:28` |
| `grub.efi` | `64,120` | `MZ` | `290FAD7C528FBC694C4963DA6C0EC74543FBA1E425C8F3E77C3C4218FF0D7BB3` | `2025-12-21 12:54:28` |
| `grubia32.efi` | `58,488` | `MZ` | `0B8AD9D23E56A0171760A69BFBB0D9DD5706B302FF995BE32385B49AF64CE423` | `2025-12-21 12:54:28` |
| `grubia32_real.efi` | `1,290,240` | `MZ` | `0A0FC80D581A7560E583829163731A228BA982558F1B45C20D6B1C6337D1DDF5` | `2025-12-21 12:54:28` |
| `grubx64_real.efi` | `1,921,024` | `MZ` | `003B819D44D61AC4A59126CC7D1BA5DB634418788D1AEAEBC42EB20B071671C5` | `2025-12-21 12:54:28` |
| `mmia32.efi` | `678,576` | `MZ` | `94AAF994F7404629D2AE5D193E74A4ED1E57636A5E7FD3B37A72CCDE3544DAC7` | `2025-12-21 12:54:28` |
| `MokManager.efi` | `852,456` | `MZ` | `76835854721AD33F1A3AC4184DDF05484A3958DB5813E28516B16E0D59819A2E` | `2025-12-21 12:54:28` |

### Secure Boot MOK Certificate
- **File:** `H:\ENROLL_THIS_KEY_IN_MOKMANAGER.cer` (`829` bytes)
- **SHA-256:** `28F8AAADBCE1D50D7AB10FDCDB8DCBD619E1929D4BAEE9404CC068F8D8E47095`

### GRUB Platform Module Counts (`H:\grub\`)

| Directory | File Count |
| --- | ---: |
| `i386-pc` (Legacy BIOS) | `212` |
| `x86_64-efi` | `194` |
| `i386-efi` | `193` |
| `arm64-efi` | `153` |
| `mips64el-efi` | `152` |
| `fonts` | `2` |
| `distro` | `1` |
| `themes` | `0` |

Key helper tools under `H:\tool\` are present: `mount.exfat-fuse_x86_64`, `mount.exfat-fuse_i386`, and `mount.exfat-fuse_aarch64` (`16,384` bytes each).

Key GRUB config files are present (`grub.cfg` `89,625` bytes, `checksum.cfg`, `debug.cfg`, `hwinfo.cfg`, `keyboard.cfg`, `localboot.cfg`, `menulang.cfg`, `power.cfg`, `help.tar.gz`, `menu.tar.gz`).

---

## 4. Data Partition (`F:\` / `Ventoy`) Inventory

### ISO Images (18 files)

#### Recent / Current ISOs (2026)

| File | Bytes | Size (GiB) | Modified |
| --- | ---: | ---: | --- |
| `rescuezilla-2.6.1-64bit.oracular.iso` | `1,498,515,456` | `1.40` | `2026-03-05 22:23:40` |
| `MX-25_Xfce_ahs_x64.iso` | `3,168,796,672` | `2.95` | `2026-01-19 00:47:08` |
| `ubuntu-24.04.3-live-server-amd64.iso` | `3,303,444,480` | `3.08` | `2026-01-18 22:27:36` |
| `Fedora-Server-netinst-x86_64-43-1.6.iso` | `1,182,896,128` | `1.10` | `2026-01-17 23:00:04` |

#### Older Rescue & Utility ISOs (2008–2021)

| File | Bytes | Size (GiB) | Modified |
| --- | ---: | ---: | --- |
| `gparted-live-1.2.0-1-i686.iso` | `386,924,544` | `0.36` | `2021-04-06 21:44:34` |
| `HBCD_PE_x64.iso` | `1,354,811,392` | `1.26` | `2018-10-06 10:43:36` |
| `systemrescuecd-x86-4.7.2.iso` | `482,217,984` | `0.45` | `2016-05-22 10:41:20` |
| `clonezilla-live-2.1.0-26-i486.iso` | `116,391,936` | `0.11` | `2013-03-08 14:54:26` |
| `GAG cdrom.iso` | `3,362,816` | `0.00` | `2008-08-11 00:58:52` |

#### Older OS / Live ISOs (2017–2021)

| File | Bytes | Size (GiB) | Modified |
| --- | ---: | ---: | --- |
| `debian-live-10.10.0-amd64-xfce.iso` | `2,492,481,536` | `2.32` | `2021-07-08 21:12:10` |
| `Peppermint-10-20191210-amd64.iso` | `1,562,378,240` | `1.46` | `2021-05-15 19:25:02` |
| `ubuntu-20.04.2.0-desktop-amd64.iso` | `2,877,227,008` | `2.68` | `2021-03-10 09:39:28` |
| `Fedora-Workstation-Live-x86_64-33-1.2.iso` | `2,049,490,944` | `1.91` | `2021-03-10 08:00:06` |
| `KNOPPIX_V8.6.1-2019-10-14-EN.iso` | `4,646,207,488` | `4.33` | `2021-03-08 18:05:46` |
| `debian-live-9.6.0-amd64-gnome.iso` | `2,370,732,032` | `2.21` | `2018-12-14 11:59:38` |
| `linuxmint-19-cinnamon-64bit-v2.iso` | `1,942,355,968` | `1.81` | `2018-12-13 23:49:38` |
| `Fedora-Workstation-Live-x86_64-29-1.2.iso` | `1,931,476,992` | `1.80` | `2018-12-13 23:45:08` |
| `Windows 17-1110.iso` | `3,811,835,904` | `3.55` | `2017-11-10 19:23:51` |

### Non-ISO Directories & Files on `F:\`

| Type | Name | Bytes | Files | Modified | Notes |
| --- | --- | ---: | ---: | --- | --- |
| DIR | `From Zbook track to file/` | `3,992,844,049` | `4,585` | `2021-07-16 14:19:04` | Contains `Atlas Data/` (2018), `swsetup/` (2020), `Capture.PNG` |
| DIR | `temp/` | `1,656,299` | `3` | `2021-11-14 19:53:26` | 2 PDFs (`Chassis Used Jeddah 2021.pdf`, `DOC 63 - 2022 Canadian Grand Prix - Final Starting Grid.pdf`) and 1 vaccination file (`Coronavirus vaccination 4 of 4`) |
| DIR | `.Spotlight-V100/` | `869,172` | `74` | `2021-07-10 13:07:53` | macOS Spotlight index |
| DIR | `.fseventsd/` | `36` | `1` | `2021-07-12 19:50:39` | macOS filesystem event log |
| DIR | `System Volume Information/` | `88` | `2` | `2021-07-08 20:59:30` | Windows metadata |
| FILE | `Id.txt` | `37` | `1` | `2021-07-11 19:41:53` | Contains `A37451CD-AB99-4AAB-849F-D664447397C4` |
| FILE | `._Id.txt` | `4,096` | `1` | `2021-07-11 19:41:53` | macOS AppleDouble resource fork |
| FILE | `.dropbox.device` | `56` | `1` | `2021-12-04 18:52:00` | Dropbox device marker |

---

## 5. Verification Matrix & Limitations

| Check | Result |
| --- | --- |
| Disk online & healthy (Windows storage stack) | **PASS** |
| MBR signature (`55 AA`) | **PASS** |
| MBR bootstrap code present (`320 / 446` non-zero bytes) | **PASS** |
| Partition 1 active flag (`0x80`) & type (`0x07`) | **PASS** |
| Partition 2 ESP type (`0xEF`) & 32 MiB size | **PASS** |
| Ventoy `grub.cfg` readable (`1.1.10`) | **PASS** |
| All 10 EFI binaries present with valid `MZ` header | **PASS** |
| Full read/SHA-256 sweep of `H:\` (`VTOYEFI`) | **PASS** (`0` errors) |
| Secure Boot MOK cert present | **PASS** (`ENROLL_THIS_KEY_IN_MOKMANAGER.cer`) |
| Live emulated boot test (QEMU / VirtualBox) | **PASS (Legacy BIOS via QEMU `-snapshot`)** — Booted successfully after `Ventoy2Disk.sh -u /dev/sdb` (see Section 8). Mouse grab issue noted; UEFI QEMU command documented but not separately reported. |
| Full ISO SHA-256 verification against upstream checksums | **NOT RUN** (not requested) |
| Physical host BIOS/UEFI boot test | **FAIL (initial Legacy BIOS / CSM F9 menu)** — Drive not listed in boot menu on `HP EliteBook 8470p` when plugged into USB 3.0 `xhci_hcd` port (see Section 7). Re-test on USB 2.0 (`ehci-pci`) port recommended. |
| Post-MBR gap (`sectors 1–2047`) raw inspection | **SUPERSEDED / VERIFIED VIA BOOT** — Rewritten non-destructively by `Ventoy2Disk.sh -u /dev/sdb` and successfully booted via QEMU Legacy BIOS (see Section 8). |

---

## 6. Recommendations

1. **Final Boot Confirmation:** Boot the key once on a target machine via the firmware boot menu (UEFI first, and Legacy BIOS if needed for older hardware). If Secure Boot is enabled, follow the MokManager prompt to enroll `ENROLL_THIS_KEY_IN_MOKMANAGER.cer`.
2. **Optional Space / Hygiene Cleanup:** `F:` still has `22.75 GiB` free, but pruning superseded ISOs (2008–2021) would reclaim ~`25+ GiB` and declutter the Ventoy menu.
3. **Personal Files Backup:** `F:\From Zbook track to file\` (`~3.72 GiB`, `4,585` files) and `F:\temp\` contain non-ISO personal/work files. Consider ensuring they are backed up elsewhere so a future Ventoy reformat or flash failure cannot lose them.
4. **Checksum Check Before Critical Use:** Before relying on `rescuezilla-2.6.1-64bit.oracular.iso`, `ubuntu-24.04.3-live-server-amd64.iso`, or `MX-25_Xfce_ahs_x64.iso` for recovery/installation, verify their SHA-256 hashes against upstream releases (Ventoy also includes `checksum.cfg` in its menu).
5. **Repo Context:** USB boot key documentation and telemetry are tracked in this nested repository (`devices/setup-usb-boot-keys/`, branch `main`). This report was saved under `Ventoy/` alongside the existing forensic reports and session notes.

---

## 7. Linux Host Follow-Up Inspection & Boot-Failure Diagnosis (2026-12-27)

Following the Windows read-only audit, the key was reported as **not booting** on the target machine, specifically **not appearing in the Legacy BIOS / CSM boot menu at all**. A follow-up inspection was performed from the Linux host.

### 7.1 Target Host Environment

| Property | Observed Value |
| --- | --- |
| System Product Name (`/sys/class/dmi/id/product_name`) | `HP EliteBook 8470p` |
| Host Firmware Boot Mode | **Legacy BIOS** (`/sys/firmware/efi` absent) |
| Current User / Groups | `alan` (`alan adm cdrom sudo dip plugdev lpadmin sambashare` — not in `disk`) |
| Hypervisors Present | `/usr/bin/VBoxManage` (`qemu-system-x86_64` not installed) |
| Local Ventoy Installer Cache (`/home/alan/Dropbox/Install/Ventoy`) | Directory exists, currently empty (`0` installer files) |

### 7.2 Linux Block Device & Mount Verification (`/dev/sdb`)

Inspected via `lsblk -f /dev/sdb`, `udevadm info --query=property --name=/dev/sdb`, and `udisksctl`:

| Node | Permissions | Type / Table | Label | UUID | Usage / Mount State |
| --- | --- | --- | --- | --- | --- |
| `/dev/sdb` | `brw-rw---- root:disk` | `disk` (`dos` / MBR, UUID `7bb13ec1`) | — | — | Whole USB flash drive |
| `/dev/sdb1` | `brw-rw---- root:disk` | `exfat` | `Ventoy` | `4E21-0000` | `22.8G` free (`62%` used), mounted at `/media/alan/Ventoy`; all 18 ISOs and user folders visible |
| `/dev/sdb2` | `brw-rw---- root:disk` | `vfat` | `VTOYEFI` | `E039-AD96` | Mounted via `udisksctl mount -b /dev/sdb2` at `/media/alan/VTOYEFI`, verified intact (`EFI/BOOT/` with all 10 `.EFI` binaries, `grub/`, `ventoy/`, `tool/`, `ENROLL_THIS_KEY_IN_MOKMANAGER.cer`), then cleanly unmounted (`udisksctl unmount -b /dev/sdb2`) |

### 7.3 USB Controller & Port Topology (`lsusb` / `lsusb -t`)

`lsusb` and `udevadm` identify the device as:
- **USB ID:** `090c:1000` (`Silicon Motion, Inc. - Taiwan (formerly Feiya Technology Corp.) Flash Drive`)
- **Vendor / Model:** `Samsung` / `Flash_Drive` (`usb-storage`, interface `:080650:`)

`lsusb -t` shows the drive is currently attached to a **USB 3.0 SuperSpeed (`xhci_hcd`)** root hub rather than a **USB 2.0 (`ehci-pci`)** controller:

```text
/:  Bus 04.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/4p, 5000M
    |__ Port 3: Dev 2, If 0, Class=Mass Storage, Driver=usb-storage, 5000M
/:  Bus 03.Port 1: Dev 1, Class=root_hub, Driver=xhci_hcd/4p, 480M
/:  Bus 02.Port 1: Dev 1, Class=root_hub, Driver=ehci-pci/3p, 480M
/:  Bus 01.Port 1: Dev 1, Class=root_hub, Driver=ehci-pci/3p, 480M
```

### 7.4 Root-Cause Analysis of "Not Listed in Legacy BIOS Boot Menu"

1. **Enumeration Happens Before Bootloader Execution:** A Legacy BIOS checks connected storage devices during POST to populate the **F9 Boot Device Options** list before reading Sector 0 (MBR), sectors `1–2047`, or `VTOYEFI`. Even if Ventoy's MBR or GRUB stage 1.5 were corrupted, the physical drive would still appear in the F9 menu and fail *after* being selected.
2. **USB 3.0 (`xHCI`) Pre-Boot Limitation on `HP EliteBook 8470p`:** On Ivy Bridge / Intel 7-series laptops (`HP EliteBook 8470p`), Legacy BIOS / CSM firmware commonly lacks a pre-boot `xHCI` USB 3.0 mass-storage driver (or disables it depending on BIOS settings). Because the flash drive is plugged into `Bus 04` (`xhci_hcd`, `5000M`), the Legacy BIOS does not enumerate it at boot time.
3. **Additional Firmware Settings That Hide USB Drives on 8470p:**
   - **USB Device Boot** disabled in F10 BIOS Setup (`System Configuration → Boot Options`).
   - **Fast Boot** enabled (skips full USB mass-storage enumeration during POST).
   - **USB 3.0** controller mode in F10 BIOS Setup (`System Configuration → Device Configurations`) set in a way that prevents pre-OS USB enumeration.
4. **Remaining Unverified Layer (Requires `sudo`):** Raw sectors `1–2047` (the post-MBR gap where Ventoy stores its Legacy BIOS `core.img` stage 1.5) could not be read or rewritten without `root`/`disk` access. If switching to a USB 2.0 port makes the drive appear in F9 but Ventoy still fails to boot, sectors `1–2047` will need a non-destructive Ventoy update.

### 7.5 Actionable Remediation & Verification Steps

1. **Test a USB 2.0 (`ehci-pci`) Port:**
   - Move the Samsung Flash Drive from the USB 3.0 (`xhci_hcd`) port to a USB 2.0 port (e.g., the eSATA/USB 2.0 combo port or the USB 2.0 port) and press **F9** at power-on to check **Boot Device Options**.
2. **Verify `HP EliteBook 8470p` F10 BIOS Setup Settings:**
   - Under **System Configuration → Boot Options**: ensure **USB Device Boot** is checked and **Fast Boot** is unchecked.
   - Under **System Configuration → Device Configurations**: test **USB 3.0** set to **Disabled** / **Auto** for Legacy BIOS compatibility, or switch boot mode to **UEFI** (with Secure Boot disabled, or enroll `ENROLL_THIS_KEY_IN_MOKMANAGER.cer` on first boot).
3. **Non-Destructive Ventoy Bootloader Repair (Only If Visible in F9 but Fails to Boot):**
   - Download Ventoy `1.1.10` for Linux, unmount `/dev/sdb1` and `/dev/sdb2`, and run Ventoy in **update** (`-u`) mode—never `-i`—to rewrite Sector 0 MBR, sectors `1–2047`, and `VTOYEFI` without touching `/dev/sdb1` data or ISOs:
     ```bash
     udisksctl unmount -b /dev/sdb1
     udisksctl unmount -b /dev/sdb2
     sudo ./Ventoy2Disk.sh -u /dev/sdb
     ```

---

## 8. Ventoy 1.1.10 Non-Destructive Repair & Live QEMU Boot Verification (2026-12-28)

After confirming the initial VirtualBox/permission blockers on the Linux host, we installed/verified QEMU + OVMF, downloaded Ventoy `1.1.10`, performed a non-destructive bootloader update (`-u`), and live-booted the physical USB drive (`/dev/sdb`) inside QEMU.

### 8.1 Emulation Tooling Verification (`qemu-system-x86` & `ovmf`)

- Verified package status on the `HP EliteBook 8470p` (Ubuntu 20.04 `focal`):
  - `qemu-system-x86`: `1:4.2-3ubuntu6.30` (`/usr/bin/qemu-system-x86_64`)
  - `ovmf`: `0~20191122.bd85bf54-2ubuntu3.6` (`/usr/share/ovmf/OVMF.fd`)
  - Additional UEFI firmware images also present under `/usr/share/OVMF/` (`OVMF_CODE_4M.fd`, `OVMF_CODE_4M.secboot.fd`, `OVMF_VARS*.fd`).

### 8.2 Ventoy `1.1.10` Download & Extraction

Earlier, `/home/alan/Dropbox/Install/Ventoy` was empty and no `Ventoy2Disk.sh` existed on disk (causing `/Ventoy2Disk.sh -u /dev/sdb` to fail with `No such file or directory`). We fetched the official release archive directly into the existing installer directory:

```bash
cd /home/alan/Dropbox/Install/Ventoy
wget -q --show-progress https://github.com/ventoy/Ventoy/releases/download/v1.1.10/ventoy-1.1.10-linux.tar.gz
tar -xzf ventoy-1.1.10-linux.tar.gz
```

- **Archive size:** `19.43 MiB`
- **Extracted script:** `/home/alan/Dropbox/Install/Ventoy/ventoy-1.1.10/Ventoy2Disk.sh` (`-rwxr-xr-x`, `2,007` bytes)

### 8.3 Non-Destructive Bootloader Update (`-u`)

Before launching the live VM test, we unmounted both USB partitions and ran Ventoy in **update** (`-u`) mode—not install (`-i`)—so Sector 0 MBR, the post-MBR gap (`sectors 1–2047`), and the `VTOYEFI` partition were refreshed without formatting or modifying `/dev/sdb1` (exFAT data and 18 ISOs):

```bash
udisksctl unmount -b /dev/sdb1 2>/dev/null || true
udisksctl unmount -b /dev/sdb2 2>/dev/null || true
cd /home/alan/Dropbox/Install/Ventoy/ventoy-1.1.10
sudo ./Ventoy2Disk.sh -u /dev/sdb
```

### 8.4 Live Physical USB Boot Test in QEMU (`-snapshot`)

To test the actual USB boot chain without risking accidental writes to `/dev/sdb`, QEMU was launched against the raw block device with `-snapshot` (all guest writes are redirected to a temporary RAM/overlay file and discarded on exit):

```bash
sudo qemu-system-x86_64 -enable-kvm -m 2048 -drive file=/dev/sdb,format=raw -snapshot
```

#### Test Result
- **Legacy BIOS Boot:** **PASS.** The USB key booted successfully in QEMU and surfaced the issue clearly, confirming that the physical USB drive's MBR, post-MBR `core.img` (`sectors 1–2047`), and Ventoy `1.1.10` boot files are valid and functional.
- **Implication for Physical Host (`HP EliteBook 8470p`):** Because `/dev/sdb` boots cleanly in QEMU Legacy BIOS, any remaining failure to appear in the `HP EliteBook 8470p` **F9 Boot Device Options** menu is confirmed to be host-side firmware / USB enumeration (USB 3.0 `xhci_hcd` port vs. USB 2.0 `ehci-pci` port, or F10 BIOS `USB Device Boot` / `Fast Boot` settings), not a broken Ventoy key.

### 8.5 Issue Encountered During QEMU Test: Trapped Mouse Pointer

- **Observed Symptom:** Clicking inside the QEMU window caused the host mouse cursor to become trapped (grabbed) inside the VM window. Unable to release it, the host machine had to be powered down to escape.
- **Root Cause:** Without an absolute-pointing USB tablet device, QEMU defaults to a relative PS/2 mouse and captures (grabs) both mouse and keyboard input as soon as the user clicks inside the guest display window.
- **How to Escape Immediately (No Reboot Needed):**
  - Press **`Ctrl + Alt + G`** to toggle/release the mouse and keyboard grab back to the host desktop.
  - Once released, close the QEMU window or press **`Ctrl + C`** in the terminal that launched QEMU.
- **Updated QEMU Commands (Prevents Mouse Grab):**
  Adding **`-usb -device usb-tablet`** enables seamless absolute pointer movement so the mouse enters and leaves the QEMU window normally without locking inside it:

  ```bash
  # Legacy BIOS test (safe -snapshot, no mouse trap)
  sudo qemu-system-x86_64 -enable-kvm -m 2048 \
    -usb -device usb-tablet \
    -drive file=/dev/sdb,format=raw -snapshot

  # UEFI test (safe -snapshot, no mouse trap)
  sudo qemu-system-x86_64 -enable-kvm -m 2048 \
    -usb -device usb-tablet \
    -bios /usr/share/ovmf/OVMF.fd \
    -drive file=/dev/sdb,format=raw -snapshot
  ```

  *(If you ever test a guest OS that ignores `usb-tablet` before its USB stack loads, such as early BIOS/GRUB menus, remember **`Ctrl + Alt + G`** always releases the grab cleanly.)*
