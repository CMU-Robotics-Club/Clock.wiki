# Hardware

* Some massive array of LED squares(came into Roboclub ownership estimated ~2004)(could not find a part number for it)

* Arduino Mega

* Arduino Ethernet Shield

* [9V 1A Power Supply](http://www.adafruit.com/products/63) 


# Software

The Clock checks for the API datetime endpoint for the current datetime.  It also checks the Clock channel to see if it should display a message.

To compile the code you must have the [ArduinoRC library](https://github.com/CMU-Robotics-Club/arduinorc) and [TimerThree library](https://github.com/PaulStoffregen/TimerThree) installed.

The device is netreg'd for CMU's network under the RC account as `clock`.  