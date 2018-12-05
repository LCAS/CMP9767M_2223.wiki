This tutorial will demonstrate a basic usage of the [MoveIt!](https://moveit.ros.org/) package together with the [Sawyer](https://www.rethinkrobotics.com/sawyer/) robot. There is a bit of preparation required before you can start.

# Preparation

## Dependencies
 - Sawyer simulation works only with Gazebo 7 and therefore you need to remove Gazebo 8 from your PC: `sudo apt-get remove --auto-remove "gazebo8*" "libgazebo8*" "ros-kinetic-gazebo8-*"`.

- Install all dependencies for the Sawyer’s SDK (Intera): `sudo apt-get install git-core python-argparse python-wstool python-vcstools python-rosdep ros-kinetic-control-msgs ros-kinetic-joystick-drivers ros-kinetic-xacro ros-kinetic-tf2-ros ros-kinetic-rviz ros-kinetic-cv-bridge ros-kinetic-actionlib ros-kinetic-actionlib-msgs ros-kinetic-dynamic-reconfigure ros-kinetic-trajectory-msgs ros-kinetic-rospy-message-converter ros-kinetic-joint-state-controller ros-kinetic-moveit`

 - Install all dependencies for Sawyer’s gazebo simulation: `sudo apt-get install gazebo7 ros-kinetic-qt-build ros-kinetic-gazebo-ros ros-kinetic-gazebo-ros-control ros-kinetic-gazebo-ros-pkgs ros-kinetic-ros-control ros-kinetic-control-toolbox ros-kinetic-realtime-tools ros-kinetic-ros-controllers ros-kinetic-xacro python-wstool ros-kinetic-tf-conversions ros-kinetic-kdl-parser ros-kinetic-sns-ik-lib ros-kinetic-roslint`

## Installation
 - Create a new workspace so that it does not conflict with your Thorvald-related projects: e.g. 
```
mkdir ~/moveit_ws/src -p
cd ~/moveit_ws/src
catkin_init_workspace
```

Download and build Sawyer packages:
```
cd ~/moveit_ws/src
wstool init .
git clone https://github.com/RethinkRobotics/sawyer_robot.git
wstool merge sawyer_robot/sawyer_robot.rosinstall
git clone https://github.com/RethinkRobotics/sawyer_simulator.git
wstool merge sawyer_simulator/sawyer_simulator.rosinstall
wstool merge https://raw.githubusercontent.com/RethinkRobotics/sawyer_moveit/master/sawyer_moveit.rosinstall
wstool update
cd ..
catkin_make
```

Your src folder should contain five folders: `intera_common`, `intera_sdk`, `sawyer_robot`, `sawyer_simulator` and `sawyer_moveit`.

Setup the robot’s launch file: `cp ~/moveit_ws/src/intera_sdk/intera.sh ~/moveit_ws` and change  the line specifying ros_version to `ros_version="kinetic"`. You will need to run this script before issuing any of the follow up packages.
 
# Tutorial

## Startup Procedure
- Start the simulator:
```
~/moveit_ws/intera.sh sim
roslaunch sawyer_gazebo sawyer_world.launch
```

- In a new terminal window, enable the robot and start the trajectory controller (robot driver):
```
~/moveit_ws/intera.sh sim
rosrun intera_interface enable_robot.py -e
rosrun intera_interface joint_trajectory_action_server.py
```

- In a new terminal windows, run rviz with the MoveIt! Plugin:
```
~/moveit_ws/intera.sh sim
roslaunch sawyer_moveit_config sawyer_moveit.launch
```

## Task 1 
Now follow the tutorial on using Sawyer with the [rviz MoveIt! plugin](http://sdk.rethinkrobotics.com/intera/MoveIt_Tutorial#Tutorial).

## Task 2
Learn how to use the `moveit_commander` with a command line tool. Start the commander:
```
~/moveit_ws/intera.sh sim
rosrun moveit_commander moveit_commander_cmdline.py joint_states:=/robot/joint_states
```
Type `use right_arm` to enter the Sawyer’s right arm move group. Follow the [basic tutorial](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/moveit_commander_scripting/moveit_commander_scripting_tutorial.html) on scripting robot movement in the commander. 

Now, record the start position in variable `s`. Move the arm to a new position (e.g. in rviz) and record the state in variable `g`. Execute plans for going to `s` and `g` from the command interface.
Save the current variables in a file (e.g. `test.txt`). Then complete the script that will move the robot to `s` then wait 5 sec., move to `g`, wait 5 sec. and move back to `s`.

Experiment with other functionality of the commander (type `help` for more info).

# Post-installation notes
If you would like to restore your system to the original state, remove Gazebo 7 and re-install the tutorial packages:
```
sudo apt-get remove --auto-remove "gazebo7*" "libgazebo7*" "ros-kinetic-gazebo7-*"
sudo apt-get install ros-kinetic-uol-cmp9767m-base
```
If there are any missing packages, issue the following command from your original workspace: `rosdep install --from-paths src --ignore-src -r -y`.