# Conversational Artifact Archive Manifest

**Date:** 2026-12-28 (UTC)  
**Scan Root:** `~/.gemini/antigravity-cli/brain/` (11 conversation directories)  
**Deduplication Method:** Exact SHA-256 hash comparison against all files in `devices/` repositories (excluding `.git/`)

---

## Summary

| Category | Count |
| --- | ---: |
| Total conversations scanned | `11` |
| Total conversational artifacts found | `5` |
| Unique artifacts approved & copied | `3` |
| Exact duplicates ignored (already in version control) | `2` |
| Excluded temporary media files (`.tempmediaStorage/*.png`) | `4` |

---

## Artifact Disposition Table

| Status | Source Conversation / Artifact | Bytes | SHA-256 (prefix) | Destination / Existing Match | Notes |
| --- | --- | ---: | --- | --- | --- |
| **Copied** (`y`) | `143d2d19-57b5-4c01-bccb-65b9e07d6bd4/rescuezilla_2.6.2_MD5SUM.txt` | `343` | `c46945d20f954865` | `devices/setup-usb-boot-keys/Ventoy/rescuezilla-2.6.2-md5sums.txt` | MD5 checksums for Rescuezilla `2.6.2` `.deb` and 4 64-bit ISOs. |
| **Copied** (`yes`) | `76c73a81-0eaa-4967-8c35-78b00e9918f0/elitebook_ssd_recovery_plan.md` | `2,341` | `2f10e1a3a9d57c44` | `devices/ap-elitebook-win10-setup/docs/hp-elitebook-8470p-ssd-recovery-plan.md` | `ddrescue` / `e2fsck` / swap plan for HP EliteBook 8470p SanDisk → BIWIN 1TB SSD migration (moved from `ap-elite-setup` desktop repo). Historical Dec 24, 2026 snapshot preserved verbatim; BIWIN M100 1TB is now installed as `/dev/sda`. |
| **Copied** (`y`) | `eab2ae4a-6a23-4a42-910e-426744684555/ventoy_2_implementation_and_test_plan.md` | `7,257` | `22dbf8d4f788d294` | `devices/setup-usb-boot-keys/ventoy-2-key/ventoy-2-implementation-and-test-plan.md` | Ventoy 2 (128 GB USB) upgrade, F6 GRUB, persistence, and `TC-01`–`TC-08` test plan. Historical Sept 3, 2026 snapshot preserved verbatim (references `casper-rw`, later superseded by `writable` for Ubuntu 24.10 Oracular). |
| **Duplicate** (ignored) | `e6111a8d-7df6-4f52-a046-889cd0685206/session_technical_notes_2026-09-06.md` | `13,216` | `c817abe57055c564` | `devices/setup-usb-boot-keys/ventoy-2-key/session_technical_notes_2026-09-06.md` | Byte-for-byte identical (SHA-256 match); skipped. |
| **Duplicate** (ignored) | `e6111a8d-7df6-4f52-a046-889cd0685206/troubleshooting_persistence_and_usb_boot_hang.md` | `3,275` | `6d861fc9f1a64547` | `devices/setup-usb-boot-keys/ventoy-2-key/troubleshooting_persistence_and_usb_boot_hang.md` | Byte-for-byte identical (SHA-256 match); skipped. |

---

## Excluded Non-Artifact Files

The following files reside under `.tempmediaStorage/` in conversation `bf1a60f8-5216-4d78-80a1-7234c0621841` and were excluded as temporary media attachments rather than conversational artifacts:

| File | Bytes | SHA-256 (prefix) |
| --- | ---: | --- |
| `bf1a60f8-5216-4d78-80a1-7234c0621841/.tempmediaStorage/media_1788422099401.png` | `111,512` | `540f32b71a0c781f` |
| `bf1a60f8-5216-4d78-80a1-7234c0621841/.tempmediaStorage/media_1788424038241.png` | `233,714` | `64b515b118121842` |
| `bf1a60f8-5216-4d78-80a1-7234c0621841/.tempmediaStorage/media_1788424610673.png` | `73,116` | `75ee42b0828c03e7` |
| `bf1a60f8-5216-4d78-80a1-7234c0621841/.tempmediaStorage/media_1788428843500.png` | `65,102` | `bef630038608e075` |
