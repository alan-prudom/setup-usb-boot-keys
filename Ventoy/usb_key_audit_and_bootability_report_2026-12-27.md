# USB Boot Key Audit & Bootability Report

**Date:** 2026-12-27 (UTC)  
**Host OS:** Windows (PowerShell inspection, read-only)  
**Device:** Samsung Flash Drive (`Disk 1`, 64 GB, Ventoy `1.1.10`)  
**Key Identifier (`F:\Id.txt`):** `A37451CD-AB99-4AAB-849F-D664447397C4`  
**Overall Verdict:** Structurally **bootable** for both **Legacy BIOS (MBR)** and **UEFI** (`x86_64`, `ia32`, `aa64`, `mips64el`). No read errors were encountered across the `VTOYEFI` boot partition. Live firmware/VM boot testing was **not** executed because no hypervisor/emulator (`qemu-system-x86_64` or `VBoxManage`) is installed on this host.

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
| Live emulated boot test (QEMU / VirtualBox) | **NOT RUN** (neither `qemu-system-x86_64` nor `VBoxManage` installed on host) |
| Full ISO SHA-256 verification against upstream checksums | **NOT RUN** (not requested) |
| Physical host BIOS/UEFI boot test | **NOT RUN** (requires reboot / second machine) |

---

## 6. Recommendations

1. **Final Boot Confirmation:** Boot the key once on a target machine via the firmware boot menu (UEFI first, and Legacy BIOS if needed for older hardware). If Secure Boot is enabled, follow the MokManager prompt to enroll `ENROLL_THIS_KEY_IN_MOKMANAGER.cer`.
2. **Optional Space / Hygiene Cleanup:** `F:` still has `22.75 GiB` free, but pruning superseded ISOs (2008–2021) would reclaim ~`25+ GiB` and declutter the Ventoy menu.
3. **Personal Files Backup:** `F:\From Zbook track to file\` (`~3.72 GiB`, `4,585` files) and `F:\temp\` contain non-ISO personal/work files. Consider ensuring they are backed up elsewhere so a future Ventoy reformat or flash failure cannot lose them.
4. **Checksum Check Before Critical Use:** Before relying on `rescuezilla-2.6.1-64bit.oracular.iso`, `ubuntu-24.04.3-live-server-amd64.iso`, or `MX-25_Xfce_ahs_x64.iso` for recovery/installation, verify their SHA-256 hashes against upstream releases (Ventoy also includes `checksum.cfg` in its menu).
5. **Repo Context:** USB boot key documentation and telemetry are tracked in this nested repository (`devices/setup-usb-boot-keys/`, branch `main`). This report was saved under `Ventoy/` alongside the existing forensic reports and session notes.
