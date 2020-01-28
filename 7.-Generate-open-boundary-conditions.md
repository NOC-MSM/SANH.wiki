Generate the open boundary conditions (OBC) using Copernicus (CMEMS) data
----------------------------------------------------------------------------------------------------

To generate the OBC we use PyNEMO, which is currently only configured using Python 2. As of January 2020, only *livljobs7* has the Python2 module installed, and so all OBC need to be generated on this linux server. 

### 1. Install PyNEMO

The first step is to install PyNEMO using the instructions found [here](https://github.com/NOC-MSM/SEAsia_ERSEM_R12/blob/master/FILES_START/OBC-TIDES/Install_NRCT.sh), being sure to change the paths. 


### 2. Generate the coordinates and mask files

There were inconsistencies with the mask files that were taken directly from CMEMS. This resulted in problems with PyNEMO that materialized as erroneous SSH and velocities that broke NEMO. Another option is to manually create the coordinates and mask files from the data we've already downloaded. We can do this using the modified script from SEAsia (annkat): ``generate_CMEMS_coordinates.sh``

Only one data file is needed to create the coordinates. Edit the script to add your chosen filename, and then run:: 

   . ./generate_CMEMS_coordinates.sh

This will spit out ``CMEMS_subdomain_coordinates.nc`` and CMEMS_subdomain_mask.nc``


### 3. Create the PyNEMO input files

PyNEMO needs a series of input files to tell it where to look for the data. These are the namelist (which you will have to edit to reflect your chosen year, e.g. namelist_1993.bdy, and the inputs_src_zgr.ncml and inputs_dst.ncml files. (ADD LINKS)

Also needed is a ncml file, edited for your chosen year, such as CMEMS_1993.ncml (ADD LINK)

### 4. Run PyNEMO

Ensure you have your ``domain_cfg.nc`` and ``bathy_meter.nc`` file. 

Edit the OUTPUT year in the ``Run_Pynemo.sh`` script. 

Run PyNEMO::

    . ./Run_PyNEMO.sh

Text output will be stored in Test_pynemo.txt, and the entire script will take 1-2 hours depending on the size of the domain. Repeat for each year, creating a NCML and a namelist_YEAR.bdy for each year and then editing the ``Run_Pynemo.sh`` script appropriately. 


### 5. Run PyNEMO for tides

PyNEMO has two different branches in which to generate the OBC. The ORCA0083 branch was used in Step 4 (above) to generate
the OBC for each year. 

We can use PyNEMO to generate the tidal OBC by changing the branch of PyNEMO to Generalise-tide-input. This is done inside the script ``Run_Pynemo_TIDES.sh``. This requires its own separate namelist called namelist_FES.bdy.

Once you have edited the paths inside the script::

    . ./Run_Pynemo_TIDES.sh

Depending on how many tidal constituents you have, this can take a good 2 hours. However, this only needs to be run once so long as your domain remains the same. 

### 6. Amending time stamps
In order to run, PyNEMO needs the 31st Dec/1st Jan from the previous/subsequent years. Occasionally such a file does not exist, say when generating OBC at the beginning or end of a data series. As such, we need to create a dummy data file with the right time stamp.

For example, to create a dummmy variable for the 31st Dec 1992, we first make a duplicate of the 1st Jan 1993::

    cp CMEMS_1993_01_01_download.nc CMEMS_1992_12_31_download.nc

We then need to create another NCML file for January that incorporates this dummy file::

    cp CMEMS_1993.ncml CMEMS_1993_JAN.ncml

Edit the ``CMEMS_1993_JAN.ncml`` script to add in the spoofed time value, e.g.::

     <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
        <aggregation dimName="time" type="joinExisting">
             <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
               <aggregation dimName="time" type="joinExisting">
                             <!-- Spoof or read 31st Dec (from prev year) time value -->
                             <netcdf location="/projectsa/accord/SANH_jenjar/CMEMS_SANH/CMEMS_data/1992/CMEMS_1992_12_31_download.nc" coordValue="376932" />
               </aggregation>
             </netcdf>
             <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
               <aggregation dimName="time" type="joinExisting">
                 <scan location="/projectsa/accord/SANH_jenjar/CMEMS_SANH/CMEMS_data/1993/"  regExp="CMEMS_1993.*\.nc$" />
               </aggregation>
             </netcdf>
        </aggregation>
     </netcdf>

  <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
        <aggregation dimName="time" type="joinExisting">
             <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
               <aggregation dimName="time" type="joinExisting">
                             <!-- Spoof or read 31st Dec (from prev year) time value -->
                             <netcdf location="/projectsa/accord/SANH_jenjar/CMEMS_SANH/UV_components/1992/CMEMS_1993_12_31_download_UV.nc" coordValue="376932" />
               </aggregation>
             </netcdf>
             <netcdf xmlns="http://www.unidata.ucar.edu/namespaces/netcdf/ncml-2.2">
               <aggregation dimName="time" type="joinExisting">
                 <scan location="/projectsa/accord/SANH_jenjar/CMEMS_SANH/UV_components/1993/"  regExp="CMEMS_1993.*\.nc$" />
               </aggregation>
             </netcdf>
        </aggregation>
     </netcdf>

where the ``CoordValue`` is the time stamp for the 31st Dec 1992. 

(N/B: you can check the time stamp by using the command ``date +"%F %H:%M" --date="1950-01-01 00:00:00 376932 hours"``)

Repeat for the U and V components, and edit the ``CMEMS_1993_JAN.ncml`` script accordingly. 

Next, edit the path in ``namelist_1993.bdy`` to find the spoofed NCML file, and set to only run for January::

    !-----------------------------------------------------------------------
    !  Time information
    !-----------------------------------------------------------------------
    nn_year_000     = 1993        !  year start
    nn_year_end     = 1993          !  year end
    nn_month_000    = 1          !  month start (default = 1 is years>1)
    nn_month_end    = 1         !  month end (default = 12 is years>1)
    sn_dst_calendar = 'gregorian' !  output calendar format
    nn_base_year    = 1900        !  base year for time counter in output data
    sn_tide_grid    = '/work/jelt/tpxo7.2/grid_tpxo7.2.nc'
    nn_src_time_adj = 0  != -3168000 - 86400 ! N01: fix to align model time stamp

Finally, edit the namelist name in ``Run_pynemo.sh`` and run the script. PyNEMO should just run for the January. Set ``nn_month_00 = 2`` and ``nn_month_end = 12`` in the namelist and run PyNEMO again for Feb through to Dec, being sure to edit the right NCML file in ``Run_pynemo.sh``

## Troubleshooting: bdy_mask
When generating the OBC for SANH, there was a persistent dimensions error that broke PyNEMO. This was only rectified when I introduced a bdy_mask.nc file. _NOTE: this was not needed for SEAsia_

Load modules:: 

    module load anaconda
    module load nco

Being sure your ``bathy_meter.nc`` is in the directory, run::

    python create_bdy1.py

Then use the commands::

    rm -f bdy_mask.nc tmp[12].nc
    ncks -v top_level domain_cfg.nc tmp1.nc
    ncrename -h -v top_level,mask tmp1.nc tmp2.nc
    ncwa -a t tmp2.nc bdy_mask.nc
    rm -f tmp[12].nc

And finally run:: 

    python create_bdy2.py


All of the above commands are in a single shell script called ``create_bdy_mask.sh``, which can just be run::

    . ./create_bdy_mask.sh

And will spit out the mask file (``bdy_mask.bc``) for your domain. 

In the namelist, set ``ln_mask_file   = .true.`` and run PyNEMO.



