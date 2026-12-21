# Vedant Nadgir

**ASIC physical design · Digital IC implementation · University of Michigan ’27**

I’m a Computer Engineering senior interested in how floorplanning, routing and circuit design affect processor timing. At Cadence, I worked on PCIe RTL for automotive safety and debugged credit-management logic. I’m looking for 2027 physical design and implementation opportunities.

[Portfolio](https://vedantnadgir.github.io/) · [Résumé](https://vedantnadgir.github.io/Vedant-Nadgir-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/vedantnadgir/) · [Email](mailto:vedantnadgir@gmail.com)

## Selected work

### [16-bit RISC processor and standalone MAC](https://vedantnadgir.github.io/#risc)

Our Michigan EECS 427 team combined a full-custom datapath with standard-cell control logic in TSMC 65 nm. I worked on schematics and layout, took the program counter and decoder through place and route, and debugged layout-versus-schematic mismatches.

| Block | Clock period | Setup slack | Hold slack |
| --- | ---: | ---: | ---: |
| Program counter | 1.0 ns | +307 ps | +7 ps |
| Instruction decoder | 1.5 ns | +668 ps | +9 ps |

I compared four decoder floorplans and selected one with 82.8% core utilization and positive post-route timing margins. The separate 16 × 16-bit MAC uses Booth encoding, a compressor tree and 40-bit accumulation.

### [Banked SRAM controller](https://github.com/VedantNadgir/Mem_subsys_rtl)

I built a parameterized SystemVerilog controller with round-robin arbitration and byte-enable writes. All 117 tests passed across 12 configurations. Synthesis with Yosys/ABC targeting SKY130 HD reported a 4.14 ns critical path.

### [Out-of-order processor](https://vedantnadgir.github.io/#ooo)

I explored how micro-op queue depth and instruction cache size affect a two-way superscalar LC2K processor with a limited out-of-order issue window.

## Tools I use

- **Physical design** — Innovus, Design Compiler, Virtuoso, Calibre, HSPICE
- **RTL and verification** — SystemVerilog, Verilog, Xcelium, JasperGold, Verilator
- **Automation** — Tcl, Python, Bash, Make

<!---
VedantNadgir/VedantNadgir is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
