## Installation of the daeplanner

Follow the following steps to be able to run the planners.

1. Install and setup your docker solution.
2. The script "dev_env.sh" is used to manage docker. It is used in the following way: `./dev_env.sh COMMAND IMAGE EXTRA`

- To build an image, run: `./dev_env.sh build IMAGE` (Note: This will take some time the first time you do this)
  * Available images (one for each planner currently)
    - daep
    - aep_dep
    - dep
    - nbvp_dep
    - Add your own docker image (/images/ folder)
  * So for example run `./dev_env.sh build daep` to build the daep container.
- To start a docker environment, run `./dev_env.sh start IMAGE`
- To open another terminal inside the same docker, run `./dev_env.sh bash IMAGE`