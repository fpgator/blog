---
layout: post
title: "Verilator in the browser: frontend, yes - simulator, no"
description: Why FPGAtor runs Verilator's real frontend for elaboration and diagnostics in WASM, but executes your testbench on Icarus - the honest limits of wasm32-wasip1.
date: 2026-12-31
image: /assets/img/verilator-icarus-split.svg
tags: verilog, systemverilog, verilator, icarus, wasm
---

When you pick "Verilator (elaboration)" in FPGAtor's Simulation view,
something honest happens: Verilator really does check your design - and then
Icarus Verilog runs your testbench. That is not a bug or a missing flag. It is
the maximum that `wasm32-wasip1` lets me do without lying to you.

## Verilator is a translator, not an interpreter

Verilator translates Verilog and SystemVerilog into C++, compiles that C++
with a native compiler and links it against the Verilated runtime. The speed
comes from that native compile - which also means a Verilator simulation is
inseparable from a C++ toolchain. There is no interpreter mode to fall back
on.

## What actually runs in the browser

The Verilator in FPGAtor is `verilator-wasm` (npm, v1.1.1, MIT AND
(LGPL-3.0-only OR Artistic-2.0)), a complete `wasm32-wasip1` build of
`verilator_bin` by wavedrom. It runs in the simulation worker through an
in-memory filesystem, and `scripts/build-verilator-assets.mjs` stages it into
`web/verilator/` - a generated, git-ignored artifact of about 7 MiB, like the
other toolchain pieces.

The supported modes are the single-pass, single-process ones: `--lint-only`,
`--json-only` and `--cc`. `--build` and `--hierarchical` shell out, so they
are out of scope by construction - and so is compiling the C++ it emits.

## Why I stopped at elaboration

I looked at compiling Verilator's C++ output in the browser with a clang WASM
toolchain. The build environment does have `wasi-sdk-34.0` with clang++,
libc++ and wasm-ld - it compiles the other WASM components. But four things
are missing:

1. **The runtime.** `verilator-wasm` ships `verilator_bin` and its VROOT data
   files (for example `include/verilated_std.sv`). It does not ship
   `verilated.h`, `verilated.cpp` or the thread support, and nothing in the
   repository vendors them.
2. **Threads.** The Verilated runtime uses threads, and `wasm32-wasip1` has no
   thread support. A single-threaded build still links the runtime's thread
   paths.
3. **A WASI shim.** Node has one; browsers do not.
4. **A driver.** Someone has to write `main()`, clock the testbench and write
   the VCD.

That is a project of its own, not a flag. The decision record
`docs/verilator-simulation-backend.md` in the repository has the full
comparison of the options and their cost.

## What you actually get

The split lives in `web/lib/sim-backend.mjs`: a Verilator request is
elaborated by Verilator (`frontend: "verilator"`) and executed by Icarus, with
the reason attached - "Verilator elaborated the design, but its C++ output
cannot be compiled in the browser, so the simulation runs on Icarus Verilog."
Without the staged frontend it falls back to Icarus and says so. VHDL always
goes to NVC, because Verilator simulates Verilog and SystemVerilog only.

The payoff is diagnostics. Verilator's SystemVerilog support is better than
Icarus's, it checks the design before Icarus runs it, and its
`%Error`/`%Warning-NAME` lines become Problems entries with file, line and
column. If elaboration fails, the run stops there instead of handing a broken
design to the simulator.

## What I don't claim

The acceptance criterion "the same testbench runs on both backends" is not
met - it is blocked, not pending. There is no Verilator waveform and no
Verilator speed. What you get is a real Verilator check and an Icarus
simulation, which is the honest maximum with the current toolchain.

The practical side - which backend to pick for what - is in
[Icarus, Verilator or NVC: which simulator runs in the web IDE]({{ '/which-simulator-runs-in-the-web-ide/' | relative_url }}), and the wider
toolchain picture is in
[How an FPGA toolchain runs in your browser]({{ '/how-an-fpga-toolchain-runs-in-your-browser/' | relative_url }}). Try it at
[fpgator.com/ide](https://fpgator.com/ide).
