# Before you Start
  1. You need the original `gazebo8-*` packages to work through the tasks here. Follow the [post-installation notes](https://github.com/LCAS/CMP9767M/wiki/Workshop-11---Manipulation#post-installation-notes) of Workshop 10 to reinstall them.
  2. Pull the latest changes from `https://github.com/LCAS/cmp9767m` to your catkin workspace.
  3. There would be a conflict as you will have a binary of `uol_cmp9767m_base` installed in `/opt/ros/kinetic` and another one existing in your catkin workspace. As the necessary gazebo8 dependencies are installed now, you can safely remove the binary installation of `uol_cmp9767m_base`.
```
sudo apt-get remove ros-kinetic-uol-cmp9767m-base
```
  4. Go to the root directory of your catkin workspace and do a `catkin_make`.

# Tasks
## Task 1 - Running Topological Navigation on Demo Map

## Task 2 - Modifying the Topological Map

## Task 3 - ROS Action - DoDishes Action Specification, Server and Client

An action specification (`DoDishes.action`) is in the `action` folder of package `uol_cmp9767m_tutorial`. Also two scripts (frst an action server and the second an action client), which use this action specification are provided. 

1. You have to enable the action specification by modifying `CMakeLists.txt` and `package.xml` files. Search for lines with "`For DoDishesAction: uncomment the following lines`" and uncomment the lines just below it.
  - Go to the root of your catkin workspace in a terminal and do a `catkin_make install`
  - Look in the `install/share/uol_cmp9767m_tutorial/msg` folder, for the new `.msg` files generated based on the `DoDishes.action`.
2. Enable the action service and action client scripts in `CMakeLists.txt` install target. While this is not necessary for running these scripts from the catkin workspace, it is necessary to bundle these scripts in the `scripts` directory when binaries are built. Search for lines with "`For scripts using DoDishesAction: uncomment the following lines`" and uncomment the lines immediately following it.
    - Go to the root of your catkin workspace in a terminal and do a `catkin_make install`
    - Look in the `install/lib/uol_cmp9767m_tutorial/` folder. The python scripts you enabled in the install targets must be in there.
3. Test the scripts that use `DoDishes.action` specification. Run the following lines from terminal. Repeat the third line multiple times and see what happens. 
    - `roscore`
    - `rosrun uol_cmp9767m_tutorial do_dishes_server.py`
    - `rosrun uol_cmp9767m_tutorial do_dishes_client.py`
    - Inspect `rosrun uol_cmp9767m_tutorial/scripts/do_dishes_server.py` and `rosrun uol_cmp9767m_tutorial/scripts/do_dishes_server.py` to see how an action service is created and executes when a goal is received, how a goal is sent from the client etc.
    - Optional: Modify these scripts, so that the goal will be sent with a `diswasher_id` (already in the DoDishesGoal.msg) and server will keep track of the total dishes done in each dishwasher_id and returns the `total_dishes_cleaned` for the `dishwasher_id` in the goal.

## Task 4 - ROS Action - Action Client for Topological Navigation