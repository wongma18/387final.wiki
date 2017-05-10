## Microcontrollers
### ATMega 2560
![](https://github.com/wongma18/387final/blob/master/Images/Arduino%20Mega.jpg)
Arduino Mega
* This is the primary microcontroller. The code posted in this repository operates on an Ardunio Mega. It is capable of serial communication and interrupts. It has analog and digital pins and runs off of 5.0 volts most of the time.

### ATMega 328p
![](https://github.com/wongma18/387final/blob/master/Images/Arduino%20Uno.jpg)
Arduino Uno
* This is the Arduino that is meant to receive serial communication from the Mega, but that is not functional in this version.

## GPS
### GPS Receiver
![](https://github.com/wongma18/387final/blob/master/Images/GPS.jpg)
USGlobalSat EM-506
* Created by: USGlobalSat:
* Cost: $39.99
* SiRF Star IV GPS Chipset
* Sensitivity: 163 dBm
* Voltage: 4.5 to 6 Vdc (typically 5 V)
* Pin 1,5: GND
* Pin 2:   Vin
* Pin 3:   Rx
* Pin 4:   Tx
* Pin 6:   Directive
* Rx/Tx on pins 2/3 of the rover Arduino and 7/8 of the Beacon

This GPS module has a precision of 2.5 horizontal meters. It's time-to-first-fix is less than 35 seconds from a cold start and less than 1 second for a hot start. It is perfect for embedded system design since it is light, small, and efficient.

### Breakout Board
![](https://github.com/wongma18/387final/blob/master/Images/GPSbreakout.jpg)
* Sparkfun GPS Breakout BOB-11818 ROHS
* This is a simple breakout board with an SMD connecter. It is used to test the GPS receiver on a breadboard.

## Other I/O
### Keypad
![](https://github.com/wongma18/387final/blob/master/Images/keypad.jpg)
3x4 Matrix Membrane Keypad
* This is a simple membrane keypad which is used for coordinate entry.

### Display
![](https://github.com/wongma18/387final/blob/master/Images/LCD.jpg)
* This is a basic 16 x 2 LCD screen with contrast adjustment and a backlight.
* It is used in this system do display all relevant information about GPS and navigation.