# Launching the Simulation

* Simple environment single robot, and fake localisation:
 
      roslaunch bacchus_gazebo vineyard_demo.launch world_name:=vineyard_small

  The parameter is also the default, so can be launched also as

      roslaunch bacchus_gazebo vineyard_demo.launch

  The Gazebo simulator is on pause by default after launching so you need to press the 'play' button in the bottom toolbar of Gazebo to start the simulation.


* More complex environment with different plant stages:
 
      roslaunch bacchus_gazebo vineyard_demo.launch world_name:=<WORLD>

  with `<WORLD>` being one of the following:
    * `vineyard_small`
    * `vineyard_small_s0_coarse`
    * `vineyard_small_s1_coarse`
    * `vineyard_small_s2_coarse`
    * `vineyard_small_s3_coarse`
    * `vineyard_small_s4_coarse`
    * `vineyard_stage0`
    * `vineyard_stage0_heightmap`
    * `vineyard_stage0_small`
    * `vineyard_stage1`
    * `vineyard_stage2`
    * `vineyard_stage3`
    * `vineyard_stage4`
    * `vineyard_stage4_small`
* If you intend to run a real localisation system (e.g. amcl) based on maps then set `fake_localisation:=false`. 

