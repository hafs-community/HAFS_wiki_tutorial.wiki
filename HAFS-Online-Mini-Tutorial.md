# Welcome to HAFS online mini tutorial

This tutorial serves as a guide to learning how to use the Hurricane and Forecast System (HAFS) through a series of practical tests that explore the various capabilities of the model. 

This tutorial is based on the latest version of HAFS, and contains information about the prerequisites, installation and building process that are also available in the [HAFS User's Guide](https://hafs.readthedocs.io/en/latest/index.html). The tests can be run in any order, although it is recommended to follow the established order for a better understanding of the model. 

## Prerequisites and setting environment 

The examples in this tutorial are tailored be run on the Mississippi State University's High Performance Computing System (MSU-HPC). The MSU-HPC consist of two components, [Orion](https://intranet.hpc.msstate.edu/helpdesk/resource-docs/orion_guide.php) and [Hercules](https://intranet.hpc.msstate.edu/helpdesk/resource-docs/hercules_guide.php) that share a InfiniBand interconnect and two Lustre file systems, "/work/" and "/work2/". In this tutorial, we will use Hercules.
 
### 1. MSU account to access to MSU-HPC

To get a MSU-HPC, contact your project's Account Manager to submit an account request. Once the account is fully set up, you can login to MSU-HPC. To login to Orion or Hercules via SSH, you will have to use your MSU account username, MSU password, and Duo two-factor authentication. 

### 2. MSU Hercules login 

Hercules login nodes are available externally via SSH. 

- Linux/Mac users can use the standard ssh client for logging in: ssh -Y username@hercules-login.hpc.msstate.edu
* Windows users can use one of the well-known clients such as Putty or Windows PowerShell. 
  - To install Putty and Xming (for X11 window forwarding) if they are not yet installed/available on your device: 
    - Putty: https://www.putty.org/
    - Xming: https://sourceforge.net/projects/xming/
  - You can login using Putty as shown below:
![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture2_1.png)

  - To use Windows PowerShell<br/>
    $env:DISPLAY='localhost:0.0'<br/>
    ssh -Y username@hercules-login.hpc.msstate.edu
### 3. Setting up proper environment

After logging into Hercules, the next step is to set up the proper shell environment. To do so, you can edit ~/.bashrc and source ~/.bashrc. This step involves editing files. To become more familiar with text editors and basic commands, refer to the reference section for a Vim cheatsheet. It can also be useful to acquaint yourself with basic Linux commands, see the reference section for a Linux commands cheatsheet. 

**Edit .bashrc and add the following:**<br/>

$ vi ~/.bashrc <br/>
> module use /apps/contrib/modulefiles <br/>
module load rocoto <br/>
module load noaatools <br/>
module use /work/noaa/hwrf/soft/modulefiles <br/>
module load emc-utils/1.1.0 <br/>
module load imagemagick <br/>
                         
**_Optional to alias for slurm related commands in .bashrc_**<br/>
>alias sq='squeue' <br/>
alias squ='squeue -u ${USER}' <br/>
alias sqj='squeue -j' <br/>
alias sqp='squeue -p' <br/>
alias sqq='squeue -q' <br/>
alias si='sinfo' <br/>
alias ssj='scontrol show job' <br/>

**_Also optional to alias for commonly used dirs in .bashrc_**<br/>
>alias tsv2='cd /work2/noaa/hwrf/tutorial/save/${USER}' <br/>
alias tns2='cd /work2/noaa/hwrf/tutorial/noscrub/${USER}' <br/>
alias tsc2='cd /work2/noaa/hwrf/tutorial/scrub/${USER}' <br/>


**Then source .bashrc**<br/>

$ source ~/.bashrc

## Downloading, building and installing HAFS

This section provides the instructions to obtain the source code from the HAFS Github repository, build and install HAFS, and configure the model to run it. The guidelines provided here to download, build and install HAFS are customized for this tutorial. For more detailed directions on downloading any other branch from the HAFS Github repository, please refer to the [HAFS User's Guide](https://hafs.readthedocs.io/en/latest/index.html)

### 1. Creating directory 

Before cloning the HAFS repository, you will need to create a directory to copy the source code and run HAFS, to keep the tutorial tests separate from other work. 

$ mkdir -p /path-of-hafs-directory/<br/>
$ cd /path-of-hafs-directory/<br/>


### 2. Cloning the HAFS Github repository

Once you are in the directory where you want to copy the source code, the next step is to clone the source code from the HAFS Github repository using the following command:<br/>

$ git clone <-b BRANCH> --recursive https://github.com/hafs-community/HAFS.git ./

The BRANCH for this tutorial is [feature/hafs-ncas-m](https://github.com/hafs-community/HAFS/tree/feature/hafs-ncas-m)<br/>
Simply set <-b BRANCH> option to the branch name

### 3. Building and installing HAFS

After cloning and checking out the tutorial branch, go to the sorc directory to build and install HAFS<br/>

$ cd /path-of-hafs-directory/sorc<br/>
$ ./install_hafs.sh > install_hafs.log 2>&1<br/>

This step could take ~30 mins or longer. If you got any errors during this step, look into the '/sorc/logs' directory<br/>

The install_hafs.sh script conducts the following steps:<br/>
- Run ./build_all.sh to build executables for all HAFS subcomponents and tools
* Run build_forecast.sh, build_post.sh, build_tracker.sh, build_utils.sh, build_tools.sh, build_gsi.sh, build_hycom_utils.sh, build_ww3_utils.sh
- The above build_*.sh can also run individually to build the specific subcomponent only
* Run ./install_all.sh to copy and install all executables
- Run ./link_fix.sh to link fix directories and files
* Copy platform specific system.conf file


### 4. Configuring and running HAFS

After successfully installing HAFS, check and edit HAFS system.conf, and ensure that it has the appropriate configuration<br/>

$ cd /path-of-hafs-directory/parm<br/>
$ cp system.conf.<'''system'''> system.conf<br/>
$ vi system.conf<br/>

where <'''system'''> in this case is hercules<br/>

>disk_project=hwrf<br/>
tape_project=emc-hwrf<br/>
cpu_account=hurricane<br/>
archive=disk:/work2/noaa/{disk_project}/tutorial/noscrub/{ENV[USER]}/hafsarch/{SUBEXPT}/{out_prefix}.tar<br/>
CDSAVE=/work2/noaa/{disk_project}/tutorial/save/{ENV[USER]}<br/>
CDNOSCRUB=/work2/noaa/{disk_project}/tutorial/noscrub/{ENV[USER]}/hafstrak<br/>
CDSCRUB=/work2/noaa/{disk_project}/tutorial/scrub/{ENV[USER]}<br/>
syndat=/work/noaa/hwrf/noscrub/input/SYNDAT-PLUS<br/>


To run HAFS, change directories and go to the /rocoto directory to modify the workflow driver (e.g. cronjob_hafs.sh). Make sure HOMEhafs is correct<br/>

$ cd /path-of-hafs-directory/rocoto<br/>
$ vi cronjob_hafs.sh <br/>

After modifying the script, you can repeat running the driver periodically, or add it as a cron task to advance the workflow<br/>
1. Manually:<br/>
   $ ./cronjob_hafs.sh
   
2. Set up a cron task to run periodically:<br/>
   $ crontab -e <br/>
   > */5 * * * * /path-of-hafs-directory/rocoto/cronjob_hafs.sh<br/>


To set up the cron task you need to login login-node-1. This can be done with the following command:<br/>
$ ssh hercules-login-1<br/>

The practical tests in this tutorial will guide you to further explore and comprehend the steps to run HAFS with specific configurations.  



## Online Tutorial Tests 

### Test case (Hurricane Ida 2021 09L)

Hurricane Ida made landfall near Port Fourchon, Louisiana, on August 29, 2021, as a Category 4 hurricane with sustained winds of 150 mph. 
Ida is one of the costliest Atlantic hurricanes in the United States, having caused at least $75.25 billion (2021 USD) in damages.
A total of 107 deaths were attributed to Ida, including 87 in the USA and 20 in Venezuela.</br>






![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture1.png)





### Test 0: Regional standalone 6km resolution storm-focused configuration

This first test will generate a 12h forecast for the 20210827 12Z cycle of Hurricane Ida (2021), using a regional standalone 6-km resolution storm-focused configuration with the Extended Schmidt Gnomonic (ESG grid), with no moving nest. The run uses GFS (Global Forecast System) 0.25 degree resolution grib2 format input data for atmospheric initial and lateral boundary conditions. The test is a coldstart run from GFS. We won't be using vortex initialization or data assimilation. The test uses an atmospheric only configuration, with no ocean coupling and uses the GFDL MP scheme. This test will use the default workflow without DA/coupling, and include the following tasks:<br/>

* launch 
* atm_prep
* atm_ic
* atm_lbc
* forecast
* atm_post
* output 
* archive 


#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test0.sh_. To do so you will first have to change into the rocoto directory. where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto<br/>
$ vi cronjob_hafs_tutorial_test0.sh<br/>






![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture3.png)



As shown in the example above, the cronjob driver establishes the cycle and storm to be run and configuration<br/>


#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _hafs_regional_atm.conf_<br/>

![](https://github.com/nriveratorres-NOAA/hafs_wiki_test/blob/main/test0_configuration_1.png)
![](https://github.com/nriveratorres-NOAA/hafs_wiki_test/blob/main/test0_configuration_2.png)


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

To check the rocoto workflow related files, after running the driver, use the following command to list the files 

$ ls -1 hafs-hafs_202405_tutorial_test0-09L-2021082712*

The following files should be generated:





![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture4.png)





The cronjob driver should also have submitted the launch or other jobs/tasks.

#### Checking and monitoring the Rocoto workflow 

You can check the Slurm jobs through "squ"<br/>

$ squeue -u ${USER}

Or through the "qac" command<br/>

$ qac

_Note: if qac command does not work, please run the “gem install rexml” command first._

You can use Rocoto commands to check the status and rewind the Rocoto worflow taks. For example:

$ rocotostat -w hafs-hafs_202405_tutorial_test0-09L-2021082712.xml -d hafs-hafs_202405_tutorial_test0-09L-2021082712.db<br/>

![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture5.png)


For more information about rocoto: <br/>
https://github.com/christopherwharrop/rocoto/ <br/>
https://christopherwharrop.github.io/rocoto/ <br/>

You can also check the status of the rocoto workflow and rewind failed tasks with rocoto/rocoto_util.sh 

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

Search for CDSCRUB and list files <br/>

$ ls /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id <br/>

For example, in Hercules when running experiment hafs_202405_tutorial_test0 for Ida (09L) for cycle 2021082712 in directory:<br/>
HOMEhafs=/work2/noaa/hwrf/tutorial/save/${USER}/hafs_202405 <br/>

The log files are located in the directory:<br/>
WORKhafs=/work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/2021082712/09L <br/>

To list the log files:<br/>
$ ls /work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/2021082712/09L <br/>


![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture6.png)


##### Check workflow products under COMhafs

The workflow products are located under the COMhafs directory with the following naming convention:<br/> 
COMhafs=/CDSCRUB_directory/com/experiment_name/cycle_date_and_time/storm_id <br/>

To find the directory:<br/>
$ cat /path-of-hafs-directory/parm/system.conf <br/>

Search for CDSCRUB <br/>

$ ls /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id <br/>

For example, in Hercules when running experiment hafs_202405_tutorial_test0 for Ida (09L) for cycle 2021082712 in directory:<br/>
HOMEhafs=/work2/noaa/hwrf/tutorial/save/${USER}/hafs_202405 <br/>

The workflow products are located in the directory:<br/>
COMhafs=/work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/com/2021082712/09L <br/>

$ ls /work2/noaa/hwrf/tutorial/scrub/${USER}/hafs_202405_tutorial_test0/com/2021082712/09L <br/>



![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture7.png)


#### Viewing results using NCVIEW

After successfully running HAFS, check forecast job log and results use ncview to view forecast history outputs (atmfhhh.nc,sfcfhhh.nc, e.g.)<br/>

Load the necessary modules:<br/>
$ module use /path-of-hafs-directory/modulefiles <br/>
$ module load hafs.hercules <br/>
$ module load ncview <br/>
$ module list <br/>

Change into the directory with the results

$ cd /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id/forecast <br/>

To check the forecast job log, you can use the following command: <br/>
$ vi forecast.log <br/>

To use ncview to view forecast output you can use the following command: 
$ ncview NETCDF_FORMAT_FILE <br/>

For example:<br/>
$ ncview atmf012.nc & <br/>
$ ncview sfcf012.nc & <br/>

This will show the 12-h forecast results

### Test 1: Regional storm-focused moving-nesting configuration

The test described in this section is similar to Test 0 that employed a regional standalone 6-km resolution storm-focused configuration, but this time using moving-nesting. This test will generate a 12h forecast for the 20210827 12Z cycle of Hurricane Ida (2021), with a regional coarse-resolution storm-focused moving-nesting configuration with the Extended Schmidt Gnomonic (ESG grid). This test uses a 12-km resolution parent domain with a 4-km resolution storm-following moving nest. For initial conditions (IC) we will use GFS NetCDF format analysis, and 0.25 degree resolution grib2 format forecast for lateral boundary conditions (LBC) The test is a coldstart run from GFS. We won't be using vortex initialization or data assimilation. The test uses an atmospheric only configuration, with no ocean coupling and uses a HAFSv2A-like NATL physics suite (with Thompson microphysics). As shown in the diagram below, the workflow of this test is similar to the workflow for Test 0, with the addition of the atm_prep_mvnest task.  <br/>

#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test1.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto <br/>
$ vi cronjob_hafs_tutorial_test1.sh<br/>

#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _hafs_tutorial_test1.conf_<br/>

![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture8.png)
![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture9.png)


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

This test is similar to Test 1, and uses the same configuration and initial conditions as Test 1, but with HFSB-like physics. The purpose of this section is to demonstrate how to change physics in HAFS. This test generates a 12h forecast for the 20210827 12Z cycle of Hurricane Ida (2021). 

#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test2.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto <br/>
$ vi cronjob_hafs_tutorial_test2.sh<br/>

#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _hafs_tutorial_test2.conf_<br/>

To see the differences between the configuration of Test 1 and Test 2, use the following command to list the differences: <br/>

$ diff hafs_tutorial_test1.conf hafs_tutorial_test2.conf 

#### Running the cronjob driver 

After reviewing the configuration, it is time to run the driver. To do so change back into the rocoto directory and execute the driver. The cronjob driver should also have submitted the launch or other jobs/tasks  <br/>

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

To view and modify the model namelists change into the parm directory<br/>
$ cd /path-of-hafs-directory/parm/forecast<br/>
$ cd regional <br/>
$ ls <br/>

To view and modify, for example namelist input.nml.tmp <br/>
$ vi input.nml.tmp <br/>


### Test 3: Vortex initialization/Data assimilation (VI/DA) and MOM6 coupling configuration

This practical test explores a coupled configuration with VI and DA. Similar to Test 1, this test generates a 12h forecast for the 20210827 12Z cycle of Hurricane Ida (2021) using a moving nest, where the parent domain has a 12-km resolution, and the moving nest has a 4-km resolution. This test uses VI and MOM6 ocean coupling, but without DA and one-way wave (WW3) coupling turned off. A shown in the diagram below, the workflow now includes tasks atm_init, atm_vi, analysis_merge, ocn_prep and ocn_post.<br/>

* atm_init: Interpolates GFS analysis into model grid<br/>
* atm_vi: Conducting VI<br/>
* analysis_merge: Merges VI output data into GFS background analysis to prepare the forecast input file<br/>
* ocn_prep: Preparing RTOFs input data for MOM6<br/>
* ocn_post: Generates ocean products<br/>

#### Checking the cronjob driver

To run HAFS with the configuration described above we are going to use the cronjob driver _cronjob_hafs_tutorial_test3.sh_. To do so you will first have to change into the rocoto directory where the cronjob driver is located, and check that the script has the right information, making sure that the HOMEhafs dir is correct. 

$ cd /path-of-hafs-directory/rocoto <br/>
$ vi cronjob_hafs_tutorial_test3.sh<br/>

#### Reviewing the configuration 

Before running the cronjob driver, we are going to review the configuration of the run, to make sure it matches the intended configuration. To do so, we change into the parm directory and check the configuration file defined in the cronjob driver _../parm/tutorial/hafs_tutorial_test3.conf_<br/>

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


![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture10.png)

#### Plotting VI binary output files 

To plot the final VI and GFS analysis field before VI with the following steps:<br/>

1. Copy _Copyexec.sh_ to your atm_vi directory (e.g., /CDSCRUB_directory/experiment_name/cycle_date_and_time/storm_id/atm_vi) from /work2/noaa/hwrf/noscrub/jhshin/VI_Hercules/Copyexec.sh on Hercules.  <br/>
2. Run _Copyexec.sh_ to copy the necessary executable files that can plot the VI binary output files <br/>
3. Run the script file _Runexec.sh_ <br/>
4. Use GrADS and ctl files to plot the VI output <br/>
   * Plot-storm_anl_combine.ctl (Final VI output) <br/>
   * Plot-vi_inp_30deg0p02.ctl (GFS analysis field before VI) <br/>
More information about GrADS: http://cola.gmu.edu/grads/gadoc/gadoc.php <br/>
#### Turning on DA

The cronjob driver of Test 3, contains a section that allows to run the test using data assimilation. To enable the data assimilation configuration follow the next steps:<br/>

1. Check and edit cronjob_hafs_tutorial_test3.sh to use ../parm/tutorial/hafs_tutorial_test3a.conf <br/>
2. Review configuration file ../parm/tutorial/hafs_tutorial_test3a.conf<br/>
3. Run the cronjob driver<br/>

Now, on top of Test 3, data assimilation through GSI is further turned on<br/>

The workflow will look as following:<br/>
![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture11.png)

## HAFS Graphics 

HAFS graphics are run for every storm and forecast cycle. For active storms, graphics are available for both operational [HFSA](https://www.emc.ncep.noaa.gov/hurricane/HFSA/) and [HFSB](https://www.emc.ncep.noaa.gov/hurricane/HFSB/)<br/> 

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


![](https://github.com/nriveratorres-NOAA/hafs_wiki_test/blob/main/hafs_graphs.png)

HAFS graphics can be run as part of the HAFS workflow. To do so, turn on emcgraphics by adding config.run_emcgraphics=yes into the cronjob driver <br/>
Example: In the driver, set _config.run_emcgraphics=yes_ <br/>
![alt text](https://github.com/chuankaiwang/test1/blob/main/Picture12_1.png)

It can also be run from the HAFS graphics package, using the following drivers in _/path-of-hafs-directory/hafs_graphics/run_: 
* jobhafsATCF.sh <br/>
* jobhafsatmos_orion.sh <br/>
* jobhafsocean_orion.sh <br/>

These drivers are platform dependent, and not yet set up for Hercules. 

Lastly, you can run the Python scripts manually. 

1. Load the Python environment<br/>
   $ module purge<br/>
   $ module use /path-of-hafs-directory/sorc/hafs_graphics.fd/emc_graphics/modulefiles<br/>
   $ module load graphics.run.hercules<br/>
   $ module list<br/>

2. Locate the Python code
   $ cd /path-of-hafs-directory/sorc/hafs_graphics.fd/emc_graphics/ush/python/<br/>

   There are three directories: _ATCF, atmos, ocean_
   Using the ocean directory as an example, it contains:<br/>
   - plot_* files: scripts that produce the figures<br/>
   - plot_ocean.yml: file that needs to be edited with the location of the HAFS output and storm information<br/>

3. Edit the plot_ocean.yml 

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

4. Run a Python script<br/>
  _To avoid core dump error on Hercules: $ export QT_QPA_PLATFORM=offscreen_ <br/>
  $ ipython <br/>
  $ run plot_storm_ohc.py<br/>
  $ display IDALIA10L.2023082718.HFSA.ocean.storm_ohc.f024.png<br/>

![](https://github.com/nriveratorres-NOAA/hafs_wiki_test/blob/main/hafs_graphs_2.png)
  

## References
[User Guide Quickstart](https://hafs.readthedocs.io/en/develop/BuildingRunningTesting/QuickStart.html) <br/>
[User Guide](https://hafs.readthedocs.io/en/develop/Backgroundinfo/index.html) <br/>
[Vim Cheatsheet](https://devhints.io/vim) <br/>
[Linux commands cheatsheet](https://linuxconfig.org/linux-commands-cheat-sheet) <br/>