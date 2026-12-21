---
title: A minimal Linux kernel and TFTP netboot workspace for the BeagleBone Black
description: Building an AM335x kernel from tinyconfig fragments, a static BusyBox initramfs, QEMU/U-Boot netboot checks, and loading it all over TFTP from U-Boot on a board with a dead eMMC.
date: 2026-12-21 12:00:00 +0100
tags:
  - beaglebone
  - linux
  - kernel
  - embedded
  - netboot
  - u-boot
  - tftp
  - qemu
  - fedora
---

After bringing the €6 BeagleBone Black back to life with Debian on a USB stick, the next thing I wanted was to boot a kernel I built myself. The dead eMMC is still dead, so the boot path stays the same: push SPL and U-Boot over UART, then let U-Boot fetch the kernel, device tree and initramfs over TFTP instead of reading them from a stick.

What follows is how the workspace in `~/workspace/bbb` is put together, and the things that went wrong along the way. I kept it all behind a Makefile and a handful of scripts, mostly because I won't remember these commands in a month. The workspace is on Codeberg as [daniel-petrovic/bbb](https://codeberg.org/daniel-petrovic/bbb) — only the scripts, configs, device tree and initramfs files are in the repo, while the upstream sources and build output are fetched/generated locally with `make sources`.

<figure>
  <img src="{{ '/assets/images/bbb-tinylinux.jpg' | relative_url }}" alt="BeagleBone Black">
  <figcaption>BeagleBone Black</figcaption>
</figure>

## What is in the box

| Component | Version | Notes |
|---|---|---|
| Kernel | Linux 6.19.14 | AM335x, `tinyconfig` + config fragments |
| Toolchain | Bootlin `armv7-eabihf--musl--stable-2026.08-1` | GCC 15.3.0, `arm-buildroot-linux-musleabihf-` |
| Userland | BusyBox 1.38.0 | statically linked, packed into an initramfs |
| U-Boot | 2026.10 | only for the QEMU netboot simulation |
| Host | Fedora 44, QEMU 10.2.2, dnsmasq 2.92 | build and TFTP/DHCP server |

The board keeps its existing U-Boot (2022.04 from the Debian image); the 2026.10 build is only there for the simulator. The layout is deliberately flat:

```text
bbb/
├── Makefile
├── env.sh                      # paths, toolchain prefix, board defaults
├── configs/                    # kernel fragments (minimal, net, qemu)
├── dts/am335x-bbbdev.dts       # BeagleBone Black with mmc2/eMMC disabled
├── rootfs/initramfs/           # /init and /etc/init.d/rc.local
├── scripts/
│   ├── fetch-sources.sh        # download and extract dl/ -> src/, toolchain/
│   ├── build-kernel.sh         # tinyconfig + fragments -> zImage, DTB, modules
│   ├── build-busybox.sh        # static busybox -> out/busybox/root
│   ├── build-initramfs.sh      # cpio.gz for a kernel variant
│   ├── build-uboot.sh          # U-Boot for QEMU virt
│   ├── publish-tftp.sh         # stage files in out/tftp/
│   ├── run-qemu.sh             # QEMU virt direct-boot smoke test
│   ├── sim-uboot-netboot.py    # U-Boot + e1000 + TFTP + bootz in QEMU
│   ├── netboot-server.sh       # dnsmasq DHCP/TFTP server for the board
│   ├── test-netboot-server.sh  # rootless netns test of that server
│   └── netns-dhcp-client.py    # raw-socket DHCP client used by the test
├── dl/                         # upstream tarballs
├── src/                        # linux-6.19.14, busybox-1.38.0, u-boot-2026.10
├── toolchain/                  # extracted Bootlin toolchain
├── out/                        # build trees, artifacts, tftp root
└── logs/                       # last build/run logs
```

On Fedora 44 the host packages were the usual kernel build dependencies plus the netboot tooling:

```bash
sudo dnf install gcc make flex bison bc perl elfutils-libelf-devel openssl-devel \
    ncurses-devel diffutils qemu-system-arm dnsmasq picocom lrzsz curl cpio gzip
```

`make sources` pulls the four tarballs into `dl/` and unpacks them; the workspace already has them in `src/` and `toolchain/`. `env.sh` just exports the paths, `CROSS_COMPILE`, `ARCH=arm`, `JOBS`, and the serial/TFTP defaults (`BBB_TTY=/dev/ttyUSB0`, `BBB_BAUD=115200`).

## Starting from `tinyconfig`

Rather than taking `omap2plus_defconfig` and turning things off, I started from `make tinyconfig` and merged small fragments on top with `merge_config.sh`:

```bash
make -s -C "$KSRC" ARCH=arm O="$O" tinyconfig
"$KSRC/scripts/kconfig/merge_config.sh" -m -O "$O" "$O/.config" \
    configs/bbb_minimal.fragment configs/bbb_net.fragment
make -s -C "$KSRC" ARCH=arm O="$O" olddefconfig
make -s -C "$KSRC" ARCH=arm CROSS_COMPILE="$CROSS_COMPILE" O="$O" -j"$JOBS" \
    zImage modules
```

`scripts/build-kernel.sh {minimal|net|qemu}` wraps that, copies in the board DTS, builds the DTBs and stages any modules. Each variant gets its own build directory under `out/build/`. After changing a fragment, `RECONFIG=1 ./scripts/build-kernel.sh net` regenerates `.config`; otherwise the rebuild is incremental.

Layered fragments turned out to be a good fit here. The difference between a console-only kernel and one that can use the board's peripherals is visible in a few files instead of in a 4,000-line `.config`:

| Variant | Fragments | Result |
|---|---|---|
| `minimal` | `bbb_minimal.fragment` | 968 KiB `zImage`: AM33xx UP, 8250-OMAP console, devtmpfs, initramfs, modules |
| `net` | `bbb_minimal` + `bbb_net.fragment` | 1.7 MiB `zImage`: adds CPSW/MDIO/PHY, MMC, ext4/vfat, I2C, SPI, RTC, watchdog |
| `qemu` | `qemu_virt.fragment` | 887 KiB `zImage` for QEMU `virt` only: SMP, PL011 console |

The first build also taught me two things about `tinyconfig` the hard way:

```text
# tinyconfig starts with MMU=n; ARCH_MULTI_V7/SOC_AM33XX depend on it
CONFIG_MMU=y
CONFIG_ARCH_MULTIPLATFORM=y
CONFIG_ARCH_MULTI_V7=y
CONFIG_SOC_AM33XX=y
# CONFIG_SMP is not set

# hard-float musl userspace needs FPU/NEON context switching
CONFIG_VFP=y
CONFIG_NEON=y
```

Without `CONFIG_MMU=y` the platform and SoC symbols silently stay off, and the kernel ends up built for ARMv7-M. And since both the toolchain and BusyBox are hard-float musl, missing `CONFIG_VFP=y`/`CONFIG_NEON=y` means every userspace binary — starting with `/init` — dies with `SIGILL` as soon as it runs.

The `net` fragment only adds what is needed to make the board useful: `TI_CPSW` and `TI_DAVINCI_MDIO` for Ethernet, `SMSC_PHY` for the LAN8710A PHY, `MMC_OMAP_HS` for microSD, ext4/vfat, `I2C_OMAP`, `SPI_OMAP24XX` + `SPI_SPIDEV`, `RTC_DRV_OMAP` and `OMAP_WATCHDOG`. The resulting config and images land in `out/bbb/`.

## The device tree: keeping the dead eMMC out

The only board-specific change so far is the device tree. In the mainline DTS the microSD slot is `mmc1` and the onboard eMMC is `mmc2`, so `dts/am335x-bbbdev.dts` wraps the stock BeagleBone Black tree and disables the eMMC node:

```dts
#include "am335x-boneblack.dts"

/ {
	model = "TI AM335x BeagleBone Black (bbbdev, eMMC disabled)";
};

&mmc2 {
	status = "disabled";
};
```

That keeps the kernel from probing the broken Micron chip while leaving microSD alone. The build script drops this file into `src/linux-6.19.14/arch/arm/boot/dts/ti/omap/am335x-bbbdev.dts` (the DTS files live under `ti/omap` in 6.19) and builds `am335x-bbbdev.dtb`.

## A static BusyBox initramfs

For userland I only needed a shell and enough tools to inspect the board, not a full Debian rootfs. I built BusyBox with the same cross toolchain and forced it static:

```bash
make -s -C "$BUSYBOX_SRC" O="$O" ARCH=arm CROSS_COMPILE="$CROSS_COMPILE" defconfig
sed -i -e 's/^# CONFIG_STATIC is not set$/CONFIG_STATIC=y/' \
       -e 's/^# CONFIG_UDHCPC is not set$/CONFIG_UDHCPC=y/' "$O/.config"
make -s -C "$BUSYBOX_SRC" O="$O" ARCH=arm CROSS_COMPILE="$CROSS_COMPILE" oldconfig
make -s -C "$BUSYBOX_SRC" O="$O" ARCH=arm CROSS_COMPILE="$CROSS_COMPILE" -j"$JOBS"
make -s -C "$BUSYBOX_SRC" O="$O" ARCH=arm CROSS_COMPILE="$CROSS_COMPILE" \
    CONFIG_PREFIX="$ARTIFACTS/busybox/root" install
```

The binary that comes out is a static ARM ELF with the applets I care about (`sh`, `udhcpc`, `tftp`, `ip`, `insmod`, ...). Packing the initramfs means copying that BusyBox install together with `/init`, `/etc/init.d/rc.local`, `bin/sh -> busybox` and any staged modules under `/lib/modules`, then wrapping it up as a gzipped newc cpio archive:

```bash
(cd "$stage" && find . -print0 | cpio --null -o -H newc --owner=0:0 2>/dev/null | gzip -9) \
    > "$ARTIFACTS/initramfs-net.cpio.gz"
```

`init` mounts `devtmpfs`, `proc`, `sysfs` and `tmp`, prints a banner with `/proc/version`, the kernel cmdline and `/proc/device-tree/model`, loads any `cpsw*.ko` it finds in `/lib/modules`, runs `rc.local` and drops to a shell with `exec setsid cttyhack /bin/sh`. The kernel runs it via `rdinit=/init`.

`rc.local` is only there to bring up networking if `eth0` exists. By default it runs `udhcpc -i eth0 -q -n -t 3 -T 2`; if you want a fixed address, you can pass it on the kernel command line instead:

```text
bbbip=192.168.7.2/24 bbbgw=192.168.7.1
```

The console is `console=ttyS0,115200n8` (8250-OMAP UART0). A build ends with three files in `out/tftp/`:

```text
out/tftp/zImage               # net kernel (1,764,280 bytes in this build)
out/tftp/am335x-bbbdev.dtb    # board DTB (70,361 bytes)
out/tftp/initramfs.cpio.gz    # busybox userland (828,683 bytes)
```

## Testing what can be tested without the board

QEMU 10.2.2 has no upstream AM335x/BeagleBone machine (the old OMAP3 board support never made it upstream), and Renode does not model AM335x for Linux either. So the AM335x kernel and DTB themselves can only be tested on the board. Everything around them — toolchain, config, initramfs, userland, TFTP and the U-Boot command sequence — can be exercised locally with QEMU's generic `virt` machine, and that caught a few mistakes before they became board debugging.

The simplest check is `make qemu-run`, which boots the separate `qemu` kernel with the same BusyBox initramfs:

```bash
qemu-system-arm -M virt -cpu cortex-a15 -smp 2 -m 256M -nographic -monitor none \
    -kernel out/qemu/zImage -initrd out/initramfs-qemu.cpio.gz \
    -append "console=ttyAMA0,115200 rdinit=/init loglevel=6"
```

The banner shows up, `uname -a` reports `6.19.14 armv7l`, and `poweroff -f` shuts QEMU down cleanly.

The more interesting one is `make sim-netboot`. It builds U-Boot 2026.10 with `qemu_arm_defconfig` (e1000, DHCP, TFTP, `bootz`) and boots it on QEMU `virt`. QEMU's user-mode network answers DHCP and serves TFTP from `out/tftp/qemu`:

```bash
qemu-system-arm -M virt -cpu cortex-a15 -m 512M -nographic -monitor none \
    -bios out/build/u-boot/u-boot.bin \
    -nic user,model=e1000,tftp=out/tftp/qemu
```

A small Python driver waits for the U-Boot `=> ` prompt and sends the same commands I use on the board:

```text
setenv serverip 10.0.2.2
setenv ipaddr 10.0.2.15
tftpboot 0x44000000 zImage
tftpboot 0x48000000 initramfs-qemu.cpio.gz
setenv bootargs console=ttyAMA0,115200 rdinit=/init loglevel=7
bootz 0x44000000 0x48000000:${initrd_size} ${fdtcontroladdr}
```

It compares the transfer sizes with the files on disk, waits for `bbbdev initramfs up`, runs `uname -a` and powers QEMU off. The only ARM-virt-specific part is `${fdtcontroladdr}` (U-Boot's in-memory control FDT); on the real board the DTB is loaded separately and passed at its load address. The run passes with a 908,136-byte `zImage` and a 828,705-byte initramfs.

Finally, `make test-server` checks the server side without needing root or hardware. It starts `scripts/netboot-server.sh` inside an unprivileged user/network namespace (`unshare -Urn`), connects a veth pair `bbb0 <-> bbb1`, gets a lease on `bbb1`, and downloads all three TFTP files with BusyBox `tftp`, comparing SHA-256 checksums. Three details make that work:

- In a rootless user namespace `/proc/self/setgroups` is `deny`, so dnsmasq's `setgroups()` / `setuid()` calls fail with `EPERM`. The test preloads a tiny shared library that makes those calls no-ops; it's only safe because the process is already UID 0 inside its own namespace. The real server runs as normal root.
- The DHCP client is a raw `AF_PACKET` Python script rather than BusyBox `udhcpc` under `qemu-arm`, which did not receive the offer in this setup. BusyBox `tftp` under `qemu-arm` works fine for the downloads.
- The test gives dnsmasq its own pid and lease files via `BBB_DNSMASQ_PIDFILE` / `BBB_DNSMASQ_LEASEFILE`, so it does not collide with a real `netboot-server.sh` running on the LAN.

It is a bit of a contraption, but being able to break the server configuration without touching the host network has already been useful.

## Serving TFTP from the PC

For the board I wrapped dnsmasq in `scripts/netboot-server.sh`; it re-executes itself through `sudo` unless it is already root. There are two ways I use it:

- **Same LAN as the board** (`make serve` → `sudo ./scripts/netboot-server.sh --no-dhcp`): TFTP only. The interface comes from the default route (`enp4s0`, `192.168.0.59/24`) and the router's DHCP leases the board an address.
- **Direct cable between PC and board** (`make serve-dhcp` → `sudo ./scripts/netboot-server.sh --iface enp4s0 --addr 192.168.7.1/24 --dhcp`): temporarily adds `192.168.7.1/24` to the interface, hands out leases from the last octet `.50-.100` (1h), and sets the DHCP router, DNS and TFTP server options to the PC. The address is removed again on Ctrl-C.

Under the hood it is just dnsmasq:

```bash
dnsmasq --keep-in-foreground --log-facility=- --log-dhcp --port=0 \
  --user=root --group=root --no-resolv --no-hosts --bind-interfaces \
  --interface=enp4s0 --enable-tftp --tftp-root=out/tftp \
  --pid-file=/tmp/bbb-dnsmasq.pid --dhcp-leasefile=/tmp/bbb-dnsmasq.leases
# plus in DHCP mode:
  --dhcp-range=192.168.7.50,192.168.7.100,255.255.255.0,1h --dhcp-authoritative \
  --dhcp-option=option:router,192.168.7.1 --dhcp-option=option:dns-server,192.168.7.1 \
  --dhcp-option=option:tftp-server,"192.168.7.1"
```

`--port=0` turns off DNS, and I don't use `--tftp-secure` because the TFTP root sits under the home directory and is owned by my normal user. When things work, dnsmasq logs `DHCPDISCOVER`/`DHCPOFFER`/`DHCPACK` and `sent .../zImage to ...`.

### The firewall gotcha

This is the part that cost me the most time, and it had nothing to do with U-Boot. TFTP from the board hung with `Loading: T T T T ...` while dnsmasq logged no incoming requests at all. The server was listening, and a local `curl` fetch worked. On Fedora, firewalld was active and `enp4s0` sits in the `FedoraWorkstation` zone, which only allows `dhcpv6-client`, `mdns`, `samba-client` and `ssh`. UDP 69 was being dropped before it ever reached dnsmasq.

```bash
sudo firewall-cmd --add-service=tftp     # runtime, until reboot/reload
firewall-cmd --query-service=tftp        # should print: yes
```

When the board is silent it helps to check the two halves separately:

```bash
ss -lunp | grep :69
curl -s -o /tmp/zImage tftp://192.168.0.59/zImage && sha256sum /tmp/zImage out/tftp/zImage
```

If `curl` can pull the file over TFTP and the board still shows `T T T`, the firewall or the network path is the thing to look at, not U-Boot.

## Booting the board over TFTP

The board still starts the same way as in the original USB boot: `picocom -r -b 115200 /dev/ttyUSB0` and the SPL/U-Boot XMODEM/YMODEM upload (`make serial` opens the port). The U-Boot from the Debian image is `2022.04-g5509547b`. It does have networking and TFTP — `? tftpboot` shows it — but the command is named `tftpboot`; typing `tftp` gives `Unknown command`, even though the help prefix match makes it look otherwise.

With the server running and UDP 69 finally open, my first attempt at `setenv serverip 192.168.0.59` followed by `dhcp` still ended in `T T T ...`:

```text
=> setenv serverip 192.168.0.59
=> dhcp
BOOTP broadcast 1
*** Unhandled DHCP Option in OFFER/ACK: 23
DHCP client bound to address 192.168.0.66 (213 ms)
Using ethernet@4a100000 device
TFTP from server 192.168.0.1; our IP address is 192.168.0.66
Filename 'zImage'.
Loading: T T T T T T T T T T
Retry count exceeded; starting again
```

Two U-Boot defaults combined here. `dhcp` overwrites `serverip` with the DHCP server address (the router, `192.168.0.1`) unless U-Boot is built with `CONFIG_BOOTP_SERVERIP`, and `autoload` defaults to yes, so `dhcp` immediately tries to TFTP `$bootfile` (`zImage`) from that address. The router does not serve TFTP, hence the `T T T`. Option 23 (default IP TTL) is harmless.

The sequence that works is:

```text
setenv autoload no
dhcp
setenv serverip 192.168.0.59
tftpboot 0x82000000 zImage
tftpboot 0x88000000 am335x-bbbdev.dtb
tftpboot 0x88080000 initramfs.cpio.gz
setenv bootargs console=ttyS0,115200n8 rdinit=/init loglevel=7
bootz 0x82000000 0x88080000:${filesize} 0x88000000
```

`setenv autoload no` stops `dhcp` from auto-loading `$bootfile`, and `serverip` is set after `dhcp` because DHCP overwrites it.

### Where `0x82000000`, `0x88000000` and `0x88080000` come from

Those three addresses had been sitting in my notes from the USB boot experiment, and I reused them here without thinking much about them. When I finally looked them up, they turn out to be TI's stock Linux boot addresses for AM335x boards: `DEFAULT_LINUX_BOOT_ENV` in U-Boot's `include/configs/ti_armv7_common.h`, included from `am335x_evm.h`. The same block is in the board's U-Boot 2022.04 and in the 2026.10 build used for the simulation:

```c
#define DEFAULT_LINUX_BOOT_ENV \
	"loadaddr=0x82000000\0" \
	"kernel_addr_r=0x82000000\0" \
	"fdtaddr=0x88000000\0" \
	"fdt_addr_r=0x88000000\0" \
	"rdaddr=0x88080000\0" \
	"ramdisk_addr_r=0x88080000\0" \
	"scriptaddr=0x80000000\0" \
	"pxefile_addr_r=0x80100000\0" \
	"dtboaddr=0x89000000\0" \
	"bootm_size=0x10000000\0" \
	"boot_fdt=try\0"
```

So at the board's `=>` prompt, `printenv loadaddr fdtaddr rdaddr` should show the same values, and `tftpboot ${loadaddr} ${bootfile}` would be the environment-variable version of `tftpboot 0x82000000 zImage`. I kept the literal numbers in my commands so they match the simulation and don't depend on environment state.

They also make sense against the AM335x memory map. DRAM starts at `0x80000000` and the BeagleBone Black has 512 MiB, so it ends at `0x9FFFFFFF`; the board DTS has `memory@80000000 { reg = <0x80000000 0x20000000>; }`, and U-Boot defines `CFG_SYS_SDRAM_BASE` as `0x80000000`.

- **`0x82000000` (`loadaddr`)** is 32 MiB above the start of DRAM. A 32-bit ARM `zImage` is a self-extracting wrapper, and this kernel is built with `CONFIG_AUTO_ZRELADDR=y`: the decompressor works out where to put the real kernel as `(PC & 0xf8000000) + TEXT_OFFSET` — round the current address down to a 128 MiB boundary and add `TEXT_OFFSET` (`0x8000` on ARM). Loading the zImage at `0x82000000` unpacks the kernel at `0x80008000`, the physical address behind `_text = 0xc0008000` (`PAGE_OFFSET = 0xc0000000`). The uncompressed `Image` is 6.5 MiB and the kernel including BSS ends at `0x806af5cc`, so `0x82000000` is comfortably clear. The 128 MiB rounding is also why the kernel has to be loaded in the first 128 MiB window: a zImage loaded at `0x88000000` would try to decompress to `0x88008000`, right on top of the DTB.
- **`0x88000000` (`fdtaddr`)** is 128 MiB above the DRAM base, past the decompressor and kernel area, and clear of the low memory used for boot scripts (`scriptaddr = 0x80000000`, `pxefile_addr_r = 0x80100000`). The DTB is 70,361 bytes (`0x112d9`), so it spans `0x88000000`–`0x880112d9`.
- **`0x88080000` (`rdaddr`)** is exactly 512 KiB (`0x80000`) after `fdtaddr`, which leaves a fixed gap for the DTB before the initramfs. The 828,683-byte (`0xca50b`) initramfs spans `0x88080000`–`0x8814a50b`. All of them stay inside the 256 MiB bootm window (`bootm_size = 0x10000000`, `0x80000000`–`0x90000000`) and below `dtboaddr = 0x89000000`.

The final line, `bootz 0x82000000 0x88080000:${filesize} 0x88000000`, maps to `bootz <kernel> <initrd>:<size> <fdt>`. U-Boot validates the zImage at `0x82000000`, records the initramfs range in the DTB's `/chosen` node (`linux,initrd-start`/`linux,initrd-end`) and in the FDT memory reservation map, then jumps to the zImage with the DTB pointer set. The initramfs has to be fetched last because `tftpboot` overwrites `filesize` on every download, so after the third load `${filesize}` is the initramfs size. (`Bytes transferred = 828683 (ca50b hex)` is also where the explicit `0xca50b` comes from.) Over in QEMU `virt` the RAM starts at `0x40000000`, which is why the simulation script uses `0x44000000` and `0x48000000` and `${fdtcontroladdr}`; the three-argument `bootz` shape is the same.

With the server running and UDP 69 open, all three transfers completed with byte counts matching `out/tftp/` (1,764,280 / 70,361 / 828,683 bytes). The next step is the first real test of the AM335x kernel and DTB themselves — QEMU cannot validate those. Expected output once `bootz` runs:

```text
==============================================================
  bbbdev initramfs up
==============================================================
Linux version 6.19.14 ...
cmdline: console=ttyS0,115200n8 rdinit=/init loglevel=7
model:   TI AM335x BeagleBone Black (bbbdev, eMMC disabled)
--------------------------------------------------------------
eth0: dhcp ok
>>> dropping to shell on console (exit to panic/reboot)
~ #
```

If the console stays silent after `Starting kernel ...`, add `earlycon=omap-serial0,115200n8 ignore_loglevel` to `bootargs` and retry.

## Driver work from here

Once the board boots over TFTP, the loop for driver work is short enough that I'll actually use it. I edit the driver in `src/linux-6.19.14`, run `make kernel` for an incremental rebuild, then `make tftp` to refresh `out/tftp/`. On the next boot I push U-Boot over UART as usual and run the same `tftpboot`/`bootz` block; a second or two later the new kernel is in RAM.

For new code I'll start with a module (`CONFIG_FOO=m`). The kernel build stages modules under `out/modules-net/`, `make initramfs` copies them into `/lib/modules` in the initramfs, and from the `~ #` prompt I can `insmod /lib/modules/.../foo.ko` without touching the kernel config again (only `cpsw*.ko` is auto-loaded at boot). When something works, switching it to built-in is just `CONFIG_FOO=y` in a fragment followed by `RECONFIG=1 make kernel`, and small static test programs can be cross-compiled with `toolchain/bin/arm-buildroot-linux-musleabihf-gcc -static` and dropped into `rootfs/initramfs/` before the next `make initramfs`.

For generic platform, virtio or char drivers, `make qemu-run` is still the quicker loop. Everything AM335x-specific — CPSW, the OMAP MMC/I2C/SPI controllers, pinctrl — goes back to the real board.
