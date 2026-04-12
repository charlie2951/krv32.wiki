# Process of Uploading Application firmware to board 

**Steps:**
1. Make the `BOOT` switch `HIGH` to enable boot mode(slide switch: J15 of Nexys4 and V17 for Basys-3 board located at the extreme right side ).
2. Reset the board by pressing `Reset` button (C12 for Nexys-4 and U18 for Basys-3, C2 for Arty A7).
3. The 7-segment display should show `boot` (Not applicable for Arty A7) and all 8 LEDs (4 LEDs for Arty A7) will glow. Now the board is ready to accept `hex` file via UART.
4. Identify the COM port number of your PC. Generally, it is `COMxx` for Windows and `ttyUSBx` format for Linux. For Windows, see the Device Manager to locate the name of COM port.
5. Open a terminal and navigate to the `SDK` directory. 
6. Type `python3 boot.py COM5 firmware.hex` and press enter, here `COM5` is my COM port number, replace it with your own. Now the uploading is going on, you can see the status on the terminal, and also see that the UART LEDs are blinking. 
7. After successful uploading, the 7-segment display will show `DONE` message (Only on Nexys4 and Basys3), and all on-board LEDs will be OFF.
8. Make the `BOOT` switch to `Low` position and `Reset` the board to execute your application.
9. If you have written any code that will print something on the serial monitor, then open any serial terminal app such as `PUTTY` or `Tera Term` to see the console output coming from the system UART. Make sure that you have configured `PUTTY` or `Tera Term` at a baud rate of `115200`. Instead of using these terminal apps, you can also use the script `read_serial.py` available inside `SDK` to see the serial terminal output. Type `python3 read_serial.py COMxx` to see the serial terminal output. This script is already configured to `115200` baud as per the requirement.

>[!TIP]
> Starting from Version-5, you can directly build and upload firmware using a single command `make clean` followed by `make upload APP=appname PORT=COMxx`. Make sure that `BOOT` mode is enabled to upload firmware.

>[!NOTE]
> For the boards with flash-supported MCS,  the application firmware is uploaded and stored in Flash memory (`Macronix and Spansion flash supported only`), and will not be erased. When the board is powered on, the built-in bootloader will copy the firmware from Flash to BRAM, and execution will start. For non-flash-supported MCS, the uploader script will load the application directly into BRAM, and execution will start after the board is reset. In that case, after powering off, the application firmware will be erased.