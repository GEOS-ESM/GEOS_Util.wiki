# Remap Restart: Default Configuration

The use of the __MERRA-2__ dataset is the default configuration of the remap tool. 
Users do not need to do anything to stage MERRA-2 data, but `remap_restarts.py` must be called from a head node. 



## Expected restart files

When the MERRA-2 default configuration is used, all the necessary data files are made available to the users and the remapping of restart files is done seamlessly. 
With the user's provided restart files, it is important to know what are the required restart files for each
remap option.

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

In most cases, beyond the requested horizontal resolution, the defaults presented by the tool are a good place to start. Here are the questions that are asked:

```
    Would you like to remap archived MERRA-2 restarts? (y/N)

    From what restart date/time would you like to remap? (must be 10 digits: yyyymmddhh) 

    Enter the directory for new restarts:

    Enter new atmospheric grid:
         C12   C180  C1000
         C24   C360  C1440
         C48   C500  C2880
         C90   C720  C5760

   Enter new atmospheric levels: (71 72 91 127 132 137 144 181) 72

   Select ocean model for new restarts: (Use arrow keys)
        » data
          MOM5
          MOM6
   Select new ocean grid: (Use arrow keys)
          360X180
          1440X720
          2880X1440
        » CS

   Enter GCM or DAS tag for new restarts: INL

   Select bcs base for new restarts: (Use arrow keys)
       » discover_ops
         discover_lt
         discover_couple
         other

   Would you like to remap upper air? (Y/n)

   Would you like to remap surface? (Y/n)

   Regrid bkg files? (y/N)

   Write lcv? (y/N)

   What is value of Wemin? 26

   What is value of Wemout? 13

   What is value of zoom [1-8]? 2

   Enter new restarts expid:

   qos? debug

   account? k3002

   constraint? (Use arrow keys)
      » sky
        cas
```

The dialogue process ends with a summary of the settings (displayed on the screen) and the question:

```
   Above is the YAML config file, would you like to continue? (Y/n)
```

The file `remap_params.yaml` is then created and the remap process autimatically begins.

**When the MERRA-2 option is selected, it is important to note that only restart files at 21z can be created. This means that the 10-digit date/time should end with the number 21 (hh).**



