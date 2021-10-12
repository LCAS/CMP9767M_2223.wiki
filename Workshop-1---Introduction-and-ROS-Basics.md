# TASK 0 - Module Workshop Preparation 

1. First (Re-)Boot in Ubuntu 18.04 if your machine is running Windows (or nothing at all): reboot, quickly press F12, wait for boot loader to appear, select Ubuntu.
2. Login as user `computing`

## Update and Install
You may find a machine that hasn't got all the required packages installed. Simply do:
1. `sudo apt-get update && sudo apt-get upgrade`
2. `sudo apt-get install ros-melodic-uol-cmp9767m-base ros-melodic-desktop` (if this latter resulted in error, there's a conflicting package installed, try `sudo apt-get purge "*gazebo*"` first, and then install again). _Yes, if this is the first time you install it, it'll take up to 10 minutes_
3. run `source /opt/ros/melodic/setup.bash` in any terminal window you want to use! You may want to add this command at the bottom of the file `~/.bashrc` so it is automatically configured for each new terminal you are starting.
    
_You should always execute Step 1. at the beginning of any workshop session to ensure you have the latest release of any software (We will keep updating throughout the module)_

# TASK 1 – READING EXERCISE (this may be something to do _outside_ the timetabled workshop)

1.	Familiarise yourself with the module’s reading list at https://rl.talis.com/3/lincoln/lists/44FDC6E8-9E46-D2CB-E393-AA617B897C48.html

2.	Read chapter 2 of _Mahtani et al, “Effective Robotics Programming with ROS”_ (available on blackboard) _Please note that the book talks about ROS kinetic, while we use a slightly newer version: melodic._

# TASK 2 – ROS TUTORIALS (this may be something to do _outside_ the timetabled workshop)
Complete the “Beginner Level” tutorials 1-7 at http://wiki.ros.org/ROS/Tutorials. If you have previous ROS experience, you may skip over the bits you already know, but be prepared to answer questions by the delivery team on the different concepts.

# TASK 3 – PROPRIOCEPTIVE SENSING
A computer is already seen as a central part of any robot. In ROS, different components are communicating with one another over _topics_. "Proprioceptive Sensing" refers to measuring the internal (as opposed to the external) state of a robot/computer. As a very simple example, the currently free memory (RAM) of a computer could be considered as part of the internal state. This information may well be relevant to another component in a robot, e.g. to decide if the resources available are adequate to run some algorithm. Hence, your first job is to write a _Publisher_ for a topic called `/freemem` that continuously publishes the currently free memory of your computer. The type of the Publisher shall be `std_msgs/String`, i.e., you will just be publishing this as a text.
There are many different possibilities to achieve this: 
* Use existing command line tools, such as `rostopic pub` and read the information from e.g. `/proc/meminfo` and parse the relevant parts using command line tools
* Write a small ROS python node that, e.g., uses `psutil` (in general [stackoverflow](https://stackoverflow.com/questions/276052/how-to-get-current-cpu-and-ram-usage-in-python) is a very valuable resource you might end up using a lot), creates a `rospy.Publisher` and publishes the information required.

Whichever way you choose, this is already a typical example of how ROS is used in robotic systems: System information from hardware is read by components (sensors) and published regularly on a topic, making the information available to other components.

This task will require you to research some way to accomplish it on your own, but please discuss with your fellow students and the delivery team.

# TASK 4 - Launch the Thorvald Simulation

Get to know your robot companion for this module: `roslaunch bacchus_gazebo vineyard_demo.launch world_name:=vineyard_small`

If this doesn't work, make sure you check TASK 0 again... Or, just to be on the safe side, you may want to make sure that all simulator instances really have been terminated: `killall -9 gzserver`

# (Optional) TASK 5 - Install distribution on your own computer

Consider installing Ubuntu 18.04 and the L-CAS software on your own computer: https://github.com/LCAS/CMP9767M/wiki/useful-resources#install-the-l-cas-ubuntu-distribution-for-the-module-on-your-own-pc
