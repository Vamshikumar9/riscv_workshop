### ASSGINMENT_1  
    ### DATE:05/12/2026

### Cross-Compilation and Spike Simulation of a C Program (three_digit_by_two.c) on RISC-V

<img width="1912" height="1032" alt="3by2" src="https://github.com/user-attachments/assets/e59ae541-7e4a-4166-98e7-a2807dd8613f" />

Information / Overview:
  1.Objective: To write, compile, and verify a C program (three_digit_by_two.c) performing division of a three-digit integer (224) by 2.0, comparing native execution against       RISC-V cross-compilation and simulation.
  2.Environment: GitHub Codespaces (vsd-riscv2 workspace, /workspaces/vsd-riscv2/samples directory).
  3.Source Code (three_digit_by_two.c):Declares an integer variable num = 224 and a floating-point variable result.Computes result = num / 2.0; and outputs the result              formatted to two decimal places (Result = 112.00).
Execution Workflow:
    1.Native Compilation & Execution: Compiled with gcc three_digit_by_two.c -o three_gcc and executed        via ./three_gcc, producing Result = 112.00.
    2.RISC-V Cross-Compilation: Compiled for the RISC-V target architecture using riscv64-unknown-elf-        gcc -o three_risc three_digit_by_two.c.
    3.RISC-V ISA Simulation: Executed on the Spike RISC-V ISA simulator via the Proxy Kernel (spike pk        three_risc), yielding the matching output Result = 112.00.   
