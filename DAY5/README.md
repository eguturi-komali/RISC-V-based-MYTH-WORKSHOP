Day 5: Complete Pipelined RISC-V CPU Microarchitecture
VSD RTL Design & RISC-V MYTH Workshop

Summary
Day 5 wraps up the RISC-V MYTH Workshop by taking a single-cycle processor design and transforming it into a fully pipelined RISC-V CPU using TL-Verilog on the Makerchip platform. The session focuses on breaking the datapath into pipeline stages, resolving data and control hazards, and adding data memory support through load and store instructions.

Module Breakdown

RV-D5SK1: Pipelining the CPU

Introduced core CPU pipelining concepts and throughput benefits.

Organized the processor datapath into distinct pipeline stages.

Built and simulated the initial pipelined CPU structure in TL-Verilog.

RV-D5SK2: Solutions to Pipeline Challenges

Implemented register file read/write operations across pipeline stages.

Handled data hazards using register file bypassing (forwarding).

Resolved control hazards for branch instructions by squashing invalid shadow instructions.

RV-D5SK3: Load/Store Instructions and Final Integration

Added data memory access for load and store operations.

Implemented load data formatting and store write-enable logic.

Instantiated and connected all remaining processor components to complete the RISC-V microarchitecture.

Key Concepts & Skills

RISC-V Instruction Set Architecture (ISA)

Pipelined CPU Microarchitecture

Hazard Detection, Bypassing, and Branch Squashing

Load/Store Data Memory Integration

Digital Logic Design with TL-Verilog

Simulation & Waveform Debugging in Makerchip

Tech Stack

TL-Verilog: Hardware description and pipelined RTL design

Makerchip: Online compilation, simulation, and waveform visualization

RISC-V ISA: Target processor architecture

Learning Outcomes

Understand how instruction execution is split across pipeline stages.

Identify and solve pipeline hazards in hardware.

Implement full load/store memory operations alongside ALU and branch logic.

Integrate and verify a complete pipelined RISC-V processor in simulation.

Milestone Checklist
[x] RV-D5SK1 – Pipelining the CPU
[x] RV-D5SK2 – Solutions to Pipeline Challenges
[x] RV-D5SK3 – Load/Store Instructions and Completing the RISC-V CPU

Part of my ongoing RISC-V learning journey with the VSD RTL Design and RISC-V MYTH Workshop.
