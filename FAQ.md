Q : Why do you use awkward names like HD44780 instead of LCD ?

A : Well, because they are better describing what they are... The HD44780 is the LCD-driver-chip name, and all displays built around that driver will work with the library. 'LCD' on the other hand is very vague, and you can find many LCDs with other driver chips, which won't work with the Arduino LCD library. So when we write drivers for devices based around a certain device, I think it is best to name the driver based upon the device...

When you have a display in your hand, it's as easy as identifying the driver chip's name, and then Google for an (Arduino) library for that.