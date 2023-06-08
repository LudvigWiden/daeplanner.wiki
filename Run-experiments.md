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

### DEP

1. Requires **three** terminal windows (We call them **t1**, **t2** and **t3**)

- In t1, run `./dev_env.sh start dep`
- In t2, run `./dev_env.sh bash dep`
- In t3, run `./dev_env.sh bash dep`

2. In t1, install [voxblox_ros](https://voxblox.readthedocs.io/en/latest/pages/Installation.html). Follow the steps below (Taken from the original [DEP installation](https://github.com/Zhefan-Xu/DEP) instructions but slightly modified):
- `mkdir -p ~/tsdf_ws/src`
- `cd ~/tsdf_ws`
- `catkin init`
- `catkin config --extend /opt/ros/melodic`
- `catkin config --cmake-args -DCMAKE_BUILD_TYPE=Release`
- `catkin config --merge-devel`
- `cd ~/tsdf_ws/src/`
- `git clone https://github.com/ethz-asl/voxblox.git`
- `wstool init . ./voxblox/voxblox_https.rosinstall`
- `wstool update`
- `cd ~/tsdf_ws/src/`
- `catkin build voxblox_ros`

3. In t1, then we need to add `esdf.launch` to `~/tsdf_ws/src/voxblox/voxblox_ros/launch`.
- `cd ~/tsdf_ws/src/voxblox/voxblox_ros/launch`
- `touch esdf.launch`
- Copy the following into `esdf.launch`:

```
<launch>
    <node name="esdf_node" pkg="voxblox_ros" type="esdf_server" output="screen" args="-alsologtostderr" clear_params="true">
      <remap from="pointcloud" to="/camera/depth/points"/>
      <remap from="esdf_node/esdf_map_out" to="esdf_map" />
      <param name="tsdf_voxel_size" value="0.2" />
      <param name="tsdf_voxels_per_side" value="16" />
      <param name="publish_esdf_map" value="true" />
      <param name="publish_pointclouds" value="true" />
      <param name="use_tf_transforms" value="true" />
      <param name="update_mesh_every_n_sec" value="1.0" />
      <param name="clear_sphere_for_planning" value="true" />
      <param name="world_frame" value="world" />
      <param name="sensor_frame" value="camera_link"/>
    </node>
</launch>
```
 
4. In t1, we need to install [nlopt](https://github.com/stevengj/nlopt/tree/v2.7.1): Follow these steps:
- `cd` (To return to the default directory)
- `git clone --branch v2.7.1 https://github.com/stevengj/nlopt.git`
- `mv nlopt nlopt-2.7.1` (Rename the folder to make the CMakeLists work properly)
- `./fix_nlopt.sh`

5. Finally, in t1, build the `catkin_ws`:
- `cd ~/catkin_ws`
- `rm -rf build devel`
- `source ~/tsdf_ws/devel/setup.bash`
- `cd ~/catkin_ws`
- `catkin_make`
- `source ~/catkin_ws/devel/setup.bash`

6. To start the simulation environment, run the following in t1:

- `./simulation.sh WORLD MODE OPTIONAL`

7. Start the ESDF server by running the following in t2:

- `./voxblox.sh`

8. Wait until the following is outputted in t1

- _\[spawn_drone-6\] process has finished cleanly log file: /home/daep/.ros/log/996c3af2-fba5-11ed-b022-2ee609d202ab/spawn_drone-6_.log or similair.

9. In t3, start the exploration

- `./exploration.sh [WORLD]_exploration.yaml`

### RH-NBVP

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

This script will automatically build and start the required docker containers, and will also start the planners with the configurations defined in the _experiments.yaml_-file. To visualize the acquired data, see [Visualization](https://github.com/LudvigWiden/daeplanner/wiki/Visualize-the-results).