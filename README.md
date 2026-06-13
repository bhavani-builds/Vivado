# Logic Gates in Verilog (Vivado)

A Verilog HDL implementation of basic logic gates — **NOT**, **NAND**, and **NOR** — simulated using Xilinx Vivado's XSim behavioral simulator.

---

## Project Structure

```
project/
│
├── logic_gates.v     # Main design module
├── stimulink.v       # Testbench
└── README.md
```

---

## Design Module

### Module: `logic_gates`

| Port | Direction | Description        |
|------|-----------|--------------------|
| `a`  | Input     | Input A            |
| `b`  | Input     | Input B            |
| `y0` | Output    | NOT A              |
| `y1` | Output    | NAND(A, B)         |
| `y2` | Output    | NOR(A, B)          |

### Verilog Code

```verilog
module logic_gates(
    input  a,
    input  b,
    output y0,
    output y1,
    output y2
);

    assign y0 = ~a;
    assign y1 = ~(a & b);
    assign y2 = ~(a | b);

endmodule
```

---

## Testbench

The testbench (`stimulink.v`) applies all four possible input combinations with 10ns delays between each:

```verilog
initial begin
    a = 0; b = 0;
    #10 a = 0; b = 1;
    #10 a = 1; b = 0;
    #10 a = 1; b = 1;
    #10 $finish;
end
```

---

## Truth Table

| A | B | Y0 = ~A | Y1 = NAND(A,B) | Y2 = NOR(A,B) |
|---|---|---------|----------------|----------------|
| 0 | 0 |    1    |       1        |       1        |
| 0 | 1 |    1    |       1        |       0        |
| 1 | 0 |    0    |       1        |       0        |
| 1 | 1 |    0    |       0        |       0        |

---

## Simulation

### Tool

- **Xilinx Vivado 2025.2** — Simulator: **XSim**

### Steps

1. Create a new Vivado project.
2. Add `logic_gates.v` as a **Design Source**.
3. Add `stimulink.v` as a **Simulation Source**.
4. Set `stimulink` as the **simulation top module**.
5. Run **Behavioral Simulation**.
6. Observe the waveform outputs in the XSim waveform viewer.

---

## Results

Simulation confirmed correct behavior for all gates:

- ✅ `y0` — NOT gate
- ✅ `y1` — NAND gate
- ✅ `y2` — NOR gate

All outputs matched the expected truth table across all input combinations.
