# Task 0: Update system

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install today's packages: 
    ```
    sudo apt-get install \
        ros-kinetic-opencv-apps \
        ros-kinetic-rqt-image-view \
        ros-kinetic-uol-cmp9767m-base \
        ros-kinetic-find-object-2d \
        ros-kinetic-video-stream-opencv 
    ```
* make sure to close all terminals and open them fresh after the update

# Task 2: OpenCV and ROS

## Streaming and viewing images

* provide an image stream from a live camera on topic `/camera/image_raw`: `roslaunch video_stream_opencv camera.launch video_stream_provider:=/dev/video0 camera_name:=camera visualize:=true`
* provide an image stream from a video file on topic `/camera/image_raw`: `roslaunch video_stream_opencv camera.launch video_stream_provider:=video.mp4 camera_name:=camera visualize:=true`
* relay a topic (useful to link up two pipelines), e.g. `rosrun topic_tools relay /thorvald_001/kinect2_camera/hd/image_color_rect /camera/image_raw`
* view image streams: `rqt_image_view`
* measure the frequency of an image topic: `rostopic hz <topic_name>`

## Coding practice in Python using `cv_bridge`

* create a catkin package `my_opencv_test`, which should depend on `cv_bridge` and `rospy` (remember how to do that?)
* be inspired by the implementation of [`opencv_bridge.py`](https://github.com/LCAS/teaching/blob/kinetic/cmp3641m-code-fragments/scripts/opencv_bridge.py) and code some small piece of python code that subscribes to the simulated Kinect camera of your Thorvald robot, and e.g. masks out any green stuff in the image
* (optional) also publish the result from the above operation

# Task 3: More advanced CV
 
## Some OpenCV nodes readily available (it's about not reinventing the wheel, right?)

* Look at [http://wiki.ros.org/opencv_apps](http://wiki.ros.org/opencv_apps)
* install with `sudo apt-get install ros-kinetic-opencv-apps`
* e.g. run any of the following:
	* `rosrun opencv_apps simple_flow image:=/camera/image_raw`
	* `rosrun opencv_apps find_contours image:=/camera/image_raw`
	* always view output with `rqt_image_view`

## 2D Object Detection

### Local feature-based
* read [http://introlab.github.io/find-object/](http://introlab.github.io/find-object/) and [http://wiki.ros.org/find_object_2d](http://wiki.ros.org/find_object_2d)
* read about the feature detectors and descriptors used in the [OpenCV Documentation](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_feature2d/py_table_of_contents_feature2d/py_table_of_contents_feature2d.html)
* install with `sudo apt-get install ros-kinetic-find-object-2d`
* run as `rosrun find_object_2d find_object_2d image:=/camera/image_raw`
* train different objects and try different features

### YOLO
First, read about [YOLO](https://pjreddie.com/darknet/yolo/), and even the original [paper](https://pjreddie.com/media/files/papers/yolo_1.pdf).

* clone into your workspace `git clone --recursive https://github.com/leggedrobotics/darknet_ros.git`
* install its depepndencies: `rosdep update; rosdep install --from-paths . -i -y`
* build it: `catkin_make`
* edit `./darknet_ros/darknet_ros/config/ros.yaml` to use the correct image topic, e.g.: 
	```
	  camera_reading:
	    topic: /camera/image_raw
    	queue_size: 1
    ```
* source your workspace and run as `roslaunch darknet_ros darknet_ros.launch`



        
