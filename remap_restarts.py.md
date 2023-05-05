
# Remapping Restart

## Introduction

The remapping restart tool consists of a main driver:

`remap_restarts.py`

and supporting utility files:

- `remap_questions.py` -- Questionary for users and generates the file `raw_answer.yaml`.
- `remap_params.py` --  Uses `raw_answer.yaml` (created by `remap_questions.py`) and `remap_params.tpl` as inputs and generates a config yaml file named `remap_params.yaml`.
- `remap_params.tpl` -- Template for `remap_param.py` to generate the config yaml file.
- `remap_upper.py` -- Regrid upper air restarts by using `remap_params.yaml` as input.
- `remap_lake_landice_saltwater.py` -- Regrid lake, landice and saltwater by using `remap_params.yaml` as input.
- `remap_catchANDcn.py` -- Regrid catchment or catchmentCN restarts by using `remap_params.yaml` as input.
- `remap_analysis.py` -- Regrid analysis restarts by using `remap_params.yaml` as input.
- `remap_utils.py` -- Contains utility functions.

The user needs to focus on `remap_restarts.py` that is runs from the command line.
It is important to note that internally, the tool creates two YAML files `raw_answer.yaml` and `remap_params.yaml`. The first one capture the user's provided options and the second one contains the set of parameters needed to perform the remapping operations.

## Running `remap_restarts.py`

### Load necessary modules

To run the tool, the user needs make sure that the necessary Python packages are available.
The use can either source `g5_modules` file:

```
    source g5_modules
```

or at load a Python 3 distribution module, for instance: 

```
    module load python/GEOSpyD/Min4.11.0_py3.9
```

### Stage input data

#### MERRA-2

The user does not need to do anything to stage MERRA-2 data, but `remap_restarts.py` must be called from a head node.

#### User provided restarts

To prepare for the remapping, users should copy the upper air restarts, surface restarts
and analysis restarts into a directory. You will then point the script to these inputs. You will also need to know the date and time for these restarts as well

### Running the script

There are three ways to use this script to remap restarts. 
1. Run `remap_restarts.py` to convert template file `remap_params.tpl` into the YAML config file `remap_params.yaml` and run the remapping: 
```
   ./remap_restarts.py 
```
This will present an interface where the user will be prompted to answer questions about the the input restarts and output restarts. Most users will only need to know:

* Horizontal and vertical resolution
* Type of ocean used (data, MOM5, MOM6)

In most cases, beyond the requested horizontal resolution, the defaults presented by the tool are a good place to start.

2. Use an existing config file to remap
```
   ./remap_restarts.py -c my_config.yaml 
```

Once you run `remap_restarts.py` interactively, the tool generates a YAML config file. This file is actually what drives the sub-scripts. So once you have one, you can edit it and use it for more regridding without needing to go through the user interface again.

3. Users can remap individual groups of restart files by `running remap_upper.py`, `remap_lake_landice_saltwater.py`, `remap_analysis.py` and `remap_catchANDcn.py`. Those scripts use config file `remap_params.yaml`. Typically, the user inputs, from the command ;ine, a flattened yaml file such as:

```
   ./remap_restarts.py -o input:air:drymass=1 input:air:hydrostatic=0 ...
```

The tool will then converts the command line parameters into a new `remap_params.yaml` file that will remap the specific component of interest.

