# Hello LED!

This tutorial shows how to blink on board LED 

```c
#include "gpio.h"
#include "delay.h"

int main()
{
//on board LED (extreme right one) connected to GPIO-8
//setting gpio-8 to output
pinMode(8,OUTPUT);
while(1) //infinite loop
{
digitalWrite(8,1);
delay(1000000);//some delay
digitalWrite(8,0);
delay(1000000);//some delay
}
return 0;
}
```
Build the app and upload the firmware in BOOT mode. After uploading, `done` will be displayed on the segment display. Disable the BOOT switch and press ~Reset` to start execution. <p>
:clap::clap::clap: Congratulations! You just built your 1st app on KRV-32.