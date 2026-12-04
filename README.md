# PitchBlack Recovery Project (PBRP) Device Tree for Xiaomi `air`

Device tree for building **PitchBlack Recovery Project (PBRP `android-12.1`)** for:
- **Xiaomi Redmi 13C 5G** (`air`)
- **Xiaomi Redmi 13R 5G** (`air`)
- **POCO M6 5G** (`air`)

## Specifications
| Component | Details |
| :--- | :--- |
| **SoC** | MediaTek Dimensity 6100+ (`MT6835`) |
| **Architecture** | `arm64-v8a` (Virtual A/B, GKI, `vendor_boot` v4) |
| **Partition Size** | `vendor_boot` = 64 MB (`67,108,864` bytes, `lz4_legacy` + AVB) |
| **Android Support** | Android 14 / 15 / 16 / 17 (HyperOS & AOSP / MistOS / LineageOS) |
| **Decryption** | Universal MITEE KeyMint + Gatekeeper + Keystore2 (`99` / `2099-12-31` universal patch props) |
| **Features** | Touch (`nt36528_spi`, `ft8057p_spi`), Display, Backlight, Torch (`/sys/class/leds/led_torch_2`), Vibrator, ADB/MTP/OTG, Fastbootd, Virtual A/B OTA |

## Flashing (Safe Recommended Method)
Always back up your current working `vendor_boot` first and flash standalone `vendor_boot.img` to your **current active slot only**:
```bash
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
```

## Credits
- [@suchit-7x](https://github.com/suchit-7x) (`twrp_device_xiaomi_air` `pbrp` base)
- [@vbs_1](https://github.com/vbs-1) & `@dream_7x` (MT6835 MITEE decryption)
- [@heppysingh](https://github.com/heppysingh) (`ofox_air` & universal decryption fixes)
- [PitchBlackRecoveryProject](https://github.com/PitchBlackRecoveryProject)
