# Using the KRV-32 SDK

## create a simple C code to print `Hello World` in Serial Monitor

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

1. Compile the code and upload via UART
2. Open a serial terminal app or simply type python3 read_serial.py <COM NO> to see the output.