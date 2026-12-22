<div align="center">

# 🅿️ FPGA Parking Meter Controller

**A working parking meter on a Xilinx Artix-7: coin buttons add time, a 7-segment display counts
down, and the display flashes when time runs out. Modular Verilog RTL with a controller/datapath split.**

![Verilog](https://img.shields.io/badge/Verilog-RTL-1f6feb)
![Vivado](https://img.shields.io/badge/Vivado-synthesis%20%2B%20STA-ff6f00)
![Board](https://img.shields.io/badge/Nexys%20A7-Artix--7-6f42c1)
![Clock](https://img.shields.io/badge/clock-100%20MHz-2ea44f)

</div>

---

## Overview

The meter behaves like the ones around Tempe:

| Input | Effect |
|---|---|
| BTNU / BTND / BTNR / BTNL | Add 30 / 120 / 180 / 300 seconds |
| SW1 | Set the time to 15 seconds |
| SW0 | Synchronous reset |

The 3-digit display shows the seconds left and counts down once per second. The total saturates
at 999 (raising the **OFLOW** LED), and at zero the display flashes at 1 Hz with a 50% duty cycle.
Everything runs from the board's single 100 MHz clock, with no clock dividers. Slower events
(the 1 s tick, the 0.5 s flash, digit refresh) are generated as clock-enable pulses.

> **Team project** (ASU CSE 320, Fall 2026) with Pablo Pelaez Fundora and Ethan Tan.
> **My part: the 7-segment output module and a hand-built 16-bit carry-lookahead adder**, plus their testbenches.

## Architecture

```mermaid
flowchart LR
  B[Buttons + switches] --> I[Input module<br/>2-FF sync · debounce · single pulse]
  I -- btn_p · set15_p --> C[Controller FSM]
  C -- op · add_sel --> D[Datapath<br/>count register · adder · saturate at 999]
  D -- is_zero --> C
  D -- count --> BCD[bin2bcd]
  BCD --> O[Output module<br/>digit mux · flash]
  C -- expired --> O
  O --> SEG[7-segment display]
```

The design follows a strict controller/datapath split. The FSM decides *what* to do (hold, add a
coin, load 15, decrement) and the datapath does the arithmetic. The team agreed on every module's
port list up front so the three of us could build and test our modules in parallel and integrate once.

ASM chart of the controller:

![Controller ASM chart](docs/asm_chart.png)

## Output module and carry-lookahead adder

- **Output module:** time-multiplexes the three digits (about 1 ms each), decodes BCD to active-low
  segments, and blanks the display on the controller's flash signal. Its testbench checks **every
  clock cycle** that only one digit is lit, that the segments match that digit, and that unused digits stay off.
- **16-bit carry-lookahead adder:** built by hand without the `+` operator, from four 4-bit CLA blocks
  and a lookahead carry unit. It is tested against every 10-bit count plus every coin value,
  **20,000 random pairs**, and carry-through-every-block corner cases.

## Results: ripple-carry vs carry-lookahead

The datapath adder can be swapped with a compile-time define (`USE_CLA`), so both versions were
implemented and timed at 100 MHz:

| Datapath adder | Setup slack at 100 MHz | LUTs |
|---|---:|---:|
| Synthesized ripple-carry (`+`) | **5.063 ns** | **107** |
| Hand-built CLA | 4.410 ns | 116 |

The design meets timing with about **5 ns of slack**, roughly double the speed it needs. The
interesting result: **the plain `+` adder beat the hand-built CLA on both delay and area.** At 10 bits
the FPGA's dedicated carry logic is already fast, and a gate-level lookahead adder can't use it.
CLA's advantage only shows up at larger widths or in gate-level designs.

| Ripple-carry timing | CLA timing |
|---|---|
| ![RCA timing](docs/timing_rca.png) | ![CLA timing](docs/timing_cla.png) |

## Tools

Verilog RTL · Vivado (simulation, synthesis, static timing analysis, bitstream) · Nexys A7-100T · self-checking testbenches

---

### Source code

This was graded coursework, so to respect ASU's academic integrity policy the RTL, testbenches and
Vivado project live in a **private repository**. I'm happy to walk through the design or share access
with recruiters and interviewers: **vigneshwarp12@gmail.com**

**Author:** [Vigneshwar Patcheappane](https://www.linkedin.com/in/vigneshwar-patcheappane-1a9180273/) · Computer Engineering, Arizona State University
