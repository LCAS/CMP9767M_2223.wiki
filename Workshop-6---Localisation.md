# Preparations

* You should start working on your assignment this week but the workshop tasks below should help you in developing additional functionality for your individual projects.

* Update: `sudo apt-get update && sudo apt-get upgrade`
* Install today's packages: 
    ```
    sudo apt-get install \
        ros-melodic-robot-localization \
        ros-melodic-thorvald \
        ros-melodic-velodyne-description \
        ros-melodic-kinect2-description \
        ros-melodic-topological-navigation \
        ros-melodic-teleop-tools \
        ros-melodic-amcl
    ```

* First, make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder. If you have your workspace set up already in the previous workshops, please pull the recent update from the repository as some of the workshop files have been updated recently. You will need to run the vineyard simulator for Task 2.

# Task 1 - Extended Kalman Filter (EKF)
Download the following [rosbag](https://lcas.lincoln.ac.uk/nextcloud/index.php/s/gb9r6e8jYbCiYFm) file containing Thorvald odometry and IMU data recorded in the strawberry polytunnel environment. Run the `uol_cmp9767m_tutorial ekf.launch` node and then play the rosbag file `rosbag play <file>.bag --clock use_sim_time:=true`. Now, in `rviz`,  set the fixed frame to `odom` and visualise two odometry topics: `odometry/base_raw` and `odometry/filtered` which correspond to raw odometry produced by the robot and the filtered output from the EK filter. Adjust the display parameters for the odometry messages including arrow size and colour, tick off the covariance box and keep 1000 past readings to see the full trajectory. If you are not confident with setting up rviz visualisations, you can alternatively load a configuration file which sets up the trajectory visualisation for you: `uol_cmp9767m_tutorial/config/ekf.rviz`. Note the differences in both trajectories especially after turns. If you would like to replay the rosbag from the start, you need to reset the ekf to its initial state by restarting the node. 

Inspect the config file `config/odom_imu_ekf.yaml` and check the filter parameters.  Read details on setting up the [ekf node](http://docs.ros.org/melodic/api/robot_localization/html/configuring_robot_localization.html) and try different configurations for the IMU by switching on/off relevant parameters. How do they influence the results? Now try different values for the `process_noise_covariance` parameter: double and halve the diagonal values and note the difference in estimation results including the covariance.

# Task 2 - Adaptive Monte Carlo Localization (AMCL)
Run our simulation environment but this time without the fake (perfect) localisation: `roslaunch bacchus_gazebo vineyard_demo.launch fake_localisation:=false`. Do not forget to start the simulation! After that, run the `uol_cmp9767m_tutorial amcl.launch` node. In `rviz` add the following visualisation: `particecloud`.

Now, teleoperate the robot using keyboard (e.g. `rosrun key_teleop key_teleop.py key_vel:=/thorvald_001/teleop_joy/cmd_vel`) and note the behaviour of the amcl particles together with localisation quality. If your robot gets lost, you can call `rosservice call /global_localization` to re-initialise all particles uniformly over the map. 

The quality of AMCL estimation heavily depends on the initial pose estimate - try out different "guesses" which should be close, medium and far from the actual location and see how these affect the quality of estimation and its convergence. Try also different confidence values by setting the initial covariance matrix. Try out other critical parameters of the amcl node (number of particles (min, max), resample interval) and observe the difference in the results. 

