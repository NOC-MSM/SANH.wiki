Instructions for how to generate the open boundary conditions (OBC) from the Copernicus (CMEMS) data
====================================================================================================

To generate the OBC we use PyNEMO, which is currently only configured using Python 2. As of January 2020, only livljobs7 has the Python2 module installed, and so all OBC need to be created using this linux server. 

1. Install PyNEMO
=================
The first step is to install PyNEMO using the instructions found [here](https://github.com/NOC-MSM/SEAsia_ERSEM_R12/blob/master/FILES_START/OBC-TIDES/Install_NRCT.sh), being sure to change the paths. 


2. Generate the coordinates and mask files
==========================================
There were inconsistencies with the mask files that were taken directly from CMEMS. This resulted in problems with PyNEMO that materialized as erroneous SSH and velocities that broke NEMO. Another option is to manually create the coordinates and mask files from the data we've already downloaded. We can do this using modified scripts from SEAsia (annkat): ``generate_CMEMS_coordinates.sh``

Only one data file is needed to create the coordinates. Once this file is edited, run the script:: 

   . ./generate_CMEMS_coordinates.sh

This will spit out ``CMEMS_subdomain_coordinates.nc`` and CMEMS_subdomain_mask.nc``


3. Create the PyNEMO input files
================================
PyNEMO needs a series of input files to tell it where to look for the data. These are the namelist (which you will have to edit to reflect your chosen year e.g. namelist_1993.bdy (ADD LINK), the inputs_src_zgr.ncml and the inputs_dst.ncml.

Also needed is a ncml file, edited for your chosen year, such as CMEMS_1993.ncml (ADD LINK)

4. Run PyNEMO
===============================
Ensure you have your ``domain_cfg.nc`` and ``bathy_meter.nc`` file. 

Edit the OUTPUT year in the ``Run_Pynemo.sh`` script. 

Run PyNEMO::

    . ./Run_PyNEMO.sh

Text output will be stored in Test_pynemo.txt, and the entire script will take 1-2 hours depending on the size of the domain. Repeat for each year, creating a NCML and a namelist_YEAR.bdy for each year and then editing the ``Run_Pynemo.sh`` script appropriately. 


5. Run PyNEMO for tides
=======================
PyNEMO has two different branches in which to calculate OBC. The ORCA0083 branch was used in Step 4 (above) to generate
the OBC for each year. 

We can use PyNEMO to generate the tidal OBC by changing the branch of PyNEMO to Generalise-tide-input. This is done inside the script ``Run_Pynemo_TIDES.sh``. This requires its own separate namelist called namelist_FES.bdy.

Once you have edited the paths inside the script::

    . ./Run_Pynemo_TIDES.sh

Depending on how many tidal constituents you have, this can take a good 2 hours. However, this only needs to be run once so long as your domain remains the same. 

6. Amending time stamps
=======================
