# TODO

http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,892,1193&Prod=CHIPKIT-WF32

### J7, J9 connectors

 Function |  PIC32  |Signal|Signal|  PIC32  | Function
----------|---------|------|------|---------|-------------------
 VREF-    |RA9  (28)|  41  | 42/A |RA10 (29)| VREF+
SCK3, U4TX|RD15 (48)|  40  | G    |  --     | GND
 U4RX     |RD14 (47)|  39  | 13   |RG6  (10)| SCK2, U6TX, LED LD6
 SDI1     |RC4  (9) |  38  | 12   |RG7  (11)| SDA4, SDI2, U3RX
.         |RD7  (84)|  37  | 11   |RG8  (12)| SCL4, SDO2, U3TX
.         |RD6  (83)|  36  | 10   |RD4  (81)| PWM5
.         |RD11 (71)|  35  | 9    |RD3  (78)| PWM4
.         |RD5  (82)|  34  | 8    |RA14 (66)| SCL1, INT3
.         |RE7  (5) |  33  | 7    |RE9  (19)| INT2
.         |RE6  (4) |  32  | 6    |RD2  (77)| PWM3
.         |RE5  (3) |  31  | 5    |RD1  (76)| PWM2
.         |RE4 (100)|  30  | 4    |RF1  (88)| .
.         |RE3  (99)|  29  | 3    |RD0  (72)| SDO1, INT0, PWM1
.         |RE2  (98)|  28  | 2    |RE8  (18)| INT1
.         |RE1  (94)|  27  | 1    |RF8  (53)| SCL3, SDO3, U1TX
.         |RE0  (93)|  26  | 0    |RF2  (52)| SDA3, SDI3, U1RX

### J8 connector (Analog)

 Function |  PIC32  |Signal|Signal|  PIC32  | Function
----------|---------|------|------|---------|-------------------
.         |RB2  (23)|14/A0 |20/A6 |RB3  (22)|
.         |RB4  (21)|15/A1 |21/A7 |RB5  (20)| VBUSON
.         |RB8  (32)|16/A2 |22/A8 |RB9  (33)|
 PGED1    |RB0  (25)|17/A3 |23/A9 |RB1  (24)| PGEC1
.         |RB10 (34)|18/A4 |24/A10|RB14 (43)|
.         |RB11 (35)|19/A5 |25/A11|RB15 (44)|


# SD card on 2.4" TFT Touchscreen Shield

http://www.smokeandwires.co.nz/blog/a-2-4-tft-touchscreen-shield-for-arduino/

 WF32  | Shield  | PIC32 | Description
-------|---------|-------|---------------
 14/A0 | LCD_RD  | RB2   | LCD Control
 15/A1 | LCD_WR  | RB4   | LCD Control / Touch Data YP
 16/A2 | LCD_RS  | RB8   | LCD Control / Touch Data XM
 17/A3 | LCD_CS  | RB0   | LCD Control
 18/A4 | LCD_RST | RB10  | LCD Reset
 D2    | LCD_D2  | RE8   | LCD Data
 D3    | LCD_D3  | RD0   | LCD Data
 D4    | LCD_D4  | RF1   | LCD Data
 D5    | LCD_D5  | RD1   | LCD Data
 D6    | LCD_D6  | RD2   | LCD Data / Touch Data XP
 D7    | LCD_D7  | RE9   | LCD Data / Touch Data YM
 D8    | LCD_D0  | RA14  | LCD Data
 D9    | LCD_D1  | RD3   | LCD Data
 D10   | SD_CS   | RD4   | SD Select
 D11   | SD_DI   | RG8   | SD Data
 D12   | SD_DO   | RG7   | SD Data
 D13   | SD_SCK  | RG6   | SD Clock
