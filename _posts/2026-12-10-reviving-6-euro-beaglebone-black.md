# Reviving a €6 "Defective" BeagleBone Black Using an ESP32, UART Booting, and a USB Stick (No SD Card Required)

Buying "defective" single-board computers on eBay is always a gamble. When I picked up a broken **BeagleBone Black** for **€6**, I had no idea if the main AM335x SoC was fried, if the power management IC (PMIC) was dead, or if it simply had a corrupted bootloader. 

To make things more interesting, I didn't have a dedicated USB-to-TTL serial cable, a Mini-USB cable, or even a spare microSD card lying around. All I had on my desk was a bench DC power supply, a multimeter, an **ESP32 dev board**, a regular **USB flash drive**, and a **Fedora Linux** workstation.

Here is the complete, step-by-step account of how I diagnosed the board, improvised a 3.3V serial adapter, booted U-Boot over UART, identified the real hardware failure (a dead onboard eMMC chip), and brought the board back to life running Debian 12 from a USB stick.

---

## Step 1: Safe Power-Up and Polarity Verification

Before applying power to an unknown board, getting the power input right is critical—especially on the BeagleBone Black, which famously **lacks reverse-polarity protection** on its 5V DC barrel jack. Reversing the voltage feeds +5V directly into the ground plane of the **TPS65217C PMIC**, burning it out almost instantaneously.

* **Connector:** 5.5 mm outer diameter × 2.1 mm inner diameter DC barrel jack
* **Voltage:** 5V DC (1A–2A recommended)
* **Polarity:** **Center-positive** (+5V on the inside pin, GND on the outer barrel)

I set my Eventek bench DC power supply to **5.0V** and plugged it in.

### Initial Symptoms: A Seemingly Dead Board
* The single blue **`PWR`** LED next to the barrel jack turned on.
* All **four blue `USER` LEDs** near the Ethernet port stayed completely off.
* Current draw on the bench power supply sat flat at **0.17 A (170 mA)**—well below the normal 300–450 mA boot draw.

---

## Step 2: Improvising a 3.3V USB-to-UART Adapter with an ESP32

Without serial console output, it is impossible to tell whether the board is failing in hardware or stalling in software. Because the BeagleBone Black uses **3.3V logic** on its serial header (`J1`), a standard 5V Arduino Uno could damage the UART pins without a voltage divider. An **ESP32 dev board**, however, operates natively at 3.3V and includes an onboard USB-to-Serial bridge chip (CP2102/CH340).

By tying the ESP32's **`EN` (Enable/Reset) pin to `GND`**, the ESP32 microcontroller is held in reset—putting its `TX0` and `RX0` pins into a high-impedance state so you can borrow its USB-to-Serial chip directly.

### Wiring (BeagleBone `J1` Header to ESP32)
On the BeagleBone Black, Pin 1 of the 6-pin `J1` serial header is marked with a white dot closest to the barrel jack:

| BeagleBone Black (`J1` Header) | ESP32 Dev Board | Purpose |
| :--- | :--- | :--- |
| **Pin 1** (`GND` — white dot) | **GND** | Common ground reference |
| **Pin 4** (`BBB RX`) | **RX0** | Connects to USB-UART bridge TX |
| **Pin 5** (`BBB TX`) | **TX0** | Connects to USB-UART bridge RX |
| *(On ESP32 itself)* **`EN`** | **`GND`** | Holds ESP32 CPU in reset |

*(Note: Never connect 3.3V or 5V power pins between the two boards—power each separately. Also note that `TX` connects to `TX0` and `RX` connects to `RX0` because the labels on the ESP32 board refer to the disabled ESP32 chip rather than the USB bridge.)*

To verify the improvised bridge before blaming the BeagleBone, I shorted `TX0` and `RX0` together on the ESP32 and opened `screen /dev/ttyUSB0 115200` on Fedora. Every character I typed echoed back cleanly—confirming the adapter worked. Yet when wired to the BeagleBone Black, the serial console remained completely silent.

---

## Step 3: Multimeter Triage & The `S2` Boot Button Breakthrough

With UART completely silent—not even printing the AM335x ROM bootloader's fallback `CCCC` characters—I checked the power rails and reset lines on the `P9` expansion header with a multimeter:

1. **`P9 Pin 3/4` (`VDD_3V3`) to `GND`:** Measured **~3.0V–3.3V** (confirming the PMIC was alive and generating 3.3V).
2. **`P9 Pin 10` (`SYS_RESETn`) to `GND`:** Measured **~3.0V** high (confirming the PMIC had completed its power-up sequence and released the AM335x CPU from reset).
3. **`J1 Pin 5` (`BBB TX`) to `GND`:** Measured a constant **3.4V** (pulled high/idle, but zero serial transmission).

### Why Was the CPU Out of Reset Yet Silent?
On power-up, the TI AM335x ROM bootloader checks boot devices in a default sequence determined by the `SYSBOOT` pins:
1. **MMC1** (Internal 4GB eMMC)
2. **MMC0** (microSD card slot)
3. **UART0** (Serial)
4. **USB0** (Client USB)

If the internal eMMC controller hardware locks up during initialization, the ROM bootloader can hang waiting for `MMC1` before ever reaching `UART0`.

To test this theory, I held down the **`S2` (Boot) button** near the microSD slot while cycling the 5V power supply. Holding `S2` changes the `SYSBOOT` configuration to skip the internal eMMC (`SPI -> microSD -> USB0 -> UART0`).

Immediately, the terminal filled with:
```text
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
```
**The processor was alive!** The `C` characters are the AM335x ROM bootloader requesting an XMODEM-CRC serial transfer over UART0.

---

## Step 4: Booting U-Boot Over UART (XMODEM & YMODEM)

Because I didn't have a microSD card, the next goal was to push U-Boot directly into the BeagleBone's RAM over the ESP32 serial bridge. This requires a two-stage transfer:
1. **Stage 1 (`u-boot-spl.bin`):** Sent via **XMODEM (`sx`)** into the AM335x internal SRAM.
2. **Stage 2 (`u-boot.img`):** Sent via **YMODEM (`sb`)** into DDR3 RAM.

### Extracting and Aligning U-Boot from a Debian 12 Image
On my Fedora PC, I installed `picocom` and `lrzsz` (`sudo dnf install picocom lrzsz`) and downloaded the latest BeagleBoard AM335x Debian 12 image (`am335x-debian-12.15-base-v6.18-armhf-2026-11-24-4gb.img`).

I extracted the raw bootloader sectors from the image:
```bash
mkdir -p ~/bbb-recover/my-extracted && cd ~/bbb-recover
dd if=am335x-debian-12.15-base-v6.18-armhf-2026-11-24-4gb.img of=my-extracted/u-boot-spl.bin bs=512 skip=256 count=256
dd if=am335x-debian-12.15-base-v6.18-armhf-2026-11-24-4gb.img of=my-extracted/u-boot.img bs=512 skip=768 count=2048
```

#### Two Gotchas When Sending Stage 1 (`SPL`) Over UART:
1. **SRAM Size Limit:** The extracted `u-boot-spl.bin` was padded to 128 KB (`1024` XMODEM blocks), causing `sx` to time out at block `915` (~114 KB) once the AM335x internal SRAM filled up.
2. **The 520-Byte SD/eMMC Header:** When booting from SD/eMMC, `MLO` starts with a 512-byte `CHSETTINGS` configuration header plus an 8-byte GP header (`520` bytes total). When booting over UART, the ROM bootloader jumps directly to byte 0—meaning those 520 header bytes must be stripped so execution begins at the ARM exception vector table.

Stripping the 520-byte header and trimming the padding to `108,544` bytes solved both issues:
```bash
dd if=my-extracted/u-boot-spl.bin of=u-boot-spl-uart.bin bs=1 skip=520 count=108544
```
Verifying with `hexdump -C -n 16 u-boot-spl-uart.bin` confirmed the ARM branch vector (`0f 00 00 ea 14 f0 9f e5`) sat right at offset `0x00`.

### Transferring Stage 1 and Stage 2
1. Open `picocom` with `--noreset` (`-r`) and `sx`:
   ```bash
   picocom -r -b 115200 /dev/ttyUSB0 --send-cmd "sx -vv"
   ```
2. Hold `S2`, power-cycle the BeagleBone Black, release `S2`, and press `Ctrl+A` then `Ctrl+S` to send `u-boot-spl-uart.bin`.
3. As soon as Stage 1 executed, the serial console printed:
   ```text
   U-Boot SPL 2022.04-g5509547b (Jan 22 2026 - 19:56:08 +0000)
   Trying to boot from UART
   CCC
   ```
4. Exit `picocom` without resetting the serial port (`Ctrl+A`, then `Ctrl+Q`), send `u-boot.img` via YMODEM (`sb`), and immediately reconnect:
   ```bash
   sb -vv my-extracted/u-boot.img > /dev/ttyUSB0 < /dev/ttyUSB0 && picocom -r -b 115200 /dev/ttyUSB0
   ```
5. Hitting Spacebar caught the autoboot countdown and dropped straight into the **`=>`** U-Boot prompt!

---

## Step 5: Booting from a USB Flash Drive & Discovering the Dead eMMC

Initially, I planned to use U-Boot's `ums 0 mmc 1` command to expose the internal eMMC over Mini-USB and re-flash it. However, I didn't have a Mini-USB cable (the small port next to the USB-A host port on the BeagleBone Black is Micro-HDMI, not Micro-USB).

Instead, I flashed the Debian 12 `.img` file onto a standard **7.5 GB USB flash drive** on Fedora:
```bash
sudo dd if=am335x-debian-12.15-base-v6.18-armhf-2026-11-24-4gb.img of=/dev/sdb bs=4M status=progress conv=fsync
```
Then I plugged the USB stick into the BeagleBone Black's full-size **USB-A host port**.

### Finding the Kernel & Initrd on USB
At the U-Boot `=>` prompt, `run bootcmd_usb0` failed because BeagleBone's default script hardcoded `mmc 0:1`. Inspecting the USB partitions with `ls usb 0:1`, `ls usb 0:2`, and `ls usb 0:3 /boot` revealed that the root filesystem and `/boot` directory lived on **partition 3 (`usb 0:3`)**:
* `/boot/vmlinuz-6.18.64-bone64`
* `/boot/initrd.img-6.18.64-bone64` (`9,286,479` bytes = `0x8db34f`)
* `/boot/dtbs/6.18.64-bone64/am335x-boneblack.dtb`

### The Smoking Gun: `mmc1` Hardware Timeouts
When I first booted using `am335x-boneblack.dtb`, the kernel stalled while probing `mmc1` (the internal Micron `M62704` eMMC), spewing repeated 10-second hardware interrupt timeouts:
```text
[   22.497229] mmc1: Timeout waiting for hardware interrupt.
[   22.502705] mmc1: sdhci: ============ SDHCI REGISTER DUMP ===========
...
[   22.573897] mmc1: sdhci: Cmd:       0x0000123a | Max curr: 0x00000000
```
**Mystery solved:** The onboard Micron eMMC chip itself was physically dead. That explained both why the board hung at `0.17A` on power-up without `S2` and why it could never be re-flashed.

### The Fix: Disabling the Dead eMMC via `am335x-bone.dtb`
Right inside `/boot/dtbs/6.18.64-bone64/`, alongside `am335x-boneblack.dtb`, sits **`am335x-bone.dtb`**—the device tree for the original BeagleBone White, which has **no onboard eMMC**.

Booting with `am335x-bone.dtb` and passing the exact hex size of the initrd (`0x8db34f`) completely bypassed `mmc1`:
```text
usb start
load usb 0:3 0x82000000 /boot/vmlinuz-6.18.64-bone64
load usb 0:3 0x88000000 /boot/dtbs/6.18.64-bone64/am335x-bone.dtb
load usb 0:3 0x88080000 /boot/initrd.img-6.18.64-bone64
setenv bootargs console=ttyS0,115200n8 root=/dev/sda3 rootwait rw
bootz 0x82000000 0x88080000:0x8db34f 0x88000000
```
*(Memory map note: `0x82000000` is `loadaddr` (32 MB into DDR3 RAM), `0x88000000` is `fdtaddr` (128 MB), and `0x88080000` is `rdaddr`—placed so the uncompressed kernel, Device Tree Blob, and initrd never overwrite each other.)*

---

## Step 6: Fixing Two USB-Root Gotchas in `/etc/fstab` and `systemd`

Because the Debian image expected to boot from an SD card (`/dev/mmcblk0`), booting from a USB stick (`/dev/sda`) triggered two userspace issues—both easily fixed by mounting `/dev/sdb3` on Fedora (`sudo mount /dev/sdb3 /mnt/bbb`):

1. **Emergency Mode Loop (`/etc/fstab`):**
   `/etc/fstab` hardcoded `/dev/mmcblk0p1`, `/dev/mmcblk0p2`, and `/dev/mmcblk0p3`. Updating those entries to `/dev/sda3` (`/`), `/dev/sda1` (`/boot/firmware`, with `nofail`), and `/dev/sda2` (`swap`, with `nofail`) eliminated the 90-second mount timeout.
2. **Automatic Reboot Loop (`bbbio-set-sysconf.service`):**
   At ~63 seconds into every boot, the system automatically rebooted. Checking the offline systemd journal (`sudo journalctl -D /mnt/bbb/var/log/journal -b 0`) revealed the culprit:
   ```text
   BeagleBone bbbio-set-sysconf[554]: FAILED: /dev/mmcblk0: does not exist
   BeagleBone bbbio-set-sysconf[663]: Rebooting after setting up sysconf.txt options
   ```
   Masking `bbbio-set-sysconf.service` (`sudo ln -sf /dev/null /mnt/bbb/etc/systemd/system/bbbio-set-sysconf.service`) stopped the reboot loop permanently.

---

## Step 7: Automating UART + USB Boot with a Single Script (`boot-bbb.sh`)

Because the AM335x ROM bootloader cannot initialize the USB-A host port on its own, booting without an SD card requires loading U-Boot over UART whenever power is cycled. To make this effortless, I wrote a small automation script (`~/bbb-recover/boot-bbb.sh`) on Fedora that waits for `C`, pushes `u-boot-spl-uart.bin` and `u-boot.img`, paces the U-Boot commands so no characters are dropped at 115200 baud, and drops directly into `picocom`:

```bash
#!/usr/bin/env bash
set -e

PORT="/dev/ttyUSB0"
DIR="$HOME/bbb-recover"

send_line() {
    local line="$1"
    for (( i=0; i<${#line}; i++ )); do
        printf "%s" "${line:$i:1}" > "$PORT"
        sleep 0.005
    done
    printf "
" > "$PORT"
}

echo "1. Configuring $PORT at 115200 baud..."
stty -F "$PORT" 115200 cs8 -cstopb -parenb raw -echo

echo "2. Hold S2 on BeagleBone Black, power-cycle it, and release S2."
echo "   Waiting for 'C' from ROM bootloader..."
while true; do
    CHAR=$(dd if="$PORT" bs=1 count=1 2>/dev/null || true)
    if [[ "$CHAR" == "C" ]]; then
        break
    fi
done

echo "3. Sending Stage 1 (u-boot-spl-uart.bin) via XMODEM..."
sx -vv "$DIR/u-boot-spl-uart.bin" > "$PORT" < "$PORT"

echo "4. Waiting for SPL 'C'..."
while true; do
    CHAR=$(dd if="$PORT" bs=1 count=1 2>/dev/null || true)
    if [[ "$CHAR" == "C" ]]; then
        break
    fi
done

echo "5. Sending Stage 2 (u-boot.img) via YMODEM..."
sb -vv "$DIR/my-extracted/u-boot.img" > "$PORT" < "$PORT"

echo "6. Stopping U-Boot autoboot..."
sleep 0.4
printf " 
" > "$PORT"
sleep 0.4
printf " 
" > "$PORT"

echo "7. Sending USB Linux boot commands..."
sleep 2
send_line "usb start"
sleep 4
send_line "load usb 0:3 0x82000000 /boot/vmlinuz-6.18.64-bone64"
sleep 3
send_line "load usb 0:3 0x88000000 /boot/dtbs/6.18.64-bone64/am335x-bone.dtb"
sleep 2
send_line "load usb 0:3 0x88080000 /boot/initrd.img-6.18.64-bone64"
sleep 3
send_line "setenv bootargs console=ttyS0,115200n8 root=/dev/sda3 rootwait rw"
sleep 0.5
send_line "bootz 0x82000000 0x88080000:0x8db34f 0x88000000"

echo "8. Opening picocom console..."
exec picocom -r -b 115200 "$PORT"
```

---

## The Result

After logging in with the default credentials (`debian` / `temppwd` and setting a new password), my **€6 "defective" BeagleBone Black** is up and running smoothly:

```text
debian@BeagleBone:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           481Mi        48Mi       379Mi       940Ki        66Mi       433Mi
Swap:          752Mi          0B       752Mi
debian@BeagleBone:~$ uname -a
Linux BeagleBone 6.18.64-bone64 #1 SMP PREEMPT Tue Nov 17 20:43:14 UTC 2026 armv7l GNU/Linux
```

### Next Steps for Standalone Booting
I later put the bootloader on microSD and made this board start without holding `S2`. The working connection is a **10 kΩ pull-down from `P8_43` (`SYSBOOT2`) to `P8_1` (`GND`)**, fitted with power disconnected. S2 pulls this signal low; a pull-up to 3.3 V would be the wrong direction. The card preparation, wiring photo, and verified netboot are in the [follow-up post]({{ '/blog/beaglebone-black-sd-boot-dead-emmc/' | relative_url }}).
