---
layout: post
title: "Tang Nano 9K in the browser: one pin model, every tool"
description: How a single board model file - clock, LEDs, UART, flash - becomes the constraint file, the build and the programmer, with the real pin numbers.
date: 2026-12-31
image: /assets/img/tang-nano-9k-board-model.svg
tags: tang nano, gowin, nextpnr, constraints
---

Every board tutorial I have read repeats pin numbers in prose, then asks you
to hand-edit a constraint file, then repeats the same numbers again in the
programming steps. In FPGAtor a board is one file. The Tang Nano 9K is a good
example of what that file contains and what it drives.

## What the board model contains

`web/lib/boards/tangnano9k.mjs` describes the board in one place:

- the part (`GW1N(R)-9C`) and the nextpnr device string
  `GW1NR-LV9QN88PC6/I5`, plus the `GW1N-9C` packing device,
- the 27 MHz oscillator on pin 52,
- six LEDs on pins 10, 11, 13, 14, 15 and 16,
- the reset button on pin 4,
- UART: tx on pin 17, rx on pin 18,
- 4 MB of configuration flash, the IDCODE `0x0100481b`, and which write
  targets the programmer offers (SRAM and internal flash).

The board's pins, IO attributes, clock and on-board resources live in that
one file - no separate pin table in the docs, no second copy in the programmer.
Even the details you would otherwise look up are entries: the clock pin is
`LVCMOS33` with a pull-up, and the LEDs carry their drive strength.

A note on the clock: 27 MHz means a one-second blink period is 27 million
cycles, which is why every blink example on this board starts with a counter
as a prescaler rather than toggling straight from the oscillator.

## From model to constraint file

When you build, `constraintsFor(board, ports)` renders the constraint file
from the model - and only for the ports your design actually uses. For Gowin
boards that is a `.cst` file (iCE40 boards get a `.pcf` instead). If your
design has `clk`, `led[0]` and `uart_tx`, you get exactly those three pins, not
all of them.

The same model feeds the build: the nextpnr device string, the packing device
and the synthesis family all come from it, so a new board is a new file, not
a patch in five places.

## Programming: SRAM or flash

The Upload view talks to the board over WebUSB (openFPGALoader runs in a
worker and speaks to the FTDI FT2232). For the Tang Nano 9K you can write to
SRAM (fast, gone when the board loses power) or to the 4 MB flash (survives),
read the flash back and bulk-erase it.

One safety detail I care about: the IDCODE from the bitstream is compared
with the board before writing, and a mismatch asks for confirmation instead of
silently writing something wrong.

If this is your first time programming from Windows, the one-time WinUSB step
is described in [A Verilog IDE on Windows without installing anything]({{ '/verilog-ide-on-windows/' | relative_url }}), and
[Blink an LED on your FPGA, from zero]({{ '/blink-an-led-on-your-fpga-from-zero/' | relative_url }}) walks through a
complete first project on a Tang Nano.

## Why this matters

Board support is where browser IDEs usually stop: an editor can be generic,
but programming a specific board needs its pins, its programmer, its flash
size and its quirks. Keeping all of it in one model file per board is what
makes "nine supported boards" a maintainable number instead of nine copies of
the same code.

The Tang Nano 9K page at [fpgator.com/boards/tang-nano-9k](https://fpgator.com/boards/tang-nano-9k/)
lists the same facts, and [fpgator.com/ide](https://fpgator.com/ide) is where
you would use them.
