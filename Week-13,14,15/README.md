# Week 13 — Introduction to ASIC Physical Design

## Overview

Week 13 marks the transition from Digital ASIC Front-End Design to Physical Design (Back-End). The focus is on understanding the ASIC Physical Design flow, floorplanning, placement, power planning, and the tools and files used during physical implementation.

The practical sessions introduce Cadence Innovus for Place and Route (PnR), Cadence Voltus for power and rail analysis, and Calibre for physical verification.

## Lectures

The first two lectures introduce the fundamentals of ASIC Physical Design.

### Lecture 01 — Introduction to Physical Design and Floorplanning

Topics covered:
- Introduction to ASIC Physical Design
- RTL-to-GDSII implementation flow
- Transition from logical synthesis to physical implementation
- Physical Design flow overview
- Floorplanning objectives and inputs/outputs
- I/O ring and chip-size estimation
- Core utilization and netlist unification
- Hard macro placement
- Placement regions, blockages, and halos
- Flat versus hierarchical design
- Power planning fundamentals
- IR drop and electromigration (EM)
- Power distribution networks and power-grid creation

### Lecture 02 — Placement

Topics covered:
- Introduction to placement
- Global and detailed placement
- Placement flow and objectives
- Random and analytical placement
- Simulated annealing
- Placement cost functions and calculations
- Recursive partitioning
- Placement legalization
- Timing-driven placement
- Congestion analysis and congestion maps
- Congestion-driven placement
- Placement strategies and optimization

Additional lecture materials will be added as they are covered.

## Labs

This section contains five practical exercises covering ASIC Physical Design implementation, required design files, Place and Route, power analysis, and physical verification.

### Lab 01 — ASIC Physical Design Implementation Flow
Introduction to the fundamental stages of Physical Design and the use of CAD tools, including floorplanning, power planning, placement, CTS, routing, STA, and physical verification.

### Lab 02 — Important Files Required for ASIC Design
Study of the essential files used throughout the ASIC implementation flow, including Verilog netlists, SDC, technology files, LEF, GDSII, SPEF, power-intent files, configuration files, and DRC/LVS reports.

### Lab 03 — Automated Place and Route (APR / PnR)
Practical introduction to the Place and Route flow, including design preparation, floorplanning, power planning, placement, CTS, routing, timing optimization, and physical verification.

### Lab 04 — Power and Rail Analysis
Introduction to Cadence Voltus power integrity analysis, including library characterization, static and dynamic power analysis, and early rail analysis.

### Lab 05 — Physical Verification: DRC, LVS, and ERC
Introduction to Calibre physical verification tools, layout inspection, Design Rule Check (DRC), Layout Versus Schematic (LVS), and Electrical Rule Check (ERC).

## Innovus Reference Material

The folder also includes the Cadence Innovus 18.1 Rapid Adoption Kit (RAK), covering:
- Innovus setup and GUI introduction
- Design import and database management
- Flat implementation flow
- Placement and pre-CTS optimization
- Early global routing and RC extraction
- Timing analysis and Clock Tree Synthesis
- Post-CTS optimization
- NanoRoute and post-route optimization
- Design verification and data export

## Notes

This folder contains handwritten lecture notes in PDF format and additional reference material related to ASIC Physical Design.

## Tools and Technologies

- Cadence Innovus
- Cadence Voltus
- Calibre
- ASIC Place and Route (PnR)
- Static Timing Analysis (STA)
- LEF, LIB, SDC, SPEF, and GDSII
- Physical Verification: DRC, LVS, and ERC

## Learning Outcomes

By completing these lectures and practical exercises, the aim is to:
- Understand the complete ASIC Physical Design flow.
- Identify the inputs required for physical implementation.
- Understand floorplanning and placement concepts.
- Become familiar with Cadence Innovus.
- Understand power distribution and rail analysis.
- Understand physical verification and manufacturing design rules.

---

**Note:** This repository will be updated as additional lectures, lab exercises, reports, and practical results are completed.
