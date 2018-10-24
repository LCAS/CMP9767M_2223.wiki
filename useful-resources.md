# ROS

* [ROS tutorials](http://wiki.ros.org/ROS/Tutorials)
* [ROS community](https://answers.ros.org/)
* [ROS stackoverflow](https://stackoverflow.com/questions/tagged/ros)
* [Module Reading List](https://lincoln.rl.talis.com/lists/8B9035AF-B3DE-21ED-D79F-F01A6C52D556)
* Using the [L-CAS software repository](https://github.com/LCAS/rosdistro/wiki#the-l-cas-build-farm) at home (only for ROS _kinetic_ on Ubuntu 16.04LTS)
* [ROS Cheat Sheet](ROScheatsheet_catkin.pdf)
* Steps to create a fresh workspace:
  1. decide where you want your workspace, e.g. in `~/CMP9676M_ws`
  1. create the workspace and the `src/` directory within in one go: `mkdir -p ~/CMP9676M_ws/src`
  1. go to the source directory: `cd ~/CMP9676M_ws/src`
  1. clone any repository you want to us: `git clone https://github.com/YOURNAME/CMP9767M.git`
  1. go to the top-level dir of the workspace: `cd ~/CMP9676M_ws` and invoke `catkin_make`
  1. go to the checked out source dir: `cd ~/CMP9676M_ws/src/CMP9767M.git`
  1. add the upstream remote `git remote add upstream https://github.com/LCAS/CMP9767M.git`
  1. update from upstream: `git pull upstream master`


# Python

* [Python Cheat Sheet](Python_Cheat_Sheet.pdf)
* [Jupyter Tutorial Notebooks](https://github.com/jradcliffe5/Python-Lectures)
* [Collection of free Python Courses](https://github.com/EbookFoundation/free-programming-books/blob/master/free-courses-en.md#python)

# Software Engineering & Version Control System (GIT)

* GitHub
  * [Basic GitHub Workflow](https://guides.github.com/introduction/flow/)
  * [Forking and Pull Requests](https://guides.github.com/activities/forking/)
  * [Lynda: Up-Running-Git-GitHub](https://www.lynda.com/Git-tutorials/Up-Running-Git-GitHub/409275-2.html)
* Git
  * [Git Cheat Sheet](https://services.github.com/on-demand/downloads/github-git-cheat-sheet.pdf)
  * [Pro Git Free Book](https://git-scm.com/book/en/v2)
  * [Good git basic tutorial](https://git-scm.com/docs/gittutorial)
  * [Lynda: Git Essentials](https://www.lynda.com/Git-tutorials/Git-Essential-Training/100222-2.html)
* Testing
  * ROSTest: How to write unit tests using [rostest](http://wiki.ros.org/rostest)
  * [Jenkins](https://en.wikipedia.org/wiki/Jenkins_(software))

# Install the L-CAS Ubuntu Distribution for the Module on your own PC

* Install Ubuntu alongside Windows: https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/
* Make sure you install [Ubuntu 16.04LTS (Xenial Xerus)](http://releases.ubuntu.com/16.04.5/)
* Install the L-CAS Ubuntu distribution as explained here: https://github.com/LCAS/rosdistro/wiki#the-l-cas-build-farm 
  * To make your life as easy as possible, here is an automated way to install everything necessary: https://github.com/LCAS/rosdistro/wiki#batch-install
* try `sudo apt-get install ros-kinetic-desktop ros-kinetic-uol-cmp9767m-base`

# Thorvald Tips and Tricks

* simple keyboard teleop with Thorvald simulation: `rosrun turtlebot_teleop turtlebot_teleop_key /turtlebot_teleop/cmd_vel:=/twist_mux/cmd_vel`