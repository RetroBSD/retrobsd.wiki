## Target board: eflightworks DIP

TODO

[http://www.eflightworks.net/PIC32_DIP.htm http://www.eflightworks.net/sitebuildercontent/sitebuilderpictures/IMG_6194_small.jpg]

[http://www.eflightworks.net/PIC32_DIP.htm PIC32-on-a-DIP module] is developed by eflightworks.net.
Basic model has PIC32MX440F256H installed, and versions with PIC32MX795F512H chips are available on special requests.

Features:
 * PIC32 microcontroller 80 MHz (MIPS architecture)
 * 47 usable i/o pins
 * Primary crystal 8MHz, secondary crystal 32.768kHz.
 * MiniUSB connector
 * One USB LED and 4 programmable LEDs
 * Reset button
 * Two programmable buttons
 * Power from USB or from external 5-9VDC source

Memory:
 * 512 kbytes of Flash memory
 * 12 kbytes of additional boot Flash memory
 * 128 kbytes of RAM

= Signals =

|| *Function*        || *PIC32* ||*J1*||*J2*|| *PIC32* || *Function*        ||
|| U3TX, SDO2, SCL4  || G8  (6) || 1  || 1  || G7  (5) || U3RX, SDI2, SDA4  ||
|| /Reset            ||/MCLR (7)|| 2  || 2  || G6  (4) || U6TX, SCK2        ||
|| U6RX              || G9  (8) || 3  || 3  || E7  (3) ||                   ||
||                   || B5  (11)|| 4  || 4  || E6  (2) ||                   ||
||                   || B4  (12)|| 5  || 5  || E5  (1) ||                   ||
||                   || B3  (13)|| 6  || 6  || E4  (64)||                   ||
||                   || B2  (14)|| 7  || 7  || E3  (63)||                   ||
|| PGEC1             || B1  (15)|| 8  || 8  || E2  (62)||                   ||
|| PGED1             || B0  (16)|| 9  || 9  || E1  (61)||                   ||
||                   || B6  (17)|| 10 || 10 || E0  (60)||                   ||
||                   || B7  (18)|| 11 || 11 || F1  (59)||                   ||
|| U5RX              || B8  (21)|| 12 || 12 || F0  (58)||                   ||
||                   || B9  (22)|| 13 || 13 || D7  (55)||                   ||
|| TMS               || B10 (23)|| 14 || 14 || D6  (54)||                   ||
|| TDO               || B11 (24)|| 15 || 15 || D5  (53)||                   ||
|| TCK               || B12 (27)|| 16 || 16 || D4  (52)||                   ||
|| TDI               || B13 (28)|| 17 || 17 || D3  (51)|| U1TX, SDO3, SCL3  ||
|| U5TX, SCK4        || B14 (29)|| 18 || 18 || D2  (50)|| U1RX, SDI3, SDA3  ||
||                   || B15 (30)|| 19 || 19 || D1  (49)|| U4TX, SCK3        ||
|| U2RX, SDI4, SDA5  || F4  (31)|| 20 || 20 || C14 (48)||                   ||
|| U2TX, SDO4, SCL5  || F5  (32)|| 21 || 21 || C13 (47)||                   ||
||                   || F3  (33)|| 22 || 22 || D0  (46)|| INT0              ||
|| +5V               || 5v      || 23 || 23 || D11 (45)|| INT4              ||
|| +3.3V             || 3.3v    || 24 || 24 || D10 (44)|| SCL1, INT3        ||
|| GND               || GND     || 25 || 25 || D9  (43)|| U4RX, SDA1, INT2  ||
|| GND               || GND     || 26 || 26 || D8  (42)|| INT1, RTCC        ||

= UART and SPI pins =
|| *UART* || *SPI*|| *PIC32*  || *Connector* ||
||  U1RX  || SDI3 || D2 (50)  || J2-18       ||
||  U1TX  || SDO3 || D3 (51)  || J2-17       ||
||  U3RX  || SDI2 || G7 (5)   || J2-1        ||
||  U3TX  || SDO2 || G8 (6)   || J1-1        ||
||  U2RX  || SDI4 || F4 (31)  || J1-20       ||
||  U2TX  || SDO4 || F5 (32)  || J1-21       ||
||  U4RX  || --   || D9 (43)  || J2-25       ||
||  U4TX  || SCK3 || D1 (49)  || J2-19       ||
||  U6RX  || --   || G9 (8)   || J1-3        ||
||  U6TX  || SCK2 || G6 (4)   || J2-2        ||
||  U5RX  || --   || B8 (21)  || J1-12       ||
||  U5TX  || SCK4 || B14 (29) || J1-18       ||

= Extensions =

Eflightworks.net also has a MicroSD card Breakout Board, which can be used for RetroBSD.
List of connections:
|| *PIC32 DIP*|| *Signal*  || *SD/MMC board* ||
||  J2-16     || D4 - /CS  || 2 - CS         ||
||  J2-17     || D3 - SDO3 || 3 - DI         ||
||  J1-24     || +3.3V     || 4 - VCC        ||
||  J2-19     || D1 - SCK3 || 5 - CLK        ||
||J1-25, J1-26|| GND       || 6 - GND        ||
||  J2-18     || D2 - SDI3 || 7 - DO         ||

= Bootloader =
Bootloader is a small program, which resides in boot memory of microcontroller, and allows you to put your application into a main flash memory via USB cable.  No special programming adapter is needed.  Unfortunately, the board comes without bootloader, so first you will need to get any USB programmer for PIC32 to write a bootloader image to the device.  I use PICkit 2 adapter and [http://code.google.com/p/pic32prog/ pic32prog] utility.  A booloader image for DIP board could be downloaded here: [http://retrobsd.googlecode.com/svn/trunk/sys/pic32/dip/boot.hex]

There is a 5-contact row near b0-b6-b7 pins, with ICSP signals, needed for programmer.  To attach PICkit2 adapter, I use five male-to-male jumper wires, and connect them according to the following table.  Note: signals 4 and 5 are crosswise.
|| *PIC32 DIP*|| *Signal*  || *PICkit 2*     ||
|| 1 (near b0)|| /MCLR     || 1              ||
|| 2          || +3.3V     || 2              ||
|| 3          || GND       || 3              ||
|| 4          || PGC       || 5              ||
|| 5 (near b7)|| PGD       || 4              ||

After a bootloader is installed, you can use [http://code.google.com/p/pic32prog/ pic32prog] utility to write a kernel image (or any other application) to the board.  To enter bootloader mode, hold user button 1 (near e7) and press Reset button.  LEDs L1 and L2 will start blinking, indication a programming mode.  User region of Flash memory is 9d000000-9d07ffff (512 kbytes).  Application is started from address 9d000000.
