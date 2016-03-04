To import library:

`import sys`  
`sys.path.insert(0,"PATH_PYEMMA")`  
`from pyemma import *`  

where PATH_PYEMMA is the 'pyemma' folder

To reate a "run" object use:
`run=io.Run("PATH")`  

In a run object there is a param object containing the simulation parameters and informations, and N step objects containing the data.

