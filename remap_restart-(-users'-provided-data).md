# Remap Restart: User's Provided Data

For this option, the tool relies on the user's data to create the new restart files.

## Expected restart files

With the user's provided restart files, it is important to know what are the required restart files for each
remap option.

```
   Catchment
      catch_intenal_rst
   
   Lake/Landice/Saltwater (any of the files is optional): 
      seaice_internal_rst        saltwater_internal_rst  landice_internal_rst  
      lake_internal_rst          roue_internal_rst       openwater_internal_rst
      
   Upper Air (any of the files is optional): 
      fvcore_internal_rst        moist_internal_rst      agcm_import_rst
      agcm_internal_rst          carma_internal_rst      achem_internal_rst
      geoschemchem_internal_rst  gmichem_internal_rst    gocart_internal_rst
      hemco_internal_rst         mam_internal_rst        matrix_internal_rst
      stratchem_internal_rst     pchem_internal_rst      tr_internal_rst
      ss_internal_rst            du_internal_rst         cabr_internal_rst
      cabc_internal_rst          caoc_internal_rst       ni_internal_rst
      su_internal_rst
```

Users need to create a folder (will be referred to `rst_dir` in the `remap_params.yaml` file) that stores the input restart files.

## Understanding the `remap_params.yaml` file

The `remap_params.yaml` file sets the remapping configuration that determines information such as
locations of the input/target boundary condition files, resolutions of the input/target grids, etc.
It was created after answering the questions. The file has two mains sections: `input:` (dealing with provided restart files) and 
`output:` (for the target restart files). 

Here is a sample setting (does not include all the parameters) for the two sections:

```
input:
  shared:
    MERRA-2: false
    agrid: C48
    bcs_dir: /discover/nobackup/projects/gmao/share/gmao_ops/fvInput/g5gcm/bcs/Icarus-NLv3/Icarus-NLv3_Reynolds/CF0048x6C_DE0360xPE0180
    expid: c48-NLv3
    ogrid: 180x90
    rst_dir: full_path_to_the_location_of_input_restart_file
    yyyymmddhh:
output:
  shared:
    agrid: C90
    bcs_dir: /discover/nobackup/projects/gmao/share/gmao_ops/fvInput/g5gcm/bcs/Icarus-NLv3/Icarus-NLv3_Reynolds/CF0090x6C_DE0360xPE0180/
    expid: test
    ogrid: 360X180
    out_dir: full_path_to_where_the_target_restart_will_be_created
  air:
    # remap upper air or not
    remap: true
    nlevel: '72'
  surface:
    split_saltwater: true
    surflay: 50.0
    wemin: '13'
    # remap lake, saltwater, landicet
    remap_water: true
    # remap catch(cn)
    remap_catch: true
    # if catch_tilefile is null, it searches bcs_dir
    catch_tilefile:
  analysis:
    bkg: true
    aqua: true
    lcv: true
```

Let us explain the key components of the above settings:
- We want to remap restart files from the `C48` grid (input) to the `C90` grid (output).
- In the `input: shared:` subsection:
    - `MERRA-2` needs to be set to `false`
    - `bcs_dir` points to an existing directory with the boundary coundition files for the input grid (here `C48`).
    - `rst_dir` is the directory where the input restart files (at `C48`) are located at.
- In the `output: shared:` subsection: 
    - `bcs_dir` is the directory containing existing boundary condition files for the target grid.
    - `out_dir` is the directory where the newly created restart files will be moved into.

Now we can try to explain which settings are needed for a specific remap configuration.

### Catchment
To exercise the Catchment option, we need to have at least `remap_catch: true` in the `output: surface:` subsection, and the setting of the variable `catch_model` in the `input: surface:` subsection.
The two variables are necessary to produce the catchment restart file. 
The users also need to set the variables `wemin` and `surflay`.

### Lake/Landice/Saltwater
`remap_water: true` in the subsection `output: surface:` is required for this option to generate restart files. 

### Analysis
There should be an `output: analysis:` subsection that contains logical (`true` or `false`) settings for the parameters `bkg` (if set to `false` no analysis will be performed), `aqua` and `lcv`. It assumes that the input `rst_dir` has at least one of the set of files:
- `*_eta_rst*`
- `*_sfc_rst*`
- `*ana_satb*`
- `*.trak.GDA.rst*`

### Upper Air
To remap any upper air related file, the users need to set `remap: true` in the `output: air:` subsection.

## Running the script

Use an existing config file, `my_config.yaml`, to remap
```
   ./remap_restarts.py config_file -c my_config.yaml 
```

Here `my_config.yaml` is an edited version of the file `remap_params.yaml` as described in a previous section.

Use an existing config file, `my_config.yaml`, to remap
```
   ./remap_restarts.py command_line xxxx 
```
where xxxx are command line arguments. Users can reference `remap_restarts.CMD` or run `./remap_restarts.py command_line -h` to know more about the options
    