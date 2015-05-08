![CGCOLORMAX2](https://raw.githubusercontent.com/wiki/sergev/retrobsd/binaries/colormax2.jpg)

[CGCOLORMAX2](http://www.circuitgizmos.com/products/cgcolormax2/cgcolormax2.shtml)
is a clone of famous Geoff's Colour Maximite computer](http://geoffg.net/maximite.html),
developed by CircuitGizmos ([Programming Tutorial](http://www.circuitgizmos.com/files/begmax.pdf)).

Features:
 * [Microchip PIC32MX795](http://www.microchip.com/wwwproducts/Devices.aspx?product=PIC32MZ2048ECG100) microcontroller 80 MHz (MIPS architecture)
 * 40 usable i/o pins
 * Compatible with Arduino shields
 * USB 2.0 controller with mini-USB connector
 * SD card connector at SPI?
 * RS-232 port (5x1 header) at UART?
 * RS-485 port (4x1 header) at UART?
 * CAN port
 * VGA port with color output, 480 by 432
 * PS/2 port for keyboard
 * Battery-backed Real Time Clock (RTC)
 * On-board oscillator 8 MHz
 * Power select switch: from USB or from external source
 * External power connector, 9-18 volts DC
 * One power LED and one user LED
 * User button
 * User I/O port (13x2 header)

Memory:
 * 512 kbytes of Flash memory
 * 12 kbytes of additional boot Flash memory
 * 128 kbytes of RAM

A rich set of peripheral functions is available: UART, SPI, I2C, I2S, ADC, timers.
Two internal oscillators available: 8 MHz and 32 kHz.

# Signals

 Pin    | Function | PIC32    | Function
--------|----------|----------|--------------------
 J9 21  | I/O 1    | B5 (20)  | AN5
 J9 19  | I/O 2    | B4 (21)  | AN4
 J9 17  | I/O 3    | B3 (22)  | AN3
 J9 15  | I/O 4    | B2 (23)  | AN2
 J9 13  | I/O 5    | B1 (24)  | AN1
 J9 11  | I/O 6    | B0 (25)  | AN0
 J9 9   | I/O 7    | B12 (41) | AN12
 J9 7   | I/O 8    | B13 (42) | AN13
 J9 5   | I/O 9    | B14 (43) | AN14
 J9 3   | I/O 10   | B15 (44) | AN15
 J9 4   | I/O 11   | E8 (18)  | INT1
 J9 6   | I/O 12   | A15 (67) | INT4, SDA1
 J9 8   | I/O 13   | A1 (66)  | INT3, SCL1
 J9 10  | I/O 14   | E9 (19)  | INT2
 J9 12  | I/O 15   | G15 (1)  |
 J9 14  | I/O 16   | E5 (3)   |
 J9 16  | I/O 17   | C1 (6)   |
 J9 18  | I/O 18   | C2 (7)   |
 J9 20  | I/O 19   | C3 (8)   |
 J9 22  | I/O 20   | A0 (17)  |
J13 D0  | I/O 21   | D8 (68)  |
J13 D1  | I/O 22   | D11 (71) |
J13 D2  | I/O 23   | D12 (79) |
J13 D3  | I/O 24   | D4 (81)  |
J13 D4  | I/O 25   | F0 (87)  |
J13 D5  | I/O 26   | F1 (88)  |
J13 D6  | I/O 27   | G1 (89)  |
J13 D7  | I/O 28   | G0 (90)  |
J13 D8  | I/O 29   | A6 (91)  |
J13 D9  | I/O 30   | A7 (92)  |
J13 D10 | I/O 31   | G14 (95) |
J13 D11 | I/O 32   | G12 (96) |
J13 D12 | I/O 33   | G13 (97) |
J13 D13 | I/O 34   | E4 (100) |
J13 A0  | I/O 35   | B8 (32)  | AN8
J13 A1  | I/O 36   | B9 (33)  | AN9
J13 A2  | I/O 37   | B10 (34) | AN10
J13 A3  | I/O 38   | B11 (35) | AN11
J13 A4  | I/O 39   | B7 (27)  | AN7
J13 A5  | I/O 40   | B6 (26)  | AN6
