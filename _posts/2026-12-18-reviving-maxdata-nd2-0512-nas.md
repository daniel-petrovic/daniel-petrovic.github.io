---
title: Reviving a MaxData ND2 0512 NAS with an ext4 disk
description: Debugging an old Linux 2.6 NAS whose Samba service depended on a missing /system mount.
date: 2026-12-18 00:00:00 +0100
tags:
  - linux
  - nas
  - samba
  - fedora
---

I bought a MaxData ND2 0512 on eBay in 2022, but did not get around to setting it up until late 2026.

<div class="grid-two">
  <figure>
    <img src="{{ '/assets/images/maxdata_01.jpg' | relative_url }}" alt="Front of the MaxData ND2 0512 NAS with its display showing the network address">
    <figcaption>The MaxData ND2 0512 NAS.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/maxdata_02.jpg' | relative_url }}" alt="Inside the NAS, showing the circuit board and SATA connectors">
    <figcaption>Inside the NAS.</figcaption>
  </figure>
</div>

The box runs Linux `2.6.32.11-2.00.03-al`.

## Checking the serial header

I considered updating the kernel, but found little documentation for the board. I located a UART header and used a multimeter to identify the pins shown below:

<figure>
  <img src="{{ '/assets/images/maxdata_04_uart.jpg' | relative_url }}" alt="UART header on the NAS board, annotated from top to bottom: GND, TX, RX, VCC">
  <figcaption>The UART header and the pin order I found.</figcaption>
</figure>

I hoped the serial connection might provide a way to recover from a failed bootloader or kernel change, perhaps using XMODEM or YMODEM. I tried several serial settings, but could not get readable output. I saw a burst of data immediately after power-on, followed by silence during boot. Without a working console or a confirmed recovery method, I left the kernel alone.

I fitted the NAS with a freshly formatted 2.5-inch SATA disk with an ext4 partition and wanted one writable share for my home network. The disk itself worked, but the firmware assumed its original disk layout and would not start Samba. Here is what I found and changed, mostly as a reference for the next time I replace the disk.

My Fedora workstation sees the NAS at `192.168.0.17`; on the NAS, the 500 GB disk appears as `/dev/sda` with one data partition, `/dev/sda1`.

## Connecting to an old SSH server

The NAS's SSH server only offers old RSA and SHA-1 based algorithms. Fedora's normal SSH/SCP client did not connect reliably; in particular, a direct `scp -O` attempt ended with `error in libcrypto`. I used a local `nas_ssh.sh` wrapper that starts an Alpine container with Podman, installs `openssh-client` and `sshpass`, and connects through the host network with the legacy `ssh-rsa` host key and Diffie-Hellman key exchange options enabled. For example:

```bash
/home/dane/nas_ssh.sh uname -r
/home/dane/nas_ssh.sh --sudo id
```

The second command confirmed `uid=0(root)` before changing NAS configuration. The wrapper also supplies the NAS password, so I keep it local and do not publish it. I used the same Podman/Alpine approach to copy the boot script to the NAS after the host's direct SCP failed.

## 1. Confirm that the ext4 partition is usable

The NAS detected `sda1` in `/proc/partitions` and listed `ext4` in `/proc/filesystems`, but had no `blkid`. I first mounted it read-only without replaying the journal:

```sh
mkdir -p /tmp/diskcheck
mount -t ext4 -o ro,noload /dev/sda1 /tmp/diskcheck
df -h /tmp/diskcheck
umount /tmp/diskcheck
```

That showed a 458.4 GiB filesystem with only `lost+found`. A read/write mount at `/mnt/nas` and a create/delete test then succeeded:

```sh
mkdir -p /mnt/nas
mount -t ext4 -o rw,noatime /dev/sda1 /mnt/nas
touch /mnt/nas/.write-test && rm /mnt/nas/.write-test
```

The firmware generates `/etc/fstab` from UCI, so editing that file would not persist. I changed its existing mount section instead (these are commands on the NAS as root):

```sh
uci set 'fstab.@mount[0].target=/mnt/nas'
uci set 'fstab.@mount[0].fstype=ext4'
uci set 'fstab.@mount[0].options=rw,noatime'
uci set 'fstab.@mount[0].enabled=1'
uci commit fstab
uci show fstab
```

That section already identified `/dev/sda1`. Running the `uci set` commands separately also avoided a quoting mistake we hit when passing a multiline `sh -c` command through the SSH wrapper: the shell split the command, leaving only part of the UCI change in place.

## 2. Why a configured Samba share still refused connections

I created `/mnt/nas/share` with mode `0777` and added a guest-writable `NAS` share:

```sh
mkdir -p /mnt/nas/share
chmod 0777 /mnt/nas/share
uci set samba.nas=sambashare
uci set samba.nas.name=NAS
uci set samba.nas.path=/mnt/nas/share
uci set samba.nas.guest_ok=yes
uci set samba.nas.read_only=no
uci commit samba
/etc/init.d/samba restart
```

Yet `smbclient` got `NT_STATUS_CONNECTION_REFUSED`, and `netstat -lnt` showed neither port 139 nor 445. Reading `/etc/init.d/samba` explained it: its `start()` function checks whether `df` shows `/system` and only then runs `smbd` and `nmbd`. Both `/usr/sbin/smbd` and `nmbd` were symlinks into `/system/hddapp/ad_samba`. The freshly formatted disk had no mounted `/system`, so restarting the service did essentially nothing.

I copied the existing account files before covering `/system` with a bind mount, then ran the firmware's bundled Samba installer:

```sh
mkdir -p /mnt/nas/system
cp -a /system/etc /mnt/nas/system/
mount -o bind /mnt/nas/system /system
/usr/local/samba/ad_install.sh
/etc/init.d/samba restart
netstat -lnt
```

`ad_install.sh` unpacked the firmware's Samba 3.6.4 bundle into `/system/hddapp/ad_samba`. Ports 139 and 445 appeared, and the guest share accepted a test write. The `cp -a` step is a one-time migration: do it *before* bind-mounting `/system`.

## 3. Why it broke again after a reboot

The first successful mount and Samba start were only runtime changes. At boot, `S20fstab` mounts the disk, then the vendor's `S80startnas` runs `rc_HD` and regenerates parts of the NAS and Samba setup. After the first reboot, the NAS was listening on port 445 but the `NAS` share was missing from `uci show samba` and `/tmp/smb.conf`; a client got `NT_STATUS_BAD_NETWORK_NAME`. The system bind mount also had to be restored before Samba could use its disk-resident binaries.

I installed `/etc/init.d/nas-systembind` and linked it as `/etc/rc.d/S81nas-systembind`, immediately after `S80startnas`. Its effective startup logic is:

```sh
#!/bin/sh /etc/rc.common
START=81

start() {
    grep -q ' /mnt/nas ' /proc/mounts || mount /mnt/nas || return 1
    grep -q ' /mnt/nas ' /proc/mounts || return 1
    grep -q ' /system ' /proc/mounts ||
        mount -o bind /mnt/nas/system /system || return 1

    (
        while [ "$(date +%Y)" -lt 2020 ]; do
            rdate -s time.nist.gov >/dev/null 2>&1 && break
            sleep 60
        done
    ) </dev/null >/dev/null 2>&1 &

    uci set samba.nas=sambashare || return 1
    uci set samba.nas.name=NAS || return 1
    uci set samba.nas.path=/mnt/nas/share || return 1
    uci set samba.nas.guest_ok=yes || return 1
    uci set samba.nas.read_only=no || return 1
    /etc/init.d/samba restart
}
```

The clock retry is there because the NAS boots in 1970 and `hwclock -r` returns `RTC_RD_TIME: Input/output error`. A manual `rdate -s time.nist.gov` worked after networking came up, but the firmware's early boot time setup did not. This hook sets the clock once after boot; it does not keep it synchronized over time. Its Samba `uci set` calls restore the share for the current boot after the vendor startup code has run.

One attempt to run `/etc/init.d/nas-systembind enable` printed a permission error, but `ls -l /etc/rc.d/S81nas-systembind` showed the symlink was already present. I verified the actual boot result rather than treating that message as proof the hook was absent.

## 4. Verify the service, then mount it on Fedora

After a reboot, I checked that `df` showed both `/mnt/nas` and `/system` on `/dev/sda1`, that `netstat -lnt` showed ports 139 and 445, and that the clock had the right year. From Fedora, this test created and removed a directory through Samba:

```bash
smbclient -N -U '%' --option='client min protocol=NT1' -m NT1 \
  //192.168.0.17/NAS -c 'mkdir .nas-test; rmdir .nas-test'
```

The server only speaks SMB1, so I explicitly select `vers=1.0` when mounting it on Fedora. I chose a manual mount rather than an `/etc/fstab` entry:

```bash
mkdir -p "$HOME/NAS"
sudo mount -t cifs //192.168.0.17/NAS "$HOME/NAS" \
  -o "guest,vers=1.0,uid=$(id -u),gid=$(id -g),nounix,file_mode=0600,dir_mode=0700"
findmnt "$HOME/NAS"

# Before turning off the NAS:
sudo umount "$HOME/NAS"
```

If the NAS is turned off while mounted, access can stall and then return I/O errors. Once unmounted, `~/NAS` is an ordinary local directory; files written there are **not** on the NAS. I check the mount before copying data.

The final setup is a guest-writable SMB1 share for my trusted LAN. The disk mount, Samba configuration, `/system` bind mount, boot order, and clock each had to be addressed; fixing only the Samba share definition was not enough.
