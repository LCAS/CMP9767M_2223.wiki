This week, you shall *all* start using GitHub for our development process. We will learn about *forking*, *pulling*, *merging*

# Task 1

1. Fork https://github.com/LCAS/CMP9767M into your own repository (if you haven't done so yet), then clone on your computer
1. create a new branch from the master branch, named `week_4` and make sure you are working in that branch (how can you check?)
1. create and commit a file `mytest.txt` in branch `week_4` with content:
    ```
    this is some
    text I include in this file
    ```
1. check out branch `master` again
1. check out a new branch `week_4_sidetrack` based on `master`
1. create and commit again a file `mytest.txt` in branch `week_4_sidetrack` with content:
    ```
    this is some MORE
    text I include in this file
    ```
1. check out `week_4` again
1. merge `week_4_sidetrack` into `week_4` (you'll have a conflict!)

# Task 2

1. Add your code from previous weeks into its own package in a separate branch (e.g. `week_3`).
1. Open a "pull request" against the `master` branch of https://github.com/LCAS/CMP9767M. 
1. Observe the continuous integration output

# Task 3 

* Read about http://wiki.ros.org/rostest and design your own test for your code from last week



