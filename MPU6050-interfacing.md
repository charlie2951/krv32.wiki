## Interfacing MPU6050 accelerometer and gyro sensor with KRV-32

Note: MPU6050 sensor can be connected to any one hardware I2C port. If using I2C0, connect the sensor pin SDA to PMOD JA pin-3 and SCL to pin-4.  If using I2C1 port, then connect SDA and SCL to JA pin-7 and pin-8. Also, connect VDD and GND with the proper pins discussed earlier. 

### Sample code

```c
#include "mpu6050.h"
#include "printf.h"
#include "delay.h"
#define I2C I2C0 //select which I2C is used
int main(void)
{
    mpu_init(&I2C);

    uint8_t id = mpu_whoami(&I2C);//initialize sensor, default I2C speed for mpu6050 is 100KHz
     printf("\r\nDevice ID:%x",id);
     int16_t ax, ay, az;
     int16_t gx, gy, gz;
   
    while (1){
        mpu_read_accel(&I2C, &ax, &ay, &az);
        mpu_read_gyro(&I2C, &gx, &gy, &gz);
        uint16_t temperature=(mpu_read_temp(&I2C)/340)+36;//converting raw temp data to 'C
        // Print sensor data//
        printf("\r\n a_x=%d, a_y=%d, a_z=%d, g_x=%d, g_y=%d, g_z=%d, temp=%d 'C", ax,ay,az,gx,gy,gz,temperature);
        delay(2000000);
    }

    return 0;
    }
```