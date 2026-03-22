### Interfacing DHT11 temperature and humidity sensor

**Pin Connection:**<p>
DHT pin is GPIO-4 i.e. pin7 of JB header, connect VDD and GND of the sensor to JB VDD and GND.

```c
/**
 DHT11 interfacing demo
 */
#include <stdint.h>
#include "printf.h"
#include "delay.h"
#include "dht11.h"

int main(void){
    uint32_t temperature, humidity;
    dht11_init(4);//DHT pin is GPIO-4 i.e. pin7 of JB header
    printf("setup done\r\n");
    delay(5000000);

    while(1) {

    
    int ret = dht11_read_temperature_humidity(&temperature, &humidity);
    

    if (ret == 0)
    {
        printf("\r\n Temp: %d, humidity=%d", temperature, humidity);
    }
    else
    {
       printf("\r\nError, DHT not connected ....\r\n");
    }

    delay(5000000);
}
}
```

