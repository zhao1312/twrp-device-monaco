# TWRP Device Tree for XTC Z11 (monaco)

Device tree for building TWRP recovery for the XTC Z11 smartwatch.

## Device Info

- **Device:** XTC Z11 (小天才)
- **Codename:** monaco
- **SoC:** Qualcomm Snapdragon Wear 4100+ (SW5100)
- **Architecture:** ARM64 (arm64-v8a + armeabi-v7a)
- **Android:** 11 (R)
- **Screen:** 640x400, DPI 416
- **Partition layout:** Virtual A/B with dynamic partitions (super)
- **Encryption:** FBE (File-Based Encryption)

## Features

- Full touch GUI (landscape_mdpi theme, 640x400 custom resolution)
- Dynamic partitions (super) support
- Virtual A/B support
- FBE decryption support
- ADB support in recovery
- USB OTG support
- Prebuilt kernel from stock recovery.img

## Build

Use with [Action-TWRP-Builder](https://github.com/azwhikaru/Action-TWRP-Builder):

- **MANIFEST_URL:** https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git
- **MANIFEST_BRANCH:** twrp-12.1
- **DEVICE_TREE_URL:** https://github.com/zhao1312/twrp-device-monaco
- **DEVICE_TREE_BRANCH:** main
- **DEVICE_PATH:** device/XTC/monaco
- **DEVICE_NAME:** monaco
- **MAKEFILE_NAME:** twrp_monaco
- **BUILD_TARGET:** recovery
