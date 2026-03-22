# Using the KRV-32 SDK

## create a simple C code to print `Hello World` in Serial Monitor
Open your favourite text editor and create the file named `hello.c` and save it inside `SDK` with `.c` extension.
 
```
#include "delay.h"
#include "printf.h"

int main()
{
printf("Hello world!, welcome to KRV-32 RISC-V CPU.../r/n");
while(1); //infinite loop after that, generally all embedded sys follow it
return 0;
}
```

1. Compile the code and upload via UART. The compilation and uploading process is mentioned [here](https://github.com/charlie2951/krv32/wiki/Toolchain-Setup).
2. Reset your board, Open a serial terminal app or simply type python3 read_serial.py <COM NO> to see the output.