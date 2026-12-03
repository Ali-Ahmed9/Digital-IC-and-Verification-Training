# Lab 07 — Synthesis and Static Timing Analysis of an SPI Master

======================================================

## Overview

This lab focuses on RTL synthesis and Static Timing Analysis of an SPI Master design using Cadence Genus, with and without timing constraints.

======================================================

## Objectives

- Run RTL synthesis with and without timing constraints.
- Interpret Genus timing reports.
- Distinguish constrained paths from unconstrained paths.
- Apply deliberate over-constraints to investigate setup violations.
- Estimate the maximum operating frequency (Fmax) using an iterative binary-search approach.
- Perform post-synthesis gate-level simulation after synthesis runs.
- Correlate simulation behavior with STA results.

======================================================

## Suggested Workflow

1. Inspect the SPI Master RTL design.
2. Run synthesis without timing constraints.
3. Run synthesis with timing constraints.
4. Analyze timing reports and identify unconstrained paths.
5. Reduce the clock period iteratively to investigate setup slack.
6. Estimate Fmax when setup slack remains positive.
7. Generate the synthesized netlist.
8. Perform gate-level simulation and document the results.


[Lab 07_sol.pdf](https://github.com/user-attachments/files/35827818/Lab.07_sol.pdf)

======================================================
