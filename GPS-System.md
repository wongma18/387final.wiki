## Interfacing with the GPS Receiver
The credit for this interaction goes out the creators of the TinyGPS++ library. I have a copy of their source code in my code repo. Using this library along with SoftwareSerial, NMEA sentences can be automatically parsed out and information can be accessed by calling simple functions with an object. This was particularly handy for cutting down on the amount of code I needed since I used GPS in every operating mode of the system. 

## Operating modes
I did not make a state machine as such since some of my code would still have to execute outside of it, but I did find that a simple switch case was an easy and convenient way to organize my system. I used interrupts attached to pushbuttons to switch between 6 operating modes.

 