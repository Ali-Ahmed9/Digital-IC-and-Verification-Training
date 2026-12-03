# Lab 09 — Single-Cycle Processor: Functional Simulation, Synthesis and Post-Netlist Verification
======================================================

## Overview

This lab takes a single-cycle RISC-V processor through the front-end verification and synthesis flow, 
from RTL functional simulation to timing-constrained synthesis and gate-level verification.

The objective is to verify functional correctness, identify potential differences between RTL and gate-level behavior,
and document the debugging process with supporting evidence.

======================================================

## Prerequisites

- Working and elaboration-clean single-cycle RISC-V processor RTL.
- Verilog/SystemVerilog source code.
- Self-checking testbench.
- Instruction sequences covering R-type, I-type, load/store, and branch operations.
- Standard-cell library (`.lib`) and Genus technology setup.
- Basic familiarity with `irun` and Cadence Genus.

======================================================

## Objectives

1. Verify processor functionality through RTL simulation.
2. Exercise the major instruction classes.
3. Synthesize the processor using realistic timing constraints.
4. Generate the gate-level netlist.
5. Perform post-synthesis gate-level simulation.
6. Identify and debug any RTL-to-gate-level mismatch.
7. Document verification evidence and debugging decisions.

======================================================

## Verification and Synthesis Flow

1. RTL inspection and elaboration.
2. Functional simulation.
3. Testbench and waveform analysis.
4. Timing-constrained synthesis using Genus.
5. Gate-level netlist generation.
6. Post-netlist simulation using Incisive.
7. RTL and gate-level result comparison.
8. Debugging and documentation.

======================================================

## Here is a Solved Pdf of Lab 9.

[Lab_9_sol.pdf](https://github.com/user-attachments/files/35828120/Lab_9_sol.pdf)
