You should continue working on your assignment this week. The workshop tasks below should help you in developing additional functionality for your individual projects. First, clone the repository in your workspace.

Run our simulation environment. Then start the basic `move_base node` by issuing  `uol_cmp9767m_tutorial move_base_example.launch`. Run rviz and add the following visualisations: map, global and local cost maps, global and local trajectories, robot footprint and scan. You can now send a robot from the rviz interface to any place by specifying 2D Nav Goal. 

# Task 1
Navigate close to the map borders and investigate if the robot can operate safely in the presence of borders. Inspect the `config/costmap_common_parameter.yaml` file and change the values for `global_inflation` layer such that the robot does not get stuck near the walls.

# Task 2
In the simulator, place an obstacle in front of the robot and issue a navigation goal in a straight line behind the obstacle. Note the behaviour of the robot. Change values of the `local_inflation_layer` and `obstacle_layer` to assure safe operation of the robot in presence of local obstacles.

# Task 3
In `move_base_example.launch`, change the localisation method to `fake_localization`. How does the operation of the robot in presence of obstacles is influenced by this change?
