# FPGA-Based Configurable Approximate MAC Accelerator

### SYNTHESIZE 2026 — FPGA Hackathon
**Team: Voltage Vixens**

---

## Project Overview

This project investigates configurable approximate computing
for error-tolerant machine-learning inference using an
FPGA-based Multiply-Accumulate (MAC) accelerator.

The accelerator supports four arithmetic modes and uses a
shared 32-bit accumulator. The objective is to explore
trade-offs between arithmetic accuracy, FPGA resource
utilization, timing performance and ML inference accuracy.

## Arithmetic Modes

| Mode | Description |
|------|-------------|
| 00 | Exact multiplication |
| 01 | Truncation-based approximation |
| 10 | Broken-array multiplication |
| 11 | Compressor-based multiplication |

## Hardware and Tools

| Component | Specification |
|-----------|---------------|
| FPGA Board | Anmaya Artix-7 |
| FPGA Device | XC7A35T-FTG256-1 |
| Development Tool | AMD Xilinx Vivado 2026.1 |
| Clock Frequency | 24 MHz |
| Accumulator | 32-bit |
| Communication | UART, 115200 baud |

## Current Project Status

| Milestone | Status |
|-----------|--------|
| MAC architecture | Completed |
| Four arithmetic modes | Completed |
| UART integration | Completed |
| Behavioral simulation | Passed |
| Synthesis | Completed |
| Implementation and internal timing analysis | Completed |
| Bitstream generation | Successful |
| Physical FPGA validation | Pending |
| ML model integration | Pending |
| Comparative inference evaluation | Pending |

## Reported Verification Results

The UART-integrated MAC system was evaluated through
behavioral simulation.

- Commands tested: 202
- Check failures: 0
- TX timing errors: 0
- TX framing errors: 0
- Final DUT accumulator: -2016
- Final reference model accumulator: -2016
- Overall simulation result: PASS

## Reported Synthesis Results

| Resource | Used | Available |
|----------|-----:|----------:|
| Slice LUTs | 548 | 20,800 |
| Slice Registers | 204 | 41,600 |
| DSPs | 0 | 90 |
| Block RAM tiles | 0 | 50 |
| Bonded IOB | 3 | 170 |
| BUFGCTRL | 1 | 32 |

## Reported Implementation Results

| Timing Parameter | Result |
|------------------|-------:|
| WNS | +21.988 ns |
| TNS | 0 ns |
| WHS | +0.175 ns |
| THS | 0 ns |
| WPWS | +20.333 ns |
| TPWS | 0 ns |

Bitstream generation was successful.

These results cover reported internal timing checks.
Complete external UART I/O timing closure and physical
hardware operation remain unverified.

## Repository Structure

The repository will contain:

- RTL source code
- Simulation testbenches
- UART communication modules
- FPGA constraints
- Synthesis and implementation reports
- Technical documentation
- Research references
- Experimental results
- Hardware evidence
- Video documentation scripts

## Research Objective

To evaluate configurable approximate arithmetic using:

- Arithmetic accuracy and numerical error
- FPGA resource utilization
- Timing performance
- ML inference accuracy
- Comparative latency

No power savings, acceleration or ML accuracy improvements
are claimed without supporting measurements.

## Future Work

- Physical FPGA programming and UART validation
- Machine-learning model inspection and integration
- Exact versus approximate inference evaluation
- Arithmetic error analysis
- Research literature review
- Final hardware demonstration

---

**Voltage Vixens | SYNTHESIZE 2026**

*This repository is a living engineering research record.
All experimental claims must be supported by evidence.*
