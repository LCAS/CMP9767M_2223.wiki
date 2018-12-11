# Before you Start
  1. You need the original `gazebo8-*` packages to work through the tasks here. Follow the [post-installation notes](https://github.com/LCAS/CMP9767M/wiki/Workshop-11---Manipulation#post-installation-notes) of Workshop 11 to reinstall them.
  2. Pull the latest changes from `https://github.com/LCAS/cmp9767m` to your catkin workspace.
  3. There would be a conflict as you will have a binary of `uol_cmp9767m_base` installed in `/opt/ros/kinetic` and another one existing in your catkin workspace. As the necessary gazebo8 dependencies are installed now, you can safely remove the binary installation of `uol_cmp9767m_base`.
```
sudo apt-get remove ros-kinetic-uol-cmp9767m-base
```
  4. Go to the root directory of your catkin workspace and do a `catkin_make`. Install new missing dependencies.

# Aim

In this workshop, we will learn about running LCAS topological navigation stack on our Thorvald simulation. We will also look into ROS actions, and writing our own action server and clients. Finally we will apply this knowledge (writing action clients) to create a client to topological navigation action of the robot.

# Tasks
## Task 1 - Running Topological Navigation on Demo Map

In this task, we will run the topological navigation demonstrated in the lecture. You will learn how a topological map is defined, how it is loaded to the mongodb, and making the robot move to different waypoints (nodes) using RVIZ.

1. The topological map for the demo is available as `test.yaml` in `uol_cmp9767m_tutorial/maps/test.yaml`. Look at this file and understand how a topological map is specified.
2. Create a folder (named `mongodb`) in your home directory. Your mongodb will store the database files for the demo in this directory.
3. Launch the demo setup
    - `roslaunch uol_cmp9767m_base thorvald_sim.launch`
    - `roslaunch uol_cmp9767m_tutorial move_base_topo_nav.launch`
    - `roslaunch uol_cmp9767m_tutorial topo_nav.launch`
    - You will see some warnings in the terminal where you launched `topo_nav.launch` saying the pointset is not found in the `message_store`. This is because we haven't loaded the topological map to the mongodb yet. Once you do the next step, that warning should stop.
    - `rosrun topological_utils load_yaml_map.py $(rospack find uol_cmp9767m_tutorial)/maps/test.yaml`
    - `rviz -d $(rospack find uol_cmp9767m_tutorial)/config/topo_nav.rviz`
    - Click on the green arrows at the nodes seen in `rviz` to send `topological_navigation` goals to the robot.
    - *Optional*: Look at `rostopic list` to see that all robot related topics (including `move_base`) are now namespaced to `thorvald_001`. Look at different topics such as `/thorvald_001/topological_navigation/goal` and `/thorvald_001/move_base/goal` to see the topics being published when clicking on the green arrows in `rviz`.

## Task 2 - Modifying the Topological Map

We have already seen some service calls in the lecture about creating a new topological map directly into the mongodb, rather than loading a map file. In this task, we will use the same service calls to modify our existing topological map we used in [Task 1](https://github.com/LCAS/CMP9767M/wiki/Workshop-12---Topological---Navigation#task-1---running-topological-navigation-on-demo-map).

1. In a terminal, add a node to the map
```
rosservice call /topological_map_manager/add_topological_node "
name: WayPoint6
pose:
  position:
    x: -2.0
    y: -2.0
    z: 0.0
  orientation:
    x: 0.0
    y: 0.0
    z: 0.0
    w: 1.0
add_close_nodes: false"
```
2. Add uni-directional edge to the new node (`WayPoint6`) from an existing node (`WayPoint0`)
```
rosservice call /topological_map_manager/add_edges_between_nodes "
origin: WayPoint0
destination: WayPoint6
action: move_base
edge_id: WayPoint0_WayPoint6”
```
3. Add bi-directional edge between the new node (`WayPoint6`) and an existing node (`WayPoint3`)
```
rosservice call /topological_map_manager/add_edges_between_nodes "
origin: WayPoint6
destination: WayPoint3
action: move_base
edge_id: WayPoint6_WayPoint3”
```
```
rosservice call /topological_map_manager/add_edges_between_nodes "
origin: WayPoint3
destination: WayPoint6
action: move_base
edge_id: WayPoint3_WayPoint6”
```
3. Visualise the map in `rviz`. Navigate the robot to the new node.
4. *Optional*: Save the modified map as a yaml file.
```
rosrun topological_utils map_to_yaml.py test $(rospack find uol_cmp9767m_tutorial)/maps/test_mod.yaml
```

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
    - *Optional*: Modify these scripts, so that the goal will be sent with a `diswasher_id` (already in the DoDishesGoal.msg) and server will keep track of the total dishes done in each dishwasher_id and returns the `total_dishes_cleaned` for the `dishwasher_id` in the goal.

## Task 4 - ROS Action - Action Client for Topological Navigation (Optional)

In this task, you will create an action client that can send goals to the robot's topological navigation action. 

1. Follow the steps in [Task 1](https://github.com/LCAS/CMP9767M/wiki/Workshop-12---Topological---Navigation#task-1---running-topological-navigation-on-demo-map) to launch the topological_navigation stack.
2. In another terminal run `rosrun uol_cmp9767m_tutorial set_topo_nav_goal.py` and see what is happening. 
3. Look at the script (uol_cmp9767m_tutorial/scritps/set_topo_nav_goal.py) to see how the goals are sent. Compare it with the script with action client to `do_dishes` action used in [Task 3](https://github.com/LCAS/CMP9767M/wiki/Workshop-10---Topological---Navigation#task-3---ros-action---dodishes-action-specification-server-and-client).
4. *Optional*: Modify the script to send the robot to the new node added in [Task 2](https://github.com/LCAS/CMP9767M/wiki/Workshop-12---Topological---Navigation#task-2---modifying-the-topological-map).