### What is GSI?
First of all, I should mention ubports GSI definition is different from android, but both are generic.  
ubports root file system was always generic and works for most cases, but devs were porting halium system image to add device-specific (HALs and configs) support to ubports Android container.  
But after project treble which introduced in android 8, all device-specific parts of android system image moved to vendor partition and we can use "Generic system images" over one vendor partition.  
In halium version 9, we use this adventure and have a totally generic system image + root file system.  

### What phones can use halium 9 and GSI?
Halium version 9 is basically for phones released with android 8 or later, in other words devices with vendor partition.  
Devices without vendor partition or released before android 8 is suggested to see "halium 7" portings.  
#### AB/A-Only/System-as-root?
This GSI is compatible with any partition types. 

### Requirements for using GSI?
The only Requirement of booting GSI is having Halium patched kernel. See Kernel patching section  
Keep in mind having **android 9 firmware installed** on the device as GSI base is mandatory (GSI can be used on android 8.0 and 8.1 vendors but experimental and not supported yet)  

### Download link:
https://mirrors.lolinet.com/firmware/halium/GSI/

### How to install GSI?
* FORMAT data in custom recovery (TWRP recommended)
* Flash halium-boot.img of your device
* Flash GSI zip

### How to build patched kernel or halium-boot?
there's 2 way of building kernel, first is using halium boot which requires downloading full halium source. see [Halium-9](https://github.com/ubports/porting-notes/wiki/Halium-9)  

or just build kernel standalone:
* Get kernel source code of your device
* Patch kernel (See [common kernel patches section](https://github.com/ubports/porting-notes/wiki/Generic-system-image-(GSI)#common-kernel-patches))
* Build and flash kernel [More info](https://forum.xda-developers.com/android/software-hacking/reference-how-to-compile-android-kernel-t3627297)
* Flash [halium-ramdisk](https://mirrors.lolinet.com/firmware/halium/GSI/tools/halium-ramdisk.zip)
* Flash [apparmor_enabler](https://mirrors.lolinet.com/firmware/halium/GSI/tools/apparmor_enabler.zip)

### Common kernel patches:
* First of all patch defconfig using this [script](https://github.com/erfanoabdi/halium-boot/blob/halium-9.0/check-kernel-config)
* In order to get media working you need to update in apparmor in kernel, check links below as example
  * [3.18 apparmor patches](https://github.com/MotoZ-2016/android_kernel_motorola_msm8996/commits/halium-9.0/security/apparmor)
  * [4.4 apparmor patches](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commits/halium-9.0/security/apparmor)
  * [4.9 apparmor patches](https://github.com/erfanoabdi/android_kernel_motorola_sdm632/commits/halium-9.0/security/apparmor)
  * [4.14 apparmor patches](https://github.com/kdrag0n/proton_zf6/commits/halium/security/apparmor)
* Fix device bootloop to fastboot after enabling CONFIG_VT
  * [revert "tty: move tty_port workqueue to be a kthread"](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commit/6e9ee368bf929a8c9ddafff1d2bb8d0bcca55117)
* To fix hwbinder hals crashing
  * [revert "binder: create node flag to request sender's security context"](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commit/d6d8b51485eaf02933055e2d201c338bca1020f6)
* If qcacld3 wifi is broken kernel have real ipa issues, our suggestion is to use clean stock source code, temp solution is to disable ipa3 but this breaks mobile data
  * [Disable IPA3](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commit/213b5b80308acc356c4e31c8b5be0b3e57a73e97)
* To fix QTI service crashing
  * Pick [rmnet usb commits](https://github.com/moto-SDM660/android_kernel_motorola_sdm660/commits/halium-9.0/drivers/usb)
* To load kernel modules from vendor partition
  * Pick ["kernel: module: Ignore all magic mismatches"](https://github.com/erfanoabdi/android_kernel_motorola_sdm632/commit/a1d16bf0f1dd79f1d693b690e49a80447b1fc0bb)
* To run anbox
  * Pick [anbox Binder](https://github.com/ubports-lavender/kernel/commit/4f1985f0864418b59a87fedff7ebf3d59d9f6c93) and [configs](https://github.com/ubports-lavender/kernel/commit/31eafeddb9ca2015546c17fc1c665955c13214d9)

### Troubleshooting:
* If device crashed to "Failed to boot" on networks, flash [Halium-boot_no_console_patch](https://mirrors.lolinet.com/firmware/halium/GSI/tools/Halium-boot_no_console_patch.zip)
* Password is "phablet"
* To connect to shell use `ssh phablet@10.15.19.82`
* In order to get camera working need to run commands below in terminal:
```
wget https://static.peat-network.xyz/junk/ubports/com.ubuntu.camera_3.1.2+gstdroid3_armhf.click
pkcon install-local --allow-untrusted com.ubuntu.camera_3.1.2+gstdroid3_armhf.click
```
