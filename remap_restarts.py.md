## Introduction

This tool includes a group of files:

1. `remap_restarts.py` -- main driver
2. `remap_questions.py` -- questionary for users
3. `remap_params.py` -- convert answers from questionary to config yaml file
4. `remap_params.tpl` -- template for `remap_param.py` to generate config yaml file
5. `remap_upper.py` -- regrid upper air restarts
6. `remap_lake_landice_saltwater.py` -- regrid lake, landice and saltwater
7. `remap_catchANDcn.py` -- regrid catchment or catchmentCN restarts
8. `remap_analysis.py` -- regrid analysis restarts

Of these, a user will usually only run `remap_restarts.py`.

## Running `remap_restarts.py`

### Load necessary modules

To run this tool, users need to source `g5_modules` or at least load a Python 3 module: `module load python/GEOSpyD/Min4.11.0_py3.9`.

### Stage input data

#### MERRA-2

The user does not need to do anything to stage MERRA-2 data, but `remap_restarts.py` must be called from a head node

#### User provided restarts

To prepare for the remapping, users should copy the upper air restarts, surface restarts
and analysis restarts into a directory. You will then point the script to these inputs. You will also need to know the date and time for these restarts as well

### Running the script

There are three ways to use this script to remap restarts. 
1. Run `remap_restarts.py` to convert template `remap_params.tpl` to `remap_params.yaml` and run the remapping. 
```
./remap_restarts.py 
```
This will present a user interface where users answer questions about the the input restarts and output restarts. Most users will only need to know:
* Horizontal and vertical resolution
* Type of ocean used (data, MOM5, MOM6)
In most cases beyond resolution, the defaults presented by the tool are a good place to start

2. Use a config file to remap
```
./remap_restarts.py -c my_config.yaml 
```

Once you run `remap_restarts.py` interactively, you will be provided a YAML file. This file is actually what drives the sub-scripts, so once you have one, you can edit it and use it for more regridding without needing to go through the user interface.

3. Users can remap individual groups of restart files by running remap_upper.py, remap_lake_landice_saltwater.py, remap_analysis.py and `remap_catchANDcn.py`. Those scripts use `remap_params.yaml`.

