# Week 12 — PicoSoC Verification, Synthesis & Logic Equivalence Checking
======================================================

## Overview

Week 12 of the Digital IC Design and Verification Training focused on front-end verification and implementation of a RISC-V-based SoC, 
timing constraint development, gate-level verification, and formal Logic Equivalence Checking (LEC).

The practical work covered a complete PicoSoC RTL-to-gate verification flow and a series of equivalence-checking exercises using behavioral RTL,
structural implementations, sequential circuits, black-box configurations, and post-synthesis netlists.

======================================================

## Lab 10 — PicoSoC: RTL-to-Gate Verification & Timing Constraints

This lab takes PicoSoC through a complete front-end verification and implementation loop.

## Key Activities

- RTL functional simulation of a RISC-V SoC using `irun`.
- Translation of design requirements into SDC timing constraints.
- Synthesis using Cadence Genus.
- Post-synthesis gate-level functional simulation.
- SDF-annotated timing simulation.
- Investigation and correction of RTL-to-gate-level mismatches.
- Complete port-by-port SDC development for a multi-clock-domain SoC.
- Timing verification using `check_timing`.


## Learning Objectives

- Run and interpret RTL functional simulations.
- Develop timing constraints for a real SoC.
- Perform synthesis under clock constraints.
- Verify gate-level netlists using functional and SDF-annotated simulations.
- Diagnose and correct RTL-to-gate mismatches.
- Develop and validate a complete SoC timing constraint file.

======================================================

## Logic Equivalence Checking (LEC)

The LEC section introduces formal equivalence checking through four practical exercises.

======================================================

## LEC Lab 01 — Basic Logic Equivalence Checking
- Compare a behavioral 4-bit ALU with a handwritten structural implementation.
- Introduce a controlled carry-output bug.
- Locate the mismatch.
- Correct the implementation and prove equivalence again.

======================================================

## LEC Lab 02 — Sequential FIFO Equivalence
- Prove equivalence between two synchronous FIFO descriptions.
- Introduce a simultaneous-transfer defect.
- Identify incorrect state updates.
- Correct the defect and repeat the equivalence proof.

======================================================

## LEC Lab 03 — Black Boxes and Equivalence Scope
- Compare a hierarchical adder implementation.
- Identify an internal error.
- Exclude the core from comparison and understand the scope of a PASS result.
- Introduce a boundary error.
- Restore the complete equivalence comparison.
- 
======================================================

## LEC Lab 04 — RTL Versus Post-Synthesis Netlist
- Synthesize a packet statistics engine into GPDK standard cells.
- Prove equivalence between the original RTL and synthesized netlist.
- Introduce a controlled netlist error.
- Diagnose the failing comparison point.
- Correct the issue and restore a complete PASS result.

======================================================

## Tools and Technologies

- Verilog / SystemVerilog
- RISC-V PicoSoC
- Cadence Genus
- Cadence Incisive (`irun`)
- SDF timing annotation
- SDC constraints
- Static Timing Analysis
- Logic Equivalence Checking
- Conformal equivalence workflow
- GPDK standard-cell library

======================================================
