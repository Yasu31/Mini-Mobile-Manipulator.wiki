# Camera

## publish USB camera as ROS node
* [Cameras -ROS.org](http://wiki.ros.org/Sensors/Cameras)
* [How to connect to an IEEE 1394 camera](http://wiki.ros.org/camera1394/Tutorials/ConnectingToIEEE1394Camera)
Get the `ros-kinetic-camera1394` package. Also get the `coriander` package for checking connectivity to cameras
## USB camera### [How to Connect to an IEEE 1394 Camera](http://wiki.ros.org/camera1394/Tutorials/ConnectingToIEEE1394Camera)
Get the camera1394 package with `sudo apt install ros-kinetic-camera1394; rosdep install camera1394; rosmake camera1394`

Use the "coriander" tool to check connectivity to IIDC cameras.

But this doesn't work for my camera...

### [cv_camera driver](http://wiki.ros.org/cv_camera)
```
sudo apt install ros-kinetic-cv-camera
rosparam set cv_camera/device_id 1
rosrun cv_camera cv_camera_node
```
This one works!

### [ROS cameras](http://wiki.ros.org/Sensors/Cameras)
`sudo apt install ros-kinetic-camera-calibration` for calibration


## publish RasPi camera as ROS node
[raspicam_node](https://github.com/UbiquityRobotics/raspicam_node) seems perfect for my purpose

roslaunch raspicam_node camerav1_1280x720.launch

use `rosrun image_view image_view image:=/raspicam_node/image _image_transport:=compressed` to view it

### Topics
* /raspicam_node/compressed: Publishes sensor_msgs/CompressedImage with jpeg from the camera module.
* /raspicam_node/camera_info: Publishes sensor_msgs/CameraInfo camera info for each frame.
### Services
* /set_camera_info: Used to update calibration info for the camera.
Parameters:
* camera_frame_id (tf frame): The frame identifier to associate the camera.
* camera_info_url: The URL of the camera calibration .yaml file.
* camera_name (string): The name of the camera, should match with name in camera_info file.
* framerate (fps): Framerate to capture at. Maximum 90fps
* height (pixels): Height to capture images at.
* width (pixels): Width to capture images at.
* quality (0-100): Quality of the captured images.


## get positions of AR markers with [AR_track_alvar](http://wiki.ros.org/ar_track_alvar) library
tutorial thing: [ARタグの姿勢を取得](http://ishi.main.jp/ros/ros_ar_indiv.html)
http://wikiwiki.jp/naonaorange/?ROS%2FPackage%2Far_track_alvar
https://github.com/ros-perception/ar_track_alvar/blob/kinetic-devel/ar_track_alvar/launch/pr2_indiv.launch

base launch file on pr2_indiv_no_kinect.launch

This only reads sensor_msgs/Image and not sensor_msgs/CompressedImage(which is the output of raspicam_node), so I rewrote raspicam_node to output sensor_msgs/Image. Hopefully it'll work...

-> it didn't. I must [convert the compressed image to image](https://answers.ros.org/question/35183/compressed-image-to-image/), using republish
`rosrun image_transport republish compressed in:=(in_base_topic) raw out:=(out_base_topic)`
In this case,
```
rosrun image_transport republish compressed in:=/raspicam_nodimage raw out:=/raspicam_node/image/image_raw
```
I can put this in a launch file as a node. Use args="compressed in:=/raspicam_nodimage raw out:=/raspicam_node/image/image_raw"(http://wiki.ros.org/roslaunch/XML/node)


The launch file for AR_track_alvar is in mmm_control package, name ar_track.launch. You can see the visualization by subscribing to /visualization_marker in RVIZ.

So, to get marker recognition...
```
in separate terminals,
$roslaunch mmm_control robot.launch
$rosrun image_transport republish compressed in:=/raspicam_node/image raw out:=/raspicam_node/image/image_raw
$roslaunch mmm_control ar_track.launch
