### SPI Flash controller

Currently, KRV32 has a hardwired SPI flash controller that can operate in single SPI mode. Standard interface pins are: `CS`, `SCLK`, `MOSI` and `MISO`. It can be used to connect any SPI sensor and flash memory whose driver is available in SDK. 
>[!IMPORTANT]
> Hardware SPI IP can operate SPI mode-0 to 3. Mode-0 is common for most of the cases. However, some sensors demand mode-3. User-defined clock division can be applied to select SPI clock speed. See `spi.h` and `spi.c` inside `include` directory for details of the API.

>[!NOTE]
> A soft SPI library is also available on SDK. In some situations, where two SPI ports are required, the soft SPI interface can be used. Soft-SPI uses  GPIO-0 to 3 (JB header pin 1 to 4) which emulates a SPI master controller. However, for best performance, use hardware SPI port.
<p>

**Soft SPI connection with GPIO (defined in `soft_spi` library):**

```
// Pin Definitions
#define PIN_SCLK (1 << 0)//gpio-0[JB-1]
#define PIN_MOSI (1 << 1)//gpio-1[JB-2]
#define PIN_MISO (1 << 2)//gpio-2[JB-3]
#define PIN_CS   (1 << 3)//gpio-3[JB-4]

```