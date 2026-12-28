# 01. Project Overview

## Project Identity

**Project Title:** FPGA-Based Configurable Approximate MAC
Accelerator for Error-Tolerant ML Inference

**Event:** SYNTHESIZE 2026 — FPGA Hackathon

**Team:** Voltage Vixens

## 1. Introduction

Multiply-Accumulate (MAC) operations are fundamental to
many machine-learning computations, particularly neural
network inference.

A MAC operation consists of multiplication followed by
accumulation:

ACC = ACC + (A × B)

Repeated MAC operations are used to compute weighted
sums in machine-learning models.

Implementing exact arithmetic in hardware requires
computational resources. Approximate computing
investigates whether controlled arithmetic errors can
be accepted in error-tolerant applications.

## 2. Problem Statement

Traditional arithmetic circuits are designed to produce
exact numerical results. However, some machine-learning
workloads may tolerate small numerical deviations.

The challenge is to investigate whether approximate
multiplication techniques can provide useful trade-offs
between hardware resources and computational accuracy.

## 3. Proposed Solution

We propose a configurable FPGA-based MAC accelerator
supporting four arithmetic modes:

- Exact multiplication
- Truncation-based approximation
- Broken-array multiplication
- Compressor-based multiplication

A shared 32-bit accumulator is used across all modes.
The arithmetic mode can be selected during operation.

UART communication enables the exchange of operands,
control commands and accumulator results between a
laptop and the FPGA.

## 4. Project Objectives

- Design a configurable MAC architecture.
- Implement four multiplication modes.
- Integrate a shared accumulator.
- Develop a UART communication interface.
- Verify arithmetic and communication functionality.
- Analyze FPGA resource utilization.
- Analyze implementation timing.
- Investigate approximate arithmetic in ML inference.
- Compare numerical accuracy across arithmetic modes.

## 5. Hardware Platform

| Parameter | Specification |
|-----------|---------------|
| FPGA | Artix-7 XC7A35T-FTG256-1 |
| Board | Anmaya Artix-7 |
| Clock | 24 MHz |
| Tool | Vivado 2026.1 |
| UART | 115200 baud |
| Operand width | Signed 8-bit |
| Accumulator width | 32-bit |

## 6. Research Scope

The project investigates the relationship between:

- Arithmetic approximation and numerical error.
- Approximation and FPGA resource utilization.
- Configurable arithmetic and implementation overhead.
- Approximation and ML inference accuracy.
- Communication overhead and inference latency.

## 7. Current Status

The following milestones have been completed:

- Configurable MAC architecture.
- Four arithmetic modes.
- UART integration.
- Behavioral simulation.
- FPGA synthesis.
- Implementation and internal timing analysis.
- Bitstream generation.

The following milestones remain pending:

- Physical FPGA validation.
- ML model inspection and integration.
- Comparative inference experiments.
- Arithmetic error analysis.

## 8. Documentation Principle

This project maintains a research-oriented engineering
record. Proposed, simulated, synthesized, implemented
and physically verified results are distinguished.

No unmeasured performance improvements, power savings
or hardware acceleration are claimed.

---

**Team Voltage Vixens**
