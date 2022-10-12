We shall develop our own first ROS package(s) in Python today.

# Task 0: Always update!

We continuously release updates to our robotic software (and to ROS), so update regularly! Simply check the instructions at [[using the module resources in docker#using-the-modules-docker-image]] and run the `docker-compose pull` command again at the beginning of your session, before you issue `docker-compose up` to start the software environment. 

__This week only, please issue the command `docker volume rm bacchus_lcas_bacchus_home` before you do `docker-compose up`, which will reset your user home directory in the container, to make sure we start off from a clean sheet.__

# Task 1: Launch the Thorvald simulation

_How did we do this again??? Did you keep your notes from last time? You should put your code on github or the likes. And maybe add a `README.md` file that you keep adding to with all those needed commands?_

Check out [[Launching the Simulation]] to see the different options to launch the simulation. You may even look at the [XML launch file](https://github.com/LCAS/bacchus_lcas/blob/teaching_noetic/bacchus_gazebo/launch/vineyard_demo.launch) which details all the options and arguments, and the nodes we are starting automatically here. You may want to read http://wiki.ros.org/roslaunch/XML to understand these files, but it's not mission critical for this module.

# Task 2: Tutorial to create a ROS package 

* Basically, follow http://wiki.ros.org/ROS/Tutorials/CreatingPackage 
 * e.g. create a directory `cmp9767m_ws` as the root of your workspace
* Optional (only if you feel confident enough in ROS, not essential):
  * Discuss the dependencies you may need and you consider
  * Complete the `package.xml` with your own information,
* Implement a simple Publisher/Subscriber as in Tutorials ["Writing a Simple Publisher and Subscriber"](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29) (You may skip over to Task 3 already if you are confident with this)

# Task 3: Introspect Thorvald

* find the topic to make the robot move, and make it move using `rostopic pub`!
* using [RViz](http://wiki.ros.org/rviz) show the robot's
    * laser scan
    * image stream
    * odometry 

# Task 4: Write a simple Python Controller for Thorvald

Here is what it should achieve:

* run across the field at up to `0.8 m/s`
* turn around from any obstacles (the walls), so don't hit them, and keep going
* _(Optional challenge):_ Record the distance travelled so far and publish on a topic `/mileage` (so, you may indeed want to convert the value to _miles_).

In addition, you should create a [ROS launch file](http://wiki.ros.org/roslaunch/XML) (e.g. as `<YOURPACKAGE>/launch/myrobot.launch`) that starts both the simulation and your component, as well as RViz to show the robot moving.

# Task 5: Code on GitHub (or where you want)

* look at [[useful resources#software-engineering--version-control-system-git]] if you don't know git workflows
* decide on a name for your repository and create it to keep all your work in it.
* add your own package(s) to the repository and keep track of *all* developments there. Only add your implementation to your source code repository (what is under `src/` in your workspace)

**Always Please make sure you keep this implementation safe (i.e. commit it to github)**

# HOMEWORK

For next week, watch https://www.youtube.com/watch?v=We6CQHhhOFo and work through https://industrial-training-master.readthedocs.io/en/melodic/_source/session5/OpenCV-in-Python.html
