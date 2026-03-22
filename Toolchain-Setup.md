# Setting up toolchain and SDK and Prepare your FPGA board
## Toolchain Setup
1. Download pre-built Windows toolchain from [here](https://sysprogs.com/getfile/40/risc-v-gcc7.7.1.exe), and install it. While installing, select the option-add to path to add it to the Windows path so that it can be called from anywhere.
2. Install Python3 (if not installed) in your system. Also, install `pyserial` package by typing `pip install pyserial` in the terminal. This package is required to access the serial port of your PC to debug and to upload the firmware to board.
3. Optional: Install **VSCode** for editing and writing C code. Also, you can use any text editor such as notepad.
4. Clone the `krv32` git repo into your local machine.
5. Navigate to the `SDK` directory from your terminal. Whenever you are creating an application, make sure that it is present inside the `SDK` directory, the `Makefile` will not be able to find it for building.
6. Type `make clean` to clear all temporary packages. Typically, this is required if you have made some changes in libraries present inside `include` directory, otherwise, no need to run `make clean`.
7. Generate firmware by typing `make APP=filename`, do not type `.c`. extension in filename. For example, if your code name is `hello.c` then type `make APP=hello`. The `Makefile` will automatically build the firmware for you.
8. Upload the generated `firmware.hex` using UART using the process mentioned [here](https://github.com/charlie2951/krv32/wiki/Uploading-Hex-file).

