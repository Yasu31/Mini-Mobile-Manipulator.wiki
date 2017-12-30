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
### run examples
1. Connect cables- on the Arduino nano, A4=SDA and A5=SCL. Connect 1kΩ resistors between 5V and these pins.
1. check if it's really connected, with `sudo i2cdetect -y 1`
1. On the Arduino, load demo_i2c sketch
1. On the RasPi, run the demo_i2c.py script
### Pin Layout
[[https://github.com/Yasu31/fantastic-octo-parakeet/blob/master/img/raspi.png]]

# let's try to send data as efficiently as realistically possible!

### reference
* [How to Work with I2C Communication in Raspberry Pi
](http://radiostud.io/howto-i2c-communication-rpi/)
* [Github for the tutorial above](https://github.com/suryasundarraj/rpi-series)
* [Convert a list of characters into a string Python](https://stackoverflow.com/questions/4481724/convert-a-list-of-characters-into-a-string)
* [smbus2](https://github.com/kplindegaard/smbus2)
* [Converting an int or String to a char array on Arduino](https://stackoverflow.com/questions/7383606/converting-an-int-or-string-to-a-char-array-on-arduino)
