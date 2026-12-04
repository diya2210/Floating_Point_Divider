# Floating_Point_Divider

We made a floating point divider based on minimum relative error distance approach.

## Novel Low-Power Floating-Point Divider with Linear Approximation and Minimum Mean Relative Error

- **Authors:** Diya Tahliyani, Ram Soni
- **Institution:** Indian Institute of Technology Gandhinagar (IITGN)
- **Course / Project:** VLSI Design
- **Design Architecture:** Low-Power Floating-Point Divider using Piecewise Linear Approximation, Truncated Mantissas, Exponent Normalization, and Optimized Coefficients
- **Tool Environment:** Cadence Virtuoso and Spectre Simulation Environment
- **Reference:** S. Swetha, T. Narasimha, V. Ramkumar, and S. E. Ahmed, "Novel Low-Power Floating-Point Divider with Linear Approximation and Minimum Mean Relative Error," IEEE Transactions, 2026.

---

## Introduction and Project Objectives

High-performance arithmetic units in deep neural networks and digital signal processing require power-efficient division hardware. Conventional division schemes involve expensive iterative subtraction or SRT division algorithms, which consume substantial silicon area and dynamic power. The proposed architecture replaces complex iterative division with an optimized piecewise linear approximation based on linear coefficient equations for $N = 4$ and $N = 8$ configurations.

Project objectives include:

- Designing and implementing the architecture in Cadence Virtuoso across both configurations.
- Constructing hierarchical sub-circuits for mantissa calculation, normalization, exponents, and complete cores.
- Configuring transient pulse stimuli from 1 ns to 64 ns.
- Evaluating relative and absolute errors across 74 total test cases.

---

## Cadence Virtuoso Hierarchy and Blocks

All hierarchical schematics, layout views, and testbenches were designed in Cadence Virtuoso and organized across the following functional blocks:

### Top-Level FPDME Systems

- **FPDME:** Top-level $N=4$ floating-point divider schematic
- **FPDMEInt_TB_diya:** Top-level $N=4$ floating-point divider testbench
- **FPDME_N8:** Top-level $N=8$ floating-point divider schematic
- **FPDME_TB_diya_N8:** Top-level $N=8$ floating-point divider testbench
- **FPDME_TB_diya_N8_cust:** Top-level $N=8$ floating-point divider testbench for customized test cases

### $N = 4$ Sub-Circuit Blocks (32 Test Cases across 4 Sub-Circuits)

- **MantissaCal:** Mantissa calculation block for $N=4$
- **MantissaCal_TB_diya:** Mantissa calculation testbench block for $N=4$
- **Mantissa_Norm:** Mantissa normalization block for $N=4$
- **Mantissa_Norm_TB_diya:** Mantissa normalization testbench block for $N=4$
- **Exponent:** Exponent block for $N=4$
- **FPDME_TB_diya:** Exponent testbench block for $N=4$

### $N = 8$ Sub-Circuit Blocks (32 Test Cases across 4 Sub-Circuits)

- **MantissaCal_N8:** Mantissa calculation block for $N=8$
- **Mantissa_Cal_TB_diya:** Mantissa calculation testbench block for $N=8$
- **Mantissa_Norm_N8:** Mantissa normalization block for $N=8$
- **Mantissa_Norm_TB_diyaN8:** Mantissa normalization testbench block for $N=8$
- **Exponent_N8:** Exponent block for $N=8$
- **Exponent_TB_diya_N8:** Exponent testbench block for $N=8$

### Cint and Bint Blocks

- **Cint_Block:** `Cint` block
- **Cint_Block_TB:** `Cint` block testbench
- **Bint_Block:** `Bint` block
- **Bint_Block_TB:** `Bint` block testbench

---

## Transient Pulse Stimuli Configuration

Transient analysis in Cadence Virtuoso was configured with specific pulse generator settings to evaluate dynamic behavior. Mantissa input bits use designated periods such as 2 ns and 4 ns, while remaining bits are set to 0. Control and coefficient bits use periods of 32 ns and 64 ns. Operand and exponent bits use periods ranging from 2 ns to 32 ns alongside fixed high or low values to thoroughly test the system across the 1 ns to 64 ns pulse window.

---

## Verification and Truth Table Matrix (74 Total Cases)

The verification suite comprises 74 total test cases divided across $N=4$ sub-circuits, $N=8$ sub-circuits, and 10 core verification cases.

### Sub-Circuit & System Verification Suites

| Test Suite | Stimuli | Computed Output | Actual Output | Mean Relative Error |
| --- | --- | --- | --- | --- |
| $N=4$ — Mantissa Calculation Block | `Mx[0]=2ns`, `Mx[1]=4ns`, `My[6]=32ns` | `1.453125` (Z) | `1.437500` (Z) | `1.09%` |
| $N=4$ — Mantissa Normalization Block | `A[3]=0 (32ns)`, `A[1]=1`, `A[7:4]=1000` | `1.875000` (Z) | `1.866667` (Z) | `0.45%` |
| $N=4$ — Exponent Block | `Ex[1]=32ns`, `Ey[0]=16ns`, `Ey[7]=1` | `129` (Ez) | `129` (Ez) | `0.00%` |
| $N=4$ — Complete FPDME | `X[21:0]` pulse, `X=10`, `C[2:0]=111` | `3.015625` (Z) | `3.000000` (Z) | `0.52%` |
| $N=8$ — Mantissa Calculation Block | `Mx[0]=2ns`, `Mx[1]=4ns`, `My[7]=64ns` | `1.343750` (Z) | `1.285714` (Z) | `4.51%` |
| $N=8$ — Mantissa Normalization Block | `A[2,0]=0,1 (64ns)`, `B[1:0]=10` | `3.343750` (Z) | `3.333333` (Z) | `0.31%` |
| $N=8$ — Exponent Block | `Ex[1]=32ns`, `Ey[0]=16ns`, `Ey[7]=1` | `128` (Ez) | `128` (Ez) | `0.00%` |
| $N=8$ — Complete FPDME | `X[21:0]` pulse, `X=10`, `C[2:0]=111` | `-1.984375` (Z) | `-2.000000` (Z) | `0.78%` |

### Core FPDME Verification Cases

| Case | Operation | Stimuli | Computed Z | Actual Z | Mean Relative Error |
| --- | --- | --- | --- | --- | --- |
| **Core Test Case 1** | `6.0 / 2.0` | `Mx=1000000`, `My=0000000`, `a=128` | `3.015625` | `3.000000` | `0.52%` |
| **Core Test Case 2** | `-9.0 / 1.5` | `Mx=0010000`, `My=1000000`, `a=119` | `-6.062500` | `-6.000000` | `1.04%` |
| **Core Test Case 3** | `1.25 / 1.4375` | `Mx=0100000`, `My=0111000`, `a=117` | `0.867188` | `0.869565` | `0.27%` |
| **Core Test Case 4** | `3.5 / 1.875` | `Mx=1100000`, `My=1110000`, `a=128` | `1.875000` | `1.866667` | `0.45%` |
| **Core Test Case 5** | `5.0 / 2.5` | `Mx=0100000`, `My=0100000`, `a=124` | `2.000000` | `2.000000` | `0.00%` |
| **Core Test Case 6** | `-7.5 / -1.25` | `Mx=0110000`, `My=0100000`, `a=129` | `5.937500` | `6.000000` | `1.04%` |
| **Core Test Case 7** | `10.0 / 3.0` | `Mx=0010000`, `My=1000000`, `a=121` | `3.343750` | `3.333333` | `0.31%` |
| **Core Test Case 8** | `2.25 / 1.75` | `Mx=0001000`, `My=1100000`, `a=122` | `1.281250` | `1.285714` | `0.35%` |
| **Core Test Case 9** | `-4.5 / 2.25` | `Mx=0001000`, `My=0001000`, `a=124` | `-1.984375` | `-2.000000` | `0.78%` |
| **Core Test Case 10** | `1.125 / 1.625` | `Mx=0001000`, `My=1010000`, `a=121` | `0.695312` | `0.692308` | `0.43%` |
