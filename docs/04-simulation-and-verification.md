# Simulation and Verification

## 1. Objective

To verify the functional correctness of the configurable approximate MAC accelerator and its UART communication interface before physical FPGA testing.

## 2. Verification Environment

- FPGA: Anmaya Artix-7 XC7A35T-FTG256-1
- Design tool: Vivado 2026.1
- Testbench: tb_mac_uart.sv
- Communication protocol: UART
- Baud rate: 115200
- Data format: 8N1
- Verification method: Behavioral simulation

## 3. Test Coverage

The testbench verifies:

- All four multiplication modes
- Positive and negative operands
- INT8 boundary values (-128 and 127)
- Accumulation across different multiplication modes
- Reset, clear and enable operations
- Invalid checksum detection
- Illegal opcode handling
- Reserved-bit validation
- Garbage data before start-of-frame
- Invalid UART stop bits
- Partial-frame timeout handling
- Randomized command sequences
- UART transmission timing

## 4. Behavioral Simulation Results

| Parameter | Result |
|---|---:|
| Total commands tested | 202 |
| Expected enable pulses | 167 |
| Observed enable pulses | 167 |
| Expected clear operations | 24 |
| Observed clear operations | 24 |
| Expected reset operations | 11 |
| Observed reset operations | 11 |
| Multi-cycle pulses | 0 |
| Control conflicts | 0 |
| Error frames detected | 3 |
| Invalid frames ignored | 3 |
| Timeout events | 1 |
| TX glitches | 0 |
| TX framing errors | 0 |
| TX edges checked | 4714 |
| TX timing errors | 0 |
| Unread TX bytes | 0 |
| Check failures | 0 |

## 5. Mode-Wise Operations

| Mode | Multiplier Type | Operations Tested |
|---|---|---:|
| 00 | Exact multiplier | 41 |
| 01 | Truncation-based | 40 |
| 10 | Broken-array | 39 |
| 11 | Compressor-based | 47 |
| **Total** | | **167** |

## 6. Final Accumulator Verification

| Parameter | Value |
|---|---:|
| DUT accumulator | -2016 |
| Reference model accumulator | -2016 |

The hardware design output matched the reference model.

## 7. Final Verification Status

**RESULT: PASS**

- All expected control operations were observed.
- No functional check failures were reported.
- No UART transmission timing errors were detected.
- The final accumulator matched the reference model.

## 8. Current Validation Status

Behavioral simulation has been successfully completed.

Physical FPGA validation, hardware communication testing and ML inference evaluation are pending.
