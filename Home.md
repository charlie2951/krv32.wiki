![](https://komarev.com/ghpvc/?username=charlie2951&color=brightgreen) 
# Welcome to the krv32 wiki!
# A subset of RISC-V architecture (RV32I) SoC implementation for FPGA 
A tiny version of `RISC-V` for low-resource FPGA developed by the **Integrated System Design lab, School of Electronics, KIIT University** <p>
**Objective**
The main objective of this project is to prototype a RISC-V 32-bit CPU with an **RV32 base integer (RV32I) instruction set**. The CPU is implemented in Verilog HDL from scratch, and the RV32I instruction set is implemented. The code is compatible with the GNU RISC-V toolchain (both assembler and compiler).
## Features of KRV-32 soft IP SOC
1. Supports RISC-V RV-32I extension
2. Compatible with GNU toolchain
3. Soft-IP, configurable as per your FPGA
4. On-board LEDS can be interfaced using the C SDK
5. Fully functional UART Transmitter and Receiver (currently supports 115200 baud rate only), one for debug and another for sensor interfacing
6. Python script for firmware UPLOADER support (does not need to generate bitstream every time while changing application code)
7. Two dedicated hardware I2C master controllers support both slow and fast modes for sensor interfacing.
8. Hardware and bit-banging Soft SPI library to access SPI peripherals and flash memory(single SPI supported only).
9. Dedicated hardware IP for onboard 7-segment display.
10. Crypto core based on 32-bit AES, both encryption and decryption
11. Hardware timer and free-running counter for generating an accurate delay
12. Tested in Artix-7 series FPGA embedded in Digilent Nexys-4 DDR and Basys-3 board
13. Timing violations are fixed at 100MHz.
14. SDK with customized `Makefile` and a variety of drivers for sensor interfacing
15. Several example demos have been provided
   <p></p>

**Explore the source code in [GitHub repo of KRV-32.](https://github.com/charlie2951/krv32)**

_**This wiki site is under development**_