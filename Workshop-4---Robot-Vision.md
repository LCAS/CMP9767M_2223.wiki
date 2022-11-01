# Preparations

Check back to week 1 if you need an update on your working environment.

# Task 0: Catch-up

Make sure you have worked through the main workshops to date, in particular make sure you managed to make the robot move around (you _must_ understand what [`mover.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/mover.py) does). If you are unsure, talk to the module delivery team.

# Task 1: Familiarise yourself with the various simulation environments

Read [[Launching the Simulation]] and try out different worlds. Focus on the ones that have “small” and/or “coarse” in their name as they don’t require so much resources and should run more smoothly. You can also add the argument `gui:=false` when you launch it to remove the simulation visualisation. Discuss the different growth stages and consider which one you will initially use for your assessment.

Now, let us move the robot around your simulated environment using the rviz interface. For that, you need to change the navigation goal topic by selecting from the rviz menu "Panels/Tool Properties" and prepending `/thorvald_001` to the 2D Nav Goal topic. You should be able now to send the robot from the rviz interface to any place by specifying 2D Nav Goal from the top menu. You can select the target position of the robot in the map and its orientation using an arrow.

# Task 2: OpenCV and ROS

## Streaming and viewing images

* launch the simulator as before
* view image streams whilst driving the robot around: `rqt_image_view` (e.g. visualise the camera's image from topic `/thorvald_001/kinect2_front_camera/hd/image_color_rect`)
* measure the frequency of an image topic: `rostopic hz <topic_name>`

## Coding practice in Python using `cv_bridge`

* create a catkin package `my_opencv_test`, which should depend on `cv_bridge` and `rospy` (remember how to do that?)
* be inspired by the following example [`opencv_test.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/opencv_test.py) and code some small piece of python code that subscribes to the simulated Kinect camera of your Thorvald robot, and e.g. masks out any green stuff in the image. For masking out, the OpenCV function [`inRange`](https://docs.opencv.org/3.4/da/d97/tutorial_threshold_inRange.html) can be quite handy as also used in [this code](https://github.com/LCAS/teaching/blob/42132582719f52c6e941b2d7eb372715a530f856/cmp3103m-code-fragments/scripts/color_contours.py#L33-L35)
* Publish and visualise the result from the above operation (e.g. publish your own ROS image from your OpenCV image, and display it in something like `rqt_image_view`)

## Readily available OpenCV nodes

* Look at [http://wiki.ros.org/opencv_apps](http://wiki.ros.org/opencv_apps)
* install with `sudo apt-get update && sudo apt-get install ros-noetic-opencv-apps`
* e.g. run any of the following:
	* `rosrun opencv_apps simple_flow image:=/thorvald_001/kinect2_front_camera/hd/image_color_rect`
	* `rosrun opencv_apps find_contours image:=/thorvald_001/kinect2_front_camera/hd/image_color_rect`
	* you can view the output using `rqt_image_view` and look for a specific topic name (e.g. for `simple_flow` that should be `simple_flow_xxx/image`)

# Task 3: More fun with Computer Vision (_optional_) 

These tasks benefit from a live camera stream which is impractical in our lab setup. Therefore attempt these tasks if you either have access to the camera or a suitable video stream.

## 2D Object Detection

### Local feature-based
* read [http://introlab.github.io/find-object/](http://introlab.github.io/find-object/) and [http://wiki.ros.org/find_object_2d](http://wiki.ros.org/find_object_2d)
* read about the feature detectors and descriptors used in the [OpenCV Documentation](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_feature2d/py_table_of_contents_feature2d/py_table_of_contents_feature2d.html)
* install with `sudo apt-get install ros-noetic-find-object-2d`
* run as `rosrun find_object_2d find_object_2d image:=<image_topic>`
* train different objects and try different features
* Download the bag file from [https://lcas.lincoln.ac.uk/nextcloud/index.php/s/QQ3fTkYdoD4biaz](https://lcas.lincoln.ac.uk/nextcloud/index.php/s/QQ3fTkYdoD4biaz) and use it as an image source. Train a strawberry detector using one of the local features and see how many can be counted using a single template.

### YOLO
First, read about [YOLO](https://pjreddie.com/darknet/yolo/), and even the original [paper](https://pjreddie.com/media/files/papers/yolo_1.pdf).

* clone into your workspace `git clone --recursive https://github.com/leggedrobotics/darknet_ros.git`
* install its depepndencies: `rosdep update; rosdep install --from-paths . -i -y`
* build it: `catkin_make`
* edit `./darknet_ros/darknet_ros/config/ros.yaml` to use the correct image topic, e.g.: 
	```
	  camera_reading:
	    topic: /camera/camera2/color/image_raw
    	queue_size: 1
    ```
* source your workspace and run as `roslaunch darknet_ros darknet_ros.launch`



       