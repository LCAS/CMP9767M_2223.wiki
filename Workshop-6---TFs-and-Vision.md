# Task 0: Update system

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install today's packages: 
    ```
    sudo apt-get install \
        ros-kinetic-opencv-apps \
        ros-kinetic-rqt-image-view \
        ros-kinetic-uol-cmp-9767m-base \
        ros-kinetic-find-object-2d \
        ros-kinetic-video-stream-opencv \
        ros-kinetic-topic-tools \
        ros-kinetic-rqt-tf-tree
    ```

# Task 1: TF tree

1. Display the tf tree of the Thorvald robot, explain what a *frame* is (http://wiki.ros.org/tf might help, as might this [scientific paper](http://wiki.ros.org/Papers/TePRA2013_Foote?action=AttachFile&do=view&target=TePRA2013_Foote.pdf))
1. find a way to display the position of the robot's Kinect camera (frame `thorvald_001/kinect2_rgb_optical_frame`) in global (`thorvald_001/odom`) coordinates
    * you may either implement Python code, following http://wiki.ros.org/tf/TfUsingPython#TransformListener, or
    * figure out how to use a command-line tool: `rosrun tf tf_echo`

# Task 2: Fun with OpenCV

        
