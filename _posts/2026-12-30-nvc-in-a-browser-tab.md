---
layout: post
title: "NVC in a browser tab: running a VHDL simulator as WebAssembly"
description: How NVC, a C VHDL simulator, runs inside FPGAtor in a Web Worker - the MEMFS sandbox, the 32-bit stop-time bug, and what WebAssembly genuinely cannot do.
date: 2026-12-30
image: /assets/img/nvc-wasm-pipeline.svg
tags: vhdl, nvc, wasm, simulation
---

Every VHDL simulator I have used starts with an installer. FPGAtor - the
browser FPGA IDE I am building - runs a simulator without one: [NVC](https://github.com/nickg/nvc),
written in C, compiled to WebAssembly and running in a Web Worker inside the
tab. This post is about how that port actually works, what it cost, and where
the honest limits are.

<figure>
  <img src="{{ '/assets/img/nvc-wasm-pipeline.svg' | relative_url }}" alt="Pipeline diagram: VHDL sources and a testbench go into an in-memory filesystem inside a Web Worker where NVC runs analyze, elaborate and run; wave.vcd feeds the Surfer waveform view and the VCD source debugger, while NVC messages go to the Problems panel">
  <figcaption>What happens in the tab: NVC runs in a Web Worker, the VCD feeds the waveform view and the debugger, and NVC's messages become Problems entries.</figcaption>
</figure>

## Two tools, two jobs

FPGAtor does not use one VHDL tool for everything. [GHDL](https://github.com/ghdl/ghdl)
is the synthesis front end: it turns VHDL into Verilog, which Yosys then maps
onto the board. Simulation needs different things - elaboration, assertions, a
waveform dump - and that is NVC's job.

## The shape of the port

NVC is an ordinary command-line tool: it analyzes sources into a library,
elaborates a top unit and runs it. In the browser it is compiled with
Emscripten and linked against MEMFS, an in-memory filesystem, inside a Web
Worker. Everything NVC reads or writes lives in that memory: the design files,
the compiled `std`/`ieee`/`nvc` libraries, and the generated VCD. Nothing
touches your disk, and nothing is uploaded anywhere.

The invocation is the real NVC one:

```text
nvc --std=08 -L /nvc/lib -L /work/lib -a counter.vhd counter_tb.vhd \
  -e counter_tb -r counter_tb --stop-time=1ms --format=vcd --wave=/work/wave.vcd
```

The shipped browser build is single-threaded (`NVC_WASM_THREADS=0`). That is a
deliberate choice, not a shortcut: a single-threaded build needs no
`SharedArrayBuffer`, so the simulator itself does not depend on cross-origin
isolation tricks. The pthread build exists too, but as a Node/NODERAWFS
artifact - an earlier browser pthread variant hung in the pthread pool, so it
is not shipped.

## What it cost

The port is pinned to NVC 1.22-devel (`9fe33a7cb`) and the wasm-specific fixes
are carried as a patch in the fork FPGAtor builds from. The interesting part
is not the build, it is the seven limitations I documented along the way.
Three of them are worth repeating here.

**The 32-bit stop time.** NVC parses `--stop-time` with
`sscanf(str, "%u%3s", &base, unit)`, so the numeric part is a 32-bit unsigned
- on every platform, not just wasm. Ask for `1000000000000000fs` (one second)
and it wraps modulo 2^32 to `2764472320fs`, about 2.76 microseconds. A
testbench whose first event is at 100 microseconds then runs to nothing: exit
code 0, no output, a VCD that ends at `#0`. Silent wrong results are the worst
kind of bug, so the host layer now rewrites a value that does not fit into the
largest unit that divides it exactly (`1000000000000000fs` becomes `1sec`) and
rejects anything it cannot represent exactly instead of letting it wrap.

**32-bit pointer assumptions.** The `fixed_pkg`/`float_pkg` code paths broke
on wasm32. With the fixes in the fork, `ieee/fixed_pkg` passes the simulation
suite on the shipped single-threaded build, five runs out of five, with
identical output and VCD every run.

**VHPI and foreign C calls.** There is no `dlopen` on wasm, so VHPI plugins
and foreign C subprograms cannot work - the libffi stub aborts with a clear
message instead of misbehaving. The standard libraries themselves are fine:
they use an internal calling convention resolved through a static symbol
table, so `std`, `ieee` and `nvc` work without any dynamic loading.

## What comes along

Elaboration, checks, assertions, VCD dumping, and coverage all survive the
port - the coverage run and its HTML report work on wasm32 (a real run: 90.2 %
coverage, 46 of 51 bins, on the counter fixture). The simulation suite runs
four fixtures five times each, checks three negative controls (a syntax
error, an undefined entity, a `severity failure` assertion) and a corrupted
`nvc.wasm`, and compares the browser build against the pthread Node build.
OSVVM is bundled with the toolchain, so a testbench that says
`library OSVVM;` just works.

In the IDE, the VCD then goes to the same consumers as any other simulation:
[Surfer](https://surfer-project.org/) renders the waveforms, the source-level
debugger replays the VCD with breakpoints in the editor gutter, and NVC's
compact messages become Problems entries with markers on the offending lines.

## What it is not

NVC's own Verilog path is not shipped - Verilog and SystemVerilog simulation
in FPGAtor is Icarus Verilog. Browser pthreads are unsupported. VHPI plugins
and foreign C calls are out. And coverage is verified, but I make no claim of
32-bit correctness in the VHPI paths, because no test exercises them.

That list is the honest state of the port - and the reason I trust the parts
that do pass the suite. The simulator is
[at fpgator.com/ide](https://fpgator.com/ide.html), and the VHDL page
[fpgator.com/vhdl](https://fpgator.com/vhdl/) covers what the IDE does with it.