When writing a driver for these displays, here are some considerations : 
* they come in various 'sizes' : most common is 2 lines of 16 characters (16x2), but there are also 16x1, 20x2, 20x4, 40x2 and other sizes available.
* you may want to use more than 1 display in a design

Before using the display, it needs to be initialized with a proper sequence as described in the datasheet.


The display has its own RAM memory, but the more common approach is to have build the text-to-be-displayed in some displayRAM in memory in your microcontroller, then copy all of that memory to the display.