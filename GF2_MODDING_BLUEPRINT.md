# Panasonic Lumix DMC-GF2 - Reverse Engineering & Modding Blueprint

- **Firmware**: `GF2__V11.bin` (v1.12, 15599104 bytes)
- **MD5 (@0x040)**: `1e5bca8e4f1120c1f779d7f3ad450311` (verified)
- **SHA-256 roundtrip**: `39403bcf70db42549ac6a29622c768f3c7f6e1e3fa0f769c2ed690ae2ab148c1`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **6 268 functions** (99.94% clean, 254 767 lines, 5.97 MB)

## Partitions (2)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `program` | `0x600` | `0xe80000` (14848 KB) | `0x00000000` |
| `01` | `eep` | `0xe80600` | `0x60000` (384 KB) | `0x00fa0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: GF2 v1.12 ===
Partitions: 2
Program VMA (detected): 0x40000000
Free Code Cave (0xFF) : 0xe7fe34..0xe7ffff (0.4 KB)
  DMC-          -> 0x222ef0:"DMC-GF1"
  .upd          -> 0xa2f495:"{a:\\%s.upd", 0xa2f4a0:"a:\\%se.upd"
  .AHX          -> 0x20f746:"A:\\GF2.AHX", 0x20f752:"A:\\GF2E.AHX"
  FIRMWARE.BIN  -> 0x232685:"B:\\FIRMWARE.BIN", 0x232695:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x232667:"@B:\\ROMDATA.BIN", 0x232676:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x20d4fb:"@B:\\SETUP.ADJ", 0x20d509:"A:\\SETUP.ADJ"
  .RW2          -> 0x202556:".RW2", 0x237353:".RW2", 0x23779a:".RW2"
  .RAW          -> 0x20255c:".RAW", 0x237359:".RAW", 0x2377a0:".RAW"
  AVCHD         -> 0xa13a04:"{AVCHD_ROOT", 0xa140e9:"{\\PRIVATE\\AVCHD", 0xa140f0:"\\AVCHD"
```
