# Preparations

* You should start working on your assignment this week but the workshop tasks below should help you in developing additional functionality for your individual projects.

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install today's packages: 
    ```
    sudo apt-get install \
        ros-kinetic-robot-localization \
        ros-kinetic-topological-navigation \
        ros-kinetic-amcl
    ```
* Make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder.


# Task 1
Download the [rosbag](https://blackboard.lincoln.ac.uk/bbcswebdav/pid-2633255-dt-content-rid-4444083_2/xid-4444083_2) file from Blackboard containing Thorvald odometry and IMU data recorded in the strawberry polytunnel environment. Run the `uol_cmp9767m_tutorial ekf.launch` node and then play the rosbag file `rosbag play <file>.bag --clock use_sim_time:=true`. Now visualise two odometry topics: `odometry/base_raw` and `odometry/filtered` which correspond to raw odometry produced by the robot and the filtered output from the EK filter. Note the differences especially after turns. Inspect the config file `config/odom_imu_ekf.yaml` and check the filter parameters.  Read details on setting up the [ekf node](http://docs.ros.org/melodic/api/robot_localization/html/configuring_robot_localization.html) and try different configurations for the IMU by switching on/off relevant parameters. How do they influence the results? Now try different values for the `process_noise_covariance` parameter: double and halve the diagonal values and note the difference in estimation results including the covariance.

# Task 2
Run our simulation environment: `roslaunch uol_cmp9767m_base thorvald-sim.launch map_server:=true`. Then start the map server with an occupancy map for the simulated environment: `rosrun map_server map_server uol_cmp9767m_base/maps/cropped.yaml`. In `rviz` add the following visualisations: `map`, `particecloud`, `amcl_pose` and `scan`. Change the Fixed Frame to `map`. Teleoperate the robot (e.g. `rosrun rqt_robot_steering rqt_robot_steering`) and note the behaviour of amcl particles. You can call `rosservice type /global_localization` to re-initialise all particles uniformly over the map. Change the critical parameters of the amcl node (number of particles, initial distribution, resample interval) and observe the difference in the results.

Run our simulation environment: `roslaunch uol_cmp9767m_base thorvald-sim.launch map_server:=true`. After that, run the `uol_cmp9767m_tutorial amcl.launch` node. In `rviz` add the following visualisations: `map`, `particecloud`, `amcl_pose` and `scan`. Change the Fixed Frame to `map`. Teleoperate the robot (e.g. `rosrun rqt_robot_steering rqt_robot_steering`) and note the behaviour of amcl particles. You can call `rosservice type /global_localization` to re-initialise all particles uniformly over the map. Change the critical parameters of the amcl node (number of particles, initial distribution, resample interval) and observe the difference in the results.
