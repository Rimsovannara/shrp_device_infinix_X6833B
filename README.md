# SkyHawk Recovery Project (SHRP-Reborn) Device Tree for Infinix Note 30 (`X6833B`) — Android 13

Standalone **SkyHawk Recovery Project Reborn (`shrp-12.1`)** device tree for the **Infinix Note 30 (`X6833B`, MediaTek MT6789 / Helio G99)** targeting **Android 13 / XOS 13.0.0** (`230113V298` / `230113V299`, GKI `5.10.136`).

## Highlights
- All **202 exact `230113V298` (`5.10.136`)** kernel modules + patched `transsion_touch_patched.ko` for working touchscreen in recovery
- Exact `230113V298` DTB (`209,006` B) & Virtual A/B `snapuserd`
- Full Android 13 FBEv2 + Metadata Encryption decryption stack (Trustonic `mcDriverDaemon`, `libMcClient.so`, KeyMint, Gatekeeper, and 26 `230113V298` `mcRegistry` trustlets)
- SHRP Dark theme, center notch padding, Express settings on `/data`, fixed USB (`adb`, `sideload`, `mtp`, `fastbootd`), and AWINIC `vibrator_single` haptics patch

## Building from Source

```bash
repo init --depth=1 -u https://github.com/SHRP-Reborn/manifest.git -b shrp-12.1
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags
git clone https://github.com/Rimsovannara/shrp_device_infinix_X6833B -b shrp-12.1 device/infinix/X6833B

source build/envsetup.sh
export ALLOW_MISSING_DEPENDENCIES=true
lunch twrp_X6833B-eng
mka -j$(nproc --all) adbd vendorbootimage
```

Automated builds run in `.github/workflows/Build SHRP.yml`.
