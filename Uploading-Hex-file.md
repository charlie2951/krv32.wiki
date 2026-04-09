# Process of Uploading Hex file to board BRAM

Steps:
1. Make the `BOOT` switch `HIGH` to enable boot mode(slide switch: J15 of Nexys4 and V17 for Basys-3 board located at the extreme right side ).
2. Reset the board by pressing `Reset` button (C12 for Nexys-4 and U18 for Basys-3).
3. The 7-segment display should show `boot` and all 8 LEDs will glow. Now the board is ready to accept `hex` file via UART.
4. Identify the COM port number of your PC. Generally, it is `COMxx` for Windows and `ttyUSBx` format for linux. For windows, see the device manager to locate the name of COM port.
5. Open a terminal and navigate to the `SDK` directory. 
6. Type `python3 boot.py COM5 firmware.hex` and press enter, here `COM5` is my COM port number, replace it with your own. Now the uploading is going on, you can see the status on the terminal and also see the UART LEDs are blinking. 
7. After successful uploading, the 7-segment display will show `done` message, and all on-board LEDs will be OFF.
8. Make the `BOOT` switch to `Low` position and `Reset` the board to execute your application.
9. If you have written any code that will print something on serial monitor, then open any serial terminal app such as `PUTTY` or `Tera Term` to see the console output coming from system UART. Make sure that you have configured `PUTTY` or `Tera Term` at a baud rate of `115200`. Instead of using these terminal apps, you can also use the script `read_serial.py` available inside `SDK` to see the serial terminal output. Type `python3 read_serial.py COMxx` to see the serial terminal output. This script is already configured to `115200` baud as per the requirement.

**Note:** In this current version of KRV-32, the **user programme** is uploaded to BRAM (except Basys3 board with `basys3_flash.mcs`), and if you power off the hardware, the program will be lost. You have to upload the hex file again. In future versions, we have a plan to store the user code in the `Flash` non-volatile segment. However, the entire IP of KRV-32 is stored in Flash, and it will remain intact even after powering off. Only the user-uploaded code will be erased after power off.<p>

>[!NOTE]
> For `Basys3` board with `basys3_flash.mcs` configuration file, the firmware is uploaded and stored in Flash memory (`Macronix flash supported only`), and will not be erased. When the board is powered on, the in-built bootloader will copy the firmware from Flash to BRAM and execution will start.