The LCDs are built around a controller chip : the **Hitachi HD44780**. Initially, Hitachi included a number of features in this chip, some which are rarely used. So in order to keep this library compact, easy to read and easy to extend, I had the following in mind : 

* they come in various 'sizes' : most common is 2 lines of 16 characters (16x2), but there are also 16x1, 20x2, 20x4, 40x2 and other sizes available.  
* you may want to use more than 1 display in a design. When using I2C that means simply putting more displays in parallel on the I2C bus, each one with a different address. The PCF8574 supports 8 different addresses, typically through joining a pair of solder pads, typically called A0, A1, A2  
* the HD44780 driver can do some 'fancy' stuff like shifting and scrolling text. However, in real life, I've never seen this being used : the more flexible approach is to do all that in the microController instead of in the HD44780 display-controller.  
* The HD44780 has its own displayRAM memory (80 bytes), so you could write your text-to-be-displayed directly in there, but the more common approach is to build the text-to-be-displayed in some 'displayRAM' memory in your microcontroller, then copy all of that memory to the display in one operation.  

So, from a top-level view here is how it works:  
1. Create one (or more) instance(s) from the HD44780 class. These are the sw-representations of your displays. You pass the displayType and I2C address(*) as parameters. In simple projects, typically these will be global objects.

**`HD44780 theDisplay(displayType::Type16X2, 0x3F);`**

(*) note : for most LDC to I2C interfaces, the I2C-address is either 0x3F or 0x27.

2. After creating the instance, but before writing data to it, initialize the display, once.

**`theDisplay.initialize()`**

3. Then build your text-to-be-displayed in the microControllers copy of displayRam, calling 

**`theDisplay.print("Hello World", 0, 0);`**

4. When ready to show the text, call 

**`theDisplay.refresh();`**

