# Camera

## publish RasPi camera as ROS node
[raspicam_node](https://github.com/UbiquityRobotics/raspicam_node) seems perfect for my purpose

roslaunch raspicam_node camerav1_1280x720.launch

use `rosrun image_view image_view image:=/camera/image _image_transport:=compressed` to view it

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
