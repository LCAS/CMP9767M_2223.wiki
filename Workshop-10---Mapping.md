# Preparations

* You should start working on your assignment this week but the workshop tasks below should help you in developing additional functionality for your individual projects.

* Update: `sudo apt-get update && sudo apt-get upgrade`

* Install today's packages: 
    ```
    sudo apt-get install \
        ros-melodic-gmapping
    ```
* First, make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder. If you have your workspace set up already in the previous workshops, please pull the recent update from the repository as some of the workshop files have been updated recently.

# Task 1 - Mapping
* Run our simulation environment `roslaunch bacchus_gazebo vineyard_demo.launch`.
* Since, we want to use both lasers for mapping, let us run the laser scan merger node `roslaunch bacchus_move_base corner_lasers_merger.launch tf_prefix:=thorvald_001/` which will broadcast a merged scan under topic `thorvald_001/scan`.
* Now, run the gmapping node with the following parameters `rosrun gmapping slam_gmapping scan:=/thorvald_001/scan _odom_frame:=thorvald_001/odom _base_frame:=thorvald_001/base_link map:=gmap`. Note, that the new map is published under a different topic (i.e. `/gmap`) so that we can use the original map provided by map_server (`/map`) for navigation. In RVIZ, add visualisation for the new map.
* Now, map the environment by driving the robot around. When you are satisfied with the results, save the map by issuing `rosrun map_server map_saver map:=/gmap -f vineyard`. It is a good practice to store the maps in the `maps` folder: create one in `uol_cmp9767m_tutorial` and move the resulting map files (*.yaml and *.pgm) there.

# Task 2
* Use the setup from the [localisation workshop](https://github.com/LCAS/CMP9767M/wiki/Workshop-6---Localisation) to launch AMCL node and compare the localisation and navigation results when using the original and newly created map. 
* Modify the simulation environment by adding new static obstacles and remap the environment again. Note the changes in localisation/navigation quality after the modifications.