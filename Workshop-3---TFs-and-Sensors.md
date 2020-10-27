# Task 0: Update system

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install today's packages: 
    ```
    sudo apt-get install \
        ros-melodic-opencv-apps \
        ros-melodic-rqt-image-view \
        ros-melodic-uol-cmp9767m-base \
        ros-melodic-find-object-2d \
        ros-melodic-video-stream-opencv \
        ros-melodic-topic-tools \
        ros-melodic-rqt-tf-tree
    ```
* make sure to close all terminals and open them fresh after the update
* __ALSO, THIS WEEK IS A GOOD TIME TO CATCH UP WITH PREVIOUS WEEKS IF YOU STILL HAVE TO!__

# Task 1: Sensors (fairly quick, no more than 15 minutes on this!)

* Try the new simulation environment (You will know how to start it, right?)
* start rviz with a provided config: 

      rviz -d `rospack find uol_cmp9767m_base`/rviz/two_robots.rviz

  (you may also then save your own config based on this one)
* explore the different sensors in greater details. Find out what type of data they are and on which topics they publish.
* make the robot move again and watch the output of the different sensors. 
* (optional) if you managed a robot last week to roam and avoid obstacles, why not try two this time?

# Task 2: TF tree and sensing

1. Display the *tf tree* of the Thorvald robot (`rosrun rqt_tf_tree rqt_tf_tree`), explain what a *frame* is (http://wiki.ros.org/tf might help, as might this [scientific paper](http://wiki.ros.org/Papers/TePRA2013_Foote?action=AttachFile&do=view&target=TePRA2013_Foote.pdf))
1. find a way to display the position of the robot's Kinect camera (frame `thorvald_001/kinect2_rgb_optical_frame`) in global (`thorvald_001/odom`) coordinates
    * you may either implement Python code, following the [TranformListener example](http://wiki.ros.org/tf/TfUsingPython#TransformListener) or the given [`tf_listener.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/tf_listener.py), or
    * figure out how to use a command-line tool: `rosrun tf tf_echo`
1. Based on the given [`tf_listener.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/tf_listener.py) and on last week's [`mover.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/mover.py), devise your own Python code. Create a publisher that publishes `geometry_msgs/PoseStamped` messages at the position of the *closest* laser scan reading and display this pose in Rviz. Some useful pointers:
    * First, answer which frame the laser scans are in!
    * If you wonder how to get from `ranges` to coordinates, the community is never far away: https://answers.ros.org/question/304562/x-y-and-z-coordinates-in-laserscan/
    * (*optional*) For the fun of it, transform the `PoseStamped` from the robot that perceived it, into the `base_link` of the other robot and print on screen.
1. *(also somewhat optional):* Roam the field and call the ROS service (`/spray`) any time you see something green on the floor. 

# Sneak Peak (optional): Fun with OpenCV and ROS

THIS IS PURELY OPTIONAL. ONLY ENGAGE IF THE ABOVE ALL WORKS. IT'S TO GIVE YOU SOMETHING TO EXPLORE FURTHER.

## providing an image stream and view it

* provide an image stream from live camera on topic `/cam/image_raw`: `roslaunch video_stream_opencv camera.launch video_stream_provider:=/dev/video0 camera_name:=cam visualize:=true`
* provide an image stream from a video file on topic `/cam/image_raw`: `roslaunch video_stream_opencv camera.launch video_stream_provider:=video.mp4 camera_name:=cam visualize:=true`
* relay a topic (useful to feed link up two pipelines), e.g. `rosrun topic_tools relay /thorvald_001/kinect2_camera/hd/image_color_rect /cam/image_raw`
* view image streams: `rqt_image_view`
* measure the frequency of an image topic: `rostopic hz`

## Some coding practice in Python using `cv_bridge`

1. create a catkin package `my_opencv_test`, which should depend on `cv_bridge` and `rospy` (remember how to do that?)
1. be inspired by the implementation of [`opencv_bridge.py`](https://github.com/LCAS/teaching/blob/kinetic/cmp3103m-code-fragments/scripts/opencv_bridge.py) and code some small piece of python code that subscribes to the simulated kinetic of your Thorvald robot, and e.g. masks our any green stuff in the image
1. (optional) also publish the result from the above operation

## Using more advanced CV
 
## Some OpenCV nodes readily available (it's about not reinventing the wheel, right?)

* Look at http://wiki.ros.org/opencv_apps
* install with `sudo apt-get install ros-melodic-opencv-apps`
* e.g. run any of the following:
	* `rosrun opencv_apps simple_flow image:=/cam/image_raw`
	* `rosrun opencv_apps find_contours image:=/cam/image_raw`
	* always view output with `rqt_image_view`

## Existing 2D Object Detector Tools based on local features

* read http://introlab.github.io/find-object/ and http://wiki.ros.org/find_object_2d
* read about the feature detectors and descriptors used in the [OpenCV Documentation](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_feature2d/py_table_of_contents_feature2d/py_table_of_contents_feature2d.html)
* install with `sudo apt-get install ros-melodic-find-object-2d`
* run as `rosrun find_object_2d find_object_2d image:=/cam/image_raw`
* train objects and try different features


## running Yolo (if you have time):

First, read about [yolo](https://pjreddie.com/darknet/yolo/), and even the original [yolo paper](https://pjreddie.com/media/files/papers/yolo_1.pdf)

1. clone into your workspace `git clone --recursive https://github.com/leggedrobotics/darknet_ros.git`
1. install its depepndencies: `rosdep update; rosdep install --from-paths . -i -y`
1. build it: `catkin_make`
1. edit `./darknet_ros/darknet_ros/config/ros.yaml` to use the correct image topic, e.g.: 
	```
	  camera_reading:
	    topic: /cam/image_raw
    	queue_size: 1
    ```
1. source your workspace and run as `roslaunch darknet_ros darknet_ros.launch`



        
