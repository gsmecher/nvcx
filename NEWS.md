## Version 0.4.0 - 2026-12-21

- Vivado 2026.2: its kernel's event queue grew, which moved the field nvcx
  reads for the time of the next event, so cores hung or ran late. nvcx now
  finds the field in the kernel's own code (`ISIMK::ListQ`'s constructor)
  and refuses a kernel whose layout it does not recognize. 2023.2 through
  2026.2 are tested (`make test-all`).
- A core's `$stop` is reported (an NVC error, "$stop called" on xsim,
  "Verilog $stop" on Verilator), finishes the core, and makes the run exit
  1; on both backends it used to pass silently, and on Verilator the core
  ran on. A VHDL core's `std.env.stop` and `std.env.finish` on xsim end it
  as `$finish` does, with a note.
- `bit` and `bit_vector` shell ports on Verilog cores (xsim and Verilator):
  their values used to arrive as X, and outputs were deposited as values
  `bit` does not have. A core's X or Z output reads as '0'.
- An xsim core's `$display` text keeps what precedes its first colon
  ("term: n=0" used to arrive as "n=0").
- `nvcx.tcl`: scripts racing to publish one snapshot or model no longer
  leave one inside the other, or take a stale Verilator model for fresh. A
  Verilator core's port that nvcx cannot describe (an unpacked array, a
  real) is an error, not an undriven shell port.
- xsim: a missing kernel symbol, the error a new Vivado release would raise,
  is reported instead of crashing, and a snapshot that fails to open no
  longer crashes nvcx while it cleans up.
- `hello` runs on a host with NVC and nvcx's other needs (`make DOCKER=0`),
  as well as in the project's container.
- The XPM test no longer compiles into Vivado's own `xpm` library, which
  overwrote a writable installation's precompiled XPM and failed on a
  read-only one.

## Version 0.3.0 - 2026-11-08

- Verilator cores: `nvcx::write_shell -verilator ARGS` verilates a Verilog
  module (once per generic set) and the bridge simulates it alongside xsim
  cores and NVC's own (`src/verilator`, `nvcx::verilate`). Models are 2-state
  and settle a time slot at once, so a Verilator core must not drive a clock
  NVC uses (README, `man nvcx`). `tests/test_verilator.py` runs without
  Vivado.
- The bridge reaches cores through a backend-neutral interface
  (`nvcx::Core`, `include/nvcx/core.hpp`); xsim (`src/xsim/`) is one
  backend, chosen by what a snapshot directory holds. No change in
  behaviour.
- Releases carry a Verilator package (5.054+git202611072109.74cf7aa-1+nvcx2,
  from `contrib/verilator`: Debian's packaging, an upstream snapshot, and
  the patches nvcx needs). nvcx's package depends on it, and the Docker
  image installs it.

## Version 0.2.0 - 2026-10-26

First release.

- Cores simulated by AMD/Xilinx xsim (encrypted IP, XPM macros, and
  SystemVerilog NVC does not yet support) run inside an NVC simulation,
  each behind a generated VHDL shell, through a VHPI plugin
  (`nvc --load`).
- `nvcx::write_shell` (a Tcl package, run with `nvc --do`) writes a
  component's shell. Given a library, it elaborates an xsim snapshot for
  each set of generics the design uses, cached between runs; given a
  snapshot elaborated already, it uses that one.
- NVC and each core advance in lockstep, one delta cycle at a time, so
  delta ordering across the boundary is as in a single simulator.
- Ports may be `std_logic` or `bit` scalars and arrays, `integer`, `real`
  or `boolean`, on VHDL and Verilog cores (with 4-state values).
- A core's reports and assertions become NVC's, at their severity.
- All instances share one xsim kernel.
- Vivado 2023.2, 2024.1, 2025.1, 2025.2 and 2026.1 are supported. Older
  releases are refused: their XSI cannot open a snapshot outside the
  working directory.
- nvcx needs NVC 1.23.0 with the patches in `contrib/`, which are
  submitted upstream.
- Debian 13, Ubuntu 24.04 and Ubuntu 26.04 packages are attached to each
  release, with an NVC package carrying those patches (1.23.0-1+nvcx1)
  until an NVC release includes them.
