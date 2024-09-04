# Welcome to HAFS online mini tutorial

This tutorial serves as a guide to learning how to use the Hurricane and Forecast System (HAFS) through a series of practical tests that explore the various capabilities of the model. 

## Prerequisites and setting environment 

The examples in this tutorial are tailored be run on the Mississippi State University's High Performance Computing System (MSU-HPC). The MSU-HPC consist of two components, [Orion](https://intranet.hpc.msstate.edu/helpdesk/resource-docs/orion_guide.php) and [Hercules](https://intranet.hpc.msstate.edu/helpdesk/resource-docs/hercules_guide.php) that share a InfiniBand interconnect and two Lustre file systems, "/work/" and "/work2/". In this tutorial, we will use Hercules.
 
### 1. MSU account to access to MSU-HPC

To get a MSU-HPC, contact your project's Account Manager to submit an account request. Once the account is fully set up, you can log in to MSU-HPC. To log in to Orion or Hercules via SSH, you will have to use your MSU account username, MSU password, and Duo two-factor authentication. 

### 2. MSU login 

Hercules/Orion login nodes are available externally via SSH: 

- Linux/Mac users can use the standard ssh client for logging in: ssh -Y username@hercules-login.hpc.msstate.edu or ssh -Y username@orion-login.hpc.msstate.edu
* Windows users can use one of the well-known clients such as Putty or Windows PowerShell 

### 3. Setting up proper environment

After logging into Hercules/Orion, the next step is to set up the proper shell environment. To do so, you can edit ~/.bashrc and source ~/.bashrc.

**Edit .bashrc and add the following:**<br/>

$ vi ~/.bashrc <br/>
> module use /apps/contrib/modulefiles <br/>
module load rocoto <br/>

**Then source .bashrc:**<br/>

$ source ~/.bashrc

## Downloading, building and installing HAFS

This section provides the instructions to obtain the source code from the HAFS Github repository, build and install HAFS, and configure the model to run it. The guidelines provided here to download, build and install HAFS are customized for this tutorial. For more detailed directions on downloading any other branch from the HAFS Github repository, please refer to the [HAFS User's Guide](https://hafs.readthedocs.io/en/latest/index.html).

### 1. Creating directory 

Before cloning the HAFS repository, you will need to create a directory to copy the source code and run HAFS, to keep the tutorial tests separate from other work: 

$ mkdir -p /path-of-hafs-directory/<br/>
$ cd /path-of-hafs-directory/<br/>


### 2. Cloning the HAFS Github repository

Once you are in the directory where you want to copy the source code, the next step is to clone the source code from the HAFS Github repository using the following command:<br/>

$ git clone <-b BRANCH> --recursive https://github.com/hafs-community/HAFS.git ./

The BRANCH for this tutorial is [feature/hafs-ncas-m](https://github.com/hafs-community/HAFS/tree/feature/hafs-ncas-m).<br/>
Simply set <-b BRANCH> option to the branch name. <br/>

For example: _$ git clone -b feature/hafs-ncas-m --recursive https://github.com/hafs-community/HAFS.git ./_ <br/>

This HAFS online mini tutorial is based on the HFIP NCAS-M HAFS Summer Colloquium. More information about the HFIP NCAS-M HAFS Summer Colloquium can be found on the [HFIP webpage](https://vlab.noaa.gov/web/osti-modeling/hfip/ncas-m-hafs-summer-colloquium/2024). <br/>

### 3. Building and installing HAFS

After cloning and checking out the tutorial branch, go to the sorc directory to build and install HAFS:<br/>

$ cd /path-of-hafs-directory/sorc<br/>
$ ./install_hafs.sh > install_hafs.log 2>&1<br/>

This step could take ~30 mins or longer. If you got any errors during this step, look into the '/sorc/logs' directory.<br/>

The install_hafs.sh script conducts the following steps:<br/>
- Runs ./build_all.sh to build executables for all HAFS subcomponents and tools
* Runs build_forecast.sh, build_post.sh, build_tracker.sh, build_utils.sh, build_tools.sh, build_gsi.sh, build_hycom_utils.sh, build_ww3_utils.sh
- The above build_*.sh can also runs individually to build the specific subcomponent only
* Runs ./install_all.sh to copy and install all executables
- Runs ./link_fix.sh to link fix directories and files
* Copies platform specific system.conf file


### 4. Configuring and running HAFS

After successfully installing HAFS, check and edit HAFS system.conf, and ensure that it has the appropriate configuration:<br/>

$ cd /path-of-hafs-directory/parm<br/>
$ vi system.conf<br/>


For example:<br/>
>disk_project=hwrf<br/>
tape_project=emc-hwrf<br/>
cpu_account=hurricane<br/>
archive=disk:/work2/noaa/{disk_project}/tutorial/noscrub/{ENV[USER]}/hafsarch/{SUBEXPT}/{out_prefix}.tar<br/>
CDSAVE=/work2/noaa/{disk_project}/tutorial/save/{ENV[USER]}<br/>
CDNOSCRUB=/work2/noaa/{disk_project}/tutorial/noscrub/{ENV[USER]}/hafstrak<br/>
CDSCRUB=/work2/noaa/{disk_project}/tutorial/scrub/{ENV[USER]}<br/>
syndat=/work/noaa/hwrf/noscrub/input/SYNDAT-PLUS<br/>

_Note: This example uses the EMC hurricane team configuration. You may need to modify the settings to suite your preferences._ <br/>
>_For reference:_<br/>
_disk_project: Project name for disk space._<br/>
_tape_project: [HPSS](https://hafs.readthedocs.io/en/develop/Reference/Glossary.html#term-HPSS) project name._<br/>
_cpu_account: CPU account name for submitting jobs to the batch system (may be the same as disk_project)_<br/>
_archive=disk: Archive location (make sure you have write permission)_<br/>
_CDSAVE: HAFS parent directory_<br/>
_CDNOSCRUB: Track files will be copied to this location — contents will not be scrubbed (user must have write permission)_<br/>
_CDSCRUB: Scrubbed directory for large work files. If scrub is set to yes, this directory will be removed (user must have write permission)_<br/>

To run HAFS, change directories and go to the /rocoto directory to modify the workflow driver (e.g. cronjob_hafs.sh). Make sure HOMEhafs is correct.<br/>

$ cd /path-of-hafs-directory/rocoto<br/>
$ vi cronjob_hafs.sh <br/>

After modifying the script, you can repeat running the driver periodically, or add it as a cron task to advance the workflow.<br/>
1. Manually:<br/>
   $ ./cronjob_hafs.sh
   
2. Set up a cron task to run periodically:<br/>
   $ crontab -e <br/>
   > */5 * * * * /path-of-hafs-directory/rocoto/cronjob_hafs.sh<br/>


To set up the cron task you need to login login-node-1. This can be done with the following command:<br/>
$ ssh hercules-login-1<br/>


### 5. Input Data

Users will need the datasets listed below as input to HAFS system:
- TCVital file for TC initial position and intensity info
- GFS gridded and data for HAFS initialization
- RTOFS data for ocean model initialization
- GDAS forecast output files at 003, 006, 009 forecast hours in NETCDF format if GSI is turned on
- EnKF 80 ensemble member forecasts at 3, 6, 9 hours if GSI is turned on
- Observational data in prepBUFR format if GSI is turned on

Users need to stage input datasets on disk to work on the tutorial. A case from Hurricane Ida (2021), initialized on August 27, 2021, 12 UTC, is used for this online tutorial and the necessary input datasets are available on Orion/Hercules supercomputer. PLEASE DO NOT COPY to your working directory. The tutorial will provide instructions on how to configure the input data location on disk.

These datasets must be stored following a specific directory structure in a disk accessible by the HAFS scripts. This directory structure is listed below:

- SYNDAT-PLUS/ --> Contains TC Vitals 
- gfs.{YYYYMMDD}/{HH}/atmos --> GFS initial and forecast times files in netcdf/grib2 format (0h) and grib2 format 6-129 h 
- rtofs.{YYYYMMDD}/  --> RTOFS initial and forecast times files<br/>  
- gdas.{YYYYMMDD}/{HH}/atmos/ --> Previous 6 h GDAS 3-, 6- and 9 h forecast<br/>
- enkfgdas.{YYYYMMDD}/{HH}/atmos/mem{ENS}/ --> Previous 6 h GDAS 3-, 6- and 9 h forecast, ENS=001,002, ... 080<br/>

The default input locations are specified in ./parm/system.conf:
- syndat=/work/noaa/hwrf/noscrub/input/SYNDAT-PLUS<br/>
- COMgfs/work/noaa/hwrf/noscrub/hafs-input/COMGFSv16<br/>
- COMrtofs=/work/noaa/hwrf/noscrub/hafs-input/COMRTOFSv2<br/>  

Users need to change these directories if they provide their own input files.

## Online Tutorial Test Cases

### Test case (Hurricane Ida 09L 2021)

Hurricane Ida made landfall near Port Fourchon, Louisiana, on August 29, 2021, as a Category 4 hurricane with sustained winds of 150 mph. 
Ida is one of the costliest Atlantic hurricanes in the United States, having caused at least $75.25 billion (2021 USD) in damages.
A total of 107 deaths were attributed to Ida, including 87 in the USA and 20 in Venezuela. In this tutorial, you will generate a 12-h forecast for cycle 20210827 12Z of Hurricane Ida 09L 2021, using different HAFS configurations. </br>

[[Pictures/Picture1.png]]***Figure (a)** Best track positions for Hurricane Ida, 26 August–1 September 2021. **(b)** Selected wind observations and best track maximum sustained surface wind speed curve for Hurricane Ida, 26 August–1 September 2021. **(c)** NWS WSR-88D radar reflectivity of Ida making landfall at 1658 UTC 29 August. Courtesy of NWS WFO Lake Charles.  Source: [NHC report](https://www.nhc.noaa.gov/data/tcr/AL092021_Ida.pdf)*






### Test 0: Regional standalone 6km resolution storm-focused configuration

This initial test will be conducted using a regional standalone, 6-km resolution storm-focused configuration with the Extended Schmidt Gnomonic (ESG) grid, without a moving nest. The run utilizes GFS (Global Forecast System) 0.25 degree resolution grib2 format input data for atmospheric initial and lateral boundary conditions, and is a cold start run from GFS. The test uses an atmospheric only configuration, with the GFDL MP scheme, and excludes vortex initialization, data assimilation and ocean coupling. This test will use the default workflow, without DA/coupling, which includes the following tasks:<br/>

```mermaid
graph LR;
    launch-->atm_prep;
    atm_prep-->atm_ic & atm_lbc;
    atm_ic & atm_lbc-->forecast;
    forecast-->atm_post;
    atm_post-->product;
    product-->output;
    output-->archive;
    archive-->launch;
```


You can find detailed information about the HAFS workflow [here](https://vlab.noaa.gov/documents/17693964/37831891/Bin_Liu_and_Zhan_Zhang_1_HAFS_repository_and_workflow.pdf) and the practical session [here](https://vlab.noaa.gov/documents/17693964/37831891/Bin_Liu_and_Zhan_Zhang_1_Practical_session_download_build_install_and_r.pdf). <br/>
[](https://vlab.noaa.gov/web/osti-modeling/hfip/ncas-m-hafs-summer-colloquium/2024)

#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test0.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto<br/>
$ vi cronjob_hafs_tutorial_test0.sh<br/>




![Picture3](https://github.com/user-attachments/assets/12e2f9d7-c86d-468a-8584-ac0d4ebd8732)




As shown in the example above, the cronjob driver establishes the cycle and storm to be run and configuration.<br/>


#### Reviewing the configuration 

Before running the cronjob driver, review the configuration of the run, to make sure it matches the intended configuration. To do so, change into the parm directory and check the configuration file defined in the cronjob driver _hafs_regional_atm.conf_.<br/>


| [config]             | [grid]               | [forecast] | # GFDL MP related options |
|----------------------|----------------------|------------|---------------------------|
|run_atm_mvnest=no <br> run_wave=no<br>run_ocean=no <br> ocean_model=hycom <br><br> run_atm_init=no <br> run_atm_init_fgat=no <br> run_atm_init_ens=no <br> run_atm_merge=no <br> run_atm_merge_fgat=no <br> run_atm_merge_ens=no <br> run_atm_vi=no <br> run_atm_vi_fgat=no <br> run_atm_vi_ens=no <br> run_gsi=no <br> gsi_d01=no <br> gsi_d02=no <br> run_analysis_merge=no <br> run_analysis_merge_ens=no <br> run_fgat=no <br> run_envar=no <br> run_ensda=no <br> run_enkf=no <br><br> ictype=gfsgrib2ab_0p25|CASE=C512 <br> gtype=regional <br> gridfixdir=/let/hafs_grid/generate/grid <br> stretch_fac=1.0001 <br>target_lon={domlon}<br> target_lat={domlat} <br> nest_grids=1 <br> parent_grid_num=1 <br> parent_tile = 6 <br> refine_ratio=3 <br> istart_nest=33 <br> jstart_nest =153 <br> iend_nest=992 <br> jend_nest=872 <br> regional_esg=yes <br> idim_nest=1440 <br> jdim_nest=1080 <br> delx_nest=0.03 <br> dely_nest=0.03 <br> halop2=5 <br> pazi=-180 <br><br>|all_tasks=720 <br> atm_tasks=720 <br> ocn_tasks=60 <br> wav_tasks=60 <br><br> dt_atmos=90 <br> k_split=2 <br> n_split=5 <br> layoutx=30 <br> layouty=20 <br> npx=1441 <br> npy=1081 <br><br> is_moving_nest=.false. <br><br> ccpp_suite_regional=FV3_HAFS_v1_gfdlmp_tedmf <br> ccpp_suite_glob=FV3_HAFS_v1_gfdlmp_tedmf <br> ccpp_suite_nest=FV3_HAFS_v1_gfdlmp_tedmf <br><br> nstf_n1=2 <br> nstf_n2=1 <br> nstf_n3=0 <br> nstf_n4=0 <br> nstf_n5=0|imp_physics=11 <br> iovr=1 <br> dt_inner=45 <br> dnats=1 <br> do_sat_adj=.true. <br> lgfdlmprad=.true. <br><br> restart_interval="240" <br><br> quilting=.true. <br> write_groups=2 <br> write_tasks_per_group=60 <br><br> output_grid=regional_latlon <br> output_grid_cen_lon={domlon} <br> output_grid_cen_lat={domlat} <br> output_grid_lon_span=109.5 <br> output_grid_lat_span=81.6 <br> output_grid_dlon=0.06 <br> output_grid_dlat=0.6|

_Note:_
> CASE: FV3 resolution<br/>
LEVS: model vertical levels<br/>
gtype: grid type: uniform, stretch, nest, or regional<br/>
stretch_fac: stretching factor for the grid<br/>
target_lon: center longitude of the highest resolution tile<br/>
target_lat: center latitude of the highest resolution tile


#### Running the cronjob driver 

After reviewing the configuration, it is time to run the driver. To do so change back into the rocoto directory and execute the driver. <br/>

1. Manually:<br/>
   $ ./cronjob_hafs_tutorial_test0.sh
   
2. Set up a cron task to run periodically:<br/>
   On Hercules, cron is only available on the hercules-login-1 node<br/>
   $ ssh hercules-login-1<br/>
   $ crontab -e <br/>
   > */4 * * * * /bin/sh -l -c /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test0.sh >> /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test0.log 2>&1
 <br/>

To check the rocoto workflow related files, after running the driver, use the following command to list the files for experiment hafs_202405_tutorial_test0 for storm 09L and cycle 2021082712: 

$ ls -1 hafs-hafs_202405_tutorial_test0-09L-2021082712*

The following files should be generated:
>hafs-hafs_202405_tutorial_test0-09L-2021082712.db <br/>
hafs-hafs_202405_tutorial_test0-09L-2021082712.db.bak <br/>
hafs-hafs_202405_tutorial_test0-09L-2021082712.xml <br/>
hafs-hafs_202405_tutorial_test0-09L-2021082712_lock.db <br/>




The cronjob driver should also have submitted the launch or other jobs/tasks.

#### Checking and monitoring the Rocoto workflow 

You can check the Slurm jobs through "squeue":<br/>

$ squeue -u ${USER}

You can use Rocoto commands to check the status and rewind the Rocoto worflow taks. For example:

$ rocotostat -w hafs-hafs_202405_tutorial_test0-09L-2021082712.xml -d hafs-hafs_202405_tutorial_test0-09L-2021082712.db<br/>

![Picture5](https://github.com/user-attachments/assets/e135b391-4218-4ba0-b6ac-2a952f18b6c2)


For more information about rocoto: <br/>
https://github.com/christopherwharrop/rocoto/ <br/>
https://christopherwharrop.github.io/rocoto/ <br/>

You can also check the status of the rocoto workflow and rewind failed tasks with rocoto/rocoto_util.sh:

$ ./rocoto_utils.sh [-a | -f | -r | -s]<br/>
-a: check all active (SUBMITTING|QUEUED|RUNNING|DEAD|UNKNOWN|FAILED|UNAVAILABLE) tasks<br/>
-f: check all failed (DEAD|UNKNOWN|FAILED|UNAVAILABLE) tasks<br/>
-r: check and rewind all failed (DEAD|UNKNOWN|FAILED|UNAVAILABLE) tasks<br/>
-s: check status for all tasks<br/>

You can use the script for a specific workflow as follows:<br/>

- Check active tasks for a specific workflow:<br/>
  - $ ./rocoto_util.sh -a hafs-hafs_202405_tutorial_test0-09L-2021082712<br/>
* Check task status for a specific workflow:<br/>
  - $ ./rocoto_util.sh -s hafs-hafs_202405_tutorial_test0-09L-2021082712<br/>
- Rewind failed tasks for a specific workflow:<br/>
  - $ ./rocoto_util.sh -r hafs-hafs_202405_tutorial_test0-09L-2021082712<br/>

Alternatively, you can check active tasks, all task status and rewind all failed tasks for all workflows under current directory as follows:<br/>

- $ ./rocoto_util.sh -a<br/>
* $ ./rocoto_util.sh -s<br/>
- $ ./rocoto_util.sh -r<br/>

#### Checking workflow running directories and job logs

##### Check Job logs 

When running HAFS, it might be necessary to check the jobs log files. Typically the log files are located in the WORKhafs directory with the following naming convention: <br/>

WORKhafs=/CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id <br/>

To find the directory:<br/>
$ cat /path-of-hafs-directory/parm/system.conf <br/>

Search for CDSCRUB and list files: <br/>

$ ls /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id <br/>

For example, in Hercules when running experiment hafs_202405_tutorial_test0 for Ida (09L) for cycle 2021082712 in directory:<br/>
HOMEhafs=/work2/noaa/hwrf/tutorial/save/${USER}/hafs_202405 <br/>

The log files are located in the directory:<br/>
WORKhafs=/work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/2021082712/09L <br/>

To list the log files:<br/>
$ ls /work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/2021082712/09L <br/>

![Picture6](https://github.com/user-attachments/assets/2ba61b9e-f3c7-4a2f-aaa1-4115c18f2185)


##### Check workflow products under COMhafs

The workflow products are located under the COMhafs directory with the following naming convention:<br/> 
COMhafs=/CDSCRUB_directory/com/experiment_name/cycle_date_and_time/storm_id <br/>

To find the directory:<br/>
$ cat /path-of-hafs-directory/parm/system.conf <br/>

Search for CDSCRUB: <br/>

$ ls /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id <br/>

For example, in Hercules when running experiment hafs_202405_tutorial_test0 for Ida (09L) for cycle 2021082712 in directory:<br/>
HOMEhafs=/work2/noaa/hwrf/tutorial/save/${USER}/hafs_202405 <br/>

The workflow products are located in the directory:<br/>
COMhafs=/work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/com/2021082712/09L <br/>

$ ls /work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/com/2021082712/09L <br/>

![Picture7](https://github.com/user-attachments/assets/f3f2b7b2-a46c-4cb0-baa3-28c9fd1c854a)


#### Viewing results using NCVIEW

After successfully running HAFS, check forecast job log and results use ncview to view forecast history outputs (atmfhhh.nc,sfcfhhh.nc, e.g.).<br/>

Load the necessary modules:<br/>
$ module load intel-oneapi-compilers/2024.1.0 <br/>
$ module load ncview <br/>
$ module list <br/>

Change into the directory with the results:

$ cd /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id/forecast <br/>

To check the forecast job log, you can use the following command: <br/>
$ vi forecast.log <br/>

To use ncview to view forecast output you can use the following command:<br/> 
$ ncview NETCDF_FORMAT_FILE <br/>

For example:<br/>
$ ncview atmf012.nc  <br/>
$ ncview sfcf012.nc  <br/>

This will show the 12-h forecast results.

### Test 1: Regional storm-focused moving-nesting configuration

The test described in this section is similar to Test 0, but using a moving nest. This test uses a 12-km resolution parent domain with a 4-km resolution storm-following moving nest. For initial conditions (IC), the test will use the GFS NetCDF format analysis, and the 0.25 degree resolution grib2 format forecast for lateral boundary conditions (LBC). The test is a cold start run from GFS, and vortex initialization or data assimilation will not be used. The test uses an atmospheric-only configuration, with no ocean coupling, and employs the HAFSv2A-like NATL physics suite (with Thompson microphysics). The workflow is similar to the workflow for Test 0, with the addition of the atm_prep_mvnest job.  <br/>

```mermaid
graph LR;
    launch-->A["atm_prep(_mvnest)"];
    A["atm_prep(_mvnest)"] -->atm_ic & atm_lbc;
    atm_ic & atm_lbc-->forecast;
    forecast-->atm_post;
    atm_post-->product;
    product-->output;
    output-->archive;
    archive-->launch;
```


You can find more information about HAFS dynamics and moving nests [here](https://vlab.noaa.gov/documents/17693964/37831891/William_Ramstrom_2_HASF_dynamics_and_nesting.pdf) and the practical session [here](https://vlab.noaa.gov/documents/17693964/37831891/Bin_Liu_and_Zhan_Zhang_1_Practical_session_download_build_install_and_r.pdf). <br/>

#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test1.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto <br/>
$ vi cronjob_hafs_tutorial_test1.sh<br/>

#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _hafs_tutorial_test1.conf_.<br/>

| [grid]               | [grid_mvnest1rest]           | [forecast] |
|----------------------|-----------------------------|------------|
|CASE=C512 <br> LEVS=82 <br> gtype=regional  <br> stretch_fac=1.0001  <br> target_lon={domlon}  <br> target_lat={domlat}  <br> nest_grids=2 <br> parent_grid_num=1,2 <br> parent_tile=6,7 <br> refine_ratio=3,3 <br><br> istart_nest=313,-999 <br> jstart_nest=313,-999 <br> iend_nest=712,-999 <br> jend_nest=712,-999 <br><br> regional_esg_yes <br> idim_nest=600,300 <br> jdim_nest=600,300 <br> delx_nest=0.06,0.02 <br> dely_nest=0.06,0.02|CASE_mvnest1res=C512 <br> LEVS_mvnest1res={grid/LEVS} <br> gtype_mvnest1res={grid/gtype} <br> stretch_fac_mvnest1res={grid/stretch_fac} <br> target_lon_mvnest1res={grid/target_lon} <br> target_lat_mvnest1res={grid/target_lat} <br> nest_grids_mvnest1rest=1 <br> parent_grid_num_mvnest1res=1 <br> parent_tile_mvnest1res=6 <br> refine_ratio_mvnest1res=9 <br> istart_nest_mvnest1res313 <br> jstart_nest_mvnest1res=313 <br> iend_nest_mvnest1res=712 <br> jend_nest_mvnest1res=712 <br> regional_esg_mvnest1res={grid/regional_esg} <br> idim_nest_mvnest1res=1800 <br> jdim_nest_mvnest1res=1800 <br> delx_nest_mvnest1res=0.02 <br> dely_nest_mvnest1res=0.02|all_tasks=540 <br> atm_tasks=540 <br> ocn_tasks=60 <br> wav_tasks=60 <br><br> dt_atmos=90 <br> npx=601,301 <br> npy=601,301 <br> k_split=2,4 <br> n_split=5,6 <br> layoutx=12,12 <br> layouty=20,20 <br> ntrack=0,4 <br><br> cpp_suite_regional=FV3_HAFS_v1_thompson <br> ccpp_suite_glob=FV3_HAFS_v1_thompson <br> ccpp_suite_nest=FV3_HAFS_v1_thompson <br> nstf_n1=2 <br> nstf_n2=0 <br> nstf_n3=0 <br> nstf_n4=0 <br> nstf_n5=0|

_Note:_<br/>
>Start/end index of the regional/nested domain on the tile's super grid:<br/>
istart_nest=CRES-(idim_nest/refine_ratio)+1<br/>
iend_nest=CRES+(idim_nest/refine_ratio)+1<br/>
jstart_nest=CRES-(jdim_nest/refine_ratio+1)<br/>
jend_nest=CRES+(jdim_nest/refine_ratio)<br/>
>
>First column for regional parent, 2nd column for nest:<br/>
i/jdim: domain dimension sizes<br/>
delx/y: super grid spacing in degree, actual compute grid spacing=2*delx/y
>
>atm_tasks = parent's (layoutx * layouty) + nest's (layoutx * layouty) + write_groups * write_tasks_per_group)<br/>
atm_tasks = 12x20 + 12x20 +3x20 = 540<br/>
For uncoupled (atmosphere-only) forecast, all_tasks = atm_tasks<br/>
>
>Model physics time step: dt_atmos (same for parent and nest)<br/>
Dynamic time step: dt_atmos/k_split (different for parent and nest)<br/>
Acoustic time step: dt_atmos/kplit/n_split (different for parent and nest)<br/>
Internal tracker time interval: ntrack*dt_atmos


#### Running the cronjob driver 

After reviewing the configuration, it is time to run the driver. To do so change back into the rocoto directory and execute the driver. <br/>

1. Manually:<br/>
   $ ./cronjob_hafs_tutorial_test1.sh
   
2. Set up a cron task to run periodically:<br/>
   On Hercules, cron is only available on the hercules-login-1 node<br/>
   $ ssh hercules-login-1<br/>
   $ crontab -e <br/>
   > */4 * * * * /bin/sh -l -c /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test1.sh >> /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test1.log 2>&1
 <br/>

The cronjob driver should also have submitted the launch or other jobs/tasks, including the atm_prep_mvnest task.<br/>

### Test 2: Regional storm-focused moving-nesting configuration with HFSB-like physics

This test is similar to Test 1, using the same configuration and initial conditions, but with HFSB-like physics. 

More information about HAFS physics can be found [here](https://vlab.noaa.gov/documents/17693964/37831891/Weiguo_Wang_and_Andrew_Hazelton_2_HAFS_physics.pdf) and the practical session [here](https://vlab.noaa.gov/documents/17693964/37831891/Andrew_Hazelton_Weiguo_Wang_Zhan_Zhang_2_Practical_session_uncoupled_configuration_with_al.pdf). <br/>


#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test2.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto <br/>
$ vi cronjob_hafs_tutorial_test2.sh<br/>

#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _hafs_tutorial_test2.conf_<br/>

To see the differences between the configuration of Test 1 and Test 2, use the following command to list the differences: <br/>

$ diff hafs_tutorial_test1.conf hafs_tutorial_test2.conf 

#### Running the cronjob driver 

After reviewing the configuration, it is time to run the driver. To do so change back into the rocoto directory and execute the driver. The cronjob driver should also have submitted the launch or other jobs/tasks.  <br/>

1. Manually:<br/>
   $ ./cronjob_hafs_tutorial_test2.sh
   
2. Set up a cron task to run periodically:<br/>
   On Hercules, cron is only available on the hercules-login-1 node<br/>
   $ ssh hercules-login-1<br/>
   $ crontab -e <br/>
   > */4 * * * * /bin/sh -l -c /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test2.sh >> /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test2.log 2>&1
 <br/>

#### Modifying Physics in HAFS 

To modify physics in HAFS:<br/>

1. Create a CCPP suite with the schemes you want<br/>
2. Compile the code with this suite<br/>
3. Modify the namelists<br/>

The model physics schemes are located under:<br/>
$ cd /path-of-hafs-directory/sorc/hafs_forecast.fd/FV3/CCPP/physics/physics<br/>
$ ls -la <br/>

To look at, for example, PBL scheme codes:<br/>
$ cd PBL<br/>
$ cd SATMEDMF<br/>
$ ls -la<br/>

The model CCPP suites are located under:<br/>
$ cd /path-of-hafs-directory/sorc/hafs_forecast.fd/FV3/CCPP/suites<br/>
$ ls -l <br/>

To view and modify the model namelists change into the parm directory:<br/>
$ cd /path-of-hafs-directory/parm/forecast<br/>
$ cd regional <br/>
$ ls <br/>

To view and modify, for example namelist input.nml.tmp: <br/>
$ vi input.nml.tmp <br/>


### Test 3: Vortex initialization/Data assimilation (VI/DA) and MOM6 coupling configuration

This practical test explores a coupled configuration with VI and DA. Similar to Test 1, this test uses a moving nest. The parent domain has a 12-km resolution, and the moving nest has a 4-km resolution. This test uses VI and MOM6 ocean coupling, but DA is disabled and one-way wave (WW3) coupling turned off. The workflow now includes tasks atm_init, atm_vi, analysis_merge, ocn_prep and ocn_post.<br/>

```mermaid
graph LR;
    launch-->A["atm_prep(_mvnest)"];
    A["atm_prep(_mvnest)"] -->atm_ic & atm_lbc & ocn_prep;
    atm_ic & atm_lbc-->atm_init;
    atm_init-->atm_vi;
    atm_vi-->analysis_merge;
    analysis_merge & ocn_prep-->forecast;
    forecast-->atm_post & ocn_post & product;
    atm_post & product & ocn_post-->output;
    output-->archive;
    archive-->launch;
```

* atm_init: Interpolates GFS analysis into model grid<br/>
* atm_vi: Conducts VI<br/>
* analysis_merge: Merges VI output data into GFS background analysis to prepare the forecast input file<br/>
* ocn_prep: Prepares RTOFs input data for MOM6<br/>
* ocn_post: Generates ocean products<br/>

More information on VI can be found [here](https://vlab.noaa.gov/documents/17693964/37831891/JungHoon_Shin_and_Chuan-Kai_Wang_2_HAFS_vortex_initialization.pdf) and the practical session [here](https://vlab.noaa.gov/documents/17693964/37831891/JungHoon_Shin_Maria_Aristizabal_Bin_Liu_2_Practical_session_coupled_configuration_with_VI_a.pdf). <br/>

#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test3.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto <br/>
$ vi cronjob_hafs_tutorial_test3.sh<br/>

#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _../parm/tutorial/hafs_tutorial_test3.conf_.<br/>

#### Running the cronjob driver 

After reviewing the configuration, it is time to run the driver. To do so change back into the rocoto directory and execute the driver. <br/>

1. Manually:<br/>
   $ ./cronjob_hafs_tutorial_test3.sh
   
2. Set up a cron task to run periodically:<br/>
   On Hercules, cron is only available on the hercules-login-1 node<br/>
   $ ssh hercules-login-1<br/>
   $ crontab -e <br/>
   > */4 * * * * /bin/sh -l -c /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test3.sh >> /path-of-hafs-directory/rocoto/cronjob_hafs_tutorial_test3.log 2>&1
 <br/>

The cronjob driver should also have submitted the launch or other jobs/tasks, including tasks atm_init, atm_vi, ocn_prep, analysis_merge, ocn_post.<br/>

![Picture10](https://github.com/user-attachments/assets/34a1593b-eefc-4b2a-a910-bd9a8cc8f0da)


#### Plotting VI binary output files 

To plot the final VI and GFS analysis field before VI with the following steps:<br/>

1. Copy _Copyexec.sh_ to your atm_vi directory (e.g., /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id/atm_vi) from /work2/noaa/hwrf/noscrub/jhshin/VI_Hercules/Copyexec.sh on Hercules.  <br/>
2. Run _Copyexec.sh_ to copy the necessary executable files that can plot the VI binary output files <br/>
3. Run the script file _Runexec.sh_ <br/>
4. Use GrADS and ctl files to plot the VI output <br/>
   * Plot-storm_anl_combine.ctl (Final VI output) <br/>
   * Plot-vi_inp_30deg0p02.ctl (GFS analysis field before VI) <br/>
More information about GrADS: http://cola.gmu.edu/grads/gadoc/gadoc.php. <br/>
#### Turning on DA

The cronjob driver of Test 3, contains a section that allows to run the test using data assimilation.The workflow will look as following:<br/>

```mermaid
graph LR;
    launch-->A["atm_prep(_mvnest)"];
    A["atm_prep(_mvnest)"] -->B["atm_ic(_fgathh)"] & atm_lbc & ocn_prep & obs_prep;
    B["atm_ic(_fgathh)"] & atm_lbc-->C["atm_init(_fgathh)"];
    C["atm_init(_fgathh)"]-->D["atm_vi(_fgathh)"];
    D["atm_vi(_fgathh)"] & obs_prep-->analysis;
    analysis-->analysis_merge;
    analysis_merge & ocn_prep-->forecast;
    forecast-->atm_post & ocn_post & product;
    atm_post & product & ocn_post-->output;
    output-->archive;
    archive-->cleanup;
    cleanup--->|next forecast cycle|launch;
```

To enable the data assimilation configuration follow the next steps:<br/>

1. Check and edit cronjob_hafs_tutorial_test3.sh to use ../parm/tutorial/hafs_tutorial_test3a.conf <br/>
2. Review configuration file ../parm/tutorial/hafs_tutorial_test3a.conf<br/>
3. Run the cronjob driver<br/>

Now, on top of Test 3, data assimilation through GSI is further turned on. More information on DA with application to HAFS can be found [here](https://vlab.noaa.gov/documents/17693964/37831891/Jason_Sippel_and_Yonghui_Weng_1_Overview_on_Hurricane_DA.pdf) and the practical session [here](https://vlab.noaa.gov/documents/17693964/37831891/JungHoon_Shin_Maria_Aristizabal_Bin_Liu_2_Practical_session_coupled_configuration_with_VI_a.pdf). <br/>


![Picture11](https://github.com/user-attachments/assets/9a7e3b88-22c2-4fad-92f9-2348e73741e7)


## HAFS Graphics 

HAFS graphics are run for every storm and forecast cycle. For active storms, graphics are available for both operational [HFSA](https://www.emc.ncep.noaa.gov/hurricane/HFSA/) and [HFSB](https://www.emc.ncep.noaa.gov/hurricane/HFSB/). You can find more detailed information about HAFS graphics [here](https://vlab.noaa.gov/documents/17693964/37831891/Lin_Zhu_and_Maria_Aristizabal_3_HAFS_verification_evaluation_and_graphics.pdf). <br/>

The python scripts used to generate the graphs are located in the following Github repository:<br/>
https://github.com/hafs-community/hafs_graphics<br/>

To clone the repository in your local directory:<br/>
$ cd /path-of-hafs-directory<br/>
$ mkdir hafs_graphics<br/>
$ cd hafs_graphics<br/>
$ git clone -b production/hafs.v2 https://github.com/hafs-community/hafs_graphics.git ./<br/>

The graphics that can be generated include: 
* ATCF - To plot track and intensity <br/>
* Atmos - To plot variables like mean sea level pressure, surface temperature, heat fluxes, vertical wind shear<br/>
* Ocean - To plot sea surface temperature, sea surface salinity, ocean heat content <br/>


HAFS graphics can be run as part of the HAFS workflow. To do so, turn on emcgraphics by adding config.run_emcgraphics=yes into the cronjob driver, for example: 
> ./run_hafs.py ${opts} 2021082712 09L HISTORY ${confopts} **config.run_emcgraphics=yes** <br/>

It can also be run from the HAFS graphics package, using the following drivers in _/path-of-hafs-directory/hafs_graphics/run_: 
* jobhafsATCF.sh <br/>
* jobhafsatmos_orion.sh <br/>
* jobhafsocean_orion.sh <br/>

_Note: Before running the scripts it is necessary to make some modifications and to load graphics.run.hercules module_.

These drivers are platform dependent.

Lastly, you can run the Python scripts manually. 

1. Load the Python environment:<br/>
   $ module purge<br/>
   $ module use /path-of-hafs-directory/sorc/hafs_graphics.fd/emc_graphics/modulefiles<br/>
   $ module load graphics.run.hercules<br/>
   $ module list<br/>

2. Locate the Python code:
   $ cd /path-of-hafs-directory/sorc/hafs_graphics.fd/emc_graphics/ush/python/<br/>

   There are three directories: _ATCF, atmos, ocean_
   Using the ocean directory as an example, it contains:<br/>
   - plot_* files: scripts that produce the figures<br/>
   - plot_ocean.yml: file that needs to be edited with the location of the HAFS output and storm information<br/>

3. Edit the plot_ocean.yml: 

   $ vi plot_ocean.yml<br/>
   > stormModel: HFSA<br/>
    stormName: IDA<br/>
    stormID: 09L<br/>
    stormBasin: AL<br/>
    ymdh: '2021082712'<br/>
    fhhh: f024<br/>
    trackon: 'yes'<br/>
    COMhafs: /work2/noaa/hwrf/tutorial/scrub/bliu/hafs_202405_tutorial_test4/com/2021082712/09L
    cartopyDataDir: /work/noaa/hwrf/noscrub/local/share/cartopy<br/>

4. Run a Python script:<br/>
  _To avoid core dump error on Hercules: $ export QT_QPA_PLATFORM=offscreen_ <br/>
  $ ipython <br/>
  $ run plot_storm_ohc.py<br/>
  $ module load imagemagick <br/>
  $ display IDALIA10L.2023082718.HFSA.ocean.storm_ohc.f024.png<br/>

  