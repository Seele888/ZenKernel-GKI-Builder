# SeeleKernel — OnePlus Ace 5 Ultra

Dedicated build path for **OnePlus Ace 5 Ultra (PLC110 / OP60EDL1)**, MediaTek **MT6991**, Android 15, Linux **6.6.89**.

## Build target

| Item | Pinned target |
|---|---|
| Device model | PLC110 |
| Device codename | OP60EDL1 |
| SoC | MediaTek MT6991 |
| Android generation | Android 15 |
| Kernel | Linux 6.6.89 |
| Kernel source | OnePlusOSS/android_kernel_oneplus_mt6991 |
| Kernel source commit | `dfafb3d50681153837aa4dabcd5b647afc990f07` |
| MTK modules / device tree | OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991 |
| Modules source commit | `76d6e1e5b8deb0bcd00355d7a9e68638a501d8bc` |

## Build

Run **Actions → SeeleKernel - OnePlus Ace 5 Ultra (PLC110) → Run workflow**.

The workflow:
1. Checks out the two official source repositories at pinned commits.
2. Installs the Android Clang `r510928` prebuilt required by the pinned kernel config.
3. Applies reviewed patches from `seelekernel/patches/*.patch`, if present.
4. Uses OnePlus's MTK device-module build configuration with the explicit `gki_defconfig` baseline.
5. Builds the kernel and external device modules.
6. Checks that the output is Linux 6.6.89 and packages the Image with a device-guarded AnyKernel3 installer.
7. Uploads the Image, checksum, distribution files and AK3 ZIP as workflow artifacts.

## Driver integration

Place reviewed, ordinary Linux driver changes as patch files in `seelekernel/patches/`. A driver intended to be built into the kernel must be integrated through its Kconfig/Makefile and selected as `=y`; merely copying a source file or UAPI header does not make it part of the Image.

The patch stage deliberately uses `git apply --check` and fails closed if a patch does not apply cleanly. Keep the patch series small and reviewable.

## Scope

This branch is for transparent, documented kernel drivers, normal Linux interfaces, device build integration and AK3 packaging. It does not restore hidden syscall control channels, stealth mechanisms, process hiding, or unauthorized cross-process memory access.

## Important flashing note

The generated AK3 ZIP is device-guarded and targets the boot partition on an A/B device. It is still a custom kernel build: verify that the phone is on the matching PLC110 firmware/kernel family, keep the original boot image available, and have a tested recovery/restore route before flashing. A successful CI build is not proof of runtime compatibility.
