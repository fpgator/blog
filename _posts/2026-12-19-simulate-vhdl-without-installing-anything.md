---
layout: post
title: Simulate VHDL without installing anything
description: A counter and a self-checking testbench, simulated with NVC compiled to WebAssembly and debugged in Surfer - all in a browser tab.
date: 2026-12-19
image: /assets/img/sim-surfer.png
tags: vhdl, nvc, simulation, surfer
---

Simulating VHDL normally means installing GHDL or NVC, wiring up a Makefile,
and opening GTKWave for the waveforms. FPGAtor does the same job in a browser
tab: the simulator is [NVC](https://github.com/nickg/nvc) compiled to
WebAssembly, and the waveforms are rendered by
[Surfer](https://surfer-project.org/), also in WASM. Nothing to install - just
open [fpgator.com/ide](https://fpgator.com/ide.html).

Here's a complete example you can run right now.

## The design

A small parameterized counter with an enable:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity counter is
  generic (
    WIDTH : integer := 4
  );
  port (
    clk   : in  std_logic;
    reset : in  std_logic;
    en    : in  std_logic;
    q     : out std_logic_vector(WIDTH-1 downto 0)
  );
end entity;

architecture rtl of counter is
  signal acc : unsigned(WIDTH-1 downto 0) := (others => '0');
begin
  process (clk)
  begin
    if rising_edge(clk) then
      if reset = '1' then
        acc <= (others => '0');
      elsif en = '1' then
        acc <= acc + 1;
      end if;
    end if;
  end process;

  q <= std_logic_vector(acc);
end architecture;
```

## The self-checking testbench

The testbench generates a clock, exercises the counter and *asserts* the
expected values - so the simulation fails loudly instead of relying on you
squinting at a waveform:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity counter_tb is
end entity;

architecture sim of counter_tb is
  constant WIDTH : integer := 4;
  signal clk   : std_logic := '0';
  signal reset : std_logic := '1';
  signal en    : std_logic := '0';
  signal q     : std_logic_vector(WIDTH-1 downto 0);
  signal done  : boolean := false;
begin
  dut : entity work.counter
    generic map (WIDTH => WIDTH)
    port map (clk => clk, reset => reset, en => en, q => q);

  clk <= not clk after 10 ns when not done else '0';

  process
  begin
    wait for 25 ns;                 -- hold reset across a couple of edges
    reset <= '0';
    en    <= '1';

    for i in 0 to 7 loop            -- eight enabled edges
      wait until rising_edge(clk);
    end loop;

    en <= '0';
    assert to_integer(unsigned(q)) = 8
      report "expected 8, got " & integer'image(to_integer(unsigned(q)))
      severity failure;

    wait until rising_edge(clk);    -- must not move while disabled
    assert to_integer(unsigned(q)) = 8
      report "counter moved while disabled"
      severity failure;

    report "counter_tb passed" severity note;
    done <= true;
    wait;
  end process;
end architecture;
```

## Running it

1. Open the [IDE](https://fpgator.com/ide.html), create a project and paste
   both files (`counter.vhd`, `counter_tb.vhd`).
2. Run the simulation. Set the **testbench top** to `counter_tb` - the top is
   the testbench entity, not the design - and give it a **time limit** so a
   runaway process can't hang the tab. The limit is your friend: testbenches
   without `wait` never end.
3. Read the output. `severity failure` stops the run with your message;
   `severity note` (like `counter_tb passed`) just reports. If an assertion
   fires, you see exactly which one and why.

## The waveforms

<figure>
  <img src="{{ '/assets/img/counter-timing.svg' | relative_url }}" alt="Timing diagram of the testbench: clk with a 20 ns period, reset released at 25 ns, en high from 25 to 170 ns, and q counting 0 to 8 on each rising edge while en is high">
  <figcaption>What the testbench drives: reset is released at 25 ns, and q counts 0 to 8 on the eight rising edges while en is high.</figcaption>
</figure>

The run produces a VCD file that opens in Surfer right in the IDE: add the
signals you care about (`clk`, `en`, `q`), zoom around the interesting edges.
The VCD debugger links the waveform back to the source - click a signal value
and you land on the line of VHDL that produced it. That is the part I use
most: no more guessing which `process` drove which transition.

<figure>
  <img src="{{ '/assets/img/sim-surfer.png' | relative_url }}" alt="The FPGAtor IDE after running the counter testbench: the testbench source in the editor and the Surfer waveform pane below it with clk, reset, en and q traces">
  <figcaption>A real run of <code>counter_tb</code>: the testbench in the editor, the waveform in Surfer below it.</figcaption>
</figure>

## Why this works in a browser

NVC compiled to WASM keeps the simulator's semantics - elaboration, checks,
assertions, VCD dumping - while the browser provides the runtime. The
simulation runs in a Web Worker, so the editor stays responsive, and nothing
you simulate ever leaves your machine. Threads need cross-origin isolation
headers (`Cross-Origin-Opener-Policy` / `Cross-Origin-Embedder-Policy`), which
FPGAtor's server sets for you.

## Tips

- **Top = testbench entity.** If the run complains about a top module, you
  probably pointed it at the design instead of the `_tb`.
- **Use a time limit.** Start with something like 1 ms; raise it when the
  design needs longer.
- **Assert, don't eyeball.** `severity failure` assertions turn a simulation
  into an automated test - and the waveform is then only for debugging the
  failure, not for finding it.
- Simulation needs no board and no hardware - useful when the FPGA is on your
  desk but the bug is in the testbench.