# Task 1: Image Geometry

First, make sure that you have a working copy (fork and clone into your catkin workspace) of the course's repository as described [here](https://github.com/LCAS/CMP9767M/wiki/Workshop-2---ROS-workspaces-and-actual-coding#task-5-code-on-github-or-where-you-want). The tutorial code is included in the `uol_cmp9767m_tutorial` folder. Run the vineyard simulator as in the previous sessions.

## Camera to image projection
Run `uol_cmp9767m_tutorial image_projection_1.py` node which projects a 3D point from the (front) camera to image coordinates. Inspect the code and experiment with different values. What camera coordinates (x,y) correspond to the image borders of the Kinect sensor, assuming we are operating on the plane 1 m ahead of the camera (z=1.0)?

## World to image projection
Run `uol_cmp9767m_tutorial image_projection_2.py` node. The node visualizes the coordinates of the ground point 5 m in front of the camera specified in the robot frame (`base_link`) transformed into the camera frame (`kinect2_front_rgb_optical_frame`). Now find the distance in front of the camera which will mark exactly the horizon line.

Now place a unit sphere in front of the robot in Gazebo at an arbitrary position and note its pose in world/map coordinates. Now change your node so that the transform is calculated between the map and the camera coordinates. Then, hand-code the 3D point of the sphere in map coordinates and inspect the results. Is the blue dot representing the sphere's centre point?

## Image to world projection
Use the same sphere object as in the previous task but give it a distinct colour (e.g. red). To do so, right-click on the sphere and select 'Edit model', right-click again and 'Open Link Inspector', and in the 'visual' tab change the material's light values (Ambient/Diffuse/Specular/Emissive) so that only the red component is set to 1. The colour of the sphere should change after that. Click ok and save the model.

Now implement a node that will perform simple colour thresholding of the sphere (see the previous workshop), calculate the centre of the thresholded sphere in image coordinates and at the same time read the distance value from the depth image at these coordinates - this will require accommodating for a different aspect ratio between the colour and depth cameras as they have different field of views and image resolutions. Then re-project the sphere's centre from image to camera coordinates by casting a 3D ray and form a 3D point in camera coordinates together with the distance value. Finally, transform the resulting point into the map coordinates and print out its value. You should have now a node that automatically calculates the object's position in world coordinates from the robot's sensors. Check your results with the spheres position read from Gazebo. Should be handy to locate the grapes!

There are some technical aspects in this task that are not necessarily trivial. Therefore, if you struggle and have a look at the solution file [`uol_cmp9767m_tutorial image_projection_3.py`](https://github.com/LCAS/CMP9767M/blob/master/uol_cmp9767m_tutorial/scripts/image_projection_3.py).