This display has a simple 8-bit parallel databus (D0-D7), a 1-bit addressbus (RegisterSelect = RS), a read/write control (RW) and a latching strobe (E). All these signals are on a 14 or 16 pin connector.

In order to save some pins, you can also interface using a 4-bit databus.
To further reduce the number of pins, you can put a PCF8574 between your microcontroller and the display, reducing the signal count to 4 : GND, Vcc, SDA, SCL
The PCF8574 output pins are then being used to drive a 4-bit databus (D4-D7), RS, RW and E. The last pin can be used to switch an optional display backLight.

**Although a bit more complex at first, The I2C version is the more practical one when prototyping.**

![Interacing the LCD with I2C](https://github.com/Strooom/HD44780/blob/master/extras/LCD%20I2C%20interface%20schematic.png)

Mechanically, it looks like this : 

![Backpack on LCD](https://github.com/Strooom/HD44780/blob/master/extras/images/I2C%20backpack%20on%20LCD.png)