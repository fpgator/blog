---
layout: post
title: "What an online HDL IDE actually gives you (and what it doesn't)"
description: A concrete list behind the buzzword - editor intelligence, real diagnostics, build, simulation, programming, offline - and the one limit I haven't crossed yet.
date: 2026-12-31
image: /assets/img/online-hdl-ide-map.svg
tags: verilog, systemverilog, vhdl, ide
---

"Online IDE" usually means a text box with syntax highlighting and a run
button. I want to be precise about what FPGAtor's IDE contains instead, since
"IDE in the browser" is easy to say and hard to mean. This is the concrete
list - and the one place where it is still behind a desktop tool.

## A real editor, with HDL intelligence

The editor is Monaco, but the interesting part is the HDL language service
under it. It builds a structural index per file - modules, ports, parameters,
signals, instances, always blocks, macros - and a workspace layer resolves
those symbols across the whole project, not just the open file.

On top of that index you get navigation that desktop IDEs are expected to
have: document outline, go-to-definition for modules, ports, signals,
parameters and macros, find references, and a symbol-aware rename with a
preview. F2 renames across the project, and the plan applies completely or not
at all. Renaming an HDL file whose design unit is named after it renames the
unit and every reference too, and Shift+Alt+E extracts the module or entity at
the cursor into a new file.

There are snippets (`always_ff`, `process`, `fsm`, `testbench`) for Verilog,
SystemVerilog and VHDL, multi-cursor editing, a conservative indentation-only
formatter and a project-wide search with regex and match-case toggles.

## Diagnostics that know your project

The index also powers the diagnostics: unused signal, multiple drivers,
inferred latch, blocking assignment in a sequential block, duplicate
declaration - plus cross-file problems like an unknown port, an unconnected
input port or a duplicate module. Behind that, a background lint runs Yosys
with the read commands plus `hierarchy` only (no synthesis, no technology
mapping) two seconds after the last edit, in a worker, and maps located errors
back into the editor.

## Build, simulate, and see the waveform

The tab is not just an editor: Yosys and nextpnr build a bitstream for nine
supported boards, and simulation runs NVC (VHDL) or Icarus Verilog (Verilog)
with Verilator's frontend available for checking. The VCD output goes to the
Surfer waveform view and the VCD source debugger. Which simulator you get is
its own story:
[Icarus, Verilator or NVC: which simulator runs in the web IDE]({{ '/which-simulator-runs-in-the-web-ide/' | relative_url }}).

## Projects that don't need a server

Projects are local by default (IndexedDB), so nothing is sent anywhere while
you edit. On top of that: share links for a project, a Git integration inside
the IDE, and an optional remote backup when the deployment has R2 and D1
configured.

## Programming the board

The Upload view programs real hardware: WebUSB through openFPGALoader for
Gowin and iCE40 boards, or the iCELink mass-storage path on iCE40. On Windows
that first USB programming needs a WinUSB driver on the programmer interface -
details in [A Verilog IDE on Windows without installing anything]({{ '/verilog-ide-on-windows/' | relative_url }}).

## Offline mode

Once you press the **Offline** download button, a Service Worker keeps the app
shell and the toolchain, and editing, building and simulation keep working
without a network connection. Only sign-in, remote backup and feedback need
the network.

## A five-minute workflow

The features only matter in combination, so here is the loop I actually run:

1. Open the project, edit a module. The index updates 250 ms after you stop
   typing, and the background Yosys lint runs two seconds after the last
   edit - if a diagnostic seems to lag behind your edit, that is why, not a
   bug.
2. Rename something across the project with F2. The preview lists every
   touched file, and the plan applies completely or not at all.
3. Extract a growing module with Shift+Alt+E instead of copy-pasting it into a
   new file.
4. Simulate, then look at the VCD in Surfer or step through it in the debugger.
5. Build for the board and program it.

## Shortcuts worth memorizing

- F2 - rename symbol across the project (with preview)
- Shift+Alt+E - extract module/entity at the cursor into a new file
- Shift+Alt+F - format the document
- Ctrl+Shift+F - project search (regex and match-case toggles)
- Alt+Click / Ctrl+Click - add a cursor; Shift+Alt+drag - column selection

## Practical limits

Projects live in IndexedDB locally, and when the deployment offers remote
backup the server enforces its own limits: 50 MiB per uploaded project ZIP and
100 MiB per user by default. Over-limit uploads are rejected with an error,
not truncated. Share links and the Git integration are the other two ways to
move a project around, and neither is required for the local workflow.

## What it doesn't give you

Two honest limits. First, the language service indexes Verilog and
SystemVerilog only - VHDL editing works, but VHDL is not indexed yet. Second,
simulation is batch-only: you get the waveform and the VCD debugger
afterward, but a live session that pauses inside the simulator (VPI `$stop`)
is still future work, as is VHDL debugging on top of NVC.

Try it at [fpgator.com/ide](https://fpgator.com/ide) - the feature list is
long, but it is all in one tab.
