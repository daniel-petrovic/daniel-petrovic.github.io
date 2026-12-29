---
title: Viewing a TOMLOV DM4 microscope on Fedora 44
description: Getting the TOMLOV DM4 digital microscope to display using v4l2-ctl and ffplay.
date: 2026-12-29 12:00:00 +0100
tags:
  - fedora
  - linux
  - camera
  - microscope
  - v4l2
---

I plugged my [TOMLOV DM4 digital microscope](https://www.amazon.de/dp/B08G43G8ZV) (Amazon ASIN `B08G43G8ZV`) into my Fedora 44 workstation. The system detected it, but neither guvcview nor a direct ffplay capture showed a picture. The working route was to capture with `v4l2-ctl` and send the MJPEG bytes to ffplay.

First, I found the device:

```bash
v4l2-ctl --list-devices
```

It appeared as `GENERAL - UVC` on `/dev/video4`, with `/dev/video5` as a second node. The capture node advertised just one mode:

```text
MJPG (Motion-JPEG), 640x480, 30 fps
```

I checked that the camera was actually delivering frames before blaming the pixel format:

```bash
v4l2-ctl -d /dev/video4 --stream-mmap --stream-count=30 --verbose
```

`VIDIOC_STREAMON` succeeded and 30 buffers arrived. Their timestamps were about 44–48 ms apart, roughly 22 fps in that run, despite the advertised 30 fps. This did not prove the image was usable, but it showed that V4L2 capture worked.

The live preview finally worked with:

```bash
v4l2-ctl -d /dev/video4 --stream-mmap --stream-to=- | ffplay -f mjpeg -i -
```

Press **q** in ffplay to stop. If the microscope gets a different device number, replace `/dev/video4` with the capture node shown by `v4l2-ctl --list-devices`.

I did not pin down why the viewers failed when opening the device directly. [Another user reported similar behavior with the same `05e3:f12b` UVC device](https://unix.stackexchange.com/questions/773057/how-do-you-configure-a-v4l2-device-when-v4l2-software-cannot-read-a-v4l2-stream). The pipe above is enough for a live preview without changing the driver.
