# Synthesis and Implementation Results

## 1. Objective

To evaluate FPGA resource utilization, timing performance and implementation status of the configurable approximate MAC accelerator.

## 2. Synthesis Resource Utilization

| Resource | Used | Available |
|---|---:|---:|
| LUTs | 548 | 20,800 |
| Registers | 204 | 41,600 |
| DSP blocks | 0 | 90 |
| Block RAM | 0 | 50 |
| I/O blocks | 3 | 170 |
| BUFGCTRL | 1 | 32 |

## 3. Core MAC Utilization

The MAC core alone uses:

- 413 LUTs
- 32 registers
- 0 DSP blocks

## 4. Timing Results

| Parameter | Result |
|---|---:|
| Worst Negative Slack (WNS) | +21.988 ns |
| Total Negative Slack (TNS) | 0 ns |
| Worst Hold Slack (WHS) | +0.175 ns |
| Total Hold Slack (THS) | 0 ns |
| Worst Pulse Width Slack (WPWS) | +20.333 ns |
| Total Pulse Width Slack (TPWS) | 0 ns |

No failing endpoints were reported in the internal timing checks.

## 5. Implementation Status

- Design Rule Check violations: 0
- Critical warnings: 0
- Latches: 0
- Black boxes: 0
- Bitstream generation: Successful

## 6. Current Limitations

External UART input and output delay constraints have not yet been established. Therefore, complete external interface timing closure has not been claimed.

Physical FPGA validation remains pending.
