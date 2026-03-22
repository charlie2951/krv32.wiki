### KRV-32 UART
KRV-32 has two `UART`, one is tied to the system and another is for sensor interfacing. Both UARTs operate at a constant baud rate of `115200`. Note that UART does not have any FIFO or flow control.

### KRV32-I2C
KRV32 has two independent `I2C` master controllers connected to JA[3,4] and JA[7,8] pins. Note that only a `single-byte transfer` is supported. `Multiple byte transfer` facility is available in the Core I2C controller IP, but wrappers and drivers are not implemented to support this. In the future, this will be incorporated.