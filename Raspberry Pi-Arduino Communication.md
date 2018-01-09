# Connection between RasPi and Arduino
## [I2C protocol](https://en.wikipedia.org/wiki/I²C)

## CH340G driver
[download driver from here](https://kig.re/2014/12/31/how-to-use-arduino-nano-mini-pro-with-CH340G-on-mac-osx-yosemite.html) or anywhere else
## enable I2C on Ubuntu Mate
### using raspi-config
```
sudo raspi-config
```
and enable I2C. It will probably complain "No passwd entry for user 'pi'". The username apparently needs to be "pi" in order to do this?? So you must change the username to pi...
#### change username to "pi"
refer to [this very nice answer on askubuntu](https://askubuntu.com/questions/34074/how-do-i-change-my-username)

Use tty1, which you can access from the login screen with ctrl+alt+F1 (tty7 is the GUI- press ctrl+alt+7 to get back to GUI). Login to your account, then
```
sudo adduser temporary
sudo adduser temporary sudo
// add user named "temporary" and add it to sudo group
exit
```
Login to account "temporary"(which we'll use to change the username of our normal account), and
```
sudo usermod -l newUsername oldUsername
//if it tells you it is still running processes from oldUsername. so check it with
ps -u username
//and then
sudo kill PID-number

sudo usermod -l newUsername oldUsername
```
Login to your newUsername, and
```
sudo deluser temporary
sudo rm -r /home/temporary
```
check if you can view the I2C devices connected:
```
sudo i2cdetect -y 1
```
### This method may not work...
but I will leave it here for possible future reference.
```
sudo emacs /etc/modules
```
add i2c-dev and i2c-bcm2708
```
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.
i2c-dev
i2c-bcm2708
```
then,
```
sudo emacs /boot/config.txt
```
at line 1081, change to
```
## i2c_arm
##     Enable the ARM's i2c interface
##
##     Default off.
##
dtparam=i2c_arm=on
```
Then reboot.

### Reference
[Raspberry Pi3とUbuntu MATE 16.04でIoT開発 pt.1](http://www.myrefblog.com/archives/7111),  [Raspberry Pi3とUbuntu MATE 16.04でIoT開発 pt.2](http://www.myrefblog.com/archives/7151)
## I2C communication for RasPi
### Install [smbus-cffi Python module](https://pypi.python.org/pypi/smbus-cffi/0.5.1)
```
sudo pip install pytest
sudo pip install pyserial
sudo pip install tox

sudo apt install build-essential libi2c-dev i2c-tools python-dev libffi-dev
sudo pip install cffi
sudo pip install smbus-cffi
```
### run
1. Connect cables- on the Arduino nano, A4=SDA and A5=SCL. Connect 1kΩ resistors between 5V and these pins.
1. check if it's really connected, with `sudo i2cdetect -y 1`
### Pin Layout
[[https://github.com/Yasu31/fantastic-octo-parakeet/blob/master/img/raspi.png]]

Tried to send data as compactly as possible. In Arduino, integer is a two-byte data, expressed with [twos complement](https://www.cs.cornell.edu/~tomf/notes/cps104/twoscomp.html) so it can handle -2^15 to 2^15.

# Python and Arduino code
## i2c.py
uses [smbus2 Library](https://github.com/kplindegaard/smbus2) by kplindegaard for i2c communication.
### writeData()
input: noun, verb  both integers
sends 5 bytes
* byte[0]:0
* byte[1~2]:noun
* byte[3~4]:verb
noun is the thing I want to control, verb is how I want to control it(change joint 0 angle to 40 -> noun=0, verb=40). Of course, inspired by the [Apollo DSKY interface](https://en.wikipedia.org/wiki/Apollo_Guidance_Computer#DSKY_interface).
* noun 0~6: send angle commands to servos. angle*100 (-32.1 degrees would be verb=-3210)
* noun 10~16: set servo free or controlled (verb=0 is free, verb=1 is controlled)
* noun 20, 21: wheels (verb>0 is go forward, verb=0 is stop, verb<0 is go backwards)


### readData()
reads NUM_BYTES bytes (max is 32), and converts it to a list of NUM_BYTES/2 integers. I still need to decide which value at which index means what, but for now, the first 7 values correspond to the servo angles.

### bytes2Int(bytes):
receive a list of bytes that signify an integer, and returns the integer.

## raspi_comm.ino (inside "MMM" Arduino project)
### bytes2Val(byteArray)
converts two bytes into one integer ( -2^15 ~ 2^15 )
### receiveData()
callback function when data is received over i2c

expects 5 bytes to arrive(because it should have come from writeData() in i2c.py)

parses the noun and verb, and takes appropriate action based on the pair.
### val2Bytes()
converts integer to two bytes, for sending
### sendData()
sends data to RasPi. bytesToSend is NUM_BYTES long, and
* bytesToSend[0~13]: angles (degrees*100, so I don't have to deal with floating points) of the 7 servos
* bytesToSend[14~19]: 6 IMU measurements
* the rest of bytesToSend: other data (voltage measurement of the battery?)

## issue
Some values received over i2c have errors!! I must mitigate the noise!!

-> possible solutions:
* algorithm to ignore noise
* use smbus, not smbus2
* no, I don't want to use another communication method
* maybe I can improve that with wiring
* i2c clock speed

### reference
* [How to Work with I2C Communication in Raspberry Pi
](http://radiostud.io/howto-i2c-communication-rpi/)
* [Github for the tutorial above](https://github.com/suryasundarraj/rpi-series)
* [Convert a list of characters into a string Python](https://stackoverflow.com/questions/4481724/convert-a-list-of-characters-into-a-string)
* [smbus2](https://github.com/kplindegaard/smbus2)
* [Converting an int or String to a char array on Arduino](https://stackoverflow.com/questions/7383606/converting-an-int-or-string-to-a-char-array-on-arduino)
* [error on pip](https://stackoverflow.com/questions/36394101/pip-install-locale-error-unsupported-locale-setting)-> `export LC_ALL=C`
* use $rossetip with `sudo apt install ros-kinetic-jsk-tools`
* https://answers.ros.org/question/9679/nodes-with-2-computers/
