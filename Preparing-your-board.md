# This tutorial shows how to prepare your board to Flash the KRV-32 soft-ip into your FPGA's FLash memory.

**Prerequisite:** Vivado or Vivado lab edition (higher than 2018 recommended) installed in your PC. This is required for the 1st time. Once you have uploaded the configuration file, Vivado is no longer required.

**Download the previously built `MCS` file from the repo. It is located inside the `mcs` directory. Also, you can build your own `MCS` file (not recommended for beginners and required if you have changed the RTL code).**

## Steps for writing MCS file into FPGA Board's Flash memory (Tested on Nexys4-DDR and Basys-3 board with Vivado 2024.2)
1. Open Vivado GUI and Open Hardware manager after connecting the board to pc.
   <img width="605" height="380" alt="image" src="https://github.com/user-attachments/assets/0b190e41-a44a-4e24-8d88-d8b7e99a4878" />
2. Click on `open-target` followed by `Auto-connect`.
3. Select the `Add configuration memory device` after right click on device `xc7a100t_0` as shown in figure below. Follow same method for Basys-3 board. Here part name will be different (xc7a35t) <p>
   <img width="412" height="383" alt="image" src="https://github.com/user-attachments/assets/c844924d-fe56-44e1-8b89-3b8aafaf8081" />
   
4. Select the proper flash part as shown below. This may vary from board to board, even with same board with different version. Check your product manual carefully.<p>
   <img width="764" height="367" alt="image" src="https://github.com/user-attachments/assets/d031add0-1a5e-40be-a11d-b3b5ad2fb8f8" />
   <p></p>
For Basys-3 board, follow this <p>
<img width="595" height="364" alt="basys" src="https://github.com/user-attachments/assets/a8646c4f-b8ee-49e1-b926-2f1c89323345" />

6. Browse and select the MCS file which should be inside `impl_1` folder of project dir. Program the flash.

   <img width="324" height="440" alt="image" src="https://github.com/user-attachments/assets/c6484a6b-ecd4-4cea-ad51-a3d68b55cc4e" />


