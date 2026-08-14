# 4-Bit ALU using Verilog

A 4-Bit Arithmetic Logic Unit (ALU) is a digital circuit that performs arithmetic and logical operations on two 4-bit binary inputs.

## Features

- Two 4-bit inputs
- 3-bit operation selection input
- Supports arithmetic operations
- Supports logical operations
- Supports comparison operations
- Implemented using Verilog HDL
- Includes a testbench for verification

## Inputs and Outputs

### Inputs

- A — First 4-bit input
- B — Second 4-bit input
- sel — 3-bit operation selection input

### Output

- result — 4-bit operation result

## Working Principle

The ALU selects an operation based on the `sel` input.

| sel | Operation |
|-----|-----------|
| 000 | Addition |
| 001 | Subtraction |
| 010 | AND |
| 011 | OR |
| 100 | XOR |
| 101 | NOT A |
| 110 | A greater than B |
| 111 | A equal to B |

## Expected Output

For:

A = `0101` (5)

B = `0011` (3)

| Operation | Expected Result |
|-----------|-----------------|
| Addition | `1000` |
| Subtraction | `0010` |
| AND | `0001` |
| OR | `0111` |
| XOR | `0110` |
| NOT A | `1010` |
| A > B | `0001` |
| A = B | `0000` |

## Applications

- Microprocessors
- CPUs
- Digital signal processing
- Embedded systems
- Arithmetic and logic operations
- Computer systems

## Advantages

- Performs multiple operations in one circuit
- Compact and reusable design
- Easy to implement using Verilog HDL
- Useful for understanding processor arithmetic and logic operations

## Files

- alu_4bit.v — Verilog ALU design code
- alu_4bit_tb.v — Verilog testbench
- README.md — Project documentation
- circuit.png — ALU circuit diagram

## Future Scope

- Increase the ALU bit width
- Add multiplication and division
- Add shift and rotate operations
- Add status flags such as zero, carry, and overflow
- FPGA implementation

## Conclusion

The 4-Bit ALU project demonstrates the implementation of arithmetic, logical, and comparison operations using Verilog HDL. It provides a basic understanding of how an ALU performs multiple operations in digital computing systems.