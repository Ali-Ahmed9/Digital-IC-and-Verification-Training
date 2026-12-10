# Week 13 — ASIC Physical Design Lectures
======================================================

This folder contains lecture slides and learning materials covering the ASIC Physical Design flow, from floorplanning and placement to Clock Tree Synthesis (CTS), routing, timing signoff, and chip finishing.

======================================================

## Lecture 01 — Introduction to Physical Design and Floorplanning

### Topics Covered
- Introduction to ASIC Physical Design
- RTL-to-GDSII implementation flow
- Transition from logical synthesis to physical implementation
- Floorplanning inputs, outputs, and objectives
- I/O ring and chip-size estimation
- Utilization and netlist unification
- Hard macro placement
- Placement regions, blockages, and halos
- Hierarchical design and time budgeting
- Power planning and power distribution
- IR drop and electromigration (EM)
- Power-grid creation and early rail analysis

======================================================

## Lecture 02 — Placement

### Topics Covered
- Placement fundamentals and implementation flow
- Global and detailed placement
- Random placement and analytical placement
- Simulated annealing
- Placement cost functions
- Recursive partitioning
- Placement legalization
- Timing-driven placement
- Congestion analysis and congestion maps
- Congestion-driven placement
- Placement optimization in Innovus

======================================================

## Lecture 03 — Clock Tree Synthesis (CTS)

### Topics Covered
- Introduction to Clock Tree Synthesis
- Clock cycle time and pipelining
- Setup time, hold time, and flip-flop delay
- Clock skew and jitter
- Implications of clocking on timing, power, signal integrity, and area
- Clock distribution and clock routing challenges
- Clock synthesis approaches and clock tree structures
- H-tree clock distribution
- Clock grids and clock spines
- Active skew management and deskewing
- Clock concurrent optimization
- CTS sources, sinks, and skew groups
- Stop, ignore, and exclude pins
- Clock insertion delay and clock net routing
- Clock tree analysis and optimization
- Post-CTS interface timing
- Clock generation and local clock generation
- Clock Domain Crossing (CDC)
- Synchronizers and synchronization schemes

======================================================

## Lecture 04 — Routing

### Topics Covered
- Introduction to routing and routing challenges
- Routing flow and problem formulation
- Routing algorithms and grid assumptions
- Maze routing and maze routing expansion
- Routing blockages and multi-point nets
- Multi-layer routing and non-uniform grid costs
- Global routing and divide-and-conquer approaches
- Routing in practice
- Layer stacks
- Global route and congestion maps
- Detailed routing
- Timing-driven routing
- Signal Integrity (SI) and SI multi-aggressor timing analysis
- Signal integrity solutions
- Design for Manufacturing (DFM)
- Via optimization and wire spreading
- Routing in Innovus/Encounter

======================================================

## Lecture 05 — Timing Signoff and Chip Finishing

### Topics Covered

**Timing Signoff**
- Additional timing margins
- Signoff timing
- Best-case and worst-case timing (BC-WC)
- On-chip variation (OCV)
- Clock Reconvergence Pessimism Removal (CRPR)
- Advanced On-Chip Variation (AOCV)
- Parametric On-Chip Variation (POCV)
- Path-based and graph-based analysis

**Chip Finishing**
- RC extraction
- Aging considerations
- General signoff timing flow
- Chip finishing and signoff overview
- Filler cell insertion
- Metal density fill
- Antenna fixing

**Physical Verification and Reliability**
- IR Drop and Electromigration (EM) analysis
- Logic Equivalence Checking (LEC)
- Physical layout verification
- Resolution Enhancement Techniques (RET)

======================================================

## Learning Focus

These lectures cover the major stages of ASIC Physical Design, including floorplanning, placement, clock distribution, routing, timing optimization, signoff, and physical verification.

======================================================

### One of the Pdf of the Lecture:

[IC_Design_Lecture_Transistors_to_LEF.pdf](https://github.com/user-attachments/files/36179686/IC_Design_Lecture_Transistors_to_LEF.pdf)


======================================================
