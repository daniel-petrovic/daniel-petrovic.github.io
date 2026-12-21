---
title: Turning an ESP32 into a 16-channel logic analyzer with PulseView
description: Building lmcapacho's ESP32_LogicAnalyzer SUMP firmware with arduino-cli, and fixing the DTR/RTS reset race that made PulseView read boot-ROM garbage instead of 1ALS.
date: 2026-12-20 12:00:00 +0100
tags:
  - esp32
  - logic-analyzer
  - sigrok
  - pulseview
  - embedded
  - fedora
---

I had a spare ESP32-WROOM dev board on `/dev/ttyUSB0` and wanted a logic analyzer for PulseView. Instead of buying another piece of test gear, I flashed [lmcapacho/ESP32_LogicAnalyzer](https://github.com/lmcapacho/ESP32_LogicAnalyzer) — a SUMP/OLS-compatible 16-channel analyzer that repurposes the ESP32's I2S DMA engine.

The project claims captures up to 20 MHz, 8- and 16-bit modes, a 128,000-sample buffer and RLE compression, with the host talking to the board over UART0 at 921600 baud. Everything below is what it took to get from a bare board to a working capture on Fedora 44.

<figure>
  <img src="{{ '/assets/images/esp32_logic_analyzer.jpg' | relative_url }}" alt="Two ESP32 boards mounted on protoboard, the left one connected over USB with a jumper wire shorting GPIO22 and GPIO23">
  <figcaption>The analyzer board on the left, connected over USB, with GPIO22 (CLK_OUT) and GPIO23 (CLK_IN) jumpered together for the clock loopback.</figcaption>
</figure>

## Toolchain: arduino-cli instead of PlatformIO

The repository ships a `platformio.ini`, but the host has Python 3.14 and PlatformIO's dependencies are not happy there yet. The project also supports Arduino with ESP32 core `3.3.7`, so I used `arduino-cli` as a headless Arduino IDE:

```bash
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | BIN_DIR=$HOME/.local/bin sh

arduino-cli config init
arduino-cli config set board_manager.additional_urls \
  https://espressif.github.io/arduino-esp32/package_esp32_index.json
arduino-cli core update-index
arduino-cli core install esp32:esp32@3.3.7
```

One trap: `config add` had left a bare `https://espressif.github.io/` entry in `board_manager.additional_urls`, which made every `arduino-cli core list` complain about an invalid URL. `config set` replaced the whole list with the one correct URL.

Build with the core debug level disabled:

```bash
git clone https://github.com/lmcapacho/ESP32_LogicAnalyzer.git
cd ESP32_LogicAnalyzer

arduino-cli compile --fqbn esp32:esp32:esp32:DebugLevel=none ESP32_LogicAnalyzer
```

`DebugLevel=none` is not cosmetic: the firmware uses UART0 for SUMP, and enabling debug output would interleave log text with protocol data. The build uses 298,327 bytes of flash (22%) and 118,440 bytes of RAM (36%).

Flashing uses the same FQBN:

```bash
arduino-cli upload -p /dev/ttyUSB0 \
  --fqbn esp32:esp32:esp32:DebugLevel=none ESP32_LogicAnalyzer
```

`arduino-cli board list` reported the board as `Unknown` (expected for a generic USB-serial bridge), but esptool identified a genuine ESP32-D0WD-V3 and wrote all four flash regions at 921600 baud. No serial monitor needed after flashing — the firmware immediately starts listening for SUMP commands.

## Wiring: the clock loopback matters

The firmware receives the sample clock on GPIO23 (`CLK_IN`) and generates it on GPIO22 (`CLK_OUT`). On a bare dev board, those pins must be jumpered together — without that loopback the I2S peripheral never clocks and the capture waits forever on DMA completion.

| Channel | GPIO | Channel | GPIO |
|---------|------|---------|------|
| D0 | 21 | D8 | 14 |
| D1 | 19 | D9 | 27 |
| D2 | 18 | D10 | 26 |
| D3 | 5 | D11 | 25 |
| D4 | 4 | D12 | 33 |
| D5 | 15 | D13 | 32 |
| D6 | 13 | D14 | 35 |
| D7 | 12 | D15 | 34 |

The mapping lives in `ESP32_LogicAnalyzer/LogicAnalyzerConfig.h` (`CH0_PIN`–`CH15_PIN`), and `LogicAnalyzer.cpp` assigns them in order to `cfg.gpio_bus[0..15]`, so GPIO order equals bit order in each sample.

Keep in mind that the inputs are **3.3 V only**. There are no level shifters on a bare dev board, so a 5 V Arduino needs a divider or shifter. GPIO5/12/13/14/15 are boot-strapping pins and should not be driven high while the ESP32 is resetting (GPIO34/35 are input-only). Ground must be common with whatever is being measured.

## The DTR/RTS reset race

On the host, `pulseview` and `sigrok-cli` came from Fedora's packages (PulseView 0.4.2, sigrok-cli 0.7.2, libsigrok 0.5.2 with the `ols` driver). The obvious first attempt failed:

```bash
sigrok-cli -d ols:conn=/dev/ttyUSB0:serialcomm=921600/8n1 \
  --config samplerate=1m --samples 100 -O ascii
```

```
sr: openbench-logic-sniffer: Invalid reply (expected '1SLO' or '1ALS', got '
No devices found.
```

Note the reply byte is a newline. The ESP32 wasn't broken — the host was resetting it. Opening a tty raises DTR and RTS, and on a standard dev kit those lines drive the auto-reset transistors, pulling EN low. The `ols` driver then probes immediately by sending the SUMP reset and query bytes and reading four bytes expecting `1ALS`, while the chip is still in boot ROM printing its boot log at 115200 baud. Sampled at 921600, that log becomes garbage whose first byte happened to be `0x0A`.

A raw `termios` probe confirmed DTR and RTS were both asserted right after `open()`. Releasing them manually and pulsing reset into normal run produced the expected ROM output at 115200 (`rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)` … `entry 0x400805b4`). Switching the port to 921600 afterwards and sending `0x02` returned `1ALS`.

That last byte is worth remembering: in `LogicAnalyzer.h`, `SUMP_QUERY` is `0x02`, while `0x01` is `SUMP_ARM`. Sending `0x01` enters `captureMilli()` and blocks in `while (!s_state->dma_done)`, which hangs the firmware until a capture actually completes. `0x00` (`SUMP_RESET`) is a no-op in this firmware.

## Holding the port open

The fix is a small helper that opens the port first and keeps it in a clean, booted state. The key POSIX tty detail: the DTR/RTS lines are only raised when the tty transitions from closed to open. If a process already holds the fd open with the lines released, a second process (`sigrok-cli` or PulseView) can open the same tty without toggling them.

The helper, `esp32-la-hold`, does the following:

1. opens `/dev/ttyUSB0` in raw mode;
2. deasserts DTR and pulses RTS to reset the ESP32 into normal run;
3. waits about 0.8 s for the Arduino `setup()` to finish and sets the baud to 921600;
4. drains any boot residue and sleeps, holding the fd open.

A wrapper, `pulseview-la`, starts the holder, waits 1.5 s, then runs:

```bash
pulseview -D -d "ols:conn=/dev/ttyUSB0:serialcomm=921600/8n1"
```

and kills the holder when PulseView exits. `-D` disables scanning other drivers; the `conn` and `serialcomm` options come from the `ols` driver itself.

## First captures

With the holder running, the CLI test succeeded end to end:

```
libsigrok 0.5.2
Acquisition with 16/16 channels at 1 MHz
```

In PulseView, the workflow is single-shot: set **Samples** to 10,000 and **Sample rate** to 1 MHz, enable a channel, and press **Run**. The 10,000 samples are a 10 ms window and the run finishing almost instantly is normal — the full 128,000-sample buffer at 1 MHz gives 128 ms. Jumpering D0 (GPIO21) to GND then to 3V3 produced the expected flat low and flat high traces, and jumping the pin mid-capture at 128,000 samples showed the edge.

For protocol work, add a decoder from the toolbar (UART/I²C/SPI), pick a sample rate at least 4–10× the signal's fastest edge (1 MHz is plenty for 115200-baud UART), and save the session as an `.sr` file.

Two host-side notes: PulseView prints harmless Python `SyntaxWarning` spam from Fedora's decoders on Python 3.14, and the README's "default baud rate 912600" text is a typo — the firmware config and the working value are 921600. Also, the README's command with `pulseview -D -d ...` works only because of the held-open port on this board; without it the reset race hits every time.
