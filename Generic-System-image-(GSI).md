## What is a GSI?

First of all, the UBPorts definition of a GSI is different from the Android definition, but both are generic. The UBPorts root file system was always generic and in most cases just works. But the developers were porting the Halium system image to add device specific support to the UBPorts Android Container. This would include things such as HALs and various configurations.

After Google introduced Project Treble with Android 8, all device-specific parts of the system image were moved to the vendor partition, and now we can use a GSI (A Generic System Image) over one vendor partition.

In Halium v9, we use this adventure and now have a totally generic system image with the root file system.

## What devices can use Halium 9 and a GSI?
Halium v9 is for phones that areleased with Android 8 (Oreo) or later, in other words -- Any device that has the `vendor` partition. Devices without a vendor partition, or released prior to Android 8, it is suggested that you refer to the "Halium 7" Portings.

### AB/A-Only/System-as-Root?
The UBPorts GSI is compatible with any, this means that you don't have to worry about these.

## GSI Requirements
The only requirement for booting the GSI is having a Halium patched kernel (see Kernel Patching for more). Keep in mind that having the Android 9 Firmware as a GSI base installed is mandatory. It may work with Android 8.0 and 8.1 vendors, but it is experimental and not yet supported.

## Download Link
You can download it at [https://mirrors.lolinet.com/firmware/halium/GSI](https://mirrors.lolinet.com/firmware/halium/GSI)

## Installation
> Format data in a custom recovery (such as TWRP) \
> Flash `halium-boot.img` to the device \
> Flash `GSI.zip`

## Building a Patched Kernel or `halium-boot`
There's 2 ways of building the kernel, the first of which is using Halium boot. This requires downloading the full Halium source. See [Halium 9](https://github.com/ubports/porting-notes/wiki/Halium-9).

Alternatively, you can build the kernel standalone;
> Get the Kernel Source for your device \
> Patch the kernel (See the Common Patches) \
> Build and Flash the Kernel ([More Info](https://forum.xda-developers.com/android/software-hacking/reference-how-to-compile-android-kernel-t3627297)) \
> Flash [`halium-ramdisk`](https://mirrors.lolinet.com/firmware/halium/GSI/tools/halium-ramdisk.zip)

## Common Patches

> First, patch `defconfig` using [this](https://github.com/erfanoabdi/halium-boot/blob/halium-9.0/check-kernel-config) script.

To get media working correctly, you need to update AppArmor in the kernel. Check the links below.

> [Kernel 3.18 Patches](https://github.com/MotoZ-2016/android_kernel_motorola_msm8996/commits/halium-9.0/security/apparmor) \
> [Kernel 4.4 Patches](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commits/halium-9.0/security/apparmor) \
> [Kernel 4.9 Patches](https://github.com/erfanoabdi/android_kernel_motorola_sdm632/commits/halium-9.0/security/apparmor) \
> [Kernel 4.14 Patches](https://github.com/kdrag0n/proton_zf6/commits/halium/security/apparmor)

To fix very early crashes (with no trace in `/proc/last_kmsg`) on Samsung Qualcomm devices after enabling `CONFIG_SECURITY_APPARMOR`:
> disable `CONFIG_RKP_CFP`, `CONFIG_RKP_CFP_JOPP`, `CONFIG_RKP_CFP_ROPP` (Qualcomm RKP control flow protection) and `CONFIG_FIVE` (Samsung file-based task integrity verifier). Those conflict with security modules that are not SELinux.

Fix device bootloop to `fastboot` after enabling `CONFIG_VT`
> [Revert "tty: move tty\_port workqueue to be a kthread"](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commit/6e9ee368bf929a8c9ddafff1d2bb8d0bcca55117)

To fix `hwbinder` HALs crashing
> [Revert "binder: create node flag to request sender's security context"](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commit/d6d8b51485eaf02933055e2d201c338bca1020f6)

If `qcacld3` wifi is broken, the kernel has real IPA issues. The suggestion is to use the clean, stock source code. A temporary solution is to disable `ipa3`. However this breaks mobile data
> [Disable IPA3](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commit/213b5b80308acc356c4e31c8b5be0b3e57a73e97)

> Make a new service that does echo 1 > /dev/ipa and make it run with systemd on boot

Fix QTI Service crashing
> [rmnet USB Commits](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commits/halium-9.0/drivers/usb)

To load kernel modules from the vendor partition
> ["kernel: module: Ignore all magic mismatches"](https://github.com/erfanoabdi/android_kernel_motorola_sdm632/commit/a1d16bf0f1dd79f1d693b690e49a80447b1fc0bb)

To run `anbox`
> Pick [`anbox` Binder](https://github.com/ubuntu-touch-lavender/kernel/commit/4f1985f0864418b59a87fedff7ebf3d59d9f6c93) and [configs](https://github.com/ubuntu-touch-lavender/kernel/commit/31eafeddb9ca2015546c17fc1c665955c13214d9)

On msm-4.19 and later, the `synx` driver (part of the camera stack) has a bug with large PIDs. If you see your camera HAL crashing for no obvious reason after a certain amount of uptime, try the following patch
> [msm: synx: Prevent synx base ids from being negative](https://github.com/PeterCxy/kernel_sony_sm8250/commit/f44e8c89001a2e2e6b0142ab8bb2739c171b0046)

## Troubleshooting
If the device crashed to *Failed to Boot* on networks, try flashing [Halium-boot\_no\_console\_patch](https://mirrors.lolinet.com/firmware/halium/GSI/tools/Halium-boot_no_console_patch.zip)

The Password is `phablet`. To connect to the shell, you can connect via SSH by running `ssh phablet@10.15.19.82`.

To get the camera working, you need to run the following commands in a terminal

```bash
wget https://static.peat-network.xyz/junk/ubports/com.ubuntu.camera_3.1.2+gstdroid3_armhf.click
pkcon install-local --allow-untrusted com.ubuntu.camera_3.1.2+gstdroid3_armhf.click
```
