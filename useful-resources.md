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

* Install Ubuntu alongside Windows: https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/
* Make sure you install [Ubuntu 18.04LTS 64bit](http://releases.ubuntu.com/18.04/)!
* Install the L-CAS Ubuntu distribution as explained here: https://github.com/LCAS/rosdistro/wiki#the-l-cas-build-farm 
  * To make your life as easy as possible, here is an automated way to install everything necessary: https://github.com/LCAS/rosdistro/wiki#batch-install
* try `sudo apt-get install ros-melodic-desktop ros-melodic-uol-cmp9767m-base`, after you have installed the L-CAS distribution

# Thorvald Tips and Tricks

* simple keyboard teleop with Thorvald simulation: `rosrun key_teleop key_teleop.py key_vel:=/thorvald_001/teleop_joy/cmd_vel` (you may have to install it first: `sudo apt-get install ros-melodic-key-teleop`)