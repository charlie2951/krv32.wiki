## ADXL 345 Accelerometer interfacing

The ADXL345 is a small, thin, low power, 3-axis accelerometer with high resolution (13-bit) measurement at up to ±16g. Digital output data is formatted as 16-bit twos complement and is accessible through either a SPI or I2C digital interface. The ADXL345 is well-suited for mobile device applications. 

**1. Interfacing using I2C**

Connect SDA to JA-3 and SCL to JA-4

```c
#include "i2c.h"
#include "printf.h"
#include "adxl345.h"
#include <stdint.h>
#include "delay.h"
int main() {
    adxl345_data_t accel;
    
    // 1. Init I2C Hardware (assuming system clock 50MHz for 100kHz I2C)
    // divider = (50,000,000 / (2 * 100,000)) - 1 = 249
    i2c_init(&I2C0, 249);
    
    // 2. Init Sensor
    if (adxl345_i2c_init(&I2C0) != 0) {
        printf("Handle Error: Sensor not responding!\r\n");
        while(1);//stop execution, hang in loop
    }

    while(1) {
        // 3. Read Data
        adxl345_i2c_read(&I2C0, &accel);
        printf("a_x: %d, a_y: %d, a_z: %d", accel.x, accel.y, accel.z);
        // Use delay 
        delay(500000);//0.5sec delay
    }
}
```

**2. Using SPI to interface ADXL345**

updating soon