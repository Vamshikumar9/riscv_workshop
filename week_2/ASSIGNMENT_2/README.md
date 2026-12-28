### ASSESSMENT @2
    ### DATE: 19/DEC/2026


### 1.tlv-2stage-arithmetic-pipeline for mentioned conditions using my ROLL NUMBER

<img width="1917" height="917" alt="code" src="https://github.com/user-attachments/assets/e1eabdf5-5c57-4248-b9bc-97d8268a7e6a" />

# 2-Stage Arithmetic Pipeline (TL-Verilog / Makerchip)

## Overview
This project implements a 2-stage pipelined hardware design (`|calc`) in **TL-Verilog (TLV)** using the **Makerchip** IDE. The pipeline accepts input operands every clock cycle and computes the arithmetic expression:

$$Y = (A + B + C)*D

## Specifications
- **Pipeline Name:** `|calc`
- **Pipeline Depth:** 2 stages (`@0` and `@1`)
- **Throughput:** 1 input set accepted per cycle (`$valid_in = 1'b1`)
- **Input Operands (Stage `@0`):** Derived from ID `24EG104E19` (`10419` → `d1=1, d2=0, d3=4, d4=1, d5=9`)
  - `A = 10 * d1 + d2 = 10` (`0x0a`)
  - `B = d3 = 4` (`0x04`)
  - `C = 10 * d4 + d5 = 19` (`0x13`)
  - `D = d1 + d2 + d3 + d4 + d5 = 15` (`0x0f`)

## Pipeline Architecture

| Stage | Operation | Signals |
| :---: | :--- | :--- |
| **`@0`** | Load input operands & assert valid signal | '$A[7:0]', `$B[7:0]`, `$C[7:0]`, `$D[7:0]`, `$valid_in` |
| **`@1`** | Compute intermediate sum and final product | `$Z[7:0] = $A + $B + $C`, `$Y[15:0] = $Z * $D, `$valid_out = $valid_in` |

## Simulation Results
Verified in the Makerchip Waveform viewer (`cyc_cnt > 40`):

| Signal | Stage | Decimal | Hexadecimal |
| :--- | :---: | :---: | :---: |
| `$A` | `@0` | `10` | `0x0a` |
| `$B` | `@0` | `4` | `0x04` |
| `$C` | `@0` | `19` | `0x13` |
| `$D` | `@0` | `15` | `0x0f` |
| `$Z` | `@1` | `33` | `0x21` |
| `$Y` | `@1` | `495` | `0x1ef` |



### 2.WAVEFORM OF tlv-2stage-arithmetic-pipeline

<img width="1917" height="916" alt="Wv_1" src="https://github.com/user-attachments/assets/537c07ed-e0b3-42e7-bf7a-00b1fce76044" />

- code.png: Full editor and waveform overview showing steady-state values (`$Z = 0x21`, `$Y = 0x1ef`).
- Wv_1.png: Zoomed waveform view highlighting the reset deassertion and 1-stage latency into `@1$Z`, `@1$Y`, and `@1$valid_out`.


### 3.Pipeline Diagram of tlv-2stage-arithmetic-pipeline

<img width="1917" height="912" alt="diagram_1" src="https://github.com/user-attachments/assets/a2345508-156a-4fd6-99a5-7f514255a234" />

- `diagram_1.png`: Makerchip NAV-TLV diagram showing `/top` control signals and `|calc` retiming registers between `@0` and `@1`.


