---
layout: post
title: Blink an LED on your FPGA, from zero
description: A complete first project in the browser - Verilog, a constraint file, a bitstream and WebUSB programming - no toolchain install.
date: 2026-12-19
tags: verilog, beginner, tang nano, webusb
---

The classic first FPGA project: blink the on-board LED. What normally takes a
multi-gigabyte vendor installer, a license dance and a project wizard takes
two browser tabs here. This walkthrough uses a Sipeed Tang Nano 9K, but the
flow is the same for every board FPGAtor supports.

## 1. Open the IDE and pick your board

Go to [fpgator.com/ide](https://fpgator.com/ide.html). The Projects dialog
opens on start: choose your board (Tang Nano 9K for this walkthrough) and
create a blank project. You get a starter file, `src/top.v`.

The board choice matters later: the constraints panel knows the actual pin
map of the board, so you assign signals to named pins instead of guessing.

## 2. The Verilog

Replace the contents of `src/top.v` with a blinker:

```verilog
module top (
  input  clk,
  output led
);
  reg [24:0] counter = 0;

  always @(posedge clk)
    counter <= counter + 1;

  assign led = counter[24];
endmodule
```

Two things to note:

- `clk` is the board's crystal (27 MHz on the Tang Nano 9K), `led` is the
  on-board LED.
- Bit 24 of a free-running counter toggles about once a second at 27 MHz -
  slow enough to see, and it costs you one flip-flop per bit instead of a
  whole clock divider.

## 3. The constraint file

The FPGA needs to know *which physical pins* `clk` and `led` are. Open the
Constraints panel and create a constraint file (`.cst` on Gowin boards,
`.pcf` on iCE40). For the Tang Nano 9K:

```
// 27 MHz crystal on pin 52 (CLK27).
IO_LOC "clk" 52;
IO_PORT "clk" IO_TYPE=LVCMOS33 PULL_MODE=UP;

// On-board LED on pin 10 (LED0).
IO_LOC "led" 10;
IO_PORT "led" IO_TYPE=LVCMOS33 DRIVE=8;
```

These are the real pins from the board model - the same numbers Sipeed's
own examples use. Forget this file and the build fails with unconstrained
ports, which is the FPGA equivalent of a linker error.

## 4. Build

Hit **Build** (or `F9`). The log shows the pipeline running: synthesis with
Yosys, place and route with nextpnr, bitstream packing with Apicula - all in
your browser, all on your machine. The result is a `.fs` bitstream.

If something fails, the Problems tab points at the file and line.

## 5. Upload

Plug the board in over USB, open the Upload panel and connect through
WebUSB. The browser asks once for permission to talk to the device; after
that, upload the bitstream and the LED starts blinking.

Two hardware notes:

- On Windows, the FTDI interface may need a driver replaced with WinUSB
  (Zadig) before WebUSB sees the board - the IDE's USB driver help explains
  it.
- The bitstream goes to SRAM: it runs until you unplug power. For a
  persistent design you'd flash it instead.

## Bonus: check it before you touch hardware

Before uploading, run the simulation with a testbench - assert something
like "`led` toggles within N cycles" and look at the waveform in Surfer. The
previous post walks through a full simulation example.

The whole loop - edit, build, simulate, upload - stays in one tab, and your
code never leaves your machine. That's the point: the friction between "I
have an idea" and "the LED blinks" should be minutes, not an afternoon of
installs.
