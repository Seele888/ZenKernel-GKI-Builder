# SeeleKernel — PLC110 build branch

This branch adds a dedicated build path for the **OnePlus Ace 5 Ultra (PLC110 / OP60EDL1)** using the official OnePlus **MT6991 Android 15 / Linux 6.6.89** source release.

> The original Builder workflow targets Moto G73 / Android 12 / GKI 5.10. Use the separate PLC110 workflow below for this branch.

## Build the PLC110 kernel

1. Open **Actions**.
2. Select **SeeleKernel - OnePlus Ace 5 Ultra (PLC110)**.
3. Click **Run workflow**.
4. Download the workflow artifact `SeeleKernel-PLC110-MT6991-A15-6.6.89`.

The artifact is intended to contain:
- `Image` — compiled ARM64 kernel image
- `Image.sha256` — image checksum
- `SeeleKernel-PLC110-MT6991-A15-6.6.89-AK3.zip` — device-guarded AnyKernel3 package
- `dist/` — official build distribution outputs

## Target source pins

- Kernel: [OnePlusOSS/android_kernel_oneplus_mt6991](https://github.com/OnePlusOSS/android_kernel_oneplus_mt6991/tree/oneplus/mt6991_v_15.0.2_ace5_ultra)
- MTK modules and device tree: [OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991](https://github.com/OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6991/tree/oneplus/mt6991_v_15.0.2_ace5_ultra)

See [seelekernel/README.md](seelekernel/README.md) for pinned commits, build details, driver patch integration and flashing cautions.

## Scope

This branch is for transparent, documented kernel drivers, normal Linux interfaces, official source builds and AK3 packaging. It does not re-enable the old hidden Paradise syscall transport, stealth controls, process hiding or unauthorized cross-process memory access.
