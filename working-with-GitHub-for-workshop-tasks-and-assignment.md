# Working with GitHub repositories

It is assumed that you have a running [docker distribution](https://github.com/LCAS/CMP9767M/wiki/using-the-module-resources-in-docker) and an opened terminal window. In addition, it is assumed that you have access either to a [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) of the workshop repository (e.g. at github.com/YOURNAME/CMP9767M) if you work on the workshop tasks, or to your own repository containing the assignment code.
 
If this is your fresh docker installation, you need to create a catkin workspace and clone your repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Typical-workflows).

When all preps are done, you typically repeat these steps:
 1. Start by pulling any potential changes from the GitHub repository first (`git pull` in the repo directory). And if this is a workshop fork, then you can build the workshop code by issuing `catkin_make` from the `~/your_catkin_ws` directory.

 1. Once the code is built you can run the workshop tasks by issuing either launch files (e.g. `roslaunch uol_cmp9767m_tutorial ekf.launch`) or Python scripts (e.g. `rosrun uol_cmp9767m_tutorial image_projection_2.py`).

 1. When you finish your work, it is time to first, add all changes to the stage by issuing `git add .` from the repo directory and then commiting them locally by typing `git commit -m "your commit comment"`. After that, you can push the fresh commit to GitHub by `git push`. To complete that last step you need to authenticate access to GitHub, which can be done through a [personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#creating-a-personal-access-token-classic). Select the classic version and the repo scope. You can then use this token instead of a password when pushing back to GitHub. You can either store this token somewhere in a secure way (on your external drive) or regenerate it every time you need it.

# Useful Commands
 * `source ~/your_catkin_ws/devel/setup.bash` to activate your catkin workspace
 * `roscd` to navigate to your active workspace
 * `git status` to check the status of any changes in your local repository
