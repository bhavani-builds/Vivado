Logic Gates in Verilog (Vivado)
Overview

This project implements basic logic gates using Verilog HDL and simulates them using Xilinx Vivado.

The design includes:

NOT Gate
NAND Gate
NOR Gate

A testbench is provided to verify the functionality through simulation.

Project Structure
project/
│
├── logic_gates.v      # Main design module
├── stimulink.v        # Testbench
└── README.md
Design Module
Inputs
Signal	Description
a	Input A
b	Input B
Outputs
Signal	Function
y0	NOT A
y1	NAND(A,B)
y2	NOR(A,B)
Verilog Code
module logic_gates(
    input a,
    input b,
    output y0,
    output y1,
    output y2
);

assign y0 = ~a;
assign y1 = ~(a & b);
assign y2 = ~(a | b);

endmodule
Testbench

The testbench applies all possible combinations of inputs A and B.

initial begin
    a = 0; b = 0;
    #10 a = 0; b = 1;
    #10 a = 1; b = 0;
    #10 a = 1; b = 1;
    #10 $finish;
end
Truth Table
A	B	Y0 = ~A	Y1 = NAND	Y2 = NOR
0	0	1	1	1
0	1	1	1	0
1	0	0	1	0
1	1	0	0	0
Simulation
Tool Used
Xilinx Vivado 2025.2
Simulator: XSim
Steps
Create a new Vivado project.
Add logic_gates.v to Design Sources.
Add stimulink.v to Simulation Sources.
Set stimulink as the simulation top module.
Run Behavioral Simulation.
Observe the waveform outputs.
Results

The simulation verified that:

y0 behaves as a NOT gate.
y1 behaves as a NAND gate.
y2 behaves as a NOR gate.

All outputs matched the expected truth table.
