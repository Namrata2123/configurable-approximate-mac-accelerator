# 02. System Architecture

## 1. Architecture Overview

The configurable MAC accelerator consists of two major functional subsystems:

1. Configurable MAC arithmetic core.
2. UART-based communication interface.

The architecture enables a laptop to transmit operands and control commands to the FPGA and receive the complete 32-bit accumulator result.

## 2. System-Level Data Flow

```text
Laptop
   |
UART Receiver
   |
MAC UART Controller
   |
Configurable MAC
   |
32-bit Accumulator
   |
MAC UART Controller
   |
UART Transmitter
   |
Laptop
```

## 3. Configurable MAC Architecture

```text
Signed 8-bit Operands A and B
              |
   Four Multiplication Modes
              |
   +----------------------+
   | Exact                |
   | Truncation-based     |
   | Broken-array         |
   | Compressor-based     |
   +----------------------+
              |
      2-bit Mode Selection
              |
   Shared 32-bit Accumulator
              |
      Enable / Clear / Reset
```

## 4. Arithmetic Mode Selection

| Mode | Multiplier |
|------|------------|
| 00 | Exact multiplier |
| 01 | Truncation-based multiplier |
| 10 | Broken-array multiplier |
| 11 | Compressor-based multiplier |

The selected multiplier produces the result used by the shared accumulator.

## 5. Accumulator

The architecture uses a shared 32-bit accumulator across all four arithmetic modes.

The accumulator supports:

- Synchronous reset.
- Clear control.
- Enable control.
- Signed accumulation.
- Accumulation across arithmetic mode changes.

## 6. RTL Module Organization

| Module | Function |
|--------|----------|
| configurable_mac.v | Configurable arithmetic core |
| mac_board_top.v | Board-level MAC wrapper |
| exact_multiplier.v | Exact multiplication |
| approx_multiplier1.v | Truncation approximation |
| approx_multiplier2.v | Broken-array multiplication |
| approx_multiplier3.v | Compressor-based multiplication |
| uart_receiver.v | UART reception |
| uart_transmitter.v | UART transmission |
| mac_uart_ctrl.v | Command and response control |
| mac_uart_top.v | UART-integrated top-level design |

## 7. UART Configuration

| Parameter | Value |
|-----------|-------|
| Clock frequency | 24 MHz |
| Baud rate | 115200 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |

## 8. FPGA Board Interface

| Signal | FPGA Pin |
|--------|----------|
| Clock | D13 |
| UART RX | T2 |
| UART TX | R3 |

UART connector: PMOD J16.

The interface requires 3.3 V TTL communication and a common ground.

## 9. Architecture Status

| Stage | Status |
|-------|--------|
| RTL architecture | Completed |
| UART integration | Completed |
| Behavioral simulation | Passed |
| Synthesis | Completed |
| Implementation | Completed |
| Bitstream generation | Successful |
| Physical validation | Pending |

Physical board operation has not yet been verified.
