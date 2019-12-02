I generally recommended using proper git workflow, in particular once you get to develop larger projects. We will learn about *forking*, *pulling*, *merging*, and *testing*

You may find the official [GitHub Desktop Client](https://desktop.github.com/) useful for you daily work, but also learn the command line tools!. To install the unofficial build for Linux, execute [this script](https://gist.github.com/marc-hanheide/171bf4008d5bad6ab96f32196a288d19), then launch it with the (very inaptly named) command `desktop`.

Make sure you look at the [useful resources](https://github.com/LCAS/CMP9767M/wiki/useful-resources#software-engineering--version-control-system-git) for today's session.


**If you don't have a github account and you don't want one, you can work locally with a git repository! Some parts of the tasks, however require interaction with the a server.**

# Task 1

Look at https://guides.github.com/introduction/git-handbook/ and Find the Section "Example: Start a new repository and publish it to GitHub" (you may skip this if you had already done this)

1. Do those steps to put your source code into a remote GitHub (public) repository that you created. 
1. Team up with somebody else, can `git clone` their respective repository.
1. Each of you edit some files in your local own repository and discuss how the other one can get them.

# Task 2

1. *Fork* https://github.com/LCAS/CMP9767M into your own github account (if you haven't done so yet), then clone on your computer
1. create a new branch from the `master` branch, named e.g. `week_11` and make sure you are working in that branch (how can you check?)
1. create and commit a file `mytest.txt` in branch `week_11` with content:
    ```
    this is some
    text I include in this file
    ```
1. check out branch `master` again (where did your file go?)
1. check out a new branch `week_11_sidetrack` based on `master`
1. create and commit again a file `mytest.txt` in branch `week_11_sidetrack` with content:
    ```
    this is some MORE
    text I include in this file
    ```
1. check out `week_11` again
1. merge `week_11_sidetrack` into `week_11` (you'll have a conflict to resolve)

__Note:__ You *may* use your fork of https://github.com/LCAS/CMP9767M as the basis for your submission...


# Task 3: run a rostest

1. Clone your fork of the CMP9767M repository locally
1. Pull in the changes from upstream, i.e., pull from https://github.com/LCAS/CMP9767M.git (research how to do it, e.g. read [this](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-an-upstream-repository-into-your-fork) )
1. Run the `simple-test.py` and understand what it does
1. Run the `testme.test` ROS test

# Task 2: write a unit test

1. Look at https://github.com/steup/Ros-Test-Example/tree/master/src/python_test and understand it
1. Look at https://github.com/LCAS/CMP9767M/tree/master/uol_cmp9767m_base/tests and understand it
1. Based on [`testme.test`] extend it with a test that moves the Thorvald robot 1m forward and returns success if it does so within 30 seconds.

# Optional Task 3: Vision

1. Run the Thorvald simulation, and display the camera image (in `rviz` or `rqt_image_view`)
1. Conceptualise a solution to tell plants from the background

