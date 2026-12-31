---
layout: post
title: "A Verilog IDE on Windows without installing anything"
description: Editing, simulation and synthesis in a browser tab on a fresh Windows machine - and the one driver step WebUSB programming still needs.
date: 2026-12-31
image: /assets/img/windows-webusb-setup.svg
tags: verilog, windows, webusb, beginner
---

Every Verilog tutorial for Windows starts the same way: download Vivado or
Quartus, create an account, run the installer, wait. FPGAtor skips that
paragraph. The IDE is a web app at fpgator.com/ide, so on a fresh Windows
laptop there is nothing to install before you can write Verilog, simulate it
and build a bitstream.

## What runs in the tab

The editor is Monaco with an HDL language service: diagnostics such as an
unused signal, multiple drivers or an inferred latch, go-to-definition,
project-wide rename, snippets and a project search. The toolchain behind it -
Yosys for synthesis, nextpnr for place and route, NVC and Icarus Verilog for
simulation - is compiled to WebAssembly and runs in the same tab. I walk
through the whole feature set in
[What an online HDL IDE actually gives you]({{ '/what-an-online-hdl-ide-gives-you/' | relative_url }}).

## The one install Windows still needs

Here is the honest part: programming a real board over USB still needs a
driver. FPGAtor drives the board through WebUSB (openFPGALoader compiled to
WebAssembly), and on a Tang Nano or most iCE40 boards that is the FTDI FT2232
interface A (`0403:6010`). Windows has to bind WinUSB to that interface.

It is a one-time step with [Zadig](https://zadig.akeo.ie/), a minute of work:

- close every tool that talks to the board,
- run Zadig as administrator and enable **Options → List All Devices**,
- pick `USB Serial Converter A`,
- set the target driver to **WinUSB**, click **Replace Driver**, reconnect the
  board.

Leave interface B on the FTDI driver - that is the interface that carries the
UART, so your COM port keeps working and `$display` output stays readable.
The IDE's README has the details, including the dirtyJtag interface on the
Olimex GateMate board.

One browser caveat: WebUSB exists in Chromium-based browsers (Chrome, Edge).
Firefox and Safari do not support it, so programming a board needs Chrome or
Edge.

## Without a board

You do not need hardware for most of the workflow. Edit, lint, simulate, watch
the waveform in Surfer, synthesize and place & route all happen in the tab.
The board only enters at the last step - and
[Tang Nano 9K in the browser]({{ '/tang-nano-9k-board-model/' | relative_url }}) shows how one pin model file
drives the constraint file and the programmer.

## Offline, after one download

The IDE uses a Service Worker: the **Offline** button in the status bar
downloads the app shell and the toolchain, and after that editing, building
and simulation work without a network connection. Sign-in, remote backup and
feedback still need the network, and the dialog says so.

## Windows gotchas I hit

- If Device Manager shows the programmer interface with a warning icon, the
  driver was not replaced - rerun Zadig.
- Chrome asks for permission the first time a page wants a USB device; grant
  it once per device.
- WebUSB needs a cross-origin isolated page. fpgator.com serves the COOP/COEP
  headers, so there is nothing to configure on your side.

No installer, no license server, no 30 GB download - just a browser, one
driver step when you first program a board, and
[fpgator.com/ide](https://fpgator.com/ide) when you want to blink something.
