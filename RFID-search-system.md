### Installation and configuration of the workspace

1) Create a workspace

`mkdir -p ~/mcdm_ws/`

2) Download the required code for the workshop

```
cd ~/mcdm_ws
# Download the workspace file from Blackboard 
tar -xvf mcdm_workspace.tar.gz
```

3) Install the software and all the dependencies

```
sudo apt-get install python-catkin-tools
rosdep update
rosdep install -y --from-paths src --ignore-src --rosdistro kinetic

sudo apt-get install ros-kinetic-yaml-cpp-0-3  # missing in rfid_grid_map dependencies
sudo apt-get install ros-kinetic-tf2-geometry-msgs # missing in mcdm_exploration_framework dependencies
sudo apt-get install ros-kinetic-strands-movebase ros-kinetic-global-planner # missing in mcdm_experiment dependencies

```

4) We need to compile the workspace. Let's start from the individual `amtec` pkg which is a bit problematic (causes are still unknown :P ) and might need to be compiled twice. 

`catkin build amtec -DCATKIN_ENABLE_TESTING=0 -DCMAKE_BUILD_TYPE=Debug`

5) If no issues appeared in console, compile now the entire workspace

`catkin build -DCATKIN_ENABLE_TESTING=0 -DCMAKE_BUILD_TYPE=Debug`

6) Source the environment and add it to the ~/.bashrc to export the code in any new shell

```
source ~/mcdm_ws/devel/setup.bash
echo "source ~/mcdm_ws/devel/setup.bash" >> ~/.bashrc
```

Everything should be smooth at this point.

### The simulated environment 

1) Launch the simulated scenario in Gazebo, with the visualiser Rviz and our robot Linda

`roslaunch mcdm_experiments INB3123_experiment.launch`

2) Let's add three RFID tags in the environment and launch the trans-receiver node

`roslaunch mcdm_experiments INB3123_rfid_grid_gazebo.launch`

### Let's explore efficiently

The objective is to explore the environment not in a random way but following a policy. In order to do so, we use our Next-Best-Sense algorithm (for a better grasp have a look [here](https://docs.google.com/presentation/d/12lQCWwqHaXvM4YlQlnVauH3UrahTbrLmync8eNLku2c/edit?usp=sharing)!

`roslaunch mcdm_exploration_framework pure.launch`

You can have a look at the launch file and play with some parameters (like the field of view of the scanning sensor, its range, and some coverage metrics...)

NB: you can better understand the advantage of NBS comparing the obtained behaviour versus two other heuristics, namely `random_frontier` and `random_walk`. To do so, instead of launching `pure.launch` try `random_frontier.launch` or `random_walk.launch`, respectively.