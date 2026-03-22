### On-board seven-segment display access

A total of 4 segments are attached to the hardware IP of the SoC to make it accessible via programming. Sample code to interface displays and to print digit is shown below.

```c
#include "seven_seg.h"
#include "delay.h"


int main(void) {
    // Initialization: Show Booting
    ss_show_word(SS_WORD_BOOT);
    delay(5000000);

    // Loop through some hex values
    for (uint16_t i = 0; i < 0x100; i++) {
        ss_write_hex(i);
        delay(2000000);
    }

    // Task Complete
    ss_show_word(SS_WORD_DONE);

    while (1); // Trap
    return 0;
}
```
In this code, 1st it will display `BOOT`, then it will show `0` to `F` and after that it will show `done`. <p>
List of different API available under seven segment driver are-<p>
```
 /**
 * @brief Displays a 16-bit hex value (4 digits) on the 7-segment display.
 */
void ss_write_hex(uint16_t value)
```
```
/**
 * @brief Displays a hex value and controls the decimal point.
 */
void ss_write_hex_dp(uint16_t value, uint8_t dp_on) 
```
```
/**
 * @brief Displays pre-defined words like 'DONE' or 'BOOT'.
 */
void ss_show_word(ss_word_t word) 
```
```
/**
 * @brief Clears the display (writes 0 in hex mode).
 */
void ss_clear(void)
```
