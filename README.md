# OrangeFox fox_16.0 device tree: Xiaomi Redmi Note 11 (spes/spesn)

Ported from the supplied OrangeFox `fox-12.1` tree for the OrangeFox `fox_16.0` manifest. The device-specific partition layout, recovery fstab, init scripts, and kernel dependency are retained.

## Build

Use a Linux build host with the OrangeFox Android 16 source tree:

```bash
mkdir -p ~/OrangeFox_16.0
cd ~/OrangeFox_16.0
repo init --depth=1 -u https://gitlab.com/OrangeFox/Manifest.git -b fox_16.0
repo sync -c -j$(nproc) --no-clone-bundle --no-tags

git clone <this-device-tree> device/xiaomi/spes
git clone -b main-a16-sm8250-base https://github.com/muralivijay/kernel_xiaomi_spes kernel/xiaomi/spes
git clone -b lineage-23.2-caf https://github.com/LineageOS/android_hardware_qcom_bootctrl hardware/qcom-caf/bootctrl

export ALLOW_MISSING_DEPENDENCIES=true
export FOX_BUILD_DEVICE=spes
export FOX_BUILD_TYPE=Unofficial
export OF_MAINTAINER="Your Name"
source build/envsetup.sh
lunch twrp_spes-bp2a-eng
mka recoveryimage
```

`twrp.dependencies` records the same kernel repository and revision. Replace `<this-device-tree>` with the URL of your fork or local repository. OrangeFox-specific `FOX_*` flags are set in `vendorsetup.sh` as required by the build system.

## Port notes

- Added the Android 16 `bp2a` lunch target and kept the generic `twrp_spes-eng` target.
- Enabled the documented A/B build flag; retained the tree's Virtual A/B setting.
- Changed the build label to `Unofficial` and removed the previous maintainer name so local builds do not claim official status.
- Stopped forcing the bundled Magisk 26.3 installer; its ZIP remains in `addon/` but is unused. Use a current Magisk package if needed.
- Kept hardware-sensitive settings, including boot header 3, recovery-as-boot, partition sizes, dynamic partition layout, and FBE configuration.

This is a source-tree port; a complete OrangeFox source checkout and device are needed to verify compilation, boot, decryption, and flashing behavior.
