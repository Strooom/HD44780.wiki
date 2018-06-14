Q : **Why do you use awkward names like 'HD44780' instead of LCD ?**

A : Well, because they are a better description of what they are... The HD44780 is the LCD-driver-chip name, and all displays built around that driver will work with the library. 'LCD' on the other hand is very vague, and you can find many LCDs with other driver chips, which won't work with the Arduino LCD library. So when we write drivers for stuff based around a certain device, I think it is best to name the driver based upon the device...

When you have a display in your hand, it's as easy as identifying the driver chip's name, and then Google for an (Arduino) library for that.

***

Q : **Does this library supports multiple displays ?**

A : Yes, create as many as you have memory. Each one will live on its own I2C-address. You can mix different types.


***

Q : **Why do you build the contents of the display into microcontroller (Arduino) memory, instead of writing it directly into the display ram ?**

A : The reason is that there is a rather awkward mapping from display-row/column to the displayRam address. The displayData in the microcontroller abstracts that detail away, making it simple for any user of the class to simply write onto row/column


***

Q : **Why do you need a member-function 'initialize()' ? Can't you do that in the constructor ?**

A : Initialization of the HD44780 requires to write data to it. This requires for the I2C-interface to function. Apparently the 'Wire' library doesn't work before execution reaches the setup() function. When you create a global HD44780 object, the constructor is executed **before **the setup() function


***

Q : **Why do you use dynamic memory for the displayData ?**

A : Because the amount of memory needed depends on the type of display, and the number of displays in your project. Don't worry about it, it's done through standard C++ statements and not using any alloc() or malloc() functions.