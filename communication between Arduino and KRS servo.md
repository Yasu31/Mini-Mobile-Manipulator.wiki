# Communication between Arduino and KRS servos




You can connect the Arduino and ICS converter board like this:
[[https://github.com/Yasu31/fantastic-octo-parakeet/blob/master/img/ICS_connect.png]]

But this uses up the TX0 and RX0 pin on the Arduino, which disables communication through USB port. There is a switch on the converter board to cut off those lines, but in this project's case it is useless, as the whole point of the Arduino is to relay the data from the Raspberry Pi (over USB serial) to the robot arm. It is a bit baffling how limiting this hardware is by default...
