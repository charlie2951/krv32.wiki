### Using a free-running counter mode in Timer

KRV-32 Timer IP has a free-running counter. It can be initialized using API ` timer_init(TIMER,1);` , where `TIMER` may be `TIMER1` or `TIMER2`(user defined). After initialization, the counter will start immediately.

**Demo programme**
```c
#include <stdint.h>
#include "timer.h"
#include "delay.h"
#include "printf.h"

#define TIMER TIMER1 //using timer1 for count
//main func
int main(void)
{
        static uint32_t count_val;
    //Initialize timer in free-running counter mode to count pulse
    //Note: after initialization, immediately the counting will start
    timer_init(TIMER,1);//counter mode
      
    while(1)
    {
     delay(2000000);
     timer_getcount(TIMER,&count_val);
     printf("\r\nCount value: %x", count_val);//print value in hex
     
    }

    return 0;
}
```