# Pytaurus commands
* `pyt project prj_path`  
Generate project folders and files.

* `pyt clean prj_path`  
Clean the files in the project path except for the preserved files.

* `pyt prepare prj_path`  
Make all the folders in the project path needed when running SimCTM.
* `pyt structure prj_path`  
Build structure using sentaurus.

* `pyt solve prj_path [-vg1=0 -vg2=0 -vg3=0]`  
Run the simulation in the project path and solve the potential of the problem. The gate voltages for the cells can be assigned.

* `pyt solvevth prj_path [cell1 | cell2(default) | cell3] time_list`  
Solve vth using sentaurus in the project path. The target cell can be assigned.

* `pyt solvevth-nl prj_path [cell1 | cell2(default) | cell3] time_list`  
remove the lateral charge of the designated cell and solve vth using sentaurus in the project path. The target cell can be assigned.

* `pyt solvevth-empty prj_path [cell1 | cell2(default) | cell3] time_list`  
Remove all the charge and solve vth using sentaurus in the project path. The target cell can be assigned.

* `pyt parsevth prj_path`  
Calculate flatband shift of each time step.

* `pyt timestep prj_path`  
Generate time step input file according the methods in timestep.py file.
