## Steps for Building KRV-32 SoC for other Xilinx FPGA

If you don't have Nexys-4 DDR or Basys-3 board, you can try building KRV-32 SoC for other Xilinx FPGA. Steps are mentioned below:

1. Download your board XDC file from the official [Digilent GitHub repo](https://github.com/digilent/digilent-xdc)
2. **(Important)** Refer to Nexys-4 DDR / Basys-3 XDC file available inside `src` directory and try to map the pins of PMOD headers (JA, JB, JC, etc.) with your board's pin. Also include the line:

```
set_property CONFIG_MODE SPIx4 [current_design]
## SPI configuration mode options for QSPI boot, can be used for all designs
set_property BITSTREAM.GENERAL.COMPRESS TRUE [current_design]
set_property BITSTREAM.CONFIG.CONFIGRATE 33 [current_design]

```
Make sure that you have included these lines to your `xdc` file
```
set_property PULLUP true [get_ports { i2c0_sda }];
set_property PULLUP true [get_ports { i2c0_scl }];
set_property PULLUP true [get_ports { i2c1_sda }];
set_property PULLUP true [get_ports { i2c1_scl }];

```

3. Create a copy of `build_nexys4ddr.tcl` and rename it as per your board.
4. Update the project name in the line `set PROJECT_NAME "krv32_soc_basys3"` with your board name.
5. Update the `xdc` file name with your board's `xdc` file name here: `set SDC_FILE_PATH "./src/Basys-3-Master.xdc"`
6. Update the FPGA part number if you are using a different FPGA `set DEVICE_PART "xc7a35tcpg236-1"`. By selecting wrong part, you may get `mcs` but your device will not support it.
7. Create a new top module by copying and renaming it as per your board.
8. Remove i/o pins from top in case you are unable to map. In the maximum case, you might have a problem with mapping on board LEDs and 7-segment displays. For example, your board does not have 7-seg display. Then disable 7-seg ip in top module and disable it's port from pin definitions in i/o ports. In the same way, if your board does not have 8 LEDs, assign as much as you can and assign other pins to any PMOD header pin that is available and not mapped (such as JD), or you can even assign some free push button or slide switches. In that case, it will act as input only.
9. Include the top module in your project `$RTL_DIR/top_basys3.v \` , replace the file name with your top module. Make sure that your `top_boardname.v` file is inside `RTL` dir.
11. If you have a different `clock` speed rather than 100MHz, edit the following line and put correct time period, for 100Mhz, T=10ns. For example, if your board has 50MHz clock then T=20 and put `-waveform {0 10}`

```
## Clock signal
create_clock -period 10.000 -name my_clk -waveform {0.000 5.000} -add [get_ports clk]
```
12. Update `uart_tx.v`, `uart_rx.v` , `uart1_tx.v`, `uart1_rx.v` file in `parameter CLK_FRE = 100,  //clock frequency(Mhz)` line 
13. Check your `Reset` signal. It must be active low. If your board has a dedicated `Reset` button, which provides active low Reset such as Nexys-4 DDR C12 pin, connect it to that, otherwise assign the reset to any active high push button and follow the tricks to convert to active low. For example, Basys-3 does not have active low reset. Then the `Reset` input is converted to active low `rst` using the following way in verilog and the same `rst` signal is applied to all ip. If your board has active low reset, then take the name `rst` in input port and ignore the below mentioned trick. Follow Nexys-4 DDR top module for details.

```
//converting active high reset to active low
wire rst;
assign rst = !reset;

```
13. After generating `mcs`, upload the `mcs` using the instructions given [here](https://github.com/charlie2951/krv32/wiki/Preparing-your-board). Make sure that you are using the correct Flash manufacturer and size. Refer to your board manual to get which flash is available in your board.
14. Still, if you are unable to build, then you can mention it in `issue` section with detailed error messages. 


