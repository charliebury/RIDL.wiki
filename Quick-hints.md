[Return home](https://github.com/charliebury/RIDL/wiki)

- Running for the first time? Use ```python runRIDL.py --dependencies``` to check all required dependencies are present.

- The RIDL pipeline has been broken down into 3 components:
    - map generation: ```-p```
    - metric calculation: ```-c```
    - output file generation: ```-o```
- All three steps can be run at once: ```python runRIDL.py -i input.txt -pco```, or as 3 sequential command line calls. 

- To save room, use the additional command line flag ```--remove_maps``` to remove any generated .map files after a run has finished: ```python runRIDL.py -i input.txt -pco --remove_maps```

- Any run of RIDL will generate a separate log file stored in the output subdirectory `RIDL-log/`. Please refer to the log file if RIDL has not run to completion. 

- Try RIDL on our own test data: https://doi.org/10.5281/zenodo.1043864. See the *Writing the RIDL input file* section below for more information.
