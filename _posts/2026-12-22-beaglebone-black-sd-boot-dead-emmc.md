---
title: Booting a BeagleBone Black from microSD with a dead eMMC
description: Preparing a bootloader-only microSD card, bypassing a failed eMMC with SYSBOOT2, and netbooting Linux without holding S2.
date: 2026-12-22 12:00:00 +0100
tags:
  - beaglebone
  - embedded
  - u-boot
  - microSD
  - netboot
  - linux
---

My €6 BeagleBone Black was [running again over UART and a USB stick]({{ '/blog/reviving-6-euro-beaglebone-black/' | relative_url }}), but every cold boot still meant holding S2 and uploading two U-Boot stages. The onboard eMMC is faulty: with the default boot order, the processor tries it first and the serial console stays silent. I finally had a microSD card, so I moved SPL and U-Boot onto it and made the board select the card without touching S2.

The result is a short boot chain: **ROM → microSD SPL → microSD U-Boot → kernel, device tree and initramfs over TFTP**. The SD card holds only the bootloader; Linux still comes from the Fedora workstation. This is the same [kernel and netboot workspace]({{ '/blog/beaglebone-black-kernel-netboot-workspace/' | relative_url }}) as before.

<figure>
  <img src="{{ '/assets/images/bbb_sysboot2_sdcard_setup.png' | relative_url }}" alt="BeagleBone Black with a microSD card inserted and a 10 kΩ resistor wired between P8_43 SYSBOOT2 and P8_1 ground" loading="lazy">
  <figcaption>The tested setup: P8_43 through 10 kΩ to P8_1 ground. The breadboard holds the resistor; it is not connected to 3.3 V.</figcaption>
</figure>

## Why the card alone was not enough

The BeagleBone Black's normal ROM boot order starts with the onboard eMMC (MMC1), then microSD (MMC0). Holding S2 changes a boot-configuration bit and skips eMMC. On this board, eMMC does not merely contain a bad filesystem: it stalls hardware access, so the ROM does not reach the card in the normal sequence. The [BeagleBoard hardware documentation](https://docs.beagleboard.org/boards/beaglebone/black/ch06.html#boot-configuration-design) describes the boot order and says S2 changes the signal from high to low.

Putting U-Boot on microSD therefore removed the serial upload, but I still needed S2 until I changed that boot-configuration signal. The resistor wiring is below. First I made and tested the card with S2, so the two possible failures stayed separate.

## Make a bootloader-only microSD card

I used the SPL and U-Boot already extracted from the same Debian image I used for UART recovery: `~/bbb-recover/my-extracted/u-boot-spl.bin` (131,072 bytes) and `u-boot.img` (1,048,576 bytes). They came from sectors 256 and 768 of `am335x-debian-12.15-base-v6.18-armhf-2026-11-24-4gb.img`. The raw SPL file includes the SD/eMMC header; the shorter `u-boot-spl-uart.bin` deliberately does not, so it is the wrong file for this card.

My card appeared on Fedora as a removable 14.6 GB `/dev/sda`. **Check `lsblk` on your own machine and replace `/dev/sda` below with the actual card device. These commands erase its existing partition table and boot partition.** In my case the card still contained a Raspberry Pi image, which I no longer needed.

```bash
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,LABEL,MODEL,TRAN,RM,MOUNTPOINTS
udisksctl unmount -b /dev/sda1
printf 'label:dos\nstart=8192,size=131072,type=c,bootable\n' | sudo sfdisk --wipe always /dev/sda
sudo mkfs.vfat -F 32 -n BOOT /dev/sda1
sudo dd if="$HOME/bbb-recover/my-extracted/u-boot-spl.bin" of=/dev/sda bs=512 seek=256 conv=notrunc,fsync status=progress
sudo dd if="$HOME/bbb-recover/my-extracted/u-boot.img" of=/dev/sda bs=512 seek=768 conv=notrunc,fsync status=progress
```

The MBR has one 64 MiB FAT32 partition beginning at sector 8192 (4 MiB). The bootloader lives *before* it:

| Data | Start sector | Byte offset | Size |
|---|---:|---:|---:|
| SPL, including SD header | 256 | 128 KiB | 128 KiB |
| U-Boot image | 768 | 384 KiB | 1 MiB |
| FAT32 partition | 8192 | 4 MiB | 64 MiB |

The FAT32 partition is useful space for future files, but this particular SPL/U-Boot pair loads from raw sectors. Copying `u-boot.img` into the FAT partition would not reproduce the Debian image's boot layout. The source files matched the corresponding byte ranges in that image; I also read the card back after writing:

```bash
sudo cmp -n 131072 -i 131072:0 /dev/sda "$HOME/bbb-recover/my-extracted/u-boot-spl.bin" &&
sudo cmp -n 1048576 -i 393216:0 /dev/sda "$HOME/bbb-recover/my-extracted/u-boot.img" &&
echo 'Both bootloader stages verified'
sync && udisksctl power-off -b /dev/sda
```

With the card inserted in the unpowered board, I held S2 while applying power. The serial console reached U-Boot, proving the card was bootable. U-Boot then tried its default `distro_bootcmd`, including a TFTP request for `zImage` from the router; that was U-Boot's automatic boot path, not a card-writing failure.

## Make SD boot win without holding S2

`SYSBOOT2` is exposed on **P8_43**. S2 pulls it low during power-up. A [BeagleBoard forum discussion](https://forum.beagleboard.org/t/bootloader-mlo-u-boot-and-boot-button/19666) suggests a 10 kΩ resistor from that pin to ground as a removable way to get the same boot selection. With power completely disconnected, I wired:

```text
P8_43 (SYSBOOT2) ── 10 kΩ ── P8_1 (GND)
```

**Ground matters here.** My [earlier post]({{ '/blog/reviving-6-euro-beaglebone-black/' | relative_url }}) incorrectly proposed a pull-up from P8_43 to 3.3 V. That is the opposite of what S2 does. Do not copy that old connection. P8_43 is also `LCD_DATA2`, so a permanent pull-down can interfere with display use; this board has no display attached. BeagleBoard's hardware guide recommends gating boot-pin overrides with reset for designs that use those signals after boot. This removable resistor is the tested setup for this particular board, not a general cape design.

On the next cold power-up I did **not** touch S2. Serial output started with:

```text
U-Boot SPL 2022.04-g5509547b (Jan 22 2026 - 19:56:08 +0000)
Trying to boot from MMC1
...
U-Boot 2022.04-g5509547b (Jan 22 2026 - 19:56:08 +0000)
```

The `MMC1` text is U-Boot's numbering in this log; the bootloader bytes were read from the newly prepared microSD card. The decisive comparison was that the same board had produced no serial output without S2 before the resistor, but now reached the U-Boot prompt and booted Linux without S2.

## Reuse the same TFTP boot script

I added `--source uart|sd` to `boot-bbb-into-uboot.sh` in the [bbb workspace](https://codeberg.org/daniel-petrovic/bbb). UART remains the default. In SD mode the script skips XMODEM/YMODEM, opens the serial console, interrupts U-Boot's zero-second autoboot, then either stops at `=>` or sends the existing TFTP commands. My adapter happened to enumerate as `/dev/ttyUSB1` this time:

```bash
./boot-bbb-into-uboot.sh uboot --source sd --port /dev/ttyUSB1
./boot-bbb-into-uboot.sh boot --source sd --port /dev/ttyUSB1 --server 192.168.0.59
```

The Fedora TFTP server still runs separately:

```bash
sudo ./scripts/netboot-server.sh --no-dhcp
```

The board received `192.168.0.66` by DHCP and downloaded `zImage`, `am335x-bbbdev.dtb`, and `initramfs.cpio.gz` from `192.168.0.59`. The board-specific DTB disables the failed eMMC in Linux, so the kernel does not waste time probing it. All three downloads completed, and Linux reached the shell. I repeated the full run after fitting the resistor, this time powering on without S2.

There is still a PC and TFTP server in this boot chain. What the SD card and resistor removed was the manual button press and the UART transfer of U-Boot on every power cycle.
