# Kernel Patches
This repository contains scripts and patches for [lemonade/lemonadep kernel](https://github.com/Gamesmes90/android_kernel_oneplus_sm8350)

### Features
The compiled kernel will have the following features
- [BORE Scheduler](./patches/0001-BORE-scheduler.patch)
- [Droidspaces](./patches/0003-Droidspaces-support.patch)
- [BakaSU](https://github.com/Baka-SU/BakaSU) with [SUSFS Inline Hook](https://bakasu.org/guide/build#susfs)
- [Custom Defconfig](./patches/0002-defconfig.patch)
- [USB 2 Fast Charge](./patches/0004-oplus_chg-charger-Implement-usb2-fast-charge-mode.patch) [From crDroid](https://github.com/crdroidandroid/android_kernel_oneplus_sm8350/commit/ecd4fd900611)
- [Haptic Level Adjustment](./patches/0005-aw8697-Add-haptic-level-adjustment.patch) [From crDroid](https://github.com/crdroidandroid/android_kernel_oneplus_sm8350/commit/e24e38bde9bab3ef15f53e666ab6ed574d676da3)


### Usage
Use [patch_kernel.sh](./patch_kernel.sh) to apply these patches
```
./patch_kernel.sh [Kernel Repo Path]
```

Compile the kernel using the [build repository](https://github.com/Gamesmes90/build_android_kernel_oneplus_sm8350)