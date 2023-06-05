
# To visualize the results in tables and plots, follow the following steps

First we need to build the visualization container.

Open a terminal in the **daeplanner**-folder and run:
- `./dev_env.sh build visualization`
- `./dev_env.sh start visualization`

## Individual result
While a planner is exploring, data is continuously written to the **data**-folder  in the currently running planner's folder. 

The data is several _.csv_ files.

To visualize the data, you can use the python script `visualize.py` in the visualization folder.

Creata a folder with the following naming convenation `[PLANNER]_[WORLD]_[MODE]_[SIMULATION NUMBER]` (NOTE: only lowercase letters).

So for example if you ran DAEP in the Cafe-world with dynamic mode and starting position 1, it would be `daep_cafe_dynamic_0`.

Copy the contents of the **data**-folder to this folder. Then copy your folder into `visualization/experiment_data`.

When your data-folder are placed inside the experiment_data-folder, run the following command in the same terminal as you started the container:
- `python3 visualize.py`

The visualised results can be found in `visualization/visualized_data`

## Data from simulation loop
If you instead used the simulation loop, data is stored individually in the previously mentioned data-folder, but is overwritten for every simulation run. Thus, the data is instead stored in the **experiment_data**-folder.
- `dynamicexploration/experiment_data`

Inside this folder, the data from every desired run is stored on the form `[PLANNER]_[WORLD]_[MODE]_[SIMULATION NUMBER]`. If you want to visualize all the data at the same time, copy every folder from `experiment_data` into the `visualization/experiment_data` and run the following command in the same terminal as you started the container:
- `python3 visualize.py`

# Plots and tables
After running `python3 visualize.py`, the result is stored in a folder called `visualized_data` inside the visualization-folder (`visualization/visualized_data`).

Inside visualized_data, a subfolder called **plots** exist that stores:
- the average coverage results: _coverage_avg_
- the result from the best run in terms of coverage in percent: _coverage_p_
- the result from the best run in terms of coverage in volume: _coverage_v_

The results are also stored in tables and numbers, see 
- Aggregated results: _aggregated.txt_
- Collision data: _collision.txt_
- Coverage data: _coverage.txt_ 
- Time/Path length data: _logfile.txt_
