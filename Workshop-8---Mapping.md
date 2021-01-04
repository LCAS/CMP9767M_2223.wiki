# Preparations

* You should continue working on your assignment this week. The workshop tasks below should help you in developing additional functionality for your individual projects. 

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install gmapping: `sudo apt-get install ros-melodic-gmapping`

* Make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder.

# Task 1
* Run our simulation environment without the map server `roslaunch uol_cmp9767m_base thorvald-sim.launch`. Then in Gazebo, place several large obstacles to change the appearance of the environment.
* Run rviz and add the following visualisations: robot_model and map.
* Launch the mapping script `roslaunch uol_cmp9767m_tutorial mapping.launch`. The script allows you to use move_base to drive the robot around. Now, map the environment by driving the robot around.
* When you are satisfied with the results, save the map by issuing `rosrun map_server map_saver -f mymap`. It is a good practice to store the maps in the `maps` folder: create one in `uol_cmp9767m_tutorial` and move the resulting map files (*.yaml and *.pgm).
* Next time, when you launch your move_base script, you can use the newly created map by issuing ``roslaunch uol_cmp9767m_tutorial move_base.launch map_file:=`rospack find uol_cmp9767m_tutorial`/maps/mymap.yaml``.

# Task 2
* Setup the `move_base` launch file with AMCL localisation and compare the localisation and navigation results when using the original and newly created map. 
