# ROS on Raspberry Pi
## Installing Ubuntu
1. [Install Ubuntu Mate](https://ubuntu-mate.org/raspberry-pi/) on Raspberry Pi. Write to a micro SD card, per this website. To write to the SD card, I used gnome-disk-utility, which is the "disk" application on Ubuntu.
Hope the "failed to start load kernel modules" error at boot doesn't cause problems with connecting to Arduino and such...(to [enable SSH](https://askubuntu.com/questions/921258/how-to-enable-ssh-on-boot-in-ubuntu-mate))

1. I was not able to connect to wifi through the GUI, I instead had to do it through the terminal as such:
```
$sudo service NetworkManager restart (I don't know if this is really necessary)
$nmcli con show (shows list of wifi networks available)
$nmcli connection up <wifi SSID>
```

1. Go to System -> Administration -> Software & Updates and check the checkboxes to repositories to allow “restricted,” “universe,” and “multiverse.”([per this site](https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/))

1. try installing something, like fish or sl. You probably can't. There's an error like
```
E: Could not get lock /var/lib/dpkg/lock - open (11 Resource temporarily unavailable)
E: Unable to lock the administration directory (/var/lib/dpkg/) is another process using it?  
```
So [per this website](https://askubuntu.com/questions/15433/unable-to-lock-the-administration-directory-var-lib-dpkg-is-another-process),
```
sudo rm /var/lib/apt/lists/lock
```

1. update packages. This could take ~90minutes. (per "Robot System" class notes)
```
sudo apt dist-upgrade
```
