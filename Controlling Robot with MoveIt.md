# Controlling Robot with MoveIt!

[Source code of MoveIt!](https://github.com/ros-planning/moveit): Since I plan to use the Python interface, [the code for move_group.py should come useful](https://github.com/ros-planning/moveit/blob/kinetic-devel/moveit_commander/src/moveit_commander/move_group.py)

[Tutorial for Python interface](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/scripts/doc/move_group_python_interface_tutorial.html)

## Generate robot to move with MoveIt!
http://moveit.ros.org/install/

`roslaunch moveit_setup_assistant setup_assistant.launch`

if the setup assistant can't be launched, `sudo apt upgrade`, per [this](https://answers.ros.org/question/221569/error-when-creating-moveit-package-for-an-industrial-robot/)

There is a bug in RVIZ where the interactive marker can't be displayed, so I had to compile from [source](https://github.com/ros-visualization/rviz), as written in the [User guide](http://wiki.ros.org/rviz/UserGuide) and then `sudo apt install ros-kinetic-moveit-ros-visualization`(suggested [here](https://answers.ros.org/question/192369/moveit-rviz-plugin-error/)) along with doing a bunch of other stuff to get it to work...

Set up to do "position only IK" (3DOF): [Kinematics/Parameters](http://docs.ros.org/hydro/api/pr2_moveit_tutorials/html/kinematics/src/doc/kinematics_configuration.html) - in kinematics.yaml, set`position_only_ik: True`

### controllers.yaml
http://docs.ros.org/hydro/api/pr2_moveit_tutorials/html/planning/src/doc/controller_configuration.html, http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/src/doc/controller_configuration.html
```yaml
controller_list:
  - name: manipulator_controller
    action_ns: follow_joint_trajectory
    type: FollowJointTrajectory
    default: true
    joints:
      - link0_link1_joint
      - link1_link2_joint
      - link2_link3_joint
      - link3_link4_joint
      - link4_link5_joint
      - link5_link6_joint
  - name: gripper_controller
    joints:
      - link6_link7_joint

```
This publishes to rostopic /manipulator_controller/follow_joint_trajectory/. An "action server" is required to be running.(which I still have no idea what it is... I will read about it more later after exams)

[My robot must include a FollowJointTrajectory action](https://answers.ros.org/question/71824/gazebo-and-moveit-moveitsimplecontrollermanager-and-sending-joint-trajectory-messages/)

[Moving the arm using the Joint Trajectory Action](http://wiki.ros.org/pr2_controllers/Tutorials/Moving%20the%20arm%20using%20the%20Joint%20Trajectory%20Action#The_Joint_Trajectory_Action_Interface)

and FollowJointTrajectory is included in control_msgs, which you must first install like:
`sudo apt install ros-kinetic-control-msgs`

After searching aimlessly for hours, decided to see ROS tutorials: [Create a MoveIt Package for an Industrial Robot](http://wiki.ros.org/Industrial/Tutorials/Create_a_MoveIt_Pkg_for_an_Industrial_Robot#Connect_to_a_Real_Robot)
https://groups.google.com/forum/#!msg/swri-ros-pkg-dev/VK9odnlU6Pw/JvQL9cNkPQQJ
http://wiki.ros.org/industrial_robot_client/generic_implementation
>If desired, your robot can use the joint_trajectory_action in the industrial_robot_client package to manage the action interface. If so, your robot node is only required to subscribe/publish a few basic topic streams:
>
>publish feedback_states (control_msgs/FollowJointTrajectoryFeedback)
>subscribe joint_path_command (trajectory_msgs/JointTrajectory)

So install ros-kinetic-industrial-client, and call
```xml
<!-- joint_trajectory_action: provides actionlib interface for high-level robot control -->
  <node pkg="industrial_robot_client" type="joint_trajectory_action" name="joint_trajectory_action"/>
```
## What I did for the 自主プロ:
This should probably only be a temporary implementation: it's very sloppy

Implemented an "action server" from [ROS answers: Implement MoveIt! on Real Robot](https://answers.ros.org/question/192739/implement-moveit-on-real-robot/), which is to say I made catkin package "action_server" and created src/action_server.cpp, which is mostly taken from this link, then set it up as an executable, by adding in CMakeLists.txt:
```
add_executable(action_server src/action_server.cpp)
target_link_libraries(action_server ${catkin_LIBRARIES})
```
In a Python script, set up a callback function for rostopic /joint_trajectory_action/goal, which is in [FollowJointTrajectoryActionGoal](http://docs.ros.org/fuerte/api/control_msgs/html/msg/FollowJointTrajectoryActionGoal.html) format, then
* FollowJointTrajectory.goal.trajectory.points[i]: ith time
* FollowJointTrajectory.goal.trajectory.points[i].positions[j]: ith time, jth joint
* FollowJointTrajectory.goal.trajectory.joint_names[j]: jth joint name

## move robot to preset pose
use [named targets](https://answers.ros.org/question/253399/easy-access-to-robot-poses-created-using-the-moveit-setup-assistant/): [documentation](http://docs.ros.org/indigo/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroup.html#af6850334bb1b4f12e457257550d5f92c)

## [MoveIt! Tutorials](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/src/doc/move_group_interface_tutorial.html)

* plan Cartesian Paths by specifying list of waypoints.
* add/remove/attach/detach objects by defining [CollisionObject Message](http://docs.ros.org/kinetic/api/moveit_msgs/html/msg/CollisionObject.html). Send to `planning_scene_interface.addCollisionObjects()`

## Collision Objects
Use the `PlanningSceneInterface.add_mesh()` method(see [PlanningSceneInterface source code](https://github.com/ros-planning/moveit_commander/blob/indigo-devel/src/moveit_commander/planning_scene_interface.py)). Be careful about the STL file path- The python program is not run from where the program is, so you must provide the absolute path of the STL file. I did it by using `os.path.join(rospkg.RosPack().get_path("mayfes"), "./path/to/stl")`. Also, calling `add_mesh()` once is not enough, if you want to attach the collision object to a moving frame. Call it every time you want to update its position!

## Issue with pyassimp ...
`add_mesh()` may not work, if you don't have assimp.

* [moveit_commander fails in Kinetic due to pyassimp regression #86](https://github.com/ros-planning/moveit/issues/86)

1. git clone assimp, create makefile with `cmake CMakeLists.txt -G 'Unix Makefiles'`
1. sudo make install


## links I should really read:
http://wiki.ros.org/robot_mechanism_controllers/JointTrajectoryActionController

http://clopema.felk.cvut.cz/redmine/projects/clopema/wiki/Sending_trajectory_to_the_controller

http://wiki.ros.org/actionlib_tutorials

http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionServer%28ExecuteCallbackMethod%29

http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionServer%28GoalCallbackMethod%29
