RISC-V MYTH Workshop: Makerchip & TL-Verilog Labs

This repository documents my progress through the RISC-V MYTH Workshop labs using the Makerchip platform and TL-Verilog.

Workshop Reference Repository: stevehoover/RISC-V_MYTH_Workshop

Topics & Labs Covered

1. Makerchip Platform Setup

Explored the Makerchip IDE (makerchip.com) and configured the 4-pane workspace:

Editor / Nav-TLV (top-left)

Log (bottom-left)

Diagram (top-right)

Waveform (bottom-right)

Loaded and inspected the Validity Tutorial Pythagorean example.

2. Combinational Logic

Inverter & 2-Input Gates: Implemented basic Boolean logic (!, &&, ||, ^) and resolved UNASSIGNED-SIG errors by driving inputs with *cyc_cnt.

Vector Arithmetic: Built a 4-bit binary adder outputting to a 5-bit vector ($out[4:0] = $in1[3:0] + $in2[3:0];).

Vector Multiplexer: Implemented an 8-bit 2:1 multiplexer using the ternary operator ($sel ? $in1[7:0] : $in2[7:0]).

Combinational Calculator: Built a 32-bit calculator supporting +, -, *, and / selected by $op[1:0].

3. Sequential Logic

Fibonacci Series: Implemented a Fibonacci sequence generator (1, 1, 2, 3, 5, 8, 13, ...) using $reset and TL-Verilog delay operators (>>1$num + >>2$num).

4. Pipelined Logic (|calc)

TL-Verilog vs. SystemVerilog: Compared how TL-Verilog's @1, @2, @3 stage markers automatically generate pipeline flip-flops, reducing code size by ~3.5x compared to manual always_ff blocks in SystemVerilog.

Counter and Calculator in Pipeline: Moved the combinational calculator and a 32-bit cycle counter into stage @1 of the |calc pipeline.

2-Cycle Calculator: Replaced the counter with a 1-bit $valid toggle and retimed the output multiplexer to stage @2.

5. Validity & Memory

Validity (?$valid): Used ?$valid_or_reset to cleanly gate pipeline stages, improving debug visibility in waveforms and enabling automated clock gating.

Calculator with Single-Value Memory: Extended $op to 3 bits ([2:0]) to add recall (op == 4) and mem (op == 5) operations in @2.

6. Total Distance & Behavioral Hierarchy

Total Distance Accumulator: Built a 5-stage pipelined Pythagorean theorem calculator ($cc = sqrt($aa^2 + $bb^2)) that accumulates hop distances into $tot_dist.

Hierarchy: Used TL-Verilog behavioral hierarchy (/coord[1:0]) to eliminate duplicate squaring logic in the Pythagorean theorem circuit.
