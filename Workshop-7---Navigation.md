# Preparations

* You should continue working on your assignment this week. The workshop tasks below should help you in developing additional functionality for your individual projects. 

* Update: `sudo apt-get update && sudo apt-get upgrade`

* Install today's packages: 
    ```
    sudo apt-get install \
        ros-melodic-robot-localization \
        ros-melodic-topological-navigation \
        ros-melodic-amcl \
        ros-melodic-fake-localization \
        ros-melodic-carrot-planner
    ```
* Make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder.

* Run our simulation environment `roslaunch uol_cmp9767m_base thorvald-sim.launch map_server:=true`. Then start the basic `move_base node` by issuing  `uol_cmp9767m_tutorial move_base.launch`. Run rviz and add the following visualisations: map, global and local cost maps, global and local trajectories, robot footprint and scan. You can now send a robot from the rviz interface to any place by specifying 2D Nav Goal. If you are not confident with setting up rviz visualisations, you can alternatively load a configuration file which sets up the planner visualisation for you: `uol_cmp9767m_tutorial/config/planners.rviz`.

# Task 1 - Obstacle avoidance
Navigate close to the map borders and investigate if the robot can operate safely in the presence of borders. Inspect the `config/costmap_common_parameter.yaml` file and change the values for `global_inflation` layer such that the robot does not get stuck near the walls.

In the simulator, place an obstacle in front of the robot and issue a navigation goal in a straight line behind the obstacle. Note the behaviour of the robot. Change values of the `local_inflation_layer` and `obstacle_layer` to assure safe operation of the robot in the presence of local obstacles.

In `move_base_example.launch`, change the localisation method to `amcl_localization`. How does the operation of the robot in the presence of obstacles is influenced by this change?

# Task 2 - Global planner
In rviz, issue 2D navigation goal commands and inspect the global trajectory. Place an obstacle in front of the robot and check if that affects the global path. Introduce global re-planning every 10 s (`planner_frequency` parameter) and note the differences in the planning behaviour. Inspect the optimisation potential in rviz.

Compare carrot planner and global_planner by specifying a goal which lays in an obstacle. What is the difference in the robot's behaviour?

Compare the trajectories resulting from Dijkstra and A* search strategies.

# Task 3 - Local planner
In rviz, issue 2D navigation goal commands and inspect the local trajectory. Change the `sim_time` parameter to 5 s and note the differences in robot behaviour and local/global trajectory alignment. Compare the default Trajectory Rollout strategy to Dynamic Window Approach (DWA). 

Adjust the trajectory scoring mechanism. What are the optimal parameters for navigating with an obstacle in front of the robot?

