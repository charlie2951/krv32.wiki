# Interfacing BMP180 sensor via I2C bus
 Connect the sensor with board as per the table given below:<p>
|Sensor pin|Board pin|
|:--------:|:--------:|
|SDA|JA[pin-3]|
|SCL|JA[pin-4]|
|VCC|JA[pin-6]|
|GND|JA[pin-5]|

### Sample application code

```c
#include "bmp180.h"
#include "delay.h"
#include "printf.h"


int main() {
    i2c_init(&I2C0, 249); //initialize i2c0 50Khz speed. Set it to499 for 100Khz
    if (bmp180_init(&I2C0) != 0){
       printf("Unable to detect BMP180 sensor! \r\n ");
         while(1); // Error
    }
    printf("BMP180 found in I2C bus! \r\n ");
       
    while(1) {
        
        int32_t raw_t = bmp180_get_raw_temp(&I2C0);
        int32_t temp = bmp180_calculate_temp(raw_t); // e.g., 255 = 25.5C

        int32_t raw_p = bmp180_get_raw_pressure(&I2C0, BMP180_STANDARD);
        int32_t pressure = bmp180_calculate_pressure(raw_p, BMP180_STANDARD);
       // 3. Calculate Altitude (Relative to Sea Level)
        int32_t altitude = bmp180_get_altitude(pressure, SEA_LEVEL_PRESSURE);
        // Use temp and pressure...
        printf("\r\nTemp is %d.%d:", temp/10, temp%10);
        printf("\r\n Atmospheric pressure is %d.%d: ", pressure/100,pressure%100);
        printf("\r\n Altitude is: %d", altitude);
         
        delay(2000000);//2sec delay
    } 
    return 0;
    
}
```

Upload the firmware in boot mode and reset the board after uploading. See serial monitor to observe the sensor reading.
