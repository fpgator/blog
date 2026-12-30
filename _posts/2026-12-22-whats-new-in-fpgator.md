---
layout: post
title: "What's new in FPGAtor (December 2026): iCE40 programming, a simulation debugger and Git in the browser"
description: New in FPGAtor - WebUSB programming for iCE40 boards, an interactive board view, logic-analyzer measurements, Verilator diagnostics, a testbench suite, Git in the IDE and SDC timing.
date: 2026-12-22
image: /assets/img/whats-new-dec-2026.svg
tags: devlog, ice40, webusb, simulation, verilator, git
---

FPGAtor is the IDE I'm building for programming small FPGAs entirely in a browser
tab - from Verilog or VHDL to a bitstream, without installing a toolchain. The
last batch of commits was a big one, so here is the honest short version of what
actually changed and what each feature does.

<figure>
  <img src="{{ '/assets/img/whats-new-dec-2026.svg' | relative_url }}" alt="Diagram of the FPGAtor flow: sources go through the Verilator frontend and Icarus or NVC to a VCD, which feeds waveforms, the debugger, measurements, the board view and the testbench suite; sources also build through Yosys, GHDL and nextpnr to a bitstream programmed over WebUSB or iCELink">
  <figcaption>What a simulation produces - one VCD - and what now reads it: waveforms, the source debugger, measurements, the board view and the testbench suite.</figcaption>
</figure>

## iCE40 boards now program over WebUSB

Until now, Gowin Tang boards programmed over WebUSB while iCE40 boards only had
the iCELink mass-storage path. Both iCE40 boards - iCE Sugar
(iCE40UP5K-SG48) and Olimex iCE40HX8K-EVB (iCE40HX8K-CT256) - can now use the
FTDI interface over WebUSB too. openFPGALoader, compiled to WebAssembly, drives
it in SPI mode with the generic `ice40_generic` profile: you can write SRAM or
the external SPI flash, read the flash back and erase it. iCELink stays as the
fallback when no FTDI interface is usable.

iCE40 bitstreams carry no IDCODE, unlike Gowin `.fs` files, so before writing
the IDE reads the CRAM geometry from the bitstream header - the same width and
height detection icepack uses to tell a 5K from an 8K - and compares it with
the board's FPGA. A mismatch asks for confirmation instead of writing blindly.

The requirements are the same as before: a Chromium-based browser (Chrome or
Edge) and, on Windows, the FTDI driver replaced with WinUSB for `0403:6010`
(FT2232) or `0403:6014` (FT232H) - once, with Zadig.

## Simulate, then look inside

The simulation side got a debugger, an interactive board view, measurements and
gate-level simulation:

- **Source-level debugger** - breakpoints in the Monaco gutter (persisted in
  `.fpgator/breakpoints.json`), Step Into / Step Over / Step Out, Continue,
  Run to Cursor and a Locals panel with the signals in the stopped scope. It
  replays the recorded VCD: the simulator runs batch-only, so pausing inside a
  live simulation (VPI `$stop`) is still future work.
- **Interactive board view** - the LEDs, RGB LEDs, seven-segment displays,
  buttons and switches of the selected board, lit from the VCD of the last
  simulation. Plus the peripherals: a VGA / parallel RGB framebuffer preview
  decoded from the video signals, audio playback (PWM / sigma-delta or I2S)
  through Web Audio and PS/2 keyboard input. A pressed button, switch or key
  becomes an override on the VCD rows from the cursor time on; a new simulation
  is what makes the design itself react.
- **Logic-analyzer measurements** over a cursor window: transitions, rising
  and falling edges, high/low time, period, frequency and duty cycle on 1-bit
  signals (wider buses report transitions), and protocol decoders for UART, SPI
  and I2C.
- **Gate-level simulation** - the Design selector switches a Verilog run from
  the RTL sources to the post-synthesis netlist or the post-P&R netlist,
  optionally with SDF timing annotation. Watch the fine print: Icarus annotates
  path delays but does not implement specify-block timing checks, so setup/hold
  violations may not be reported. SDF warnings and timing violations it does
  print become Problems entries. A VHDL top stays on RTL.

## Verilator checks the design before Icarus runs it

I added the real Verilator frontend (`verilator-wasm`, a `wasm32-wasip1` build
of `verilator_bin`) for elaboration and diagnostics, while Icarus Verilog still
executes the testbench. The Simulation view has a backend selector
("Verilator (elaboration)"); if the frontend is not available or elaboration
fails, you see the reason and the run falls back to Icarus explicitly. VHDL
always goes to NVC.

Why not a full Verilator simulation? Verilator translates HDL to C++, so you'd
need a C++ compiler, the Verilated runtime and threads in the browser.
`wasm32-wasip1` has no thread support and browsers have no WASI shim, so the
frontend is the honest maximum the existing tooling allows. The decision record
is `docs/verilator-simulation-backend.md` in the repo.

## Testbench regression suite

A project can now run its testbenches as a suite - either the tops listed in
`fpgator.json` under `tests`, or every `*_tb` module or file discovered in the
project:

```json
{
  "schemaVersion": 3,
  "board": "tangnano9k",
  "top": "top",
  "tests": ["top_tb", "uart_tb"]
}
```

They run one after another, a hung testbench is stopped by the time limit and
marked failed, and finished runs are kept when you stop the suite. Each failing
testbench adds one Problems entry, and results export as JSON or JUnit XML.
Coverage is VCD-based - signals that changed value in the dump - not
instrumented code coverage.

## Editing: cross-file rename, snippets, multi-cursor

- `F2` renames a symbol across the whole project with a preview; the plan
  applies completely or not at all. Renaming an HDL file whose design unit is
  named after it renames the unit and every reference too, and `Shift+Alt+E`
  extracts the module or entity at the cursor into a new file.
- Snippets for `always_ff`, `process` (VHDL), `fsm` and `testbench` with tab
  stops.
- Multi-cursor: `Alt+Click` and `Ctrl+Click` (`Cmd+Click` on macOS) add
  cursors, `Shift+Alt+drag` or a middle-button drag selects a column, and
  pasted text goes to every cursor. `Shift+Alt+F` formats indentation,
  `Ctrl+Shift+F` searches the project with regex and match-case toggles.

## Git inside the IDE

The Source sidebar has a Git panel powered by isomorphic-git - pure JavaScript
in the browser, no Git binary and no FPGAtor server in the middle. You can
clone a public HTTPS repository into a new project, see added, modified and
deleted files against `HEAD`, commit, list, create and checkout branches, pull
(fast-forward only) and push with a personal access token. The token stays in
memory for the session and is written to IndexedDB only when **Remember on this
device** is checked - never into a URL, localStorage, a log line or a request to
FPGAtor.

GitHub's Git endpoints send no CORS headers, so cloning GitHub uses the public
`cors.isomorphic-git.org` proxy by default (you can enter your own). Not
supported: submodules, Git LFS, symlinks and a merged (non-fast-forward) pull.

## Timing constraints as SDC

The Constraints view now also owns `constraints/timing.sdc`: **Create
timing.sdc** writes a commented starter file, **Open timing.sdc** opens it in
Monaco with Tcl highlighting, and the panel lists the parsed clocks plus every
problem with its line number. The editor markers come from the same parser the
build uses (`web/lib/sdc.mjs`), and the file is passed to nextpnr as `--sdc`
in P&R and Fmax runs.

The pinned nextpnr (0.11.1) is narrow here, and the IDE says so instead of
pretending. Only this form is applied:

```tcl
# one clock per line, period in ns
create_clock -period 20 -name clk [get_ports clk]
```

`set_false_path` is parsed but has no effect yet (a warning, not a claim that
the path was cut), `-waveform` and other `create_clock` options are errors, and
every other SDC command fails the build with a line-numbered message before P&R
starts.

## Also in this batch

- **OSVVM bundled** - OSVVM 2026.09 (Apache-2.0) ships with the toolchain in
  `web/lib/vhdl/osvvm`. A testbench selects it with `library OSVVM;` and NVC
  analyses the declared library before the design; nothing is fetched at
  runtime.
- **Local AI models** - the assistant can talk to a local Ollama server
  (default `http://localhost:11434`, editable; a non-loopback URL needs
  confirmation) or Chrome's on-device LanguageModel instead of OpenRouter. Local
  models report zero cost, and the CSP allows loopback Ollama only.
- **New landing pages** - one page per supported board at
  `fpgator.com/boards/<board>/` (nine boards), a `/boards/` hub, and language
  pages at `/verilog/`, `/vhdl/` and `/systemverilog/`, all in the sitemap.
- **Consent** - the OpenAI Ads pixel is loaded only after the visitor accepts
  the new "marketing" category, shared by the IDE and the static pages.

All of it is live at [fpgator.com/ide](https://fpgator.com/ide.html) - your code
never leaves your machine, and nothing above needs an install.