# Make the robot ROS compatible

## Multiple catkin workspaces
[ROS catkin tutorials: Overlaying with catkin workspaces](http://wiki.ros.org/catkin/Tutorials/workspace_overlaying)

"Overlaying refers to building and using a ROS package from source on top of an existing version of that same package. " -> I can have multiple versions of ROS programs, or multiple catkin workspaces.
```
create new catkin workspace
$ mkdir overlay_ws
$ cd ~/overlay_ws
prepare src folder (this apparently works even when there is already a older names "src"; this way, I was able to work on a ROS project I found on GitHub. You may need to delete file called .rosinstall at src/.)
$ wstool init src
add ROS packages
$ cd ~/overlay_ws/src
$ wstool set ros_tutorials --git git://github.com/ros/ros_tutorials.git
$ wstool update
I don't really have to use wstool to import files to /src.

$ source /opt/ros/lunar/setup.bash
$ cd ~/overlay_ws/
$ catkin build

$ source devel/setup.bash
```
## Create catkin package
[ROS Tutorials: catkin creating package](http://wiki.ros.org/ROS/Tutorials/catkin/CreatingPackage)

But before that... [what is catkin](http://wiki.ros.org/catkin/conceptual_overview)?
"the official build system of ROS"(Build systems are software tools designed to automate the process of program compilation. [cs.virginia.edu](https://www.cs.virginia.edu/~dww4s/articles/build_systems.html))

must include
* a catkin compliant package.xml file.
* CMakeLists.txt which uses catkin.
```
$ catkin_create_pkg <package name> std_msgs rospy roscpp
```
edit the package.xml with your information.

## contents of catkin package
(This is heavily based on the ROS arm project by jmichels)
### src/mmm_control
### src/mmm_description
Defines the robot. Contains URDF file. mmm is the name of the robot(Mini Mobile Manipulator). Comments for some of the files:
* descriptions.launch: loads the robot's URDF to parameter robot_description.
* rviz.launch: launches rviz... the config file for RVIZ(extension is "??.rviz") can be loaded.
* mmm.rviz: config file for RVIZ
* mmm.urdf.xacro: URDF file (written with the xacro macro as well) of the robot.
### src/mmm_gazebo
### src/mmm_moveit
* moveit.launch
## create URDF
### complete workflow
<!-- explain about the URDF file, STLs and the macros I wrote. Make it so I can totally replicate what I did, later! -->
<!-- maybe use photos too -->
Mostly based on [ROS-Industrial Create a URDF for an Industrial Robot](http://wiki.ros.org/Industrial/Tutorials/Create%20a%20URDF%20for%20an%20Industrial%20Robot)
1. open one link on your CAD software
1. align CAD model so X axis is forward, Z axis is up(when the robot is at its initial position)
1. move CAD model so that the origin is at the joint on the base side. These steps aren't really necessary, but by doing this it's easier to assemble the robot later
![urdf cad](https://github.com/Yasu31/Mini-Mobile-Manipulator/blob/master/img/urdf_cad.png)
1. export as STL.
1. Use that STL in the URDF file like this: ```<mesh scale="0.001 0.001 0.001" filename="package://mmm_description/meshes/link0.stl"/>``` scaling is necessary because the units in Fusion 360 is millimeters, while in URDF it's meters.
1. create joints and links. It would typically be like:
```xml
<!-- "index" contains index of the joint -->
<!-- creates joint between link {index-1} and {index} -->
<joint name="link${index-1}_link${index}_joint" type="revolute">
  <parent link="link${index-1}"/>
  <child link="link${index}"/>
  <!-- In CAD, find out the position of the joint on link{index-1}.  -->
  <origin xyz="0.1 0.3 0"/>
  <axis xyz="0 1 0"/>
  <limit
    effort="40.0"
    velocity="1.0"
    lower="${-PI}"
    upper="${PI}"/>
</joint>

<!-- creates link {index} -->
<link name="link${index}">
  <visual>
    <geometry>
      <!-- the STL is exported from Fusion 360 in millimeters, while URDF expects it in meters.
    Therefore, scaling is required. -->
      <mesh scale="0.001 0.001 0.001" filename="package://mmm_description/meshes/link${index}.stl"/>
    </geometry>
    <material name="gray"/>
  </visual>
  <!--
  <collision></collision>
  <inertial></inertial> -->
</link>
```

## get current joint positions
cf. [Using the robot state publisher on your own robot](http://wiki.ros.org/robot_state_publisher/Tutorials/Using%20the%20robot%20state%20publisher%20on%20your%20own%20robot)

I need to create a ROS node that publishes [JointState](http://docs.ros.org/api/sensor_msgs/html/msg/JointState.html) to rostopic joint_states. That is done in the code arduino_ROS_bridge.py. This also imports the i2c.py code that deals with i2c communication with the Arduino.

Before running that Python code, I needed to install quite a few programs:
```
pip3 install pyYAML
pip3 install rospkg
pip3 install catkin_pkg
and some more stuff
```
Example of a python script publishing to a rostopic [can be found here](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29).

## Control actual robot arm through ROS
I'm not really sure where to start... I'll need to send commands about joint angles, and also receive data about the actual angles as well(and the two data won't necessarily match.) Resources probably useful are:
* [ROS control](http://wiki.ros.org/ros_control)
* [Using the robot state publisher on your own robot](http://wiki.ros.org/robot_state_publisher/Tutorials/Using%20the%20robot%20state%20publisher%20on%20your%20own%20robot)
* [ros_control: an overview](https://vimeo.com/107507546)
* (Using ROS on your custom robot)[http://wiki.ros.org/ROS/Tutorials#Using_ROS_on_your_custom_Robot]

## Launch files
use [`<include>`](http://wiki.ros.org/roslaunch/XML/include) to call launch files from launch files

make the script executable with `chmod +x script.py`

## links
* [ROS arm project on GitHub by jmichiels](https://github.com/jmichiels/arm): I referenced this project quite a lot in creating my code.
* [Five DOF arm project on GitHub by ferasboulala](https://github.com/ferasboulala/five_dof_robot_arm)
* [URDF tutorial: Building a Visual Robot Model with URDF from Scratch](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Visual%20Robot%20Model%20with%20URDF%20from%20Scratch)
* [ロボットをURDFで記述する](http://ishi.main.jp/ros/ros_create_urdf.html)
* [ROS-Industrial Create a URDF for an Industrial Robot](http://wiki.ros.org/Industrial/Tutorials/Create%20a%20URDF%20for%20an%20Industrial%20Robot)
* [URDF XML specifications](http://wiki.ros.org/urdf/XML)
* [GitHub robot arm projects](https://github.com/topics/robot-arm)

# set up to use with MoveIt!
[Moveit setup assistant](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html)
