# Hardware Setup

## 1. Required Components

- Anmaya Artix-7 FPGA board
- USB-to-TTL UART adapter
- Jumper wires
- Laptop with Vivado
- Serial terminal software

## 2. FPGA Pin Configuration

| Signal | FPGA Pin |
|---|---|
| Clock | D13 |
| UART RX | T2 |
| UART TX | R3 |

## 3. UART Connections

| USB-to-TTL Adapter | FPGA Board |
|---|---|
| TXD | UART RX |
| RXD | UART TX |
| GND | GND |

Both devices must share a common ground. Use 3.3 V TTL logic levels, not 5 V.

## 4. UART Configuration

- Baud rate: 115200
- Data bits: 8
- Parity: None
- Stop bits: 1

## 5. Hardware Validation Checklist

- Program FPGA with generated bitstream.
- Establish UART communication.
- Send valid MAC commands.
- Test all four multiplication modes.
- Compare hardware results with the reference model.
- Test invalid commands and timeout handling.

## 6. Current Status

The bitstream has been generated successfully. Physical board testing and hardware validation are pending.
