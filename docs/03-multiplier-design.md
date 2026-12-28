# 03. Multiplier Design

## 1. Introduction

The configurable MAC accelerator supports four
multiplication modes. Each mode accepts two
signed 8-bit operands and produces a product
for accumulation.

The objective is to compare exact multiplication
with approximate multiplication techniques.

## 2. Exact Multiplier

The exact multiplier performs conventional
signed multiplication.

Example:

A = 13
B = 7

Exact product = 13 × 7 = 91

This mode serves as the arithmetic reference
for evaluating approximate multiplication.

## 3. Truncation-Based Multiplier

Truncation-based approximation reduces
multiplication complexity by discarding
selected lower-order information.

This may introduce numerical error while
potentially reducing hardware complexity.

The exact truncation rule must be verified
against the implemented RTL.

## 4. Broken-Array Multiplier

The broken-array technique approximates
multiplication by modifying or omitting
selected partial-product contributions.

The resulting product may differ from
exact multiplication.

Its numerical error and hardware resource
usage must be evaluated experimentally.

## 5. Compressor-Based Multiplier

Compressor-based multiplication uses
approximate compressor logic within the
partial-product reduction structure.

Approximate compressors may reduce circuit
complexity at the expense of arithmetic
accuracy.

The implemented compressor logic must be
verified against the RTL design.

## 6. Comparison Framework

| Parameter | Purpose |
|-----------|---------|
| Product error | Arithmetic accuracy |
| Accumulated error | MAC accuracy |
| LUT utilization | FPGA logic usage |
| DSP utilization | FPGA arithmetic resources |
| Timing | Implementation performance |
| Inference accuracy | ML application impact |

## 7. Verification Strategy

Each multiplier should be tested using:

- Positive operands.
- Negative operands.
- Zero operands.
- Maximum and minimum signed values.
- Random operand combinations.
- Comparison against exact multiplication.

For signed 8-bit operands, the possible
values range from -128 to +127.

## 8. Evaluation Status

Detailed numerical error measurements and
individual hardware comparisons are pending.

No resource savings or accuracy guarantees
are claimed until measurements are available.
