# FPGA Desk Clock with Alarm

This project was created for the **Logic Design Using Hardware Description Language** course.
It implements a desk clock with an alarm on the Digilent Nexys A7-100T FPGA board, written in
Verilog and built with Xilinx Vivado.

The clock shows the month, day, hour, minute and second on the 7-segment display, and the time,
date and alarm can be set with the on-board buttons and switches. When the alarm goes off, the
LEDs flash and a beep plays on the audio output. The current date and time is also sent to a PC
terminal every second over USB-UART (115200 baud).

## Repository contents

| Path | Content |
|---|---|
| `asztali_ora.xpr` | Vivado project file |
| `asztali_ora.srcs/sources_1/new/` | Verilog sources |
| `Nexys-4-DDR-Master.xdc` | Pin constraints (referenced relative to the project folder) |
| `bitstream/top_module.bit` | Generated bitstream, ready to program the board |

## Programming the board

Open Vivado's Hardware Manager, connect to the Nexys A7-100T, choose **Program device** and select
`bitstream/top_module.bit`.
