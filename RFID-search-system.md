### Installation and configuration of the workspace

1) Create a workspace

`mkdir -p ~/mcdm_ws/src/`

2) Download the required code for the workshop

```
cd ~/mcdm_ws/src
git clone https://github.com/MFernandezCarmona/mcdm_experiments.git
wget https://raw.githubusercontent.com/MFernandezCarmona/mcdm_experiments/master/scitos.rosinstall
```

3) Install the software and all the dependencies

```
rosinstall . /opt/ros/kinetic scitos.rosinstall
rosdep update
rosdep install -y --from-paths src --ignore-src --rosdistro kinetic
```

4) We need to compile the workspace. Let's start from the individual `amtec` pkg which is a bit problematic (causes are still unknown :P )

`catkin build amtec -DCATKIN_ENABLE_TESTING=0 -DCMAKE_BUILD_TYPE=Debug`

5) If no issues appeared in console, compile now the entire workspace

`catkin build amtec -DCATKIN_ENABLE_TESTING=0 -DCMAKE_BUILD_TYPE=Debug`

Everything should be smooth at this point.


