## Working with UART

KRV-32 has two UARTs. One of them, UART-1, is used for logging and debugging, which is connected to the RS-232 port of the FPGA board. You can use the high-level API `printf()` to print data on this UART.<p> Also, you can use the low-level API `uart_sendline(UART1,"string to send");` to print a string, or `uart_sendnumber(UART1,number_in decimal)` to print a decimal number, or `uart_send(UART1,(char)uint8t val)` to send a character. In the same way, the `char ch = uart_receive(UART1)` is used to receive a character from the UART.<p>
On the other hand, `UART-2` is used for sensor interfacing such as connecting ESP-01 wifi module etc. API calling style is same for UART2. 
>[!NOTE]
> Since UART2 is not the system UART, the `printf()` helper is not available for UART-2. It only works with main UART i.e. UART-1.

>[!IMPORTANT]
> In this version of KRV-32, both UART-1 and 2 have a fixed baud rate of 115200. In future releases, it will be replaced by a user-defined baud rate.

### Sample code to interface UART
```c
//reading data from PC keystroke via UART and print the same in Serial terminal
//using low level API only
#include "uart.h"
#include "delay.h"

// Driver program to test above function
int main(void)
{
  uart_init(UART1);//initialize uart1(not mandatory, in hardware, UART will be ready after power on)
  
  uart_sendline(UART1,"RISC-V UART is listenting and ready to transmit or receive\n\r");
    while(1){
    uart_sendline(UART1,"Press any key in keyboard: \n\r");
    //Receive data from UART 
    uint8_t rx_data =uart_receive(UART1);
    uart_sendline(UART1,"You pressed:  ");
    uart_send(UART1,(char)rx_data);
    uart_sendline(UART1,"\n\r ");
    delay(100000);

  }
	

	return 0;

}
```

In this code, the UART receives a keystroke user input and prints in the serial monitor which key is pressed. <p>

### Using high-level API style printf()
In the current release of SDK, a high level API is introduced to print data on serial monitor. This works exactly the same as standard `printf` in C but does not have support of printing floating point `%f`. Sample code is shown below.

```c
#include<stdint.h>
#include "printf.h"

// --- Main Entry Point ---
int main(void) {
        
    printf("System Booting...\n");
    printf("Value: %d | Hex: %x | Bin: %b\n", 42, 42, 42);
    printf("Hello, %s!\n", "Embedded World");

    while(1);
    return 0;
}
```