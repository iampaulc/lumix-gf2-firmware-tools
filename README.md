# Panasonic Lumix DMC-GF2 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6,268 functions / 254,767 lines of C)** for the **Panasonic Lumix DMC-GF2** (Micro Four Thirds, Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD `encMode=2` Encryption Verified Bit-for-Bit**:
  - Block cipher: **AES-128-CBC** (per-model 128-bit key, 16-byte IV at `@0x080..0x08F`).
  - MD5 verified (`@0x040`): `1e5bca8e4f1120c1f779d7f3ad450311`.
  - Roundtrip verified: `SHA-256 = 39403bcf70db42549ac6a29622c768f3c7f6e1e3fa0f769c2ed690ae2ab148c1`.
- **Full C Decompilation Included (`decompiled/gf2_program_all.c`)**:
  - `00_program.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **6,268 functions** decompiled (**99.94% clean**, **254,767 lines of C**, ~5.97 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 2 Partitions Extracted (`decrypted_partitions/`)** (`00_program.bin` + `01_eep.bin`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/gf2_program_all.c` | Full Ghidra 12.2 C decompilation of `00_program.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 2 extracted partitions + `partitions.json` |
| `GF2__V11.bin` / `GF2__V11_DECRYPTED.bin` | Official & decrypted v1.12 firmware images |
| `GF2_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info GF2__V11.bin
node lumix_fw_tool.mjs decrypt GF2__V11.bin GF2__V11_DECRYPTED.bin
node lumix_fw_tool.mjs scan GF2__V11_DECRYPTED.bin
node lumix_fw_tool.mjs unpack GF2__V11_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack GF2__V11_DECRYPTED.bin decrypted_partitions GF2_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt GF2_MOD_DEC.bin GF2_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/00_program.bin gf2_program.elf auto
```
