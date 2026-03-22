# SoC Top Module

```verilog
module top(
    input reset, clk, //control signals
    input boot_en, //boot enable pin
    input uart0_rx, //uart0-rx
    output uart0_tx, //uart0-tx
    input uart1_rx,//uart1-rx
    output uart1_tx, //uart1-tx
    inout [15:0] gpio, //16 bit gpio(8 fixed to on board LEDs)
    inout i2c0_sda,//pins for i2c0(SDA)
    inout i2c0_scl,//pins for i2c0(SCL)
    inout i2c1_sda,//pins for i2c1(SDA)
    inout i2c1_scl, //pins for i21(SCL)
   //7-seg display port
    output [3:0] an,
    output [7:0] seg,
   //SPI master ports
    output wire SS,
    output wire SCK,
    output wire MOSI,
    input  wire MISO
    );
```