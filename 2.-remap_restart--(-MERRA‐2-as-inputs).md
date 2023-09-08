# Remap Restart: MERRA-2

The use of the __MERRA-2__ dataset as input restarts is an option of the remap tool. When it is chosen, 
users do not need to do anything to stage MERRA-2 data, but `remap_restarts.py` must be called from a head node. All the necessary data files are copied and converted to NetCDF files and made available to the users seamlessly. 


## Expected restart files and conversion to NetCDF format

If the user's provided restart files, it is important to know what are the required restart files for each remap option.

```
   Lale/Landice/Saltwater (any of the files is optional): 
      seaice_internal_rst  saltwater_internal_rst  landice_internal_rst  
      lake_internal_rst    roue_internal_rst       openwater_internal_rst

   Upper Air (any of the files is optional): 
      fvcore_internal_rst         moist_internal_rst   agcm_import_rst
      agcm_internal_rst          carma_internal_rst    achem_internal_rst
      geoschemchem_internal_rst  gmichem_internal_rst  gocart_internal_rst
      hemco_internal_rst         mam_internal_rst      matrix_internal_rst
      stratchem_internal_rst     pchem_internal_rst    tr_internal_rst
      ss_internal_rst            du_internal_rst       cabr_internal_rst
      cabc_internal_rst          caoc_internal_rst     ni_internal_rst
      su_internal_rst
```


## Running the script

Run `remap_restarts.py` to convert template file `remap_params.tpl` into the YAML config file `remap_params.yaml` and run the remapping:  
```
   ./remap_restarts.py 
```
This will present an interface where users will be prompted to answer questions about the the input restarts and output restarts. Most users will only need to focus on:

* Horizontal resolution
* Vertical resolution
* Type of ocean used (data, MOM5, MOM6)

In most cases, beyond the requested horizontal resolution, the defaults presented by the tool are a good place to start. Below are the questions that are asked. Depending on the answers, the subsequent questions may vary. For example, if users choose Development as bc_version, then more detailed choices will pop up.

```
    ? Would you like to remap archived MERRA-2 restarts?
    ? From what restart date would you like to remap? (must be 8 digits: yyyymmdd, hour=21z)
    ? Enter the output directory for new restarts:
    ? Select ocean model for new restarts:
    ? Select data ocean grid for new restarts:
    ? Enter new atmospheric levels: (71 72 91 127 132 137 144 181)
    ? Select BC version for new restarts:
    ? Would you like to remap upper air?
    ? Would you like to remap surface?
    ? Remap bkg files?
    ? Write lcv? 
    ? What is value of wemin (minimum snow water equivalent parameter) for new surface restarts?
    ? What is value of zoom (parameter of radius search, smaller value means larger radius) for surface inputs [1-8]?
    ? Enter new restarts expid (prefix of the output restart names):
    ? Would you like to add labels (bc_versions,resolutions) to restarts' names? No
    ? qos? If the resolution is c1440 or higher, enter allnccs
    ? account? 
```

The dialogue process ends with a summary of the settings (displayed on the screen) and the question:

```
   ? Above is the YAML config file, would you like to continue? (Y/n)
   ? Submit the jobs now ?
```

Submit or not, the files `remap_params.yaml` and `remap_restarts.CMD are created in the output directory. Users can remap restarts with the command line or yaml file later on.

**When the MERRA-2 option is selected, it is important to note that only restart files at 21z can be created. This means that the 8-digit date/time is allowed.



