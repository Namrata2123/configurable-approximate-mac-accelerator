# UART Communication Protocol

## 1. Objective

The UART interface enables communication between the laptop and the FPGA-based MAC accelerator.

## 2. Communication Configuration

| Parameter | Value |
|---|---|
| Baud rate | 115200 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Clock frequency | 24 MHz |

## 3. UART Architecture

Laptop
  → UART Receiver
  → MAC UART Controller
  → Configurable MAC Accelerator
  → UART Transmitter
  → Laptop

## 4. RTL Modules

| Module | Function |
|---|---|
| uart_receiver.v | Receives serial data |
| uart_transmitter.v | Transmits serial data |
| mac_uart_ctrl.v | Processes commands and controls the MAC |
| mac_uart_top.v | Integrates UART and MAC modules |

## 5. Error Handling

The UART controller is tested for:

- Invalid checksums
- Illegal opcodes
- Reserved-bit violations
- Invalid stop bits
- Partial-frame timeouts
- Unexpected data before start-of-frame

## 6. Verification Status

UART communication has passed behavioral simulation. Physical laptop-to-FPGA communication testing is pending.
