# Launching the Simulation

* Simple environment _without_ obstacles, single robot:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=false second_robot:=false fake_localization:=true

  ![](sim_simple.png)
  First two parameters are also the default, so can be launched also as

      roslaunch uol_cmp9767m_base thorvald-sim.launch fake_localization:=true

* Simple environment _without_ obstacles, two robots:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=false second_robot:=true fake_localization:=true

* Realistic environment _with_ obstacles, single robot:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=true second_robot:=false fake_localization:=true

* Realistic environment _with_ obstacles, two robots:
 
      roslaunch uol_cmp9767m_base thorvald-sim.launch obstacles:=true second_robot:=true fake_localization:=true

  ![](sim_complex.png)

* If you intend to run a real localisation system (e.g. amcl) rather than relying on the simulated one then set `fake_localization:=false`.

  Also available as [video](https://youtu.be/MPMHnVZvOYo0).