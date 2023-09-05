## Installation of the daeplanner

Follow the following steps to be able to run the planners.

1. Install and setup your [docker solution](https://docs.docker.com/engine/security/rootless/).
2. If you haven't already, clone the repository `git clone git@github.com:LudvigWiden/daeplanner.git` and go to that folder in your terminal environment.
2. The script "dev_env.sh" is used to manage docker. It is used in the following way: `./dev_env.sh COMMAND IMAGE EXTRA`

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
Upon trying to start the docker container you might get the error **docker: Error response from daemon: exec: "nvidia-container-runtime-hook": executable file not found in $PATH.** or similair where it complains about the gpu.
In that case try the following:
- On the host (meaning outside of the docker container) run `sudo apt-get update` and then `sudo apt-get install -y nvidia-container-toolkit-base` as described [here](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
- Open the `dev_env.sh` script and remove `--gpus all \` from the start command.
- Try to start the container again.