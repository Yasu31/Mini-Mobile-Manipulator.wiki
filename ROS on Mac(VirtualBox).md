just run:
```
sudo apt dist-upgrade;sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list';wget http://packages.ros.org/ros.key -O - | sudo apt-key add -;sudo apt update;sudo apt install ros-kinetic-desktop-full;sudo rosdep init;rosdep update;echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc;source ~/.bashrc;mkdir -p ~/catkin_ws/src;cd catkin_ws;sudo apt install python-catkin-tools;catkin build;echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```
irteusglで"no display is found"となってしまう...
