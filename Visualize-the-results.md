
# To visualize the results in tables and plots, follow the following steps.

## Individual result
While a planner is exploring, data is continuously written to the **data**-folder  in the currently running planner's folder. 

The data is several _.csv_ files.

To visualize the data, you can use the python script _visualize.py_ in the visualization folder.

Copy the contents of the **data**-folder to the folder called experiment_data (_visualization/experiment_data_).

When the _.csv_ files are placed inside the experiment_data-folder, run the following command:
- `python3 visualize.py`

## Data from simulation loop
If you instead used the simulation loop, data is stored individually in the previously mentioned data-folder, but is overwritten for every simulation run. Thus, the data is instead stored in the experiment_data.
- _dynamicexploration/experiment_data_

Inside this folder, the data from every desired run is stored with a descriptive name. If you want to visualize all the data at the same time, copy every folder from _experiment_data_ into the _visualization/experiment_data_-folder. and run
- `python3 visualize.py`

# Plots and tables
After running `python3 visualize.py`, the result is stored in a folder called _visualized_data_ inside the visualization-folder (_visualization/visualized_data_).

Inside visualized_data, a subfolder called **plots** exist that stores:
- the average coverage results: _coverage_avg_
- the result from the best run in terms of coverage in percent: _coverage_p_
- the result from the best run in terms of coverage in volume: _coverage_v_

The results are also stored in tables and numbers, see 
- Aggregated results: _aggregated.txt_
- Collision data: collision.txt_
- Coverage data: _coverage.txt_ 
- Time/Path length data: _logfile.txt_
