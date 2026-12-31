---
layout: post
title: "Nine boards, one model: what actually differs between them"
description: Every supported board is one file in the repository - here is what those files say about clocks, flash, I/O and programming targets, including the places where the label on the box and the part number disagree.
date: 2026-12-31
image: /assets/img/boards-clock.svg
tags: boards, gowin, ice40, gatemate, nextpnr, constraints
---

FPGAtor supports nine boards. The easy way to write that sentence is a
marketing table of logos. The useful way is the opposite: read the nine model
files and see where they actually disagree - the clock, the configuration
flash, the I/O, the programmer targets, and the places where the name on the
box does not match the silicon inside.

Everything below comes from `web/lib/boards/*.mjs` in the repository. Where a
field has no value I say so instead of guessing.

## What "supported board" means

One file per board. Each model carries the part, the nextpnr device string,
the clock, the LEDs, buttons, UART pins, the flash size and which write
targets the programmer offers. `constraintsFor(board, ports)` renders the
constraint file from that model - a `.pcf` for iCE40 boards, a `.cst` for
Gowin - and only for the ports your design uses. I showed that mechanism on a
single board in [Tang Nano 9K in the browser]({{ '/tang-nano-9k-board-model/' | relative_url }});
this post is the fleet view.

## The fleet, as declared

| Board | Platform | Part | Clock | Flash | LEDs | Buttons | UART |
| --- | --- | --- | --- | --- | --- | --- | --- |
| iCESugar | iCE40 | iCE40UP5K-SG48 | 12 MHz | 8 MiB | 3 | 4 | yes |
| Olimex iCE40HX8K-EVB | iCE40 | iCE40HX8K-CT256 | 100 MHz | 2 MiB | 2 | 2 | yes |
| Olimex GateMateA1-EVB | GateMate | CCGM1A1 | 10 MHz | 2 MiB | 1 | 1 | yes |
| Tang Nano 1K | Gowin | GW1NZ-1 | 27 MHz | - | 3 | 2 | no |
| Tang Nano 4K | Gowin | GW1NSR-4C | 27 MHz | 4 MiB | 1 | 2 | no |
| Tang Nano 9K | Gowin | GW1N(R)-9C | 27 MHz | 4 MiB | 6 | 1 | yes |
| Tang Nano 20K | Gowin | GW2A(R)-18(C) | 27 MHz | 8 MiB | 6 | 2 | yes |
| Tang Primer 20K (Dock) | Gowin | GW2A-LV18PG256C8/I7 | 27 MHz | 4 MiB | 6 | 5 | yes |
| Tang Primer 25K (Dock) | Gowin | GW5A-LV25MG121 | 50 MHz | 8 MiB | 3 | 2 | yes |

## Clock: a factor of ten between the fastest and the slowest

<figure><img src="{{ '/assets/img/boards-clock.svg' | relative_url }}" alt="Bar chart of the on-board clock frequency for the nine supported boards: 100 MHz on the Olimex iCE40HX8K-EVB, 50 MHz on the Tang Primer 25K, 27 MHz on the five Tang Nano and Primer 20K boards, 12 MHz on the iCESugar and 10 MHz on the GateMate board." width="960" height="470"><figcaption>The same chart you would get from the model files - generated from them, not drawn by hand.</figcaption></figure>

This matters because it is the first number in every blink example: a
one-second blink period needs a prescaler of `hz / 2` counts (toggle every
half period). On a Tang Nano at 27 MHz that is 13.5 million counts; on the
Olimex HX8K at 100 MHz it is 50 million - the same counter constant is 3.7
times larger on the fast board. Five of the nine boards share the same 27 MHz
oscillator, which is why so many examples work unchanged across the Tang
family.

## Flash: and it is not always the same kind of flash

<figure><img src="{{ '/assets/img/boards-flash.svg' | relative_url }}" alt="Bar chart of the configuration flash size for the nine supported boards: 8 MiB on the iCESugar, Tang Nano 20K and Tang Primer 25K, 4 MiB on the Tang Nano 4K, Tang Nano 9K and Tang Primer 20K, 2 MiB on the Olimex boards, and no value declared for the Tang Nano 1K." width="960" height="470"><figcaption>Nothing for the Tang Nano 1K - its model declares no flash size, and I would rather show a gap than invent one.</figcaption></figure>

The sizes range from 2 to 8 MiB, but the more interesting field is what the
programmer is allowed to write. The model distinguishes `board.writeTargetSram`,
`board.writeTargetInternalFlash` and `board.writeTargetExternalSpiFlash`:

- Tang Nano 1K, 4K, 9K and the GateMate board: SRAM and **internal** flash.
- Tang Nano 20K, Tang Primer 20K and 25K: SRAM and **external SPI** flash.
- The two iCE40 boards: no write target keys at all - their programming paths
  (WebUSB or the iCELink disk) are handled separately.

So "has flash" is the wrong level of detail. Whether it is the chip's own
configuration memory or an SPI chip on the board changes what a write means,
and the model records it per board.

## I/O: not every board has a UART

LED counts run from one (GateMate, Tang Nano 4K) to six (Tang Nano 9K and
20K, Tang Primer 20K). Button counts from one to five - the Primer 20K dock
wins that one. And two Tang Nano boards, the 1K and the 4K, declare no UART
pins at all: there is no serial pin pair for `$display` output unless you
wire one yourself.

## The label doesn't always match the part

The most interesting entries in the table are the ones that disagree with
the marketing name:

- **Tang Nano 20K** is a `GW2A(R)-18(C)`. The "20K" is the product name, not
  the part number.
- **Tang Nano 1K** is a `GW1NZ-1` - a different part family from the 4K
  (`GW1NSR-4C`) and the 9K (`GW1N(R)-9C`), even though all three are "Tang
  Nano".
- The **GateMate** board is a third platform next to iCE40 and Gowin
  (`CCGM1A1`) - and it declares internal-flash write targets just like the
  Tang Nanos, so the programming model is not Gowin-specific.

The model stores the real part number, so this mismatch never reaches the
build - it only reaches the documentation, where it should be pointed out.

## Why one file per board is worth it

A new board is a new file, not a patch in five places: the constraint
renderer, the build (nextpnr device, packing device, synthesis family) and the
programmer read the same model. That is also why I can write this post at
all - the numbers are not scattered across prose and screenshots, they are in
nine files that a script can read. And they are: the board pages under
fpgator.com/boards/ are generated, not maintained by hand.

If you are picking a first board, [Blink an LED on your FPGA, from zero]({{ '/blink-an-led-on-your-fpga-from-zero/' | relative_url }})
walks through a complete project, and if you are on Windows,
[A Verilog IDE on Windows without installing anything]({{ '/verilog-ide-on-windows/' | relative_url }})
covers the one driver step before programming works. All nine boards are in
[fpgator.com/ide](https://fpgator.com/ide).
