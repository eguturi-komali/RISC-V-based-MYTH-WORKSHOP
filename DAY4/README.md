RV Day 4 – Basic RISC-V CPU

Overview
Day 4 centers on designing and simulating a foundational RISC-V processor pipeline using TL-Verilog in Makerchip. The module walks through program counter control, instruction memory interfacing, instruction decoding, and register file read operations.
The work is divided into three main parts, moving from core pipeline setup to instruction interpretation and register file integration.

Topics Covered

1. Introduction to Simple RISC-V Microarchitecture (RV-D4SK1)
- Setting up the |cpu pipeline structure in TL-Verilog.
- Implementing the Next PC logic using reset and increment-by-4 (@0 and @1).
- Connecting the top-level *reset signal to control the program counter.
- Visualizing the CPU pipeline stages in Makerchip.

2. Fetch and Decode (RV-D4SK2)
- Instantiating the instruction memory macro (m4+imem) and connecting read-enable and word-aligned address signals.
- Capturing the 32-bit instruction ($instr) from memory.
- Classifying instructions into RISC-V formats (I, R, S, B, J, U) using opcode bits $instr[6:2].
- Extracting sign-extended 32-bit immediates ($imm) and instruction fields ($rs1, $rs2, $rd, $funct3, $funct7, $opcode) with validity conditions.
- Decoding specific branch (BEQ, BNE, BLT, BGE, BLTU, BGEU) and arithmetic (ADDI, ADD) instructions.

3. RISC-V Control Logic (RV-D4SK3)
- Instantiating the 2-read, 1-write register file macro (m4+rf).
- Mapping decoded register indices ($rs1, $rs2) and valid signals to the register file read ports.
- Assigning $src1_value and $src2_value from the register file outputs for downstream ALU execution.
- Verifying signal behavior and register values across clock cycles in the Makerchip waveform viewer.

Key Learning Outcomes
By completing Day 4, I gained practical experience in:
- Building a multi-stage CPU pipeline in TL-Verilog.
- Designing Next PC and instruction fetch logic.
- Decoding RISC-V instruction formats, immediates, and fields.
- Handling conditional signal validity in hardware descriptions.
- Interfacing a register file with the decode stage.
- Debugging and verifying processor signals through simulation waveforms.

Hands-on Learning
All three sections and their corresponding Makerchip lab exercises were implemented and compiled.
Running the simulations and inspecting the waveforms confirmed proper PC incrementing, instruction decoding, and register file read behavior.
