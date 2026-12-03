# Lab 10 — PicoSoC: RTL-to-Gate Verification & Timing Constraints
======================================================

## Overview

This lab takes PicoSoC through a complete front-end verification and implementation flow, starting with RTL simulation and 
progressing through timing-constrained synthesis, gate-level verification, and SDC development.

The lab also focuses on diagnosing RTL-to-gate-level mismatches and correcting their root causes.

======================================================

## Learning Objectives

- Run and interpret RTL functional simulation of a RISC-V SoC using `irun`.
- Develop SDC timing constraints based on design requirements.
- Synthesize the design using Cadence Genus.
- Perform post-synthesis gate-level functional simulation.
- Perform SDF timing-annotated simulation.
- Diagnose and correct RTL-to-gate mismatches.
- Write complete port-by-port timing constraints for a multi-clock-domain SoC.
- Validate timing constraints using `check_timing`.

======================================================

## Implementation Flow

1. RTL design inspection and setup.
2. RTL functional simulation using `irun`.
3. SDC timing constraint development.
4. Synthesis using Cadence Genus.
5. Gate-level netlist generation.
6. Post-synthesis functional simulation.
7. SDF-annotated timing simulation.
8. RTL-to-gate mismatch investigation and correction.
9. Multi-clock-domain SDC validation using `check_timing`.

======================================================

[LAb9_b _sol.pdf](https://github.com/user-attachments/files/35828875/LAb9_b._sol.pdf)
