# Floating_Point_Divider
We made a floating point divider based on minimum relative error distance approach.
remove all the paths from it Novel Low-Power Floating-Point Divider with Linear Approximation and Minimum Mean Relative Error

Course / Project: VLSI Design

Design Architecture: Low-Power Floating-Point Divider using Piecewise Linear Approximation, Truncated Mantissas, Exponent Normalization, and Optimized Coefficients

Tool Environment: Cadence Virtuoso and Spectre Simulation Environment

Reference: S. Swetha, T. Narasimha, V. Ramkumar, and S. E. Ahmed, "Novel Low-Power Floating-Point Divider with Linear Approximation and Minimum Mean Relative Error," IEEE Transactions, 2026.

Introduction and Project Objectives
High-performance arithmetic units in deep neural networks and digital signal processing require power-efficient division hardware. Conventional division schemes involve expensive iterative subtraction or SRT division algorithms, which consume substantial silicon area and dynamic power. The proposed architecture replaces complex iterative division with an optimized piecewise linear approximation based on linear coefficient equations for N equals 4 and N equals 8 configurations. Project objectives include designing and implementing the architecture in Cadence Virtuoso across both configurations, constructing hierarchical sub-circuits for mantissa calculation, normalization, exponents, and complete cores, configuring transient pulse stimuli from 1 ns to 64 ns, and evaluating relative and absolute errors across 74 total test cases.

Cadence Virtuoso Library and Schematic Paths
All hierarchical design paths, schematic views, layout views, and testbenches designed in Cadence Virtuoso are organized cleanly as follows:

Root Library Path:
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT

Top-Level FPDME Systems:
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/FPDME (Top-level N=4 floating-point divider schematic)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/FPDMEInt_TB_diya (Top-level N=4 floating-point divider testbench)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/FPDME_N8 (Top-level N=8 floating-point divider schematic)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/FPDME_TB_diya_N8 (Top-level N=8 floating-point divider testbench)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/FPDME_TB_diya_N8_cust (Top-level N=8 floating-point divider testbench for customized testcases)

N equals 4 Sub-Circuit Block Paths (32 Test Cases across 4 Sub-Circuits):
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT//MantissaCal (Mantissa calculation block for N=4)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/MantissaCal_TB_diya (Mantissa calculation testbench block for N=4)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Mantissa_Norm (Mantissa normalization block for N=4)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Mantissa_Norm_TB_diya (Mantissa normalization testbench testbench block for N=4)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Exponent (Exponent block for N=4)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/FPDME_TB_diya (Exponent testbench block for N=4)

N equals 8 Sub-Circuit Block Paths (32 Test Cases across 4 Sub-Circuits):
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/MantissaCal_N8 (Mantissa calculation block for N=8)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Mantissa_Cal_TB_diya (Mantissa calculation testbench block for N=8)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Mantissa_Norm_N8 (Mantissa normalization block for N=8)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Mantissa_Norm_TB_diyaN8 (Mantissa normalization testbench block for N=8)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Exponent_N8 (Exponent block for N=8)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Exponent_TB_diya_N8 (Exponent testbench block for N=8)

Cint, Bint blocks
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Cint_Block (Cint block)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Cint_Block_TB (Cint block testbench)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Bint_Block (Bint block)
/home/ramsoni/Work/UMC28_test/cds/FPDME_PROJECT/Bint_Block_TB (Bint block testbench)

Transient Pulse Stimuli Configuration
Transient analysis in Cadence Virtuoso was configured with specific pulse generator settings to evaluate dynamic behavior. Mantissa input bits use designated periods such as 2 ns and 4 ns, while remaining bits are set to 0. Control and coefficient bits use periods of 32 ns and 64 ns. Operand and exponent bits use periods ranging from 2 ns to 32 ns alongside fixed high or low values to thoroughly test the system across the 1 ns to 64 ns pulse window.

Verification and Truth Table Matrix (74 Total Cases)
The verification suite comprises 74 total test cases divided across N equals 4 sub-circuits, N equals 8 sub-circuits, and 10 core verification cases. Below are the details for the test suites:

Test Suite: N equals 4 Sub-Circuits - Mantissa Calculation Block
Stimuli: Mx[0]=2ns, Mx[1]=4ns, My[6]=32ns
Computed Z: 1.453125, Actual Z: 1.437500, Mean Relative Error: 1.09%

Test Suite: N equals 4 Sub-Circuits - Mantissa Normalization Block
Stimuli: A[3]=0 (32ns), A[1]=1, A[7:4]=1000
Computed Z: 1.875000, Actual Z: 1.866667, Mean Relative Error: 0.45%

Test Suite: N equals 4 Sub-Circuits - Exponent Block
Stimuli: Ex[1]=32ns, Ey[0]=16ns, Ey[7]=1
Computed Ez: 129, Actual Ez: 129, Mean Relative Error: 0.00%

Test Suite: N equals 4 Sub-Circuits - Complete FPDME
Stimuli: X[21:0] pulse, X=10, C[2:0]=111
Computed Z: 3.015625, Actual Z: 3.000000, Mean Relative Error: 0.52%

Test Suite: N equals 8 Sub-Circuits - Mantissa Calculation Block
Stimuli: Mx[0]=2ns, Mx[1]=4ns, My[7]=64ns
Computed Z: 1.343750, Actual Z: 1.285714, Mean Relative Error: 4.51%

Test Suite: N equals 8 Sub-Circuits - Mantissa Normalization Block
Stimuli: A[2,0]=0,1 (64ns), B[1:0]=10
Computed Z: 3.343750, Actual Z: 3.333333, Mean Relative Error: 0.31%

Test Suite: N equals 8 Sub-Circuits - Exponent Block
Stimuli: Ex[1]=32ns, Ey[0]=16ns, Ey[7]=1
Computed Ez: 128, Actual Ez: 128, Mean Relative Error: 0.00%

Test Suite: N equals 8 Sub-Circuits - Complete FPDME
Stimuli: X[21:0] pulse, X=10, C[2:0]=111
Computed Z: -1.984375, Actual Z: -2.000000, Mean Relative Error: 0.78%

Core Test Case 1: FPDME Core (6.0 / 2.0)
Stimuli: Mx=1000000, My=0000000, a=128
Computed Z: 3.015625, Actual Z: 3.000000, Mean Relative Error: 0.52%

Core Test Case 2: FPDME Core (-9.0 / 1.5)
Stimuli: Mx=0010000, My=1000000, a=119
Computed Z: -6.062500, Actual Z: -6.000000, Mean Relative Error: 1.04%

Core Test Case 3: FPDME Core (1.25 / 1.4375)
Stimuli: Mx=0100000, My=0111000, a=117
Computed Z: 0.867188, Actual Z: 0.869565, Mean Relative Error: 0.27%

Core Test Case 4: FPDME Core (3.5 / 1.875)
Stimuli: Mx=1100000, My=1110000, a=128
Computed Z: 1.875000, Actual Z: 1.866667, Mean Relative Error: 0.45%

Core Test Case 5: FPDME Core (5.0 / 2.5)
Stimuli: Mx=0100000, My=0100000, a=124
Computed Z: 2.000000, Actual Z: 2.000000, Mean Relative Error: 0.00%

Core Test Case 6: FPDME Core (-7.5 / -1.25)
Stimuli: Mx=0110000, My=0100000, a=129
Computed Z: 5.937500, Actual Z: 6.000000, Mean Relative Error: 1.04%

Core Test Case 7: FPDME Core (10.0 / 3.0)
Stimuli: Mx=0010000, My=1000000, a=121
Computed Z: 3.343750, Actual Z: 3.333333, Mean Relative Error: 0.31%

Core Test Case 8: FPDME Core (2.25 / 1.75)
Stimuli: Mx=0001000, My=1100000, a=122
Computed Z: 1.281250, Actual Z: 1.285714, Mean Relative Error: 0.35%

Core Test Case 9: FPDME Core (-4.5 / 2.25)
Stimuli: Mx=0001000, My=0001000, a=124
Computed Z: -1.984375, Actual Z: -2.000000, Mean Relative Error: 0.78%

Core Test Case 10: FPDME Core (1.125 / 1.625)
Stimuli: Mx=0001000, My=1010000, a=121
Computed Z: 0.695312, Actual Z: 0.692308, Mean Relative Error: 0.43%.
