# 2-Stage Arithmetic Pipeline using TL-Verilog (Makerchip)

## ASSESSMENT @2

**Date:** 1 January 2027  
**Roll Number:** `24EG104B45`  
**Numeric Student ID:** `10445`  
**Pipeline Name:** `|calc`

---

## 1. Overview

This project implements a two-stage pipelined arithmetic design using **TL-Verilog (TLV)** in the **Makerchip IDE**.

The pipeline accepts one set of input operands every clock cycle and computes:

\[
Y = (A + B + C) \times D
\]

The design contains two pipeline stages, `@0` and `@1`:

- **Stage `@0`:** Loads the input operands and asserts the input-valid signal.
- **Stage `@1`:** Calculates the intermediate sum, performs the multiplication, and propagates the valid signal to the output.

## 2. Input Operand Calculation from Roll Number

**Roll Number:** `24EG104B45`  
**Numeric Student ID:** `10445`

The digits used for the calculation are:

| Digit | Value |
|---|---:|
| d1 | 1 |
| d2 | 0 |
| d3 | 4 |
| d4 | 4 |
| d5 | 5 |

The input operands are calculated using the following formulas:

- **A** = 10 × d1 + d2 = 10 × 1 + 0 = **10** (`0x0A`)
- **B** = d3 = **4** (`0x04`)
- **C** = 10 × d4 + d5 = 10 × 4 + 5 = **45** (`0x2D`)
- **D** = d1 + d2 + d3 + d4 + d5 = 1 + 0 + 4 + 4 + 5 = **14** (`0x0E`)

### Expected arithmetic result

\[
Z = A + B + C = 10 + 4 + 45 = 59
\]

\[
Y = Z \times D = 59 \times 14 = 826
\]

Therefore:

- **Z = 59** (`0x3B`)
- **Y = 826** (`0x033A`)

## 3. Complete TL-Verilog Source Code

Paste the following code into the Makerchip editor:

```tlv
\m5_TLV_version 1d: tl-x.org
\m5

\SV
m5_makerchip_module

\TLV
   // Connect reset
   $reset = *reset;

   // Roll Number: 24EG104B45
   // Numeric Student ID: 10445
   // d1=1, d2=0, d3=4, d4=4, d5=5

   // Arithmetic expression:
   // Y = (A + B + C) * D

   |calc
      @0
         // FIRST PIPELINE STAGE
         // Input operands

         $A[7:0] = 10;
         $B[7:0] = 4;
         $C[7:0] = 45;
         $D[7:0] = 14;

         // Accept input every cycle
         $valid_in = 1'b1;

      @1
         // SECOND PIPELINE STAGE
         // Intermediate addition
         $Z[7:0] = $A + $B + $C;

         // Final multiplication
         $Y[15:0] = $Z * $D;

         // Valid output
         $valid_out = $valid_in;

   // Simulation completion
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;

\SV
endmodule
```

## 4. Pipeline Architecture

| Pipeline Stage | Operation | Signals |
|---|---|---|
| `@0` | Load input operands and assert input-valid | `$A`, `$B`, `$C`, `$D`, `$valid_in` |
| `@1` | Calculate the sum, multiply by D, and propagate valid | `$Z`, `$Y`, `$valid_out` |

The pipeline accepts one input set per cycle. The intermediate sum is **59**, and the final multiplication result is **826**.

## 5. Simulation Results

The expected steady-state values in the Makerchip waveform viewer are:

| Signal | Stage | Decimal | Hexadecimal |
|---|---:|---:|---:|
| `$A` | `@0` | 10 | `0x0A` |
| `$B` | `@0` | 4 | `0x04` |
| `$C` | `@0` | 45 | `0x2D` |
| `$D` | `@0` | 14 | `0x0E` |
| `$Z` | `@1` | 59 | `0x3B` |
| `$Y` | `@1` | **826** | **`0x033A`** |

The simulation completion conditions are:

```tlv
*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

The waveform screenshot included below shows the operand values and the calculated steady-state outputs. The expected output is `$Z = 0x3B` and `$Y = 0x33A`.

## 6. Makerchip Screenshots

### 6.1 TL-Verilog Code

The screenshot shows the TL-Verilog source code configured for roll number `24EG104B45`, including the operand assignments.

![Makerchip TL-Verilog code]<img width="1920" height="1020" alt="CODE" src="https://github.com/user-attachments/assets/69899bd3-7a17-4a83-9dfa-0dc2cba8aca4" />


### 6.2 Simulation Waveform

The waveform screenshot shows the input operands and the calculated pipeline outputs. The expected values are:

- `$A = 0x0A`
- `$B = 0x04`
- `$C = 0x2D`
- `$D = 0x0E`
- `$Z = 0x3B` (59)
- `$Y = 0x33A` (826)

![Makerchip simulation waveform]<img width="1920" height="1020" alt="WAVE_FORM" src="https://github.com/user-attachments/assets/0c91ab1c-8d25-460b-aa43-835605608c52" />


### 6.3 Pipeline Diagram

The Makerchip diagram illustrates the `/top` module containing the `|calc` pipeline, with inputs entering at stage `@0` and arithmetic/output logic at stage `@1`.

![Makerchip pipeline diagram]
<img width="1920" height="1020" alt="DIAGRAM" src="https://github.com/user-attachments/assets/a30f4e26-8884-41ef-9e0c-d08a9f9e716d" />

## 7. Conclusion

A two-stage arithmetic pipeline was implemented using TL-Verilog in the Makerchip IDE for roll number **24EG104B45**. The input operands were derived from numeric student ID `10445`.

The design computes:

\[
Y = (10 + 4 + 45) \times 14 = 826
\]

The intermediate result is **Z = 59 (`0x3B`)**, and the final output is **Y = 826 (`0x033A`)**. The code, waveform, and pipeline diagram screenshots are included as implementation and simulation evidence.
