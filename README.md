# VLSI Design and Simulation Projects using Cadence EDA Tools

This repository contains a comprehensive collection of VLSI design experiments, ranging from basic combinational logic to complex sequential circuits and arithmetic units. The projects are implemented using industry-standard Cadence EDA tools.

## Table of Contents

| Ex. No | Project Title | Tools Used | Description |
| :--- | :--- | :--- | :--- |
| 02 | [Full Custom 2:1 MUX](./EXP02--Design-Implementation-of-Full-Custom-2-1-MUX-using-Cadence-EDA-Tools) | Virtuoso, Spectre | Design and transient analysis of a CMOS 2:1 Multiplexer. |
| 03 | [D Flip-Flop Analysis](./Implementation-Analysis-of-D-flipflop-using-Cadence-EDA-Tools) | Virtuoso, Spectre | Implementation and sequential logic verification of a D-FF. |
| 05 | [1-Bit Full Adder](./Design-Implementation-of-1-Bit-Full-Adder-using-Cadence-Tools) | Virtuoso, Spectre | Schematic-level design and verification of a 1-bit CMOS Full Adder. |
| 07 | [4-Bit Ripple Carry Adder](./Design-and-Simulation-of-a-4-Bit-Adder-Using-cadence-nclaunch) | NCLaunch, Verilog | HDL-based design and simulation of a 4-bit Adder. |
| 08 | [Booth Multiplier](./Design-and-Simulation-of-a-Booth-Multiplier-Using-Verilog-and-Cadence-nclaunch) | NCLaunch, Verilog | Functional simulation of a signed Booth Multiplier. |

## Overview of Tools

### 1. Cadence Virtuoso
Used for custom IC design, including schematic entry and layout. Most projects in this repo utilize the Virtuoso Schematic Editor for transistor-level design.

### 2. Cadence Spectre
The high-performance circuit simulator used within the Analog Design Environment (ADE) to perform transient analysis and verify timing characteristics.

### 3. Cadence NCLaunch / SimVision
Used for digital logic simulation. These tools compile Verilog HDL code and provide a waveform viewer (SimVision) to verify functional correctness.

## Getting Started

1. **Environment Setup**: Ensure your Cadence environment variables are properly sourced in your terminal.
2. **Library Manager**: Open `virtuoso &` and use the Library Manager to attach the appropriate PDK (Process Design Kit).
3. **HDL Simulation**: For Verilog-based projects, navigate to the specific directory and use `nclaunch` to compile and elaborate the design.

## Hardware Requirements
- **OS**: RHEL/CentOS or similar Linux distribution compatible with Cadence.
- **Memory**: Minimum 4GB RAM recommended.
- **Storage**: Adequate space for simulation log files and design databases.

---
*This repository serves as a portfolio of VLSI design lab exercises and individual projects.*