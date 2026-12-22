# RTL Design Projects

Verilog and digital design projects I'm building during a 30-day hardware sprint (Dec 21, 2026 to Jan 19, 2027), on my way to ASIC design and verification roles.

I'm Fataiya (Tiya) Salifu, an Electrical and Systems Engineering student at Washington University in St. Louis, interested in digital and ASIC design.

## Projects

| # | Project | What it shows | Status |
|---|---------|---------------|--------|
| 01 | [Verilog basics](01-verilog-basics/) | Combinational and sequential logic, shift registers, blocking vs nonblocking, sync vs async reset | In progress |
| 02 | [ALU](02-alu/) | Writing a spec, RTL design, opcodes and flags, a self-checking testbench, debugging | Planned |
| 03 | [Synchronous FIFO](03-sync-fifo/) | Full and empty logic, pointer design, overflow and underflow tests | Planned |
| 04 | [UART](04-uart/) | Serial protocol, FSM design, transmitter and receiver, loopback testbench | Planned |
| 05 | [Clock domain crossing](05-cdc/) | Two-flip-flop synchronizer, async FIFO with Gray code pointers | Planned |
| 06 | [Synthesis and timing](06-synthesis-timing/) | Synthesizing my own RTL with Yosys, reading the report, finding the critical path | Planned |

## Tools

- Verilog and SystemVerilog
- [EDA Playground](https://www.edaplayground.com) for simulation in the browser
- Icarus Verilog and Yosys (through EDA Playground)
- [HDLBits](https://hdlbits.01xz.net) for practice problems

## How each project is organized

Every project folder has:

- `README.md`: the spec, how the design works, how to run it, a waveform screenshot, and what I learned
- `rtl/`: the design files
- `tb/`: the testbenches

## Progress log

| Date | Day | What I did |
|------|-----|------------|
| Dec 21, 2026 | 1 | Chose the ASIC Design lane and created this repo |
