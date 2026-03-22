# Building Toolchain from Source

If you are a linux user, you can build RISC-V GNU toolchain from source. Steps are given below for Ubuntu plaform. For Windows users, download the previously build toolchain from [here](https://sysprogs.com/getfile/40/risc-v-gcc7.7.1.exe). Ubuntu users can also download the previously build toolchain from [here](https://github.com/riscv-collab/riscv-gnu-toolchain/releases). For other linux users, you might have to build it from source. Typical steps are given below.

## Steps for building toolchain from source
1. Install prerequisites for Ubuntu/other linux (package name and repo command (dnf for RHEL variant, apt-get for Ubuntu) may vary depending upon Linux distros).
```
$ sudo apt-get install autoconf automake autotools-dev curl python3 python3-pip python3-tomli libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev ninja-build git cmake libglib2.0-dev libslirp-dev
```
2. Install RISC-V gcc toolchain. You need a Linux PC or Windows, Windows Subsystem for Linux with Ubuntu support. Follow the steps to install the toolchain <p>
Clone the official RISC-V GNU toolchain and compile for 32-bit arch with ILP32 option (RV32I) without the multiplication support that we have implemented into FPGA.
```
$ git clone https://github.com/riscv/riscv-gnu-toolchain
./configure --prefix=/opt/riscv --with-arch=rv32i --with-abi=ilp32
make linux
```
Make sure that `/opt/riscv` path has rw access. Otherwise, change it to your preferred path. <p>
To compile a toolchain for multilib support (both 32-bit and 64-bit), use the following <p>
```
./configure --prefix=/opt/riscv --enable-multilib
make linux
```
The multilib compiler will have the prefix `riscv64-unknown-elf-` or `riscv64-unknown-linux-gnu-` but will be able to target both 32-bit and 64-bit systems at a cost of installation size and build time. It will support the most common `-march/-mabi` options, which can be seen by using the `--print-multi-lib` flag on either cross-compiler.<p>
