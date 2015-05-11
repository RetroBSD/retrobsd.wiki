![Max32](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/digilent-max32.jpg)

[Max32 board](http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,719,895&Prod=CHIPKIT-MAX32)
([schematics](http://www.digilentinc.com/Data/Products/CHIPKIT-MAX32/chipKIT%20Max32_bysa_sch.pdf),
[manual](http://www.digilentinc.com/Data/Products/CHIPKIT-MAX32/chipKIT%20Max32_rm.pdf),
[files](http://www.digilentinc.com/Data/Products/CHIPKIT-MAX32/chipKIT_Max32_bysa.zip Eagle))
is am Arduino compatible board, based on Microchip PIC32MX795 microcontroller.

Features:
 * [Microchip PIC32MX795](http://www.microchip.com/wwwproducts/Devices.aspx?product=PIC32MX795F512L) microcontroller 80 MHz (MIPS architecture)
 * 83 usable i/o pins
 * Compatible with Arduino Mega shields
 * MiniUSB connector with FTDI convertor to UART1
 * Power select switch: from USB or from external source
 * External power connector
 * One power LED and one user LED
 * Reset button

Memory:
 * 512 kbytes of Flash memory
 * 12 kbytes of additional boot Flash memory
 * 128 kbytes of RAM

Digital outputs can sink or source up to 18 mA.
A rich set of peripheral functions is available: UART, SPI, I2C, ADC, timers.
Two internal oscillators available: 8 MHz and 32 kHz.
Power can be sourced from miniUSB, or from external power supply +7 ... 15 VDC.

# Signals

![Max32 pinout](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/max32-pinout.png)

### PWM/Digital connector

 Function | PIC32  |Signal|Signal| PIC32  | Function
----------|--------|------|------|--------|-------------------
 VREF-    |A9  (28)|  85  | AREF |A10 (29)| VREF+
          |G13 (97)|  84  | GND  | --     | GND
          |G12 (96)|  83  | 13   |A3  (59)| SDA2, LED
          |G14 (95)|  82  | 12   |A2  (58)| SCL2
          |A7  (92)|  81  | 11   |C4  (9) | SDI1
          |A6  (91)|  80  | 10   |D4  (81)|
          |G0  (90)|  79  | 9    |D3  (78)|
          |G1  (89)|  78  | 8    |D12 (79)|
          |D7  (84)|  77  | 7    |E9  (19)| INT2
          |D13 (80)|  76  | 6    |D2  (77)|
 SOSCI    |C13 (73)|  75  | 5    |D1  (76)|
          |D9  (69)|  74  | 4    |C14 (74)| SOSCO/
 TDO      |A5  (61)|  73  | 3    |D0  (72)| SDO1, INT0
 TDI      |A4  (60)|  72  | 2    |E8  (18)| INT1
 TCK      |A1  (38)|  71  | 1    |F8  (53)| SCL1A, SDO1A, U1ATX
 TMS      |A0  (17)|  70  | 0    |F2  (52)| SDA1A, SDI1A, U1ARX

### Communication connector

 Signal | PIC32    | Function
--------|----------|----------
 TX3 14 | F13 (39) | SCK3A
 RX3 15 | F12 (40) |
 TX2 16 | F5  (50) | SCL3A, SDO3A
 RX2 17 | F4  (49) | SDA3A, SDI3A
 TX1 18 | D15 (48) | SCK1A
 RX1 19 | D14 (47) |
 SDA 20 | A15 (67) | SDA1, INT4
 SCL 21 | A14 (66) | SCL1, INT3

### Digital connector

 Function            | PIC32   |Signal |Signal | PIC32    | Function
---------------------|---------|-------|-------|----------|----------------
                     | C2  (7) | 22    | 23    | C3  (8)  |
                     |VBUS (54)| 24    | 25    | F3  (51) |
                     | G3  (56)| 26    | 27    | G2  (57) |
                     | G15 (1) | 28    | 29 {3}| G7  (11) | SDA2, SDI2A, U2ARX
                     | E7  (5) | 30    | 31    | E6  (4)  |
                     | E5  (3) | 32    | 33    | E4 (100) |
                     | E3  (99)| 34    | 35    | E2  (98) |
                     | E1  (94)| 36    | 37    | E0  (93) |
 SCK1                | D10 (70)| 38    | 39    | D5  (82) |
                     | B11 (35)| 40 {a}| 41 {b}| B13 (42) |
                     | B12 (41)| 42 {c}| 43 {4}| G8  (12) | SCL2A, SDO2A, U2ATX
 VREF+               | A10 (29)| 44    | 45    | F0  (87) |
                     | F1  (88)| 46    | 47    | D6  (83) |
                     | D8  (68)| 48    | 49    | D11 (71) |
 SCL2A, SDO2A, U2ATX | G8  (12)| 50 {1}| 51 {5}| G7  (11) | SDA2, SDI2A, U2ARX
 SCK2A, U2BTX        | G6  (10)| 52 {2}| 53 {6}| G9  (14) | U2BRX

Notes:
 * {1} Also JP3, JP4
 * {2} Also J13-03
 * {3} Also JP3, JP4
 * {4} Also JP3, JP4
 * {5} Also JP3, JP4
 * {6} Also J13-05
 * {a} Also A11
 * {b} Also A13
 * {c} Also A12

### Analog connector

 Signal | PIC32    | Function
--------|----------|----------
 A0     | B0  (25) | PGED1
 A1     | B1  (24) | PGEC1
 A2     | B2  (23) |
 A3     | B3  (22) |
 A4     | B4  (21) |
 A5     | B5  (20) |
 A6     | B6  (26) | PGEC2
 A7     | B7  (27) | PGED2
 A8     | B8  (32) |
 A9     | B9  (33) |
 A10    | B10 (34) |
 A11 {7}| B11 (35) |
 A12 {8}| B12 (41) |
 A13 {9}| B13 (42) |
 A14    | B14 (43) |
 A15    | B15 (44) |

Notes:
 * {7} Also 40
 * {8} Also 42
 * {9} Also 41

### Power connector

 Signal| PIC32 | Function
-------|-------|---------
 RST   | (13)  | MCLR
 3V3   |       | VCC +3.3
 5V0   |       | VCC +5.0
 GND   |       | GND
 GND   |       | GND
 VIN   |       | External supply voltage

# UART and SPI pins

 UART         | SPI  | PIC32    | Connector
--------------|------|----------|-----------
 U1RX (U1ARX) | SDI3 | F2 (52)  | 0 - PWM/Digital, USB
 U1TX (U1ATX) | SDO3 | F8 (53)  | 1 - PWM/Digital, USB
 U3RX (U2ARX) | SDI2 | G7 (11)  | 29 - Digital, JP3-JP4
 U3TX (U2ATX) | SDO2 | G8 (12)  | 43 - Digital, JP3-JP4
 U2RX (U3ARX) | SDI4 | F4 (49)  | RX2 17 - Communication
 U2TX (U3ATX) | SDO4 | F5 (50)  | TX2 16 - Communication
 U4RX (U1BRX) | --   | D14 (47) | RX1 19 - Communication
 U4TX (U1BTX) | SCK3 | D15 (48) | TX1 18 - Communication
 U6RX (U2BRX) | --   | G9 (14)  | 53 - Digital, J13-05
 U6TX (U2BTX) | SCK2 | G6 (10)  | 52 - Digital, J13-03
 U5RX (U3BRX) | --   | F12 (40) | RX3 15 - Communication
 U5TX (U3BTX) | SCK4 | F13 (39) | TX3 14 - Communication
 --           | SCK1 | D10 (70) | 38 - Digital
 --           | SDI1 | C4 (9)   | 11 - PWM/Digital
 --           | SDO1 | D0 (72)  | 3 - PWM/Digital

# SD card shield

For SD and micro-SD cards, a
[MakerStudio SD Card Shield](http://makerstudio.cc/index.php?main_page=product_info&cPath=39&products_id=318)
is recommended
([User Guide](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/makerstudio-sd-card-shield-v1.1-sch.pdf),
[schematic](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/makerstudio-sd-card-shield-r1.1-guide.pdf)).

![SD shield](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/makerstudio-sd-shield.jpg)

List of connections:

 Max32 | Signal     | SD/MMC board
-------|------------|---------------
 4     | C14 - /CS0 | CS card0
 43    | G8 - SDO2  | DI
 52    | G6 - SCK2  | CLK
 51    | G7 - SDI2  | DO

You can use only one card (either SD or micro-SD) on MakerStudio shield,
alternatively selected by SW1 switch.
[shield R3](http://arduino.cc/en/Main/ArduinoEthernetShield Arduino Ethernet) or
[chipKIT WiFi shield](http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,892,1037&Prod=CHIPKIT-WIFI-SHIELD)
would work as well: they have essentially the same connection schematics for micro-SD card.

![Ethernet shield](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/arduino-ethernet-shield-v3.jpg)

[Link](http://arduino.cc/en/Main/ArduinoEthernetShield)

![WiFi shield](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/chipkit-wifi-shield.jpg)

[Link](http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,892,1037&Prod=CHIPKIT-WIFI-SHIELD)

In case you need two cards, use a second shield, with a minor modification:
cut the line between U1 and pin 4 of a digital connector, and solder it
to pin 5 of the same connector. In this case you can use the pic32 port RD1
as chip select signal for the second SD shield:

 Max32 | Signal    | SD/MMC board
-------|-----------|-----------------
  5    | D1 - /CS1 | CS card1
