## LEC Lab 04 — RTL Versus Post-Synthesis Netlist
======================================================

## Overview

This lab focuses on formal equivalence checking between an RTL design and its synthesized gate-level netlist.

The design is a packet statistics engine implemented using GPDK standard cells. It combines sequential control, buffering, arithmetic, comparisons, checksum logic, counters, and indexed readback.

======================================================

## Objectives

- Synthesize the packet statistics engine into GPDK standard cells.
- Compare the original RTL with the synthesized netlist.
- Run formal equivalence checking.
- Introduce a controlled netlist error.
- Identify the failing comparison point.
- Diagnose the mismatch.
- Correct the issue and restore a complete equivalence PASS.

======================================================

## Design Components

The packet statistics engine includes:

- Three-state controller
- Eight-sample buffer
- Arithmetic operations
- Comparison logic
- Checksum logic
- Counters
- Indexed readback

======================================================

## Workflow

1. Prepare and inspect the original RTL.
2. Configure the synthesis environment and standard-cell library.
3. Synthesize the design.
4. Generate the gate-level netlist.
5. Configure the RTL and netlist equivalence comparison.
6. Run the initial equivalence proof.
7. Introduce a controlled netlist error.
8. Identify and analyze the failing point.
9. Correct the error.
10. Repeat the formal equivalence check.

======================================================

## Key Concepts

- RTL-to-netlist equivalence
- Gate-level standard-cell representation
- Formal verification
- Equivalence debugging

======================================================

## Here is the Solved Pdf of LEC Lab 4:

[Lab_4_Student_Manual.docx](https://github.com/user-attachments/files/35880269/Lab_4_Student_Manual.docx)


