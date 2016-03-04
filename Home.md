To import library:

`import sys`  
`sys.path.insert(0,"PYEMMA_PATH")`  
`from pyemma import *`  

Where PYEMMA_PATH is the 'pyemma' folder. 
It's also possible to add PYEMMA_PATH to PYTHONPATH environment variable.

To reate a "run" object use:  
`run=io.Run("PATH")`  

In a run object there is a param object containing the simulation parameters and informations, and N step objects containing the data.

To load the particles positions of the step # 17:  
`x= run1.step_00017.part.x.data`  
`y= run1.step_00017.part.y.data`  
`z= run1.step_00017.part.z.data`  
