# Connection between RasPi and Arduino
## CH340G driver
[download driver from here](https://kig.re/2014/12/31/how-to-use-arduino-nano-mini-pro-with-CH340G-on-mac-osx-yosemite.html) or anywhere else
## enable I2C on Ubuntu Mate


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
1. On the Arduino, load demo_i2c sketch
1. On the RasPi, run the demo_i2c.py script
### Pin Layout
[[https://github.com/Yasu31/fantastic-octo-parakeet/blob/master/img/raspi.png]]
### reference
* [How to Work with I2C Communication in Raspberry Pi
](http://radiostud.io/howto-i2c-communication-rpi/)
* [Github for the tutorial above](https://github.com/suryasundarraj/rpi-series)
