# ROS on Raspberry Pi
Setting up the Raspberry Pi for use on this project. Specifically,
* Use Ubuntu Mate on Raspberry Pi
* Install ROS kinetic
* setup SSH and a way to use it headless(by speaking out loud its IP address)

## connect to wifi
```sudo nmcli d wifi connect <your SSID> password <your password> iface wlan0```
but it feels stupid setting up wifi with CUI, so might as well temporarily enable GUI. (IP email at boot is disabled after this switch, you must configure it again)

## Installing Ubuntu
1. [Install Ubuntu Mate](https://ubuntu-mate.org/raspberry-pi/) on Raspberry Pi. Write to a micro SD card. To write to the SD card, I used gnome-disk-utility, which is the "disk" application on Ubuntu. On Mac or Windows, [Etcher](etcher.io) is probably much much better than using a stupid character-only interface.
Hope the "failed to start load kernel modules" error at boot doesn't cause problems with connecting to Arduino and such...(to [enable SSH](https://askubuntu.com/questions/921258/how-to-enable-ssh-on-boot-in-ubuntu-mate))

1. I was not able to connect to wifi through the GUI, I instead had to do it through the terminal as such:
```
$sudo service NetworkManager restart (I don't know if this is really necessary)
$nmcli con show (shows list of wifi networks available)
$nmcli connection up <wifi SSID>
```
1. Go to System -> Administration -> Software & Updates and check the checkboxes to repositories to allow “restricted,” “universe,” and “multiverse.”([per this "intorobotics" ite](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/))

1. try installing something, like fish or sl. You probably can't. There's an error like
```
E: Could not get lock /var/lib/dpkg/lock - open (11 Resource temporarily unavailable)
E: Unable to lock the administration directory (/var/lib/dpkg/) is another process using it?  
```
So [per this website](https://askubuntu.com/questions/15433/unable-to-lock-the-administration-directory-var-lib-dpkg-is-another-process),
```
sudo rm /var/lib/apt/lists/lock
```

## Installing ROS
mostly based on the [intorobotics website](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/)
1. update packages. This could take ~90minutes. (per "Robot System" class notes)
```
sudo apt dist-upgrade
```
1. setup source and key (I have no idea what I'm doing)
```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
sudo apt update
```
1. Install (this also takes like an hour)
```
sudo apt install ros-kinetic-desktop-full
```
1. Initialize rosdep
```
sudo rosdep init
rosdep update
```
1. set ROS environment variables
```
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
1. install python-catkin-tools(which includes "catkin build")
```
sudo apt install python-catkin-tools
```
1. create & initialize catkin workspace
```
mkdir -p ~/catkin_ws/src
cd catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin build

echo “source ~/catkin_ws/devel/setup.bash” >> ~/.bashrc
source ~/.bashrc
```
1. done! play aroung like:
```
roscore
rosrun turtlesim turtlesim_node
rosrun turtlesim turtle_teleop_key
```
1. btw you can make it speak with
```
espeak "I can speak!"
```
1. to string it together,
```
sudo apt dist-upgrade
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
sudo apt update
sudo apt install ros-kinetic-desktop-full
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
mkdir -p ~/catkin_ws/src
cd catkin_ws/src
catkin_init_workspace
cd ~/catkin_ws/
catkin build
echo “source ~/catkin_ws/devel/setup.bash” >> ~/.bashrc
source ~/.bashrc
```
## Using SSH
1. on client computer,
```
ssh pi@192.168.3.255
```
It will probably fail. Do `sudo raspi-config` and enable SSH.
```
to do SSH, refer to [this page](https://github.com/Yasu31/transformer-robots-seminar)

### SSH just with `ssh pi@<hostname>.local`
* https://www.raspberrypi.org/forums/viewtopic.php?t=7280
The MMM Pi's hostname is *mmm*

## setup environment for Remote Desktop
```
sudo apt install xrdp
sudo systemctl enable xrdp

```

## [send files through SSH](https://help.ubuntu.com/community/SSH/TransferFiles)

scp <file> <username>@<IP address or hostname>:<Destination>

## [mount a remote system through SSH](https://github.com/libfuse/sshfs)

this allows you to use the files as though it's on your computer
    $ sshfs euclid@192.168.97.159:/home/euclid/Documents/GitHub/transformer-robots-seminar ~/Documents/test
to unmount,
    $ fusermount -u ~/Documents/test
Or
    $ umount ~/Documents/test
