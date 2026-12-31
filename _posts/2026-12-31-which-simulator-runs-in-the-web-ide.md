---
layout: post
title: "Icarus, Verilator or NVC: which simulator runs in the web IDE"
description: The Simulation view has a backend selector - here is exactly what each choice does, because one of them is not what its name suggests.
date: 2026-12-31
image: /assets/img/simulator-choice.svg
tags: verilog, vhdl, simulation, icarus, verilator, nvc
---

The Simulation view in FPGAtor has a backend selector, and one of the options
does something different from what its name suggests. Since I made that
choice, here is exactly what happens for each of them.

## VHDL always runs on NVC

If your top unit is VHDL, the simulator choice disappears entirely - VHDL runs
on NVC, the C simulator compiled to WebAssembly. Instead of a backend selector
the view shows the VHDL options: the VHDL standard, the stop time and
generics. NVC's messages become Problems entries and editor markers, and the
VCD it writes goes through the same waveform and debugger pipeline as a
Verilog run. I wrote about how that port works in
[NVC in a browser tab]({{ '/nvc-in-a-browser-tab/' | relative_url }}) and about the practical side in
[Simulate VHDL without installing anything]({{ '/simulate-vhdl-without-installing-anything/' | relative_url }}).

## Verilog runs on Icarus Verilog by default

For Verilog and SystemVerilog the default backend is Icarus Verilog - it
executes the testbench and writes the VCD. Nothing surprising there.

## "Verilator (elaboration)" is a checker, not a simulator

This is the one. Verilator translates HDL to C++ and compiles that C++ with a
native compiler - a Verilator simulation is inseparable from a C++ toolchain.
In the browser only the frontend runs, so when you pick Verilator the design
is parsed, elaborated and linted by the real Verilator, and then the
simulation still executes on Icarus. The note in the view says it plainly:
"Verilator elaborated the design, but its C++ output cannot be compiled in
the browser, so the simulation runs on Icarus Verilog."

That is not a missing flag. I explain the whole decision, including why
compiling Verilator's output in WASM is blocked, in
[Verilator in the browser: frontend, yes - simulator, no]({{ '/verilator-in-the-browser/' | relative_url }}).

If the Verilator frontend is not staged in a given toolchain build, the
selector falls back to Icarus and tells you why instead of silently ignoring
the choice: "Verilator is not available in this toolchain build (no Verilator
WASM frontend), so the run uses Icarus Verilog." The third reason string is
the VHDL one: "Verilator simulates Verilog and SystemVerilog only, so the VHDL
run uses NVC." All of them are shown in the view - I would rather the tool
explain itself than leave you guessing.

## VHDL options instead of a selector

Because the choice is fixed for VHDL, the view shows what actually varies:
the VHDL standard, the stop time and generics. The stop time is not a free
text field without limits - NVC parses it into 32 bits, so very large values
are rejected instead of silently wrapping. I hit exactly that while porting
NVC - the details are in the NVC article linked above.

## What happens when the run fails

The order matters. For a Verilog run the worker first asks Verilator (if you
picked it) to elaborate, and only if that succeeds does Icarus execute. A
Verilator elaboration error therefore stops the run before any simulation -
you get the error with file, line and column in the Problems panel and no
half-baked waveform. NVC's messages take the same route: compact NVC output
becomes Problems entries and editor markers.

## How I choose

- VHDL: nothing to choose, NVC runs it.
- Verilog, default: Icarus - fastest path to a waveform.
- Verilog, and I want strict checking before running: pick Verilator. Its
  SystemVerilog support is better than Icarus's, and its errors come with
  file, line and column. If elaboration fails, the run stops there and Icarus
  never executes a broken design.

## What comes out

Either way the run produces a VCD. That goes to the Surfer waveform view, the
VCD source debugger (step through the source with the signals of the stopped
scope) and the board handoff - the same pipeline for NVC and for Verilog runs.
Breakpoints live in the editor gutter and are persisted in
`.fpgator/breakpoints.json` per project.

If you want to try the difference yourself, [fpgator.com/ide](https://fpgator.com/ide)
runs both - pick a Verilog testbench, run it once on each backend and compare
the Problems panel.
