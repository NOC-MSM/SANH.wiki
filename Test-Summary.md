Welcome to the SANH wiki!
==============================================================================
Setting up a Bay of Bengal and East Arabian Sea (SANH) NEMO (pre)v4 configuration
==============================================================================

This page contains the original notes that Ash wrote to replicate his work. Some elements of this work have moved to their own pages in order to support python tooling:

* Recipe to build a initial condition from CMEMS data `<generate_CMEMS_initial_conditions>`_
* Recipe to build a open boundaries (T,S,u,v) from CMEMS data `<generate_CMEMS_obc>`_
* Recipe to build PyNEMO tool for the open boundaries `<install_pynemo>`_
* Description of the netcdf files stored on JASMIN (boundary files, inital conditions, etc) `<JASMIN_data_storage>`_
---

N/B: This model configuration works with closed boundaries. For open boundaries, suggest using bathymetry, inital and surface boundary conditions from ORCA (Summar Work Flow ORCA) 

Machines: ARCHER

archer$

Set up new config space::

  cd /work/n01/n01/$USER


Get Git Repo::

  git clone https://github.com/NOC-MSM/SANH.git

Generate domain_cdf.nc file
===========================

Run master script::

  cd SANH/SCRIPTS
  . main_setup1.sh

::

 echo "Making Paths"
 . ./make_paths.sh                                 > main_output.txt 2>&1
 echo "Making Directories"
 . ./make_directories.sh                          >> main_output.txt 2>&1
 echo "Loading modules (Intel)"
 . ./load_modules_1.sh                            >> main_output.txt 2>&1
 echo "Installing XIOS_2.0 - this will take 5-10 mins"
 . ./make_xios.sh                                 >> main_output.txt 2>&1
 echo "Installing NEMO - this will take a good 10/15 mins - make sure you have an NEMO account!"
 echo "WARNING - this automatically chooses OPA_SRC only"
 echo "If you want to choose anything else e.g. LIM_SRC, remove the echo in make_nemo.sh"
 . ./make_nemo.sh                                 >> main_output.txt 2>&1
 echo "Compiling various grid tools"
 . ./make_tools.sh                                >> main_output.txt 2>&1
 echo "Creating coordinate file"
 . ./create_coordinates.sh                        >> main_output.txt 2>&1
 echo "Loading other netcdf modules"
 . ./load_modules_2.sh                            >> main_output.txt 2>&1
 echo "Removing land"
 #. ./fix_elevation.sh                             >> main_output.txt 2>&1
 . ./fix_elevation_ORCA.sh                        >> main_output.txt 2>&1
 #echo "Interpolating GEBCO on to our domain"
 #. ./interpolate_gebco.sh                         >> main_output.txt 2>&1
 echo "Interpolating ORCA12 on to our domain"
 . ./interpolate_ORCA12.sh                        >> main_output.txt 2>&1
 echo "DONE"

Note that this uses ORCA bathymetry at 1/12 degree resolution. For higher resolution bathymetry, use the ``fix_elevation.sh`` and ``interpolate_gebco.sh`` scripts instead.

IMPORTANT
=========

For the domain, copy over the namelist file into your DOMAIN directory ::

  cp $GFILE/BATH/namelist_cfg $DOMAIN

Note that the namelist_cfg file always needs to corresponds to the dimensions of the coordinates file ::

   cp_cfg      =  "orca"   !  name of the configuration
   jp_cfg      =      12   !  resolution of the configuration
   jpidta      =     154   !  1st lateral dimension ( >= jpi )
   jpjdta      =     254   !  2nd    "         "    ( >= jpj )
   jpkdta      =      75   !  number of levels      ( >= jpk )
   jpiglo      =     154   !  1st dimension of global domain --> i =jpidta
   jpjglo      =     254   !  2nd    -                  -    --> j  =jpjdta


Next link the appropriate files to the $TOOLS directory ::

  cd $SCRIPTS
  . ./create_domain1.sh

Build the ``domain_cfg.nc`` file using ::

   . ./create_domain2.sh

Once completed, copy over the file to your $DOMAIN directory ::

   cp $TDIR/DOMAINcfg/domain_cfg.nc $DOMAIN/domain_cfg_ORCA12.nc


Generate tidal boundary forcing
===============================

PyNEMO tidal forcing. First build pynemo for tides::

  cd $SCRIPTS> . ./setup_python_tide.sh

Make a couple of edits to make it use the FES dataset ::

  tide_src = 'FES' # Implemented alternative tidal source dataset.
  #tide_src = 'TPXO' # Implemented alternative tidal source dataset.

in `~/.conda/envs/nrct_tide/lib/python2.7/site-packages/pynemo-0.2-py2.7.egg/pynemo/tide/nemo_bdy_tide3.py` ::

             print '/work/n01/n01/ashbre/GENERIC_NEMO_FILES/FES2014/ocean_tide_extrapolated//' +con.lower()+ '.nc'
             ## load in the data

             #self.Z_dataset = Dataset('/work/thopri/Global_Tide_Model/FES_NetCDFs/' +con.lower()+ '_Z.nc')

             #self.U_dataset = Dataset('/work/thopri/Global_Tide_Model/FES_NetCDFs/' +con.lower()+ '_U.nc')

             #self.V_dataset = Dataset('/work/thopri/Global_Tide_Model/FES_NetCDFs/' +con.lower()+ '_V.nc')

             self.Z_dataset = Dataset('/work/n01/n01/ashbre/GENERIC_NEMO_FILES/FES2014/ocean_tide_extrapolated/' +con.lower()+ '.nc')

             self.U_dataset = Dataset('/work/n01/n01/ashbre/GENERIC_NEMO_FILES/FES2014/eastward_velocity/' +con.lower()+ '.nc')

             self.V_dataset = Dataset('/work/n01/n01/ashbre/GENERIC_NEMO_FILES/FES2014/northward_velocity/' +con.lower()+ '.nc')

in ``~/.conda/envs/nrct_tide/lib/python2.7/site-packages/pynemo-0.2-py2.7.egg/pynemo/tide/fes_extract_HC.py``

Copy in relevant data and namelist files into your Tidal Forcing directory::

  cp $GFILE/TIDAL_FORCING/* $TIDE/

For the tides, we need to create a mask file ::
   
   cd $DOMAIN
   module load anaconda 
   python 

   import netCDF4
   import numpy as np
   dset = netCDF4.Dataset('domain_cfg.nc','r')
   dout = netCDF4.Dataset('bathy_meter.nc','a')
   [ny,nx] = np.shape(dset.variables['nav_lat'][:])

   #e3w = dset.variables['e3w_0'][:].squeeze() # z,y,x
   e3t = dset.variables['e3t_0'][:].squeeze() # z,y,x
   bathymetry = np.zeros((ny,nx))

   bottom_level = dset.variables['bottom_level'][:].squeeze() # y,x
    for i in range(nx):
     for j in range(ny):
      bathymetry[j,i] = np.sum(e3t[0:bottom_level[j,i],j,i],0)
      #bathymetry[j,i] = np.sum(e3w[0:bottom_level[j,i],j,i],0)

   dout.variables['Bathymetry'][:,:] = np.squeeze(bathymetry)

   dset.close()
   dout.close()

Then in Archer:: 

  rm -f bdy_mask.nc tmp[12].nc
  ncks -v top_level domain_cfg.nc tmp1.nc
  ncrename -h -v top_level,mask tmp1.nc tmp2.nc
  ncwa -a t tmp2.nc bdy_mask.nc
  rm -f tmp[12].nc

And then back in python:: 

  import netCDF4 
  import numpy as np
  dset = netCDF4.Dataset('bdy_mask.nc','a')
  [ny,nx] = np.shape(dset.variables['mask'][:])
  for i in range(nx):
    if dset.variables['mask'][1,i] == 1:
      dset.variables['mask'][0,i] = -1
    else:
      dset.variables['mask'][0,i] = 0

  for j in range(ny):
    if dset.variables['mask'][j,1] == 1:
      dset.variables['mask'][j,0] = -1
    else:
      dset.variables['mask'][j,0] = 0

  dset.close()


Then copy the bdy_mask.nc file to $TIDES ::

  cp $DOMAIN/bdy_mask.nc $TIDE
 
 Edit the namelist so it knows to use the file::
   
  ln_mask_file = .true  

Execute pynemo to build tides::

  cd $SCRIPTS> 
  . ./make_tides.sh

This generates files ::

  SANH_bdytide_rotT*
  coordinates.bdy.nc


Generate Surface forcing
========================

Obtain prebuilt files from:

:http://gws-access.ceda.ac.uk/public/accord/SANH_workshop/

Otherwise make your own with the following template:

Go to livljobs6 

Copy the appropriate .py and .sh files from `SANH/SCRIPTS/` to somewhere with space::

 cp SANH/SCRIPTS/Generate_NEMO_Forcing.py /scratch/jelt/SANH/.
 cp SANH/SCRIPTS/python_mask.py /scratch/jelt/SANH/.
 cp SANH/SCRIPTS/make_SBC_weights.sh /scratch/jelt/SANH/.
 cp SANH/SCRIPTS/make_SBC.sh /scratch/jelt/SANH/.

Run::

 cd /scratch/jelt/SANH/
 . ./make_SBC.sh

This pops out files::

  ERA5*


This will create a "FORCING" directory which you must copy into your CONFIG directory. e.g.::

  scp -r FORCING jelt@login.archer.ac.uk:/work/n01/n01/jenjar93/SANH/SANH_01/SURFACE_FORCING/

Go back to archer, load modules and generate the weights by ::  

   ln -s $DOMAIN/coordinates.nc $SBC/.
   module unload nco cray-netcdf cray-hdf5
   module load cray-netcdf-hdf5parallel/4.4.1.1
   module load cray-hdf5-parallel/1.10.0.1
   module swap PrgEnv-cray PrgEnv-intel/5.2.82

   $TDIR/WEIGHTS/scripgrid.exe namelist_reshape_bilin_atmos
   $TDIR/WEIGHTS/scrip.exe namelist_reshape_bilin_atmos
   $TDIR/WEIGHTS/scripshape.exe namelist_reshape_bilin_atmos
   $TDIR/WEIGHTS/scrip.exe namelist_reshape_bicubic_atmos
   $TDIR/WEIGHTS/scripshape.exe namelist_reshape_bicubic_atmos


This will generate bilin and bicubic weights

This pops out files::

  weights*



Generate Initial Conditions and Open Boundary Conditions
========================================================

Use parent data from Met Office 1/12 degree global ocean, which can be found openly
available through the COPERNICUS service.

Initial Conditions
==================

Obtain prebuilt files from:

:http://gws-access.ceda.ac.uk/public/accord/SANH_workshop/

Otherwise make your own with the following template through the separate page:

:https://github.com/NOC-MSM/SANH/wiki/generate_CMEMS_initial_conditions

In summary this will generate initial condition files::

  initcd_votemper.nc

  initcd_vosaline.nc


Open Boundary Conditions
========================

Obtain prebuilt files from:

:http://gws-access.ceda.ac.uk/public/accord/SANH_workshop/

Otherwise make your own with the following template through the separate page:

:https://github.com/NOC-MSM/SANH/wiki/generate_CMEMS_obc

In summary this will generate initial condition files (e.g for Jan 2016)::

  SANH_bt_bdyT_y2016m01.nc
  SANH_bdyT_y2016m01.nc
  SANH_bdyU_y2016m01.nc
  SANH_bdyV_y2016m01.nc




Rivers
======

Obtain prebuilt files from:

:http://gws-access.ceda.ac.uk/public/accord/SANH_workshop/

Otherwise make your own with the following template:

The ingredients for this are::

  coordinates.nc
  bathy_meter.nc
  SANH/SCRIPTS/river_maker.m
  SANH/SCRIPTS/Coast_finder.m
  coastal-stns-Vol-monthly.updated-oct2007.nc

The last file is in ``/projectsa/NEMO/ash/NEMO_INDIA/RIVERS/ash_nrct/rivers/DATA/``

Run `river_maker.m` making sure it can see your `coordinates.nc bathy_meter.nc coastal-stns-Vol-monthly.updated-oct2007.nc` and that `Coast_finder.m` is in the same directory.

this generates::

  river_test.nc


Running NEMO
============

To run NEMO, I have the following files in the EXPeriment run directory, which you can find in e.g.
`/work/n01/n01/jenjar93/SANH/SANH_02/EXP_2016`
(previously /work/n01/n01/annkat/SEAsia/RUN_DIRECTORY/EXP_ORCA12a`)::

  file_def_nemo.xml

  file_def_nemo-opa.xml

  field_def_nemo-pisces.xml

  field_def_nemo-opa.xml

  field_def_nemo-lim.xml

  domain_def_nemo.xml

  context_nemo.xml

  opa

  xios_server.exe

  coordinates.nc

  bathy_meter.nc

  domain_cfg.nc

  coordinates.bdy.nc

  river_test.nc

  namelist_ref

  namelist_cfg

  run_script_short.pbs % for up to 20 min short runs

  run_script.pbs % for up to 12 hour long runs

  fluxes/

  ICS/

  TIDES/

  OBC/

  restarts/

Inside fluxes::

  ERA5*

  weights*

Inside ICS::

  initcd_votemper.nc

  initcd_vosaline.nc

Inside TIDES::

  SANH_bdytide_rotT*

Inside OBC::

  SANH_bdy_*

Inside restarts: Empty, but it will crash if you don't have this directory!


Once you have your ingredients in this directory::

  qsub run_script_short.pbs

and cross your fingers!