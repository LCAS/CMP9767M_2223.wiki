# Preparations

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install today's packages: 
    ```
    sudo apt-get install \
        ros-melodic-opencv-apps \
        ros-melodic-rqt-image-view \
        ros-melodic-image-geometry \
        ros-melodic-uol-cmp9767m-base \
        ros-melodic-uol-cmp9767m-tutorial \
        ros-melodic-find-object-2d \
        ros-melodic-video-stream-opencv \
        ros-melodic-image-view

    ```
* make sure to close all terminals and open them fresh after the update

# Task 0: Catch-up

Make sure you have worked through the main workshops to date, in particular make sure you managed to make the robot move around (you _must_ understand what [`mover.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/mover.py) does. If you are unsure, talk to the demonstrators and the module delivery team.

# Task 1: Familiarise yourself with the launch file and the different simulation worlds

1. Consult the roslaunch website (and maybe the tutorial linked from there) to better understand roslaunch files (note: they are used to define the _orchestration_ of a bigger ROS system): http://wiki.ros.org/roslaunch
1. open https://github.com/LCAS/bacchus_lcas/blob/teaching/bacchus_gazebo/launch/vineyard_demo.launch and https://github.com/LCAS/bacchus_lcas/blob/teaching/bacchus_gazebo/launch/thorvald.launch and find out when and where `thorvald.launch` is included from `vineyard_demo.launch`
1. run `roslaunch --nodes bacchus_gazebo vineyard_demo.launch` and `roslaunch --files bacchus_gazebo vineyard_demo.launch`. What is shown on your screen?
1. run `roslaunch --ros-args bacchus_gazebo vineyard_demo.launch`, look at the argument `world_name` which you can use to tell the roslaunch command to start with a different simulation world. You can see all the worlds that exist by running `rosls bacchus_gazebo/worlds/`. Then you can set the `world_name` argument, e.g. to something like `vineyard_small_s4_coarse` (note that the `.world` should be omitted), i.e. `roslaunch bacchus_gazebo vineyard_demo.launch world_name:=vineyard_small_s4_coarse` (note the `:=`)

Now you can run the simulation with different worlds to later try your coursework in them.

# Task 2: OpenCV and ROS

## Streaming and viewing images

* launch the simulator as before
* view image streams: `rqt_image_view` (e.g. visualise the camera's image from topic `/thorvald_001/kinect2_camera/hd/image_color_rect`)
* measure the frequency of an image topic: `rostopic hz <topic_name>`

## Coding practice in Python using `cv_bridge`

* create a catkin package `my_opencv_test`, which should depend on `cv_bridge` and `rospy` (remember how to do that?)
* be inspired by the implementation of [`opencv_bridge.py`](https://github.com/LCAS/teaching/blob/kinetic/cmp3103m-code-fragments/scripts/opencv_bridge.py) and code some small piece of python code that subscribes to the simulated Kinect camera of your Thorvald robot, and e.g. masks out any green stuff in the image. For masking out, the OpenCV function [`inRange`](https://docs.opencv.org/3.4/da/d97/tutorial_threshold_inRange.html) can be quite handy as also used in [this code](https://github.com/LCAS/teaching/blob/42132582719f52c6e941b2d7eb372715a530f856/cmp3103m-code-fragments/scripts/color_contours.py#L33-L35)
* (optional) also publish and visualise the result from the above operation
* (optional) have the robot roaming (see the provided [`mover.py`](https://github.com/LCAS/CMP9767M/blob/4d673e60f6cc7a95aa0361c1faf268d95579e195/uol_cmp9767m_tutorial/scripts/mover.py#L31-L39) example to create a roaming robot, if you don't have your own implementation yet) and call the service `/spray` when it sees something green.

# Task 3: More advanced CV
## providing an image stream and view it

* provide an image stream from live camera on topic `/camera/image_raw`: `roslaunch video_stream_opencv camera.launch video_stream_provider:=/dev/video0 camera_name:=camera visualize:=true`
* provide an image stream from a video file on topic `/camera/image_raw`: `roslaunch video_stream_opencv camera.launch video_stream_provider:=video.mp4 camera_name:=camera visualize:=true`
* relay a topic (useful to feed link up two pipelines), e.g. `rosrun topic_tools relay /thorvald_001/kinect2_camera/hd/image_color_rect /camera/image_raw`
* view image streams: `rqt_image_view` or in rviz
* measure the frequency of an image topic: `rostopic hz`

## Some OpenCV nodes readily available (it's about not reinventing the wheel, right?)

* Look at [http://wiki.ros.org/opencv_apps](http://wiki.ros.org/opencv_apps)
* install with `sudo apt-get install ros-melodic-opencv-apps`
* e.g. run any of the following:
	* `rosrun opencv_apps simple_flow image:=/camera/image_raw`
	* `rosrun opencv_apps find_contours image:=/camera/image_raw`
	* always view output with `rqt_image_view`

## 2D Object Detection

### Local feature-based
* read [http://introlab.github.io/find-object/](http://introlab.github.io/find-object/) and [http://wiki.ros.org/find_object_2d](http://wiki.ros.org/find_object_2d)
* read about the feature detectors and descriptors used in the [OpenCV Documentation](https://docs.opencv.org/3.0-beta/doc/py_tutorials/py_feature2d/py_table_of_contents_feature2d/py_table_of_contents_feature2d.html)
* install with `sudo apt-get install ros-melodic-find-object-2d`
* run as `rosrun find_object_2d find_object_2d image:=/camera/image_raw`
* train different objects and try different features
* _optional_: download the bag file from [https://lcas.lincoln.ac.uk/nextcloud/index.php/s/QQ3fTkYdoD4biaz](https://lcas.lincoln.ac.uk/nextcloud/index.php/s/QQ3fTkYdoD4biaz) and use it as an image source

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

# Task 4: Image Geometry

First, make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder.

## Camera to image projection
Run `uol_cmp9767m_tutorial image_projection_1.py` node which projects a 3D point from the camera to image coordinates. What camera coordinates (x,y) correspond to the image borders of the Kinect sensor, assuming only points on the ground plane (z=0.5)?

## World to image projection
Run `uol_cmp9767m_tutorial image_projection_2.py` node. Note the coordinates of the ground point specified in the robot frame (`base_link`) transformed into the camera frame (`kinect2_rgb_optical_frame`). Change the node such that the transform expresses the central ground point in the camera coordinates (0,0,0.5) in the robot frame. Compare the results.

## Image to world projection
Change the orientation of the Kinect camera such it faces forward pointing at the ground at 45-degree angle (see `urdf/sensors.xarco` file and `kinect2_cam_or`, `kinect2_cam_op` and `kinect2_cam_oy` properties). Re-project the central pixel of the camera into a 3d ray and then calculate the distance from the centre of the sensor to the ground (see for example [ray vs plane intersection tutorial](https://www.scratchapixel.com/lessons/3d-basic-rendering/minimal-ray-tracer-rendering-simple-shapes/ray-plane-and-ray-disk-intersection)). Calculate the coordinates of the ground point in the camera coordinates and then transform the point into the robot frame.

# Task 5: 3D Vision with PCL
Explore pcl_ros functionality by running the following examples:
 * Publish a static transform between the base_link and pcd_link at 10 Hz (e.g. `tf static_transform_publisher 0 0 0 0 0 0 base_link pcd_link 10`).
 * Setup a `pcd_to_pointcloud` node to generate a point cloud based on the provided pcd file (`uol_cmp9767m_tutorial/models/ism_train_wolf.pcd`) in the `pcd_link` frame with 1Hz frequency
Visualise the point cloud in rviz. The wolf is quite large so you will need to adjust the point size and zoom out a lot.
 * Inspect and run the `uol_cmp9767m_tutorial passthrough.launch` nodelet which should filter out the wolf’s legs (it only lets z values above 30 m). Now modify the filter such it removes the wolf’s tail but does not affect the rest of its body.
 * Using the passthrough launch file as a template, setup and run the `StatisticalOutlierRemoval` filter. What value of the `mean_k` parameter starts to affect visually the resulting point cloud?
 * Using the passthrough launch file as a template, setup and run the `Voxelgrid` filter. What is the critical value of the `leaf_size` parameter which still makes the animal recognisable?


       