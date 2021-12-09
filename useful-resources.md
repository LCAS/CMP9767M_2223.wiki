# ROS

* [ROS tutorials](http://wiki.ros.org/ROS/Tutorials)
* [ROS community](https://answers.ros.org/)
* [ROS stackoverflow](https://stackoverflow.com/questions/tagged/ros)
* Module Reading List
* Using the [L-CAS software repository](https://github.com/LCAS/rosdistro/wiki#the-l-cas-build-farm) at home (only for ROS _melodic_ on Ubuntu 18.04LTS)
* [ROS Cheat Sheet](ROScheatsheet_catkin.pdf)
* [[Typical workflows]]

# Python

* [Python Cheat Sheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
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
  * [LinkedIn Learning on GIT](https://www.linkedin.com/learning/topics/git)
    * [GIT essentials](https://www.linkedin.com/learning/git-essential-training-the-basics/use-git-version-control-software-to-manage-project-code)
* Testing
  * ROSTest: How to write unit tests using [rostest](http://wiki.ros.org/rostest)
  * [Jenkins](https://en.wikipedia.org/wiki/Jenkins_(software))

# Install the L-CAS Ubuntu Distribution for the Module on your own PC

## Installation in Virtual Machine (like VMWare or Virtual Box) or natively (alongside other OS)

* There are many pages explaining a dual boot solution, e.g. https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/
* You can also use a virtualisation like VMWare or VirtualBox
* Make sure you install [Ubuntu 18.04LTS 64bit](http://releases.ubuntu.com/18.04/)!
* Install the L-CAS Ubuntu distribution as explained here: https://github.com/LCAS/rosdistro/wiki#the-l-cas-build-farm 
  * To make your life as easy as possible, here is an automated way to install everything necessary: https://github.com/LCAS/rosdistro/wiki#batch-install
* run `sudo apt-get install ros-melodic-desktop ros-melodic-uol-cmp9767m-base`, after you have installed the L-CAS distribution to install all the required packages

## Installation using Docker

1. Install [Docker](https://docs.docker.com/get-docker/) for you operating system, also install [docker-compose](https://docs.docker.com/compose/install/) (The /Docker Desktop/ for Windows or OSX already contains `docker-compose`)
   * Make sure you allocate enough resources (relevant only for /Docker Desktop/ on Windows or OSX, minimum RAM probably around 8Gb
1. Download https://raw.githubusercontent.com/LCAS/bacchus_lcas/teaching/docker-compose.yaml and save it on your computer
1. login to the L-CAS Docker registry (username and password available from the teaching team): `docker login lcas.lincoln.ac.uk`
1. run the command `docker-compose up` in the directory of your `docker-compose.yaml` file.
1. Open your browser at http://localhost:6080/ to access the desktop, and at http://localhost:6081/ to access the IDE directly in your browser

# Thorvald Tips and Tricks

* simple keyboard teleop with Thorvald simulation: `rosrun key_teleop key_teleop.py key_vel:=/thorvald_001/teleop_joy/cmd_vel` (you may have to install it first: `sudo apt-get install ros-melodic-key-teleop`)

# Topological Tools

1. install `apt-get install ros-melodic-topological-rviz-tools`
1. run `roslaunch topological_rviz_tools strands_rviz_topmap.launch standalone:=false launch_db:=false topmap:=test`
1. run `rviz -d $(rospack find topological_rviz_tools)/conf/topological_rviz_tools.rviz` (or a special rviz config)

Documentation for using this tools is here: https://github.com/LCAS/topological_navigation/blob/master/topological_rviz_tools/README.md