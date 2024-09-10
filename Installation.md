# Installation of the daeplanner

## Possible Prerequisites
The system has been tested with the following versions of drivers etc. It might work with other combinations of versions. For completeness are they listed here.

- Docker version 24.0.7, build afdd53b (`docker -v`)
- OS: Ubuntu 22.04.3 LTS (`lsb_release -a`)
- Kernel: 6.2.0-37-generic (`uname -r`)
- NVIDIA DRIVER: 535.129.03 (`nvidia-smi`)
- CUDA 12.2
- nvidia-container-toolkit: 1.14.3-1 (`apt-cache policy nvidia-container-toolkit`) 

## Installation instructions
Follow the following steps to be able to run the planners.

1. Install and setup your [docker solution](https://docs.docker.com/engine/security/rootless/). If you are working in AI Academy, this is done by following this [tutorial](https://gitlab.liu.se/ai-academy/ros-base).
2. If you haven't already, clone the repository `git clone git@github.com:LudvigWiden/daeplanner.git` and go to that folder in your terminal environment.
3. Inside every planner's folder, it is required to clone a [gazebo models folder](https://github.com/osrf/gazebo_models). This is to get the proper models for each world. Like this:
  * dynamicexploration/daep/gazebo_models
  * dynamicexploration/aep_dep/gazebo_models
  * dynamicexploration/dep/gazebo_models
  * dynamicexploration/nbvp_dep/gazebo_models
4. The script "dev_env.sh" is used to manage docker. It is used in the following way: `./dev_env.sh COMMAND IMAGE EXTRA`

- To build an image, run: `./dev_env.sh build IMAGE`
  * Available images (one for each planner currently)
    - daep
    - aep_dep
    - dep
    - nbvp_dep
    - Add your own docker image (daeplanner/images/<your_docker_folder>)
  * So for example run `./dev_env.sh build daep` to build the daep container.
- To start a docker environment, run `./dev_env.sh start IMAGE`
  - So for example run `./dev_env.sh start daep` to start the daep container
  - Note: The first time you do this you might get `bash: catkin_ws/devel/setup.bash: No such file or directory`                                                                                                                   Don't worry, it will disappear after you have built the catkin workspace. More on this in [Run experiments](https://github.com/LudvigWiden/daeplanner/wiki/Run-experiments).
- To open another terminal inside the same docker, run `./dev_env.sh bash IMAGE`
  - So for example run `./dev_env.sh bash daep` to open another terminal inside the daep container.

## Troubleshooting
Upon trying to start the docker container you might get the error
```
docker: Error response from daemon: failed to create task for container: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: error running hook #0: error running hook: exit status 1, stdout: , stderr: Auto-detected mode as 'legacy'
nvidia-container-cli: mount error: failed to add device rules: unable to find any existing device filters attached to the cgroup: bpf_prog_query(BPF_CGROUP_DEVICE) failed: operation not permitted: unknown.
```
There might be problems with your docker solution in that case. One thing you can try is to
- Go to `/etc/nvidia-container-runtime/config.toml`.
- Edit the line about cgroups to `no-cgroups = true` as described [here](https://github.com/NVIDIA/nvidia-docker/issues/1155#issuecomment-884499204).
- Try to start the container again.

Upon trying to start the docker container you might get the error 
```
docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]].
```
This means that docker cannot access the GPU when launching the docker container. 
In that case try the following:
- On the host (meaning outside of the docker container) install the **nvidia-container-toolkit** as described [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). (Make sure you have run `sudo apt-get update` before you try to install the package. It might be problems with the "&&" as advised [here](https://github.com/NVIDIA/nvidia-docker/issues/1034#issuecomment-520282450) or [here](https://github.com/NVIDIA/nvidia-docker/issues/1243#issuecomment-615170541).
- Restart docker using `sudo systemctl restart docker`
- Try to start the container again.

