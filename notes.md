# Notes: U-Boot on a Raspberry Pi 3 Model B+

**1.1 What is the trade-off between a full clone and a shallow, single-branch clone?**
A full clone has every commit, it is slow and large. A shallow clone downloads only one version, it has only the needed files.

**1.2 and 1.3 Which architecture, defconfig and toolchain?**
Architecture = 64-bit (AArch64)
efconfig = rpi_arm64_defconfig
Toolchain = aarch64--glibc--stable-2025.08-1

**1.6 What is the DTB naming pattern, and what is the name for a Raspberry Pi 2 Model B?**
The pattern is `<SoC>-rpi-<number>-<model>.dtb`. For a Pi 2 Model B, U-Boot's file is `bcm2836-rpi-2-b.dtb`.


## Part 2: Firmware and SD card

**Why are files from outside U-Boot needed?**
DRAM, reads `config.txt`, and loads the file named by `kernel=`. U-Boot can't start without it, and its source isn't available, so it has to come from the firmware repo.

Boot order on my board:

```
ROM -> bootcode.bin -> start.elf + fixup.dat -> config.txt -> u-boot.bin
```

**2.2 Which files does the Pi 4 need, and which does it skip?**

bootcode.bin is skipped.
The disable-bt.dtbo is needed.

**Why is the `start*.elf` filename different across models?**
 GPU generation requires its own firmware, and naming them differently allows a single SD card image to support multiple Pi models simultaneously.

**2.3 config.txt**
boot/config.txt
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt


## Changes from the Pi 4 instructions

files used for Raspi 3b+:
bootcode.bin
start.elf
fixup.dat
bcm2710-rpi-3-b-plus.dtb