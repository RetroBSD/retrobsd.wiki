![Explorer16](https://raw.githubusercontent.com/wiki/RetroBSD/retrobsd/binaries/microchip-explorer16.jpg)

[Microchip Explorer 16](http://www.microchip.com/Developmenttools/ProductDetails.aspx?PartNO=DM240001)
development board with
[PIC32MX795F512L plug in module](http://www.microchip.com/DevelopmentTools/ProductDetails.aspx?PartNO=MA320003)
and
[daughter board for SD & MMC](http://www.microchip.com/DevelopmentTools/ProductDetails.aspx?PartNO=AC164122)
is capable to run the RetroBSD operating system.

# Signals

 CPU pin | Function  | Group | Type |PIM pin | Explorer16         | SD PICTail
---------|-----------|-------|------|--------|--------------------|-----------
    1    | RG15      | PORTG | I/O  |   69   |                    |
    2    | Vdd       | Power |      |    2   |                    |
    3    | PMD 5     | PMP   | I/O  |    3   |                    |
    3    | RE 5      | PORTE | I/O  |    3   |     LCD D5         |
    4    | PMD 6     | PMP   | I/O  |    4   |                    |
    4    | RE 6      | PORTE | I/O  |    4   |     LCD D6         |
    5    | PMD 7     | PMP   | I/O  |    5   |                    |
    5    | RE 7      | PORTE | I/O  |    5   |     LCD D7         |
    6    | RC 1      | PORTC | I/O  |    6   |                    |
    6    | T2CK      | TMR2  |  I   |    6   |                    |
    7    | RC 2      | PORTC | I/O  |    7   |                    |
    7    | T3CK      | TMR3  |  I   |    7   |                    |
    8    | RC 3      | PORTC | I/O  |    8   |                    |
    8    | T4CK      | TMR4  |  I   |    8   |                    |
    9    | RC 4      | PORTC | I/O  |  9, 54 |                    |
    9    | T5CK      | TMR5  |  I   |  9, 54 |                    |
    9    | SDI1      | SPI1  |  I   |  9, 54 |                    |SD card SDO (1)
   10    | CN8       | CN    |  I   |   10   |                    |
   10    | PMA 5     | PMP   |  O   |   10   |                    |
   10    | RG 6      | PORTG | I/O  |   10   |                    |
   10    | SCK2      | SPI2  | I/O  |   10   |   25LC256 SCK      |SD card SCK (2)
   11    | CN9       | CN    |  I   |   11   |                    |
   11    | PMA 4     | PMP   |  O   |   11   |                    |
   11    | RG 7      | PORTG | I/O  |   11   |                    |
   11    | SDI2      | SPI2  |  I   |   11   |   25LC256 SDO      |SD card SDO (2)
   12    | CN10      | CN    |  I   |   12   |                    |
   12    | PMA 3     | PMP   |  O   |   12   |                    |
   12    | RG 8      | PORTG | I/O  |   12   |                    |
   12    | SDO2      | SPI2  |  O   |   12   |   25LC256 SDI      |SD card SDI (2)
   13    | MCLR      | ICD   |  I   |   13   |                    |
   14    | CN11      | CN    |  I   |   14   |                    |
   14    | PMA 2     | PMP   |  O   |   14   |                    |
   14    | RG 9      | PORTG | I/O  |   14   |                    |
   14    | SS2       | SPI2  | I/O  |   14   |                    |
   15    | Vss       | Power |      |   15   |                    |
   16    | Vdd       | Power |      |   16   |                    |
   17    | RA 0      | PORTA | I/O  |   17   |      LED0          |
   17    | TMS       | JTAG  |  I   |   17   |                    |
   18    | INT1      | INT   |  I   | 18, 66 |                    |
   18    | RE 8      | PORTE | I/O  | 18, 66 |                    |
   19    | INT2      | INT   |  I   |   19   |                    |
   19    | RE 9      | PORTE | I/O  |   19   |                    |
   20    | AN 5      | AD    |  I   |   96   |                    |
   20    | C1IN+     | CP1   |  I   |   96   |                    |
   20    | CN7       | CN    |  I   |   96   |                    |
   20    | RB 5      | PORTB | I/O  |   96   |                    |
   21    | AN 4      | AD    |  I   |   21   |                    |
   21    | C1IN-     | CP1   |  I   |   21   |                    |
   21    | CN6       | CN    |  I   |   21   |                    |
   21    | RB 4      | PORTB | I/O  |   21   |   TC1047 Vout      |
   22    | AN 3      | AD    |  I   |   22   |                    |
   22    | C2IN+     | CP2   |  I   |   22   |                    |
   22    | CN5       | CN    |  I   |   22   |                    |
   22    | RB 3      | PORTB | I/O  |   22   |                    |
   23    | AN 2      | AD    |  I   |   20   |10K Potentiometer   |
   23    | C2IN-     | CP2   |  I   |   20   |                    |
   23    | CN4       | CN    |  I   |   20   |                    |
   23    | RB 2      | PORTB | I/O  |   20   |                    |
   23    | SS1       | SPI1  | I/O  |   20   |                    |
   24    | AN 1      | AD    |  I   |   24   |                    |
   24    | CN3       | CN    |  I   |   24   |                    |
   24    | PGC1      | ICD   | I/O  |   24   |                    |
   24    | RB 1      | PORTB | I/O  |   24   |                    |SD card CS (1)
   25    | AN 0      | AD    |  I   |   25   |                    |
   25    | CN2       | CN    |  I   |   25   |                    |
   25    | PGD1      | ICD   | I/O  |   25   |                    |
   25    | RB 0      | PORTB | I/O  |   25   | Via J10 to 97      |
   26    | AN 6      | AD    |  I   |   26   |                    |
   26    | OCFA      | OC    |  I   |   26   |                    |
   26    | PGC2      | ICD   | I/O  |   26   |                    |
   26    | RB 6      | PORTB | I/O  |   26   |                    |
   27    | AN 7      | AD    |  I   |   27   |                    |
   27    | PGD2      | ICD   | I/O  |   27   |                    |
   27    | RB 7      | PORTB | I/O  |   27   |                    |
   28    | PMA 7     | PMP   |  O   |   28   |                    |
   28    | RA 9      | PORTA | I/O  |   28   |                    |
   28    | VREF -    | AD    |  I   |   28   |                    |
   29    | PMA 6     | PMP   |  O   |   29   |                    |
   29    | RA10      | PORTA | I/O  |   29   |                    |
   29    | VREF+     | AD    |  I   |   29   |                    |
   30    | Avdd      | AD    |  P   |   30   |                    |
   31    | Avss      | AD    |  P   |   31   |                    |
   32    | AN 8      | AD    |  I   |   32   |                    |
   32    | C1OUT     | CP1   |  O   |   32   |                    |
   32    | RB 8      | PORTB | I/O  |   32   |                    |
   33    | AN 9      | AD    |  I   |   33   |                    |
   33    | C2OUT     | CP2   |  O   |   33   |                    |
   33    | RB 9      | PORTB | I/O  |   33   |                    |SD card CS (2)
   34    | AN10      | AD    |  I   |   34   |                    |
   34    | CVREF     | CP1/2 |  O   |   34   |                    |
   34    | PMA13     | PMP   |  O   |   34   |                    |
   34    | RB10      | PORTB | I/O  |   34   |                    |
   35    | AN11      | AD    |  I   |   35   |                    |
   35    | PMA12     | PMP   |  O   |   35   |                    |
   35    | RB11      | PORTB | I/O  |   35   |                    |
   36    | Vss       | Power |      |   36   |                    |
   37    | Vdd       | Power |      |   37   |                    |
   38    | RA 1      | PORTA | I/O  |   38   |      LED1          |
   38    | TCK       | JTAG  |  I   |   38   |      JTAG          |
   39    | BCLK2     | UART2 |  O   |   39   |                    |
   39    | RF13      | PORTF | I/O  |   39   |                    |
   39    | U2RTS     | UART2 |  O   |   39   |    RS232 RTS       |
   40    | RF12      | PORTF | I/O  |   40   |                    |
   40    | U2CTS     | UART2 |  I   |   40   |    RS232 CTS       |
   41    | AN12      | AD    |  I   |   41   |                    |
   41    | PMA11     | PMP   |  O   |   41   |                    |
   41    | RB12      | PORTB | I/O  |   41   | !SWAP SDI1/SDO1    |
   42    | AN13      | AD    |  I   |   42   |                    |
   42    | PMA10     | PMP   |  O   |   42   |                    |
   42    | RB13      | PORTB | I/O  |   42   | !SWAP RTS1/CTS1    |
   43    | AN14      | AD    |  I   |   43   |                    |
   43    | PMA 1/AH  | PMP   | I/O  |   43   |                    |
   43    | RB14      | PORTB | I/O  |   43   |  !SWAP TX1/RX1     |
   44    | AN15      | AD    |  I   |   44   |                    |
   44    | CN12      | CN    |  I   |   44   |                    |
   44    | OCFB      | OC    |  I   |   44   |                    |
   44    | PMA 0/AL  | PMP   | I/O  |   44   |                    |
   44    | RB15      | PORTB | I/O  |   44   |     LCD RS         |
   45    | Vss       | Power |      |   45   |                    |
   46    | Vdd       | Power |      |   46   |                    |
   47    | CN20      | CN    |  I   |   47   |                    |
   47    | RD14      | PORTD | I/O  |   47   |                    |
   47    | U1CTS     | UART1 |  I   |   47   |                    |
   48    | BCLK1     | UART1 |  O   |   48   |                    |
   48    | CN21      | CN    |  I   |   48   |                    |
   48    | RD15      | PORTD | I/O  |   48   |                    |
   48    | U1RTS     | UART1 |  O   |   48   |                    |
   49    | CN17      | CN    |  I   |   49   |                    |
   49    | PMA 9     | PMP   |  O   |   49   |                    |
   49    | RF 4      | PORTF | I/O  |   49   |                    |
   49    | U2RX      | UART2 |  I   |   49   |    RS232 RX        |
   50    | CN18      | CN    |  I   |   50   |                    |
   50    | PMA 8     | PMP   |  O   |   50   |                    |
   50    | RF 5      | PORTF | I/O  |   50   |                    |
   50    | U2TX      | UART2 |  O   |   50   |    RS232 TX        |
   51    | RF 3      | PORTF | I/O  |   95   |                    |
   51    | U1TX      | UART1 |  O   |   95   |                    |
   52    | RF 2      | PORTF | I/O  |   52   |                    |
   52    | U1RX      | UART1 |  I   |   52   |                    |
   53    | RF 8      | PORTF | I/O  |   51   |                    |
   54    | RF 7      | PORTF | I/O  |    1   |                    |
   55    | INT0      | INT   |  I   |   55   |                    |
   55    | RF 6      | PORTF | I/O  |   55   |                    |
   56    | RG 3      | PORTG | I/O  |   89   |                    |SD Card CD (2)
   56    | SDA1      | I2C1  | I/O  |   89   |                    |
   57    | RG 2      | PORTG | I/O  |   90   |                    |SD card WP (2)
   57    | SCL1      | I2C1  | I/O  |   90   |                    |
   58    | RA 2      | PORTA | I/O  |   58   |      LED2          |
   58    | SCL2      | I2C2  | I/O  |   58   |                    |
   59    | RA 3      | PORTA | I/O  |   59   |      LED3          |
   59    | SDA2      | I2C2  | I/O  |   59   |                    |
   60    | RA 4      | PORTA | I/O  |   60   |      LED4          |
   60    | TDI       | JTAG  |  I   |   60   |      JTAG          |
   61    | RA 5      | PORTA | I/O  |   61   |      LED5          |
   61    | TDO       | JTAG  |  O   |   61   |      JTAG          |
   62    | Vdd       | Power |      |   62   |                    |
   63    | CLKI      | OSC   |  I   |   63   |                    |
   63    | OSC1      | OSC   |  I   |   63   |   8 MHz XTAL       |
   63    | RC12      | PORTC | I/O  |   63   |                    |
   64    | CLKO      | OSC   |  O   |   64   |                    |
   64    | OSC2      | OSC   |  O   |   64   |   8 MHz XTAL       |
   64    | RC15      | PORTC | I/O  |   64   |                    |
   65    | Vss       | Power |      |   65   |                    |
   66    | INT3      | INT   |  I   |   57   |                    |
   66    | RA14      | PORTA | I/O  |   57   |                    |
   67    | INT4      | INT   |  I   | 67, 56 |                    |
   67    | RA15      | PORTA | I/O  | 67, 56 |                    |
   68    | IC1       | IC    |  I   |   68   |                    |
   68    | RD 8      | PORTD | I/O  |   68   |                    |
   68    | RTCC      | RTCC  |  O   |   68   |                    |
   69    | IC2       | IC    |  I   |   23   |                    |
   69    | RD 9      | PORTD | I/O  |   23   |                    |
   70    | IC3       | IC    |  I   | 70, 55 |                    |
   70    | PMA15/CS2 | PMP   |  O   | 70, 55 |                    |
   70    | RD10      | PORTD | I/O  | 70, 55 |                    |
   70    | SCK1      | SPI1  |  O   | 70, 55 |                    |SD card SCK (1)
   71    | IC4       | IC    |  I   |   71   |                    |
   71    | PMA14/CS1 | PMP   |  O   |   71   |                    |
   71    | RD11      | PORTD | I/O  |   71   |                    |
   72    | OC1       | OC    |  O   | 72, 53 |                    |
   72    | RD 0      | PORTD | I/O  | 72, 53 |                    |
   72    | SDO1      | SPI1  |  O   | 72, 53 |                    |SD card SDI (1)
   73    | CN1       | CN    |  I   |   73   |                    |
   73    | RC13      | PORTC | I/O  |   73   |                    |
   73    | SOSCI     | OSC   |  I   |   73   |32kHz Oscillator    |
   74    | CN0       | CN    |  I   |   74   |                    |
   74    | RC14      | PORTC | I/O  |   74   |                    |
   74    | SOSCO     | OSC   |  O   |   74   |32kHz Oscillator    |
   74    | T1CK      | TMR1  |  I   |   74   |                    |
   75    | Vss       | Power |      |   75   |                    |
   76    | OC2       | OC    |  O   |   76   |                    |
   76    | RD 1      | PORTD | I/O  |   76   |                    |
   77    | OC3       | OC    |  O   |   77   |                    |
   77    | RD 2      | PORTD | I/O  |   77   |                    |
   78    | OC4       | OC    |  O   |   78   |                    |
   78    | RD 3      | PORTD | I/O  |   78   |                    |
   79    | IC5       | IC    |  I   |   79   |                    |
   79    | PMD12     | PMP   |      |   79   |                    |
   79    | RD12      | PORTD | I/O  |   79   |   25LC256 CS       |
   80    | CN19      | CN    |  I   |   80   |                    |
   80    | PMD13     | PMP   |      |   80   |                    |
   80    | RD13      | PORTD | I/O  |   80   |Rightmost button S4 |
   81    | CN13      | CN    |  I   |   81   |                    |
   81    | OC5       | OC    |  O   |   81   |                    |
   81    | PMWR ENB  | PMP   |  O   |   81   |      LCD E         |
   81    | RD 4      | PORTD | I/O  |   81   |                    |
   82    | CN14      | CN    |  I   |   82   |                    |
   82    | PMRD R/W  | PMP   |  O   |   82   |     LCD R/W        |
   82    | RD 5      | PORTD | I/O  |   82   |                    |
   83    | CN15      | CN    |  I   |   83   |                    |
   83    | PMD14     | PMP   |      |   83   |                    |
   83    | RD 6      | PORTD | I/O  |   83   |Leftmost button S3  |
   84    | CN16      | CN    |  I   |   84   |                    |
   84    | PMD15     | PMP   |      |   84   |                    |
   84    | RD 7      | PORTD | I/O  |   84   |  2nd button S6     |
   86    | ENVREG    | Power |  I   |   86   |                    |
   87    | PMD11     | PMP   |      |   87   |                    |
   87    | RF 0      | PORTF | I/O  |   87   |                    |SD card CD (1)
   88    | PMD10     | PMP   |      |   88   |                    |
   88    | RF 1      | PORTF | I/O  |   88   |                    |SD Card WP (1)
   89    | PMD 9     | PMP   |      |   --   |                    |
   89    | RG 1      | PORTG | I/O  |   --   |                    |
   90    | PMD 8     | PMP   |      |   --   |                    |
   90    | RG 0      | PORTG | I/O  |   --   |                    |
   91    | RA 6      | PORTA | I/O  |   91   |      LED6          |
   91    | TRCLK     | Trace |  O   |   91   |      Trace         |
   92    | RA 7      | PORTA | I/O  |   92   |LED7 + 3rd button S5|
   92    | TRD3      | Trace |  O   |   92   |      Trace         |
   93    | PMD 0     | PMP   | I/O  |   93   |                    |
   93    | RE 0      | PORTE | I/O  |   93   |     LCD D0         |
   94    | PMD 1     | PMP   | I/O  |   94   |                    |
   94    | RE 1      | PORTE | I/O  |   94   |     LCD D1         |
   95    | RG14      | PORTG | I/O  |   --   |                    |
   95    | TRD2      | Trace |  O   |   --   |      Trace         |
   96    | RG12      | PORTG | I/O  |   --   |                    |
   96    | TRD1      | Trace |  O   |   --   |      Trace         |
   97    | RG13      | PORTG | I/O  |   97   | Via J10 to 25      |
   97    | TRD0      | Trace |  O   |   97   |      Trace         |
   98    | PMD 2     | PMP   | I/O  |   98   |                    |
   98    | RE 2      | PORTE | I/O  |   98   |     LCD D2         |
   99    | PMD 3     | PMP   | I/O  |   99   |                    |
   99    | RE 3      | PORTE | I/O  |   99   |     LCD D3         |
   100   | PMD 4     | PMP   | I/O  |   100  |                    |
   100   | RE 4      | PORTE | I/O  |   100  |     LCD D4         |
