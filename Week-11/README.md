## Week 11 — Advanced Timing Analysis, Power Modeling & ASIC Synthesis
======================================================

## Overview

Week 11 of the Digital IC Design and Verification Training focused on advanced Static Timing Analysis (STA), standard-cell library characterization, timing constraints, power modeling, and practical synthesis and verification of digital designs.

The week combined lecture concepts with hands-on implementation using Cadence Genus and Incisive, covering SPI synthesis, SDC constraint development, and single-cycle processor verification.

======================================================

## Lectures — Digital IC Front End (Lecture 10)

The lecture covered advanced timing and standard-cell library concepts, including:

## Timing Constraints and Design Attributes
- `set_dont_touch`
- `set_dont_use`
- `set_max_delay`
- Recovery and removal timing checks
- Minimum pulse-width checks
- Propagation delay
- State-dependent models
- Non-state-dependent models

======================================================

## Standard-Cell Library Characterization
- XOR and XNOR cells
- Sequential cells
- Timing models and library attributes
- Leakage power representation
- Specification of timing at a pin in a Liberty (`.lib`) file

======================================================

### Power Analysis
- Power dissipation modeling
- Internal switching power
- Dynamic power
- Components of dynamic power
- Clock-pin power and double-counting considerations
- Leakage power

======================================================

## Labs

======================================================

### Lab 07 — Synthesis and Static Timing Analysis of an SPI Master
- RTL synthesis of an SPI Master using Cadence Genus
- Synthesis with and without timing constraints
- Interpretation of timing reports
- Identification of constrained and unconstrained paths
- Deliberate over-constraint and setup violation analysis
- Iterative frequency search to estimate maximum operating frequency (Fmax)
- Post-synthesis gate-level simulation and comparison with STA results

======================================================

### Lab 08 — Writing Basic Genus Constraints for a Simple SPI Core
- Development of a complete Synopsys Design Constraints (SDC) file
- Classification of top-level SPI core ports
- Wishbone/system clock definition
- Asynchronous reset modeling
- Wishbone input and output delay constraints
- SPI MOSI and MISO timing based on slave datasheet information
- Input transition, clock transition, output load, and design-rule constraints
- Genus timing report analysis

======================================================

### Lab 09 — Single-Cycle Processor: Functional Simulation, Synthesis & Post-Netlist Verification
- Functional verification of a single-cycle RISC-V processor
- Simulation of R-type, I-type, load/store, and branch instructions
- Synthesis using Cadence Genus under timing constraints
- Gate-level netlist generation
- Post-synthesis functional verification
- RTL-to-netlist mismatch identification and debugging
- Documentation of verification results and engineering evidence

======================================================



