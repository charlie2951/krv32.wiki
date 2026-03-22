## Porting KRV-32 SoC to non-AMD FPGA
If you dont have Xilinx FPGA, then also you can port KRV-32 SoC to your FPGA if logic capability permits. Typical logic utilization on Xc7a37t (Basys-3 board uses it) is shown below: <p>
| Site Type | Used | Fixed | Prohibited | Available | Util% |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Slice LUTs* | 1882 | 0 | 0 | 20800 | 9.05 |
| LUT as Logic | 1882 | 0 | 0 | 20800 | 9.05 |
| LUT as Memory | 0 | 0 | 0 | 9600 | 0.00 |
| Slice Registers | 1435 | 0 | 0 | 41600 | 3.45 |
| Register as Flip Flop | 1371 | 0 | 0 | 41600 | 3.30 |
| Register as Latch | 64 | 0 | 0 | 41600 | 0.15 |
| F7 Muxes | 0 | 0 | 0 | 16300 | 0.00 |
| F8 Muxes | 0 | 0 | 0 | 8150 | 0.00 | 

**RAM Utilization:** <p>
| Site Type | Used | Fixed | Prohibited | Available | Util% |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Block RAM Tile | 5 | 0 | 0 | 50 | 10.00 |
| RAMB36/FIFO* | 4 | 0 | 0 | 50 | 8.00 |
| RAMB36E1 only | 4 | | | | |
| RAMB18 | 2 | 0 | 0 | 100 | 2.00 |
| RAMB18E1 only | 2 | | | | |

Add all `RTL` and `MEM` files into your project and build it. Use your own constraint file compatible with your FPGA. If logic capacity exceeds, you can try disabling some IPs such as I2C, Timer etc to save hardware. Tentative steps are suggested below:<p>
1. To do that, open the `top_nexys4ddr.v` or `top_basys3.v` file, create a copy of your own, and comment out some IPs as shown below.
```verilog
//Instantiate sub modules
// Mapping CPU
  cpu cpu0(
        .rst(!rst), .clk(clk),
        .boot_en(boot_en),
        .mem_rdata(cpu_rdata),
        .mem_addr(addr),
        .cycle(),
        .mem_rstrb(rstrb),
        .mem_wdata(mem_wdata),
        .mem_wstrb(wr_strobe)
      );

//Mapping Program memory
  progmem mem0(
            .rst(!rst), .clk(clk),
            .addr(addr),
            .data_in(mem_wdata),
            .rd_strobe(rstrb & isMEM),
            .wr_strobe(wr_strobe & {4{isMEM}}),
            .data_out(mem_rdata)
          );

//mapping uart0 wrapper gpio regs
uart0_wrapper uart0_mem_map(.rst(!rst), .clk(clk),
                .addr(addr),
                .data_in(mem_wdata),
                .rd_strobe(rstrb ),
                .wr_strobe(wr_strobe),
                .data_out(uart0_data),
                .uart_tx(uart0_tx),
                .uart_rx(uart0_rx)
                );

/* disabled uart-1
//mapping uart1 wrapper gpio regs
uart1_wrapper uart1_mem_map(.rst(!rst), .clk(clk),
                .addr(addr),
                .data_in(mem_wdata),
                .rd_strobe(rstrb ),
                .wr_strobe(wr_strobe),
                .data_out(uart1_data),
                .uart_tx(uart1_tx),
                .uart_rx(uart1_rx)
                );
*/
/* disabled crypto
//Mapping with Crypto wrapper
CRYPTO_GPIO crypto_0(
.rst(rst), .clk(clk),
                .addr(addr),
                .data_in(mem_wdata),
                .rd_strobe(rstrb ),
                .wr_strobe(wr_strobe),
                .data_out(crypto_data)
                
);  
*/
// Instantiate Boot loader memory
bootmem boot_0(
.clk(clk),
.rst(!rst),
.addr(addr),
.rd_strobe(rstrb & isBOOT),
.data_out(boot_rdata),
.data_in(mem_wdata),
.wr_strobe(wr_strobe & {4{isBOOT}})
);

//GPIO controller
gpio_controller gpio_0(
.clk(clk),
.rst_n(!rst),
.addr(addr),
.rd_strobe(rstrb & isGPIO),
.data_out(gpio_rdata),
.data_in(mem_wdata),
.wr_strobe(wr_strobe & {4{isGPIO}}),
.gpio_pins(gpio) //16 gpio
);

//timer0
timer0_mmio timer0(
.rst_n(rst), .clk(clk),
.addr(addr),
.data_in(mem_wdata),
.data_out(timer0_rdata),
.rd_strobe(rstrb),
.wr_strobe(wr_strobe)

);
/* disabled timer1
//Timer1 mapping
//timer1
timer1_mmio timer1(
.rst_n(rst), .clk(clk),
.addr(addr),
.data_in(mem_wdata),
.data_out(timer1_rdata),
.rd_strobe(rstrb),
.wr_strobe(wr_strobe)

);
*/
//I2C master-0 mmio wrapper
i2c_master0_mmio i2c0(
.clk(clk),
.rst_n(rst),
.addr(addr),
.din(mem_wdata),
.dout(i2c0_rdata),
.rd_strb(rstrb),
.wr_strb(wr_strobe),
.i2c_sda(i2c0_sda),
.i2c_scl(i2c0_scl)
);
/* disabled I2C1 IP
//I2C master-1 mmio wrapper
i2c_master1_mmio i2c1(
.clk(clk),
.rst_n(rst),
.addr(addr),
.din(mem_wdata),
.dout(i2c1_rdata),
.rd_strb(rstrb),
.wr_strb(wr_strobe),
.i2c_sda(i2c1_sda),
.i2c_scl(i2c1_scl)
);
*/
/* disabled 7 seg IP
//7 seg display controller
seven_seg_mmio seg0 (
    .clk(clk),      
    .resetn(rst),   
    // MMIO Interface (Base: 0x11000000)
    .addr(addr),
    .data_in(mem_wdata),
    .data_out(segment_data),
    .rstrb(rstrb),
    .wstrb(wr_strobe),
    // Physical Pins
    .an(an),       
    .seg(seg)       
);
*/
// SPI-0 Master w25q flash interface
riscv_spi_wrapper spi0(
.clk(clk),
.reset(!rst),
.addr(addr),
.data_in(mem_wdata),
.data_out(SPI0_DATA),
.rd_strobe(rstrb),
.wr_strobe(wr_strobe),
.spi_cs_n(SS),
.sclk(SCK),
.mosi(MOSI),
.miso(MISO)
);

```
2. Then remove the extra ports associated to `port definitions in top module`. Also remove these ports from your constraint file, otherwise during place and route stage you will get error.<p>

```verilog
module top(
    input reset, clk, //control signals
    input boot_en, //boot enable pin
    input uart0_rx, //uart0-rx
    output uart0_tx, //uart0-tx
   // input uart1_rx,//uart1-rx
  //  output uart1_tx, //uart1-tx
    inout [15:0] gpio, //16 bit gpio
    inout i2c0_sda,//pins for i2c0(SDA)
    inout i2c0_scl,//pins for i2c0(SCL)
  //  inout i2c1_sda,//pins for i2c1(SDA)
  //  inout i2c1_scl, //pins for i21(SCL)
  //  output [3:0] an,
  //  output [7:0] seg,
   //SPI master ports
    output wire SS,
    output wire SCK,
    output wire MOSI,
    input  wire MISO
    );

```

3. Check how to write bitstream into flash so that after power on, the bitstream will be loaded from flash, otherwise you will have to work with RAM version, which we generally did during regular lab experiments.<p>
4. After flashing or in RAM mode, enable BOOT mode, open a serial monitor and see whether bootloader message is displayed or not. If it display bootloader version and copyright information, then you have successfully ported it!<p>

>[!IMPORTANT]
>If your board has a different clock frequency than 100MHz, some IPs will not work perfectly, such as the UART. To change the clock speed to match your board frequency, use the following tips <p>
💡 **Tips:**<p>
Open `uart_tx.v`, `uart_rx.v`, `uart1_tx.v` and `uart1_rx.v` and change the clock speed to your board clock frequency as shown below <p>

```
parameter CLK_FRE = 100,      //clock frequency(Mhz)
```
Now, your UART should work. <p>
Similarly in `timer.c`, you need to change the following function to get an accurate delay<p>

```c
void timer_delay_us(Timer_TypeDef *timer, uint32_t val) {
    uint32_t counts = (val << 6) + (val << 5) + (val << 2);
    timer_set_value(timer, counts);
    timer_init(timer, 0);
    timer_start(timer);
    while(timer_status(timer) == 0); 
}
```
For clock freq=100MHz, time period=10ns, so to generate a delay of 1usec, the multiplication factor should be 100. That is implemented using bit shifting, avoiding heavy multiplication (RV32I does not have a multiplier; repeated addition will take place). For new clock frequency, find out what the multiplication factor should be and implement it for the same to get accurate delay. Change this line `uint32_t counts = (val << 6) + (val << 5) + (val << 2);` to update the `counts` value.