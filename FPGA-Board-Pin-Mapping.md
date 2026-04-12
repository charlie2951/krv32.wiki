# Pin Assignment of FPGA Board

## Different Peripherals along with FPGA pin mapping details

| Peripheral | Nexys4- DDR     | Basys-3 |Arty-A7|
|------------|:------------------------------------:|:------------------:|:-------:|
| Onboard LED |  GPIO8-15<p>U16, U17, V17, R18,<p> N14, J13, K15, H17  |U16 to V14<p>(total 8 LEDs)|GPIO12-15<p>H5 to T10<p> Total 4 LEDs|
| UART1_TX    |  Internally connected                  |Same|Same|
| UART1_RX    |  Internally connected                  |Same|Same|
|UART2_TX|JA[pin 1]| Same | Same|
|UART2_RX|JA[pin 2]| Same |Same|
|GPIO[0-7]|JB header, pin-1 to 4,<p> and 7 to 10| Same|Same|
|GPIO[8-11]|LEDs|LEDs|JA[7]-JA[10]|
|I2C0 SDA|JA [pin-3]| Same |Same|
|I2C0 SCL| JA [pin-4]| Same |Same|
|I2C1 SDA|JA [pin-7]|Same|Chipkit shield<p> SCL|
|I2C1 SCL| JA [pin-8]|Same |Chipkit shield<p> SDA|
|Soft SPI master<p>(GPIO bit banging)| JB-1(sck), JB-2(mosi), <p>JB-3(miso), JB-4(cs/ss)|same|same|
|Hardware <p> SPI master| JC-1(ss/cs), JC-2(sck), <p>JC-3(mosi), JC-4(miso)|same|Chipkit SPI<p>(see board manual)|
|7-seg <p>display|Internally connected Disp-0 to 3| Same|Not<p>available|
| BOOT_Enable<p>(High=BOOT mode,<p> Low=Execution mode)| J15 |V17|SW0(A8)|
|AES <p>Crypto IP| Internally accessable<p> via memory mapped registers|same|same|
| Hardware <p>Timer-0,1|Internally accessable|same|same|
|CPU Reset| C12|U18|RESET(C2)|

<p>
For Nexys-4 DDR and Basys-3 board, which uses Artix-7 series FPGA, LEDS are active high and a total of 8 LEDs (GPIO-8 to 15) are connected. Refer to the table mentioned above. For Arty-A7 board, only 4 LEDs are mapped to GPIO-12 to GPIO-15 <p>

> [!IMPORTANT]
> For the location of different pmod headers, check the manual of your board.