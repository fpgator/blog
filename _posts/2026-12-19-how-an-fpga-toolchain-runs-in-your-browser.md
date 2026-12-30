---
layout: post
title: How an FPGA toolchain runs in your browser
description: Yosys, GHDL, nextpnr and friends compiled to WebAssembly - how FPGAtor turns Verilog into a bitstream without installing anything.
date: 2026-12-19
image: /assets/img/toolchain-pipeline.svg
tags: wasm, yosys, ghdl, nextpnr, webusb
---

Every FPGA project usually starts the same way: a multi-gigabyte vendor
installer, a license server, and a tool that only runs on one operating
system. I wanted to know whether that whole pipeline could fit into a browser
tab. FPGAtor is the answer I've been building - a browser-based IDE for
small FPGAs, and everything below runs inside it.

<figure>
  <img src="{{ '/assets/img/toolchain-pipeline.svg' | relative_url }}" alt="Two pipelines running in the browser: build (Sources - Yosys, GHDL, nextpnr - Apicula pack - WebUSB to the board) and simulate (VHDL + testbench - NVC - VCD - Surfer)">
  <figcaption>What runs in the tab: the build pipeline and the simulation pipeline.</figcaption>
</figure>

## The pieces

An FPGA build is a chain of transformations:

1. **Elaboration / synthesis** - Verilog or VHDL becomes a netlist. FPGAtor
   uses [Yosys](https://yosyshq.net/yosys/) for Verilog and SystemVerilog,
   with [GHDL](https://github.com/ghdl/ghdl) as the VHDL front end.
2. **Place and route** - the netlist is mapped onto the actual chip.
   [nextpnr](https://github.com/YosysHQ/nextpnr) does this for the iCE40 and
   Gowin targets.
3. **Bitstream packing** - for Gowin parts, the routed design is turned into
   a bitstream by [Apicula](https://github.com/YosysHQ/apicula)'s
   `gowin_pack`.
4. **Programming** - the bitstream goes to the board. FPGAtor talks to the
   hardware over WebUSB, using an openFPGALoader-style flow, no drivers or
   vendor software needed.

On top of that there's simulation: [NVC](https://github.com/nickg/nvc) for
VHDL, and [Surfer](https://surfer-project.org/) for looking at the resulting
waveforms.

## Why WebAssembly

All of those tools are ordinary open-source C/C++/Rust projects. Compiled to
WebAssembly they keep their semantics - same front end, same optimizations,
same results - but become sandboxed, portable and installable by opening a
URL. The browser becomes the runtime: no per-OS builds, no dependency hell,
no "works on my machine".

The browser is not a toy runtime either. Recent engines execute WASM close to
native speed, and the heavy work happens in background threads.

## Two workers, one pipeline

The UI never runs the toolchain itself. A Web Worker orchestrates the build:
GHDL (when the source is VHDL) feeds Yosys, Yosys feeds nextpnr, and the
result is handed to a second worker running Pyodide with the Apicula Python
packages for Gowin bitstreams. The editor stays responsive while all of that
happens - you can keep typing during a build.

This architecture has one famous requirement: for shared memory between the
main thread and the workers (`SharedArrayBuffer`), the page must be served
with cross-origin isolation headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Get those wrong and the toolchain silently loses its threads.

## Boards are data, not code

Supporting a new board isn't a new build of anything. Each board's pins, IO
attributes, clock and resources live in one data file - and the constraint
file (`.cst` for Gowin, `.pcf` for iCE40) is rendered from that model:

```
constraintsFor(board, ports) -> board.cst | board.pcf
```

That's how boards get added quickly: describe the hardware once, and
synthesis, the pin table, the board view and the constraint generation all
pick it up.

## Nothing leaves your machine

Because the toolchain runs in the browser, your HDL never has to touch a
server. The build, the simulation and the upload all happen locally, and
WebUSB talks straight to the board. The only network calls are the ones you
make explicitly (loading the page, saving a project).

## What it is not

<figure>
  <img src="{{ '/assets/img/ide-overview.png' | relative_url }}" alt="The FPGAtor IDE: file tabs and the Monaco editor with a VHDL counter open, the board picker and build panel on the left, and the waveform pane below">
  <figcaption>The IDE itself: Monaco editor, board picker and build panel, and the waveform pane - all in one tab.</figcaption>
</figure>


FPGAtor targets *small* FPGAs - the Tang Nano family, Tang Primer boards and
iCE40 boards like the iCE Sugar. Don't expect to place a large design on a
big part. It's also still in alpha: the toolchain is solid, the product
around it is young.

But the core claim holds: a real FPGA toolchain, running in a tab, on any
operating system - and your code never leaves the machine.