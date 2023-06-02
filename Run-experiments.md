## Run experiments

The planners can be executed in several ways, and require different commands.

**Worlds currently available**

- cafe, apartment, auditorium, tunnel, maze, field,
- crosswalks, exhibition, patrol,
- granso, granso2

**Modes currently available**

- static
- dynamic

**Optional arguments**

- Must be stated in the following order
- Spawn position: enter in the following format
  - "(x,y,z)", for example, "(0,0,0)", to start the drone in x=y=z=0
- Humans tries to avoid the drone
  - true/false
- Dynamic motion planner activated
  - true/false
- Example command `./simulation.sh cafe dynamic "(2,2,2)" false true`

**IMPORTANT:** 

* Before you can run the planners, you have to build the corresponding container, see [Installation](https://github.com/LudvigWiden/daeplanner/wiki/Installation).

* Inside every planner's folder, it is required to clone a [gazebo models folder](https://github.com/osrf/gazebo_models). This is to get the proper models for each world. Like this:
  * dynamicexploration/daep/gazebo_models
  * dynamicexploration/aep_dep/gazebo_models
  * dynamicexploration/dep/gazebo_models
  * dynamicexploration/nbvp/gazebo_models

## Run a planner individually

### DAEP

1. Requires **two** terminal windows (We call them **t1** and **t2**)

- In t1, run `./dev_env.sh start daep`
- In t2, run `./dev_env.sh bash daep`

2. Build the catkin workspace, run the following in t1
- `cd catkin_ws`
- `catkin build` (Note: If it fails, try to re-run catkin build until it builds)
- `cd ..`
- `source .bashrc`

3. To start the simulation environment, run the following in t1:

- `./simulation.sh WORLD MODE OPTIONAL`
- So for example `./simulation.sh cafe` to run the cafe world with the default spawn position in a static environment.

4. Wait until the following is outputted in t1

- _\[spawn_drone-6\] process has finished cleanly log file: /home/daep/.ros/log/996c3af2-fba5-11ed-b022-2ee609d202ab/spawn_drone-6_.log or similair.

5. In t2, start the exploration

- `./exploration.sh [WORLD]_exploration.yaml`

### AEP

1. Requires **two** terminal windows (We call them **t1** and **t2**)

- In t1, run `./dev_env.sh start aep_dep`
- In t2, run `./dev_env.sh bash aep_dep`

2. Build the catkin workspace, run the following in t1
- `cd catkin_ws`
- `catkin build` (Note: If it fails, try to re-run catkin build until it builds)
- `cd ..`
- `source .bashrc`

3. To start the simulation environment, run the following in t1:

- `./simulation.sh WORLD MODE OPTIONAL`

4. Wait until the following is outputted in t1

- _\[spawn_drone-6\] process has finished cleanly log file: /home/daep/.ros/log/996c3af2-fba5-11ed-b022-2ee609d202ab/spawn_drone-6_.log or similair.

5. In t2, start the exploration

- `./exploration.sh [WORLD]_exploration.yaml`

### DEP (NOT WORKING)

1. Requires **three** terminal windows (We call them **t1**, **t2** and **t3**)

- In t1, run `./dev_env.sh start dep`
- In t2, run `./dev_env.sh bash dep`
- In t3, run `./dev_env.sh bash dep`

2. To start the simulation environment, run the following in t1:

- `./simulation.sh WORLD MODE OPTIONAL`

3. Start the ESDF server

- ./voxblox.sh

4. Wait until the following is outputted in t1

- _\[spawn_drone-6\] process has finished cleanly log file: /home/daep/.ros/log/996c3af2-fba5-11ed-b022-2ee609d202ab/spawn_drone-6_.log or similair.

5. In t3, start the exploration

- `./exploration.sh [WORLD]_exploration.yaml`

### RH-NBVP (PLANNER CRASHING)

1. Requires **two** terminal windows (We call them **t1** and **t2**)

- In t1, run `./dev_env.sh start nbvp_dep`
- In t2, run `./dev_env.sh bash nbvp_dep`

2. Build the catkin workspace, run the following in t1
- `cd catkin_ws`
- `catkin build` (Note: If it fails, try to re-run catkin build until it builds)
- `cd ..`
- `source .bashrc`

3. To start the simulation environment, run the following in t1:

- `./simulation.sh WORLD MODE OPTIONAL`

4. Wait until the following is outputted in t1

- _\[spawn_drone-6\] process has finished cleanly log file: /home/daep/.ros/log/996c3af2-fba5-11ed-b022-2ee609d202ab/spawn_drone-6_.log or similair

5. In t2, start the exploration

- `./exploration.sh [WORLD]_exploration.yaml`

## Run a planner individually or in sequence (Simulation Loop)

Instead of opening docker containers at hand, this is done with a script. This only requires you to open a normal terminal on your host.

1. Find the _experiments.yaml_-file.
2. Configure the file as desired, set simulation time, choose planner(s), world(s), mode(s), etc.
3. Run the python script

- `python3 run_experiment.py`

This script will automatically build and start the required docker containers, and will also start the planners with the configurations defined in the _experiments.yaml_-file.