# Building `MCS` file from source

> [!NOTE]
> In general, the updated pre-build `.mcs` file is distributed and available inside `mcs` directory. If you have changed any RTL source or constraint file, or decided to re-generate `MCS` file for experimental purposes, then you need to build the project. A dedicated TCL script is provided in `src` directory to automate the task.

## Steps to build the Vivado project (Tested on Vivado 2024.2)
1. Clone the repo.
2. For Windows users, open Vivado TCL prompt and navigate to the cloned directory inside which the `TCL` script file `build_nexys4ddr.tcl` for `Nexys-4 DDR` board and `build_basys3.tcl` and `build_basys3_flash.tcl` for `Basys-3` board is present. For example, use the following as a reference. Type the following to change the directory to cloned repo (check path on your pc. Also, in TCL script, the slashes are opposite to the Windows system) `C:\Users\subir\Downloads\krv32-4.0\krv32-4.0`. For Linux user, you can open the shell inside the cloned repo directory.
3. Source the configuration `TCL`  script by typing `source build_<board_name>.tcl`. Everything will be automatically compiled and synthesis and implementation followed by bit file and MCS file generation will takes place. If you already have a project in the same name or you are building the project for 2nd time, **run the script 2 times** . For the 1st time, it will delete the previous project, and 2nd time it will build a fresh project from the beginning.
4. Program the `.mcs` file into flash (separate instruction available here). Now the SoC is ready to interact and to upload `.hex` file using the bootloader script `boot.py` .
5. Now change the mode to `boot` and upload `.hex` file or by typing `make upload APP=appname PORT=COMxxxxx` if you are using `basys3_flash.mcs`.