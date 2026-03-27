# Pin Assignment of FPGA Board

## Different Peripherals along with FPGA pin details

| Peripheral | Nexys4- DDR pin mapping      | Basys-3 board Pin mapping|
|------------|:------------------------------------:|:------------------:|
| LED (GPIO[8-15]       |  U16, U17, V17, R18, N14, J13, K15, H17  |U16 to V14(total 8 LEDs)|
| UART1_TX    |  Internally connected                  |Internally connected |
| UART1_RX    |  Internally connected                  |Internally connected|
|UART2_TX|JA[pin 1]| Same as Nexys4 DDR|
|UART2_RX|JA[pin 2]| Same as Nexys4 DDR|
|GPIO[0-7]|JB header, pin-1 to 4, and 7 to 10| Same as Nexys4 DDR|
|I2C0 SDA|JA [pin-3]| Same as Nexys4 DDR|
|I2C0 SCL| JA [pin-4]| Same as Nexys4 DDR|
|I2C1 SDA|JA [pin-7]|Same as Nexys4 DDR|
|I2C1 SCL| JA [pin-8]|Same as Nexys4 DDR|
|Soft SPI master(GPIO bit banging)| JB-1(sck), JB-2(mosi), JB-3(miso), JB-4(cs/ss)|same|
|Hardware SPI master| JC-1(ss/cs), JC-2(sck), JC-3(mosi), JC-4(miso)|same|
|7-seg display|Internally connected Disp-0 to 3| Same|
| BOOT_Enable| J15 (High=BOOT mode, Low=Execution mode)|V17|
|AES Crypto IP| Internally accessable via memory mapped registers|same|
| Hardware Timer-0, Timer-1|Internally accessable|same|
|CPU Reset| C12|U18|

<p>
For Nexys-4 DDR and Basys-3 board, which uses Artix-7 series FPGA, LEDS are active high and a total of 8 LEDs (GPIO-8 to 15) are connected. Refer to the table mentioned above. <p>

> [!IMPORTANT]
> For location of different pmod headers, check the manual of your board.