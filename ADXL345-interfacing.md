## ADXL 345 Accelerometer interfacing

The ADXL345 is a small, thin, low power, 3-axis accelerometer with high resolution (13-bit) measurement at up to ±16g. Digital output data is formatted as 16-bit twos complement and is accessible through either a SPI or I2C digital interface. The ADXL345 is well-suited for mobile device applications. 

**1. Interfacing using I2C**

Connect `SDA` to JA-3 and `SCL` to JA-4, Connect `CS` line of sensor to 3.3V, **`SD0` should be grounded in I2C mode.**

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

The ADXL345 connects to microcontrollers via SPI using 4-wire mode (CS, SDO, SDA, SCL). Key connections for Arduino/similar boards include mapping CS to board SPI interface pin `SS (JC[pin-1])`, SDA to `MOSI (JC[pin-3])`, SDO to `MISO (JC[pin-4])`, and SCL to `SCK (JC[pin-2])`

 ```c
#include "printf.h"
#include "spi.h"
#include "adxl345.h"
#include "delay.h"

// Define our SPI Configuration
// If System Clock = 100MHz, Divider 50 = 2MHz SPI Clock
#define SPI_CLOCK_DIVIDER 50 

int main(void) {
    adxl345_data_t accel;

       printf("--- SPI Universal Master Test ---\r\n");

    /* adxl_init() now performs:
       1. spi_init(SPI_CLOCK_DIVIDER, 3) -> Mode 3 is required for ADXL345
       2. Device ID verification (0xE5)
       3. Power and Format configuration
    */
    if (adxl345_spi_init(SPI_CLOCK_DIVIDER)) {
       printf("ADXL345 Initialized Successfully!\r\n");
    } else {
        printf("ADXL345 Error: ID Mismatch or Hardware Timeout\r\n");
        // Loop here on error
        while(1);
    }

    while(1) {
        // Read X, Y, Z data in one multi-byte SPI burst
        adxl345_read_accel(&accel);
        printf("\r\nX: %d, Y: %d, Z: %d",(int32_t)accel.x, (int32_t)accel.y, (int32_t)accel.z); 
        // Wait approx 500ms between samples
        delay(500000); 
    }

    return 0;
}
```