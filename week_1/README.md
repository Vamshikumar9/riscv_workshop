## WEEK_1_LAB_PRACTICAL

## Sum of Numbers from 1 to N (`sum1ton.c`)

<img width="1077" height="392" alt="sum1ton" src="https://github.com/user-attachments/assets/068c91a3-65cb-4d28-8568-c4be48407184" />


**Objective:**  
Write a simple C program to compute the sum of integers from `1` to `n` (`n = 10`) as an introductory exercise to compiling, disassembling, and simulating C programs using the RISC-V GNU Toolchain and Spike ISA simulator.

**Program Overview:**
- Initializes `sum = 0` and `n = 10`.
- Uses a `for` loop (`i = 1` to `n`) to accumulate the sum (`sum = sum + i`).
- Prints the result (`Sum from 1 to 10 is 55`) to standard output.


## Run Your First Program (`samples/sum1ton.c` → `lab_1`)

<img width="1917" height="1022" alt="c_sum1toT" src="https://github.com/user-attachments/assets/b17d818a-b15c-485d-8f02-e6bd0e41e624" />

**Objective:**  
Create, compile, and execute a C program in GitHub Codespaces (`vsd-riscv2/samples`) to calculate the sum of integers from `1` to `10` and verify the output (`55`).

**What Was Done:**
- Created `sum1ton.c` inside `samples/` using `vi`.
- Compiled the C source into an executable named `lab_1` using `gcc`.
- Executed `./lab_1` in the terminal, printing `Sum from 1 to 10 is 55` (matching `45 + 10 = 55`).
  ** Plaintext
     Sum from 1 to 10 is 55


## Sum from 1 to 100 (`samples/sum1ton.c` → `lab_1`, `n = 100`)

<img width="862" height="510" alt="c_sum1toH" src="https://github.com/user-attachments/assets/2de56aae-5cd2-4979-8c66-a6e8ec43621e" />

**Objective:**  
Update `sum1ton.c` to compute the sum of integers from `1` to `100` (`n = 100`), recompile into `lab_1`, and verify the output (`5050`).

**What Was Done:**
- Updated `n` from `10` to `100` in `samples/sum1ton.c` using `vi`.
- Recompiled the updated source into `lab_1` using `gcc`.
- Executed `./lab_1` in the terminal and verified the result `5050`.

## Cross-Compiling & Simulating on Spike (`samples/sum1ton.c` → `lab1_risc.o`)

<img width="1405" height="625" alt="risc_sum1ton" src="https://github.com/user-attachments/assets/b7e7fe24-d59d-4138-8528-2a82784a8996" />

**Objective:**  
Cross-compile `sum1ton.c` (`n = 10`) for the RISC-V architecture using `riscv64-unknown-elf-gcc` and run the resulting binary on the **Spike** RISC-V ISA simulator via the Proxy Kernel (`pk`).

**What Was Done:**
- Verified `sum1ton.c` (`n = 10`) inside `/workspaces/vsd-riscv2/samples`.
- Cross-compiled `sum1ton.c` into `lab1_risc.o` using `riscv64-unknown-elf-gcc`.
- Checked the generated file with `ls -ltr lab1_risc.o`.
- Ran `spike pk lab1_risc.o` (`bbl loader`) and confirmed the output `Sum from 1 to 10 is 55`.

## Disassembling the RISC-V Binary (`lab1_risc.o` with `objdump`)

<img width="937" height="42" alt="dumpobj" src="https://github.com/user-attachments/assets/5aab947b-ed22-40c2-986e-e65518a74ef4" />

**Objective:**  
Inspect the disassembled RISC-V instructions of the compiled binary `lab1_risc.o` using `riscv64-unknown-elf-objdump -d` in `/workspaces/vsd-riscv2/samples`.

**What Was Done:**
- Ran `riscv64-unknown-elf-objdump -d lab1_risc.o` in the Codespaces terminal to disassemble machine code into human-readable RISC-V instructions (such as `ret` / compressed `8082`).



## Inspecting `<main>` Disassembly in `lab1_risc.o`

<img width="1917" height="1021" alt="main_exe" src="https://github.com/user-attachments/assets/d97a82de-878c-4a4d-bd6b-23169943df76" />

**Objective:**  
Examine the RISC-V assembly instructions inside `<main>` (starting at address `0x10158`) from `lab1_risc.o` to see how variable initialization, the loop condition, arithmetic, and `printf` are translated into RISC-V instructions.

**What Was Done:**
- Inspected the `<main>` disassembly output from `riscv64-unknown-elf-objdump -d lab1_risc.o` in GitHub Codespaces.
- Observed stack frame setup (`addi sp,sp,-32`, saving `ra` and `s0`, setting frame pointer `s0`), initialization (`li a5,10`, `li a5,1`), loop body (`addw`, `addiw`, `sext.w`, `bge`), argument setup into `a1`/`a2` and format string pointer into `a0`, and calling `<printf>` via `jal ra,10358`.

**Disassembly Snippet (`<main>`):**
0000000000010158 <main>:
   10158:	1101                	addi	sp,sp,-32
   1015a:	ec06                	sd	ra,24(sp)
   1015c:	e822                	sd	s0,16(sp)
   1015e:	1000                	addi	s0,sp,32
   10160:	fe042423          	sw	zero,-24(s0)
   10164:	47a9                	li	a5,10
   10166:	fef42223          	sw	a5,-28(s0)
   1016a:	4785                	li	a5,1
   1016c:	fef42623          	sw	a5,-20(s0)
   10170:	a829                	j	1018a <main+0x32>
   10172:	fe842703          	lw	a4,-24(s0)
   10176:	fec42783          	lw	a5,-20(s0)
   1017a:	9fb9                	addw	a5,a5,a4
   1017c:	fef42423          	sw	a5,-24(s0)
   10180:	fec42783          	lw	a5,-20(s0)
   10184:	2785                	addiw	a5,a5,1
   10186:	fef42623          	sw	a5,-20(s0)
   1018a:	fec42703          	lw	a4,-20(s0)
   1018e:	fe442783          	lw	a5,-28(s0)
   10192:	2701                	sext.w	a4,a4
   10194:	2781                	sext.w	a5,a5
   10196:	fce7dee3          	bge	a5,a4,10172 <main+0x1a>
   1019a:	fe842703          	lw	a4,-24(s0)
   1019e:	fe442783          	lw	a5,-28(s0)
   101a2:	863a                	mv	a2,a4
   101a4:	85be                	mv	a1,a5
   101a6:	67f1                	lui	a5,0x1c
   101a8:	0e078513          	addi	a0,a5,224 # 1c0e0 <__clzdi2+0x3e>
   101ac:	1ac000ef          	jal	ra,10358 <printf>
   101b0:	4781                	li	a5,0
   101b2:	853e                	mv	a0,a5



### Paginating Disassembly Output with `less` (`lab1_risc.o`)

<img width="1022" height="50" alt="dumpobj_less" src="https://github.com/user-attachments/assets/264b0a60-0b55-40da-af25-25555a6af77d" />

**Objective:**  
Pipe the disassembled output of `lab1_risc.o` into `less` inside `/workspaces/vsd-riscv2/samples` to navigate through functions and instructions interactively.

**What Was Done:**
- Ran `riscv64-unknown-elf-objdump -d lab1_risc.o | less` in the Codespaces terminal to view the full disassembly page by page instead of scrolling past it.

## Interactive Debugging in Spike (`spike -d pk lab1_risc.o`)

<img width="1907" height="915" alt="debug_file" src="https://github.com/user-attachments/assets/c607c56e-775c-40b0-8bee-e7196e5eb056" />

**Objective:**  
Step through `lab1_risc.o` in Spike's interactive debugger (`spike -d`), reach `<main>` (`0x10158`), and inspect register values during instruction execution[cite: 8].

**What Was Done:**
- Started Spike in debug mode using `spike -d pk lab1_risc.o` inside `/workspaces/vsd-riscv2/samples`.
- Used `until pc 0 10158` to advance execution to the start of `<main>` (`0x10158`).
- Stepped through prologue and initialization instructions (`c.addi sp, -32`, `c.sdsp ra, 24(sp)`, `c.sdsp s0, 16(sp)`, `c.addi4spn s0, sp, 32`, `sw zero, -24(s0)`, `c.li a5, 10`, `sw a5, -28(s0)`, `c.li a5, 1`) and inspected registers with `reg 0 a2` and `reg 0 a5` (`0xa` and `0x1`).

## C Integer Data Types, Memory Sizes & Format Specifiers

<img width="977" height="305" alt="data_type" src="https://github.com/user-attachments/assets/bb41a81f-dead-42f6-a693-50c14fec9954" />

**Objective:**  
Reference common C integer data types, their memory sizes in bytes, and corresponding `printf` format specifiers when writing and debugging C programs for RISC-V.

**Data Type Reference:**

| Data Type | Memory (bytes) | Format Specifier |
| `unsigned int` | 4 | `%u` |
| `int` | 4 | `%d` |
| `unsigned long long int` | 8 | `%llu` |
| `long long int` | 8 | `%lld` |


## Maximum Value of `unsigned long long int` on RISC-V (`samples/unsignedhighest.c` → `unsignedhighest.o`)

<img width="1917" height="1015" alt="highest_risc" src="https://github.com/user-attachments/assets/c5353d21-2bda-4f0c-9459-58ebb2da481b" />

**Objective:**  
Write and cross-compile a C program (`unsignedhighest.c`) to find and print the maximum value representable by an 8-byte `unsigned long long int` (`18446744073709551615`, i.e., $2^{64} - 1$) on RISC-V and run it on **Spike** via `pk`.

**What Was Done:**
- Created `unsignedhighest.c` inside `/workspaces/vsd-riscv2/samples` using `vim`.
- Cross-compiled `unsignedhighest.c` into `unsignedhighest.o` using `riscv64-unknown-elf-gcc`.
- Executed `spike pk unsignedhighest.o` and verified the maximum `unsigned long long int` output (`18446744073709551615`).

## Source Code for `unsigned long long int` Maximum (`samples/unsignedhighest.c`)

<img width="1915" height="1017" alt="long int" src="https://github.com/user-attachments/assets/8adec5f2-c489-4baf-b750-a9b53103ada0" />

**Objective:**  
Implement `unsignedhighest.c` using `pow(2, 64) - 1` cast to `unsigned long long int` and print the result with the `%llu` format specifier[cite: 11].

**What Was Done:**
- Opened and edited `unsignedhighest.c` (`8L, 215B`) in `vim` inside `/workspaces/vsd-riscv2/samples.
- Included `<stdio.h>` and `<math.h>` to compute `(unsigned long long int)(pow(2, 64) - 1).
- Formatted and printed the value with `printf("highest number represented by unsigned long long int is %llu\n", max).

## Testing Negative Value Cast to `unsigned long long int` (`samples/unsignedhighest.c`)

<img width="1200" height="352" alt="highest_risc_-1" src="https://github.com/user-attachments/assets/f684cc6b-7a91-424d-9a61-1adc7182344f" />

**Objective:**  
Test how a negative result (`pow(2,10)*-1`, i.e., `-1024`) behaves when cast to `unsigned long long int` and printed with `%llu` on Spike (`spike pk unsignedhighest.o`).

**What Was Done:**
- Updated `unsignedhighest.c` inside `/workspaces/vsd-riscv2/samples` to compute `(unsigned long long int) (pow(2,10)*-1)`
- Cross-compiled into `unsignedhighest.o` with `riscv64-unknown-elf-gcc` and executed via `spike pk unsignedhighest.o`, observing `0` in this run.


## Verifying `pow(2,100) - 1` Output on Spike (`samples/unsignedhighest.c`)

<img width="1917" height="1015" alt="highest_risc_100" src="https://github.com/user-attachments/assets/4b9ff357-f55d-45a6-9315-1ff6f57a2f4f" />

**Objective:**  
Verify the cross-compilation and Spike simulation output of `unsignedhighest.c` using `(unsigned long long int) (pow(2,100) - 1)` in `/workspaces/vsd-riscv2/samples`.

**What Was Done:**
- Checked `unsignedhighest.c` (`pow(2,100) - 1`) inside `/workspaces/vsd-riscv2/samples`
- Cross-compiled into `unsignedhighest.o` using `riscv64-unknown-elf-gcc`
- Ran `spike pk unsignedhighest.o` and confirmed the output 18446744073709551615.
bbl loader
highest number represented by unsigned long long int is 18446744073709551615

## Testing Signed `long long int` with `pow(2,10)*-1` (`samples/unsignedhighest.c`)

<img width="1915" height="1020" alt="highest_signed" src="https://github.com/user-attachments/assets/fa3adf5f-b2f3-4c98-bb95-b4e92ff7c4b1" />

**Objective:**  
Test `(long long int) (pow(2,10)*-1)` with the `%lld` format specifier in `unsignedhighest.c`, cross-compile for RISC-V, and run on Spike via `pk`[cite: 15].

**What Was Done:**
- Updated `unsignedhighest.c` inside `/workspaces/vsd-riscv2/samples` to compute `(long long int) (pow(2,10)*-1)` and print with `%lld`
- Cross-compiled into `unsignedhighest.o` using `riscv64-unknown-elf-gcc`
- Ran `spike pk unsignedhighest.o` and observed `-1024` in the output.
bbl loader
highest number represented by long long int is -1024


## Signed `long long int` Range (`min` and `max`) on RISC-V (`samples/unsignedhighest.c`)

<img width="1917" height="1015" alt="signed" src="https://github.com/user-attachments/assets/88392ebe-25b0-4800-925f-a98ec5a32367" />

**Objective:**  
Compute and print both the minimum (`-2^63` = `-9223372036854775808`) and maximum (`2^63 - 1` = `9223372036854775807`) values representable by a signed 8-byte `long long int` using `%lld` on RISC-V.

**What Was Done:**
- Updated `unsignedhighest.c` inside `/workspaces/vsd-riscv2/samples` to compute `min = (long long int) (pow(2,63)*-1)` and `max = (long long int) (pow(2,63) - 1)`
- Cross-compiled into `unsignedhighest.o` using `riscv64-unknown-elf-gcc`
- Executed `spike pk unsignedhighest.o` and verified both signed 64-bit bounds (`-9223372036854775808` and `9223372036854775807`)

bbl loader
lowest number represented by long long int is -9223372036854775808
highest number represented by long long int is 9223372036854775807



## Running RV32IM Simulation with `rv32im.sh` (`riscv_workshop_collaterals/labs`)


<img width="1247" height="482" alt="git cloninig" src="https://github.com/user-attachments/assets/07e9ee83-9764-4243-9a99-ce7e7e21a33a" />


**Objective:**  
Explore the workshop lab files inside `/workspaces/vsd-riscv2/samples/riscv_workshop_collaterals/labs` (including `picorv32.v`, `testbench.v`, `1to9_custom.c`, `start.S`, `riscv.ld`, and `rv32im.sh`) and run `./rv32im.sh` to verify RV32IM execution and trap behavior.

**What Was Done:**
- Listed the lab collateral files with `ls -ltr` inside `/workspaces/vsd-riscv2/samples/riscv_workshop_collaterals/labs`.
- Inspected `picorv32.v` and `rv32im.sh` in `vim'
- Made `rv32im.sh` executable with `chmod 777 rv32im.sh` and executed `./rv32im.sh`, observing `Sum of number from 1 to 2 is 3` followed by `TRAP`.

- Sum of number from 1 to 2 is 3






































