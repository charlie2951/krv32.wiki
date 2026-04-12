# This tutorial shows how to prepare your board to flash the KRV-32 soft IP into your FPGA's Flash memory.

**Prerequisite:** Vivado or Vivado lab edition (higher than 2018 recommended) installed on your PC. This is required for the 1st time. Once you have uploaded the configuration file, Vivado is no longer required.

**Download the previously built `MCS` file from the repo. It is located inside the `mcs` directory. Also, you can build your own `MCS` file (not recommended for beginners and required if you have changed the RTL code).**
>[!IMPORTANT]
> After MCS file flashing is completed, exit Vivado, switch off the board power, or unplug the USB cable. Then power it on again. This is required to load the configuration from flash.

## Steps for writing MCS file into FPGA Board's Flash memory (Tested on Nexys4-DDR, Basys-3 and Arty A7 board with Vivado 2024.2)
1. Open Vivado GUI and Open Hardware Manager after connecting the board to pc.
   <img width="605" height="380" alt="image" src="https://github.com/user-attachments/assets/0b190e41-a44a-4e24-8d88-d8b7e99a4878" />
2. Click on `open-target` followed by `Auto-connect`.
3. Select the `Add configuration memory device` after right-clicking on the device `xc7a100t_0` as shown in the figure below. Follow the same method for the Basys-3 board. Here, the part name will be different (xc7a35t) <p>
   <img width="412" height="383" alt="image" src="https://github.com/user-attachments/assets/c844924d-fe56-44e1-8b89-3b8aafaf8081" />
   
4. Select the proper flash part as shown below (for Nexys4 DDR and Arty A7, they use the same Spansion(Infineon) flash in general). This may vary from board to board, even with the same board with a different version. Check your product manual carefully.<p>

<img width="764" height="367" alt="image" src="https://github.com/user-attachments/assets/d031add0-1a5e-40be-a11d-b3b5ad2fb8f8" />
<p></p>

For Basys-3 board, (it uses Macronix flash) follow this <p>
<img width="595" height="364" alt="basys" src="https://github.com/user-attachments/assets/a8646c4f-b8ee-49e1-b926-2f1c89323345" />

6. Browse and select the MCS file, which should be inside the `impl_1` folder of the project dir (if build from source) or from your download location. Program the flash.

   <img width="324" height="440" alt="image" src="https://github.com/user-attachments/assets/c6484a6b-ecd4-4cea-ad51-a3d68b55cc4e" />

>[!NOTE]
> After `MCS` file flashing is completed, exit Vivado, switch off the board power, or unplug the USB cable. Then power it on again. This is required to load the configuration from flash.
> Now your board is ready to accept Hex files of the application via the bootloader.
> If your board has different flash memory, then you can't run this Version-5 SoC of KRV-32.  You can use previous version (Version 3 or 4), which does not have flash support for storing user code. It will be loaded and executed from BRAM and hence volatile in nature (erased after power off). In most of the boards, these flash memories are used and hence adapted in this work.