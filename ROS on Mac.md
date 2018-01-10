# Install
just run:
```
sudo apt dist-upgrade;sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list';wget http://packages.ros.org/ros.key -O - | sudo apt-key add -;sudo apt update;sudo apt install ros-kinetic-desktop-full;sudo rosdep init;rosdep update;echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc;source ~/.bashrc;mkdir -p ~/catkin_ws/src;cd catkin_ws;sudo apt install python-catkin-tools;catkin build;echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```
irteusglで"no display is found"となってしまう...

# tidbits
## speed up Ubuntu
[How to Speed up Ubuntu 16.04 and 17.04 in VirtualBox](https://www.linuxbabe.com/virtualbox/speed-up-ubuntu-virtualbox)

## RVIZ doesn't work
on VirtualBox

[doesn't seem to work](https://answers.ros.org/question/228823/vm-rviz-inits-but-crashes-shortly-after-start/) when 3D acceleration is enabled on VirtualBox...

One long-term solution is to [get VMware](https://blogs.vmware.com/kb/2015/04/import-oracle-virtualbox-virtual-machine-vmware-fusion-workstation-player.html)
↓
## RVIZ works on VMware, but the navigation demo is agonizingly slow...
works fine for other, less cpu-intensive applications

Gazebo doesn't work on VMWare when 3D acceleration is enabled -> add "export SVGA_VGPU10=0" to ~/.bashrc([source:VMWareでvmw_ioctl_command error Invalid argument.で落ちる場合](https://qiita.com/kkoba84/items/dfa23f87b0c94d0a6935))

[Install open-vm-tools and open-vm-tools-desktop](https://qiita.com/y_minowa/items/8032a80b02432db0f5c2)
## possible solution in the future: dual boot
better ask someone first...

## subscribing to rostopics from another computer
Make sure that both computers are on the same network. Then, set ROS_IP and ROS_HOSTNAME to each computer's own IP address. That can be done immediately with `rossetip`, one of the tools included in `ros-kinetic-jsk-tools`. (This must be done on both of the PCs! )
Also, set ROS_MASTER_URI to:
* for the master computer, `$export ROS_MASTER_URI=http://localhost:11311`
* for the guest(?) computer, `$export ROS_MASTER_URI=http://<IP address of master>:11311`

http://wiki.ros.org/ROS/NetworkSetup

I was STILL unable to set up two-way communication- It was due to the combination of eduroam and vmware; eduroam didn't let the virtual machine use the "bridged connection", without which the Pi can't find the VM Ubuntu. (that's why Pi can't ping VM but the other way around was possible) So use other wifi available instead.
## CONNECTING BETWEEN UBUNTU ON VMWARE and raspi
http://aelkus.github.io/blog/2016-02-17-robot_networking.html

https://askubuntu.com/questions/894036/what-is-the-current-best-way-to-dual-boot-a-mac-with-ubuntu-on-the-latest-10-12

https://ottan.xyz/el-capitan-ubuntu-dual-boot-4020/

https://www.lifewire.com/dual-boot-linux-and-mac-os-4125733

https://answers.ros.org/question/41987/dual-boot-ubuntu-vs-virtualization/

https://linuxnewbieguide.org/how-to-install-linux-on-a-macintosh-computer/

https://linuxnewbieguide.org/how-to-install-linux-on-a-macintosh-computer/
