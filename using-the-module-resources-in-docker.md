# Using the Module Resources in Docker

All resources and the module's development environment are deployed as docker containers via the L-CAS registry

## Preparation for your own computer (if Docker is not yet installed)

**This steps are _NOT_ required in the UoL labs where Docker is already installed**
* For Linux: install Docker engine as explained in https://docs.docker.com/engine/install/ubuntu/
  * after installation, make sure you add your user account to the `docker` group as described in https://docs.docker.com/engine/install/linux-postinstall/
* For Windows and Mac: Install Docker Desktop via https://docs.docker.com/get-docker/
  * please note that there are issues with Docker on Windows when VirtualBox is installed. 
* After installation make sure it works by issuing this command in a terminal: `docker run hello-world` and check if `docker compose version` shows an installed docker-compose command. If any of this fails, seek help from the module team or your fellow students.



## Using the module's docker image

1. First, log in to the L-CAS docker registry: `docker login -u lcas -p lincoln lcas.lincoln.ac.uk`. This ensures that you can _pull_ the most recent image from the server. Usually your credentials are stored and you only have to do it once on a machine. But if you encounter problems down the line, log in again.
1. Download the `docker-compose.yaml` definition from https://raw.githubusercontent.com/LCAS/bacchus_lcas/teaching_noetic/docker-compose.yaml. Save it in an empty directory of your choice, but remember where it is.
1. in the directory that contains the `docker-compose.yaml`, run `docker compose pull` which should pull the image from the registry (if it doesn't, check the log in step again above). As the image is several Gb big, this will take a little while (make a coffee/tea). Again, unless the image cache has been cleared, it will only take long when you do this the first time. You want to, however, run this every time to always ensure you've got the latest version of our image (updates will normally only download the changes)
1. Now you are ready to start your container. Simply, in the directory that contains the `docker-compose.yaml` run 
    ```
    docker-compose up
    ```
    and the magic should happen. 
1. You can now access the virtual desktop with all required software installed in your browser by going to http://localhost:6080, and you can access a _code-server_ (open source version of MS Visual Studio Code) in the browser at http://localhost:6081
1. at the end of the work, don't forget to stop the container again. Press `[ctrl-C]` to stop `docker compose`, and to be sure, run `docker-compose down` afterwards to prevent your container using up unnecessary resources.


## The Virtual Desktop

When you have the Docker container up and running, go to http://localhost:6080 in your browser (Chrome recommended!). In the menu at the bottom left under "System Tools", you can open a terminal ("LXTerminal").

Here you can issue any terminal command you'll be using.
Here's an example of the module's simulation running:
![docker desktop exanple](docker-desktop.png) running.

## The Code Server interface

To easily code in Python in the container, you can access the code-server at http://localhost:6081 with all the comfort that Visual Studio Code offers.

You can open a terminal inside this environment and any development folders. Python support is enabled providing autocompletion etc for the ROS API.

Here what it could look like:
![code-server](code-server.png)
