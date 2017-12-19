# Communication between Arduino and KRS servos




You can connect the Arduino and ICS converter board like this:
[[https://github.com/Yasu31/fantastic-octo-parakeet/blob/master/img/ICS_connect.png]]

But this uses up the TX0 and RX0 pin on the Arduino, which disables communication through USB port. There is a switch on the converter board to cut off those lines, but in this project's case it is useless, as the whole point of the Arduino is to relay the data from the Raspberry Pi (over USB serial) to the robot arm. It is a bit baffling how limiting this hardware is by default...

So the solutions are:
* Rewrite the library for the ICS converter board to use SoftwareSerial instead of HardwareSerial. I may even need to rewrite the SoftwareSerial library. Connect RasPi & Arduino with USB.
* Have the RasPi and Arduino communicate over something other than USB serial.

Will try to do the latter for now.
