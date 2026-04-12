# Interfacing BMP-280 (or BME-280 or HW611) sensor

### Using I2C Mode
Whether you are using a BME280 (Temp/Pressure/Humidity) or a BMP280 (Temp/Pressure), the I2C physical connections are identical. Most breakout boards include a voltage regulator and level shifter, making them safe for both 3.3V and 5V microcontrollers. <p> 
**Wiring details:** <p>
**Typical Pinout**
On a standard 4-pin or 6-pin breakout board, you will find these labels:

VCC: Power supply (3.3V).

GND: Ground.

SCL (SCK): Serial Clock line. (JA-4 for I2C0).

SDA (SDI): Serial Data line. (JA-3 for I2C0).

CSB: Chip Select (Leave disconnected for I2C).

SDO: Address Select (Leave disconnected for I2C).


```c
#include "i2c.h"
#include "bme280.h"
#include "printf.h"
#include "delay.h"
#include "spi.h"//use it if using spi interface
#define I2C_PORT I2C1
int main() {
    int32_t  temperature;
    uint32_t pressure;
    uint32_t humidity;

    // Initialize I2C (adjust divider for your clock frequency)
    i2c_init(&I2C_PORT, 499); 
    uint8_t resp = bme280_init_i2c(&I2C_PORT);
    // For SPI use following
   // uint8_t resp = bme280_init_spi(10);
    // Initialize BME280
    if ( resp == 0) { 
        printf("BME280 Initialized Successfully!\r\n");
        
        while(1) {
            // 1. Trigger a fresh measurement (Forced Mode)
            // This is necessary because the sensor sleeps after every reading
          //  bme280_i2c_trigger_forced(&I2C0);//use it if using forced mode in i2c

            // 2. Read the compensated values
            // Note: bme280_get_temperature MUST be called first to update t_fine
            bme280_i2c_get_temperature(&I2C_PORT, &temperature);
            bme280_i2c_get_pressure(&I2C_PORT, &pressure);
            //bme280_get_humidity(&I2C0, &humidity);
            // For SPI, use the following
           // bme280_get_temperature_spi(&temperature);
           // bme280_get_pressure_spi(&pressure);
            // 3. Print the results
            // Temperature is returned as (Celsius * 100)
            // Pressure is returned as (hPa)
            // Humidity is returned as (%RH * 1024)
            printf(" BME280 -> Temp: %d.%d C | Press: %d.%d hPa \r\n", 
                    temperature / 100,  temperature % 100, 
                    pressure/100, pressure%100);

            // Delay for readability (adjust based on your clock speed)
            delay(8000000);
        }
    } else {
        printf("Error: BME280 not found!\r\n");
    }

    return 0;
}
```
**Output:** <p>
<img width="744" height="218" alt="image" src="https://github.com/user-attachments/assets/4f184358-e1ad-4301-b124-95389018e0e7" />
<p>

### Using SPI Mode

Connection wiring-> <p>

<!--StartFragment--><html><head></head><body>
BME280 Pin | Function | RISC-V / FPGA Pin
-- | -- | --
VCC | Power (1.71V - 3.6V) | 3.3V Supply
GND | Ground | Common Ground
SCL (SCK) | Serial Clock | SPI Clock (Output from Master)
SDA (SDI) | Serial Data In (MOSI) | SPI MOSI (Output from Master)
SDO | Serial Data Out (MISO) | SPI MISO (Input to Master)
CSB (CS) | Chip Select | Any GPIO (Active Low)

</body></html><!--EndFragment-->

**Demo code using SPI mode :** <p> 

```c
#include "i2c.h"
#include "bme280.h"
#include "printf.h"
#include "delay.h"
#include "spi.h"//use it if using spi interface
int main() {
    int32_t  temperature;
    uint32_t pressure;
    uint32_t humidity;

    // Initialize I2C (adjust divider for your clock frequency)
    //i2c_init(&I2C0, 499); 
   // uint8_t resp = bme280_init_i2c(&I2C0);
    // For SPI use following
    uint8_t resp = bme280_init_spi(10);
    // Initialize BME280
    if ( resp == 0) { 
        printf("BME280 Initialized Successfully!\r\n");
        
        while(1) {
            // 1. Trigger a fresh measurement (Forced Mode)
            // This is necessary because the sensor sleeps after every reading
          //  bme280_i2c_trigger_forced(&I2C0);//use it if using forced mode in i2c

            // 2. Read the compensated values
            // Note: bme280_get_temperature MUST be called first to update t_fine
          //  bme280_i2c_get_temperature(&I2C0, &temperature);
          //  bme280_i2c_get_pressure(&I2C0, &pressure);
            //bme280_get_humidity(&I2C0, &humidity);
            // For SPI, use the following
            bme280_get_temperature_spi(&temperature);
            bme280_get_pressure_spi(&pressure);
            // 3. Print the results
            // Temperature is returned as (Celsius * 100)
            // Pressure is returned as (hPa)
            // Humidity is returned as (%RH * 1024)
            printf(" BME280 -> Temp: %d.%d C | Press: %d.%d hPa \r\n", 
                    temperature / 100,  temperature % 100, 
                    pressure/100, pressure%100);

            // Delay for readability (adjust based on your clock speed)
            delay(8000000);
        }
    } else {
        printf("Error: BME280 not found!\r\n");
    }

    return 0;
}
```

