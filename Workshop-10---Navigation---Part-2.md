You should continue working on your assignment this week. The workshop tasks below should help you in developing additional functionality for your individual projects. First, clone the repository in your workspace.

Run our simulation environment. Then start the basic `move_base node` by issuing  `uol_cmp9767m_tutorial move_base.launch`. Run rviz and load the configuration file which sets up the planner visualisation for you: `uol_cmp9767m_tutorial/config/planners.rviz`.

# Task 1
In rviz, issue 2D navigation goal commands and inspect the global trajectory. Place an obstacle in front of the robot and check if that affects the global path. Introduce global re-planning every 10 s (`planner_frequency` parameter) and note the differences in the planning behaviour. Inspect the optimisation potential in rviz.

Compare carrot planner and global_planner by specifying a goal which lays in an obstacle. Does the experiment confirm the presented material during the lecture?

Compare the trajectories resulting from Dijkstra and A* search strategies.


# Task 2
In rviz, issue 2D navigation goal commands and inspect the local trajectory. Change the `sim_time` parameter to 5 s and note the differences in robot behaviour and local/global trajectory alignment. Compare the default Trajectory Rollout strategy to Dynamic Window Approach (DWA). 

Adjust the trajectory scoring mechanism. What are the optimal parameters for navigating with an obstacle in front of the robot?

# Task 3
Modify your Gazebo environment by placing additional static objects within the fenced perimeter. Follow the [gmapping tutorial](http://wiki.ros.org/slam_gmapping/Tutorials/MappingFromLoggedData) on building custom maps and create a new map of the environment. Use the created map with the map_server and try out global trajectory planning in the new environment.