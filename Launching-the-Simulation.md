# Launching the Simulation

* Simple environment _without_ obstacles, single robot:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=false second_robot:=false

  ![](sim_simple.png)
  This is also the default, so can be launched also as

      roslaunch uol_cmp9767m_base thorvald-sim.launch

* Simple environment _without_ obstacles, two robots:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=false second_robot:=true

* Realistic environment _with_ obstacles, single robot:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=true second_robot:=false

* Realistic environment _with_ obstacles, two robots:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=true second_robot:=true

  ![](sim_complex.png)

  <iframe width="560" height="315" src="https://www.youtube.com/embed/MPMHnVZvOYo" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>