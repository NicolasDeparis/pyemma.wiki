To import library:

`import sys`  
`sys.path.insert(0,"PYEMMA_PATH")`  
`from pyemma import *`  

Where PYEMMA_PATH is the 'pyemma' folder (containing the __init__.py file).
It's also possible to add PYEMMA_PATH to PYTHONPATH environment variable.

To reate a "run" object use:  
`run=io.Run("RUN_PATH")`  

Where RUN_PATH is the simulation folder.
In a run object there is a param object containing the simulation parameters and informations, and N step objects containing the data.

To load the particles positions of the step # 17:  
`x= run.step_00017.part.x.data`  
`y= run.step_00017.part.y.data`  
`z= run.step_00017.part.z.data`  

to load the grid:  
`x= run.step_00017.grid.x.data`  
`y= run.step_00017.grid.y.data`  
`z= run.step_00017.grid.z.data`  
`l= run.step_00017.grid.l.data`  

the step object is construct by reading the data folder of RUN_PATH. So all the available data are accessible by exploring the run object. 
