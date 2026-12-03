# Lab 08 — Writing Basic Genus Constraints for a Simple SPI Core
======================================================

## Overview

This lab focuses on developing a complete Synopsys Design Constraints (SDC) file for a Simple SPI Master core and using the constraints during synthesis in Cadence Genus.

The emphasis is on understanding how constraint values are selected rather than simply copying an existing template.

======================================================

## Learning Objectives

- Classify all top-level ports of the SPI core.
- Define the main Wishbone/system clock.
- Model asynchronous reset correctly.
- Select input and output delays for the Wishbone interface.
- Determine SPI MOSI and MISO timing using an SPI-slave datasheet.
- Model input transitions and clock transitions.
- Define output loads and design-rule constraints.
- Run Genus timing reports.
- Identify unconstrained or incorrectly constrained paths.

======================================================

## Main Constraint Areas

- Clock definition
- Asynchronous reset modeling
- Input delay constraints
- Output delay constraints
- SPI interface timing
- Input transition
- Clock transition
- Output load
- Design-rule constraints

======================================================
## Solved Pdf of Lab 8.

[Lab 8 sol.pdf](https://github.com/user-attachments/files/35827915/Lab.8.sol.pdf)
