
# Create a fresh workspace

1. decide where you want your workspace, e.g. in `~/CMP9676M_ws`
1. create the workspace and the `src/` directory within in one go: `mkdir -p ~/CMP9676M_ws/src`
1. go to the source directory: `cd ~/CMP9676M_ws/src`
1. update system `sudo apt-get update && sudo apt-get upgrade`
1. install all dependencies: `rosdep install --from-paths . -i -y`
1. clone any repository you want to us: `git clone https://github.com/YOURNAME/CMP9767M.git`
1. go to your local cloned repository (`cd ~/CMP9676M_ws/src/CMP9767M`)  and configure git: 
    1. `git config credential.helper cache` (avoids retypign password again and again)
    1. `git config user.name "YOUR NAME"`
    1. `git config user.email "12345678@students.lincoln.ac.uk"` (replace with your ID)
1. go to the top-level dir of the workspace: `cd ~/CMP9676M_ws` and invoke `catkin_make`
1. source the workspace: `source devel/setup.bash`


# Update from upstream

1. go to the checked out source dir: `cd ~/CMP9676M_ws/src/CMP9767M`
1. add the upstream remote `git remote add upstream https://github.com/LCAS/CMP9767M.git`
1. update from upstream: `git pull upstream master`

# Create a branch from master

1. make sure you are on `master`: `git checkout master`
1. create a new feature branch: `git checkout -b NEW_FEATURE` (replace `NEW_FEATURE` with a meaningful name)
1. do some work and make commits... 
1. push the new branch to your GitHub repository: `git push -u origin NEW_FEATURE`

# Troubleshooting

* Make sure the outdated gazebo is removed: `sudo apt-get purge ros-kinetic-gazebo-*`