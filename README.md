# lumix-g100-firmware-tools

Firmware container analysis and partition extraction (**Read-Only**) for **Panasonic Lumix G100** (`G100_V13.bin`, v1.30 (0x0130)), powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)**.

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Panasonic Lumix **G100** ("MC301" (rev 0x0130)) |
| **Firmware File** | `G100_V13.bin` (100.53 MB, v1.30 (0x0130)) |
| **Container** | `UPD\0` `encMode=0 / hashMode=3` + ECDSA P-256 |
| **Partitions** | 36 partitions |
| **Support Status** | **READ-ONLY** (container & partition table unpackable; `flg=3` code partitions are 5-round AES-128-CBC encrypted + ECDSA P-256 signed — NO CFW / flashing possible) |
| **Official Download** | https://av.jpn.support.panasonic.com/support/share2/eww/com/dsc/fts/zip/G100_V13.zip |

## Usage

```bash
node open-camera-firmware.mjs info G100_V13.bin
node open-camera-firmware.mjs unpack G100_V13.bin decrypted_partitions/
```

## Ghidra C Export (`ghidra_export/`)

Headless Ghidra 12.2 (`ARM:LE:32:v7`) export on `03_program.bin` (16042 functions; `flg=3` partitions remain AES-128-CBC encrypted without per-model key).
