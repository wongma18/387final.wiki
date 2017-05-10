## Interfacing with the GPS Receiver
The credit for this interaction goes out the creators of the TinyGPS++ library. I have a copy of their source code in my code repo. Using this library along with SoftwareSerial, NMEA sentences can be automatically parsed out and information can be accessed by calling simple functions with an object. This was particularly handy for cutting down on the amount of code I needed since I used GPS in every operating mode of the system. The GPS receiver uses a standard Rx/Tx setup, and many of the pins on an Arduino Mega or Uno will support software serial. This is how I have the GPS hooked up to my system.

## Operating modes
I did not make a state machine as such since some of my code would still have to execute outside of it, but I did find that a simple switch case was an easy and convenient way to organize my system. I used interrupts attached to pushbuttons to switch between 6 operating modes. There are two ISRs. Each is attached to a button. One button increments the mode, the other decrements it. Both of the ISRs raise a flag saying that the mode was changed. This flag is lowered at the beginning of each mode function. The ISRs also have small delay so they do not run multiple times each time one of the buttons is pressed.

### Mode 0
![](https://github.com/wongma18/387final/blob/master/Images/Mode0_1.jpg)
This is the default mode. It just tells the user that the GPS is on and sending data to the Arduino.

### Mode 1
![](https://github.com/wongma18/387final/blob/master/Images/Mode1_1.jpg)
This mode shows the user the date in M/D/Y and Universal Time.

### Mode 2
![](https://github.com/wongma18/387final/blob/master/Images/Mode2_1.jpg)
This mode will show the current location of the GPS in latitude and longitude to 6 decimal places of a degree. This is a precision of 11 cm, but GPS is only really accurate to about 2.5 meters so only there first 5 decimal places are significant.

### Mode 3
![](https://github.com/wongma18/387final/blob/master/Images/Mode3_1.jpg)
Mode 3 shows speed in meters per second and heading to the nearest hundredth of a degree. This is handy for doing time and distance calculations by hand.

### Mode 4
![](https://github.com/wongma18/387final/blob/master/Images/Mode4_1.jpg)
This is the navigation mode. It displays the current heading above the target heading. The target heading is the heading that would get the user to the target in the shortest distance. This mode also displays how many kilometers away from the target the user currently is.

### Mode 5
This mode sends a string representing the current coordinates over the serial port to another Arduino. I was unable to work out how to get the other Arduino to translate this bitstream back into usable data but the mode still exists.

### Coordinate entry
Since this is accessed by hitting a specific key on the keypad, I found that it was easier to have this function exist outside of this switch case I employed for most of the system. I elaborate on how I accomplished this in the [Added Value](https://github.com/wongma18/387final/wiki/Added-Value) Section.