Contents
========
1. [Introduction](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#introduction)
2. [Background](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#background)
3. [File Types](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#file-types)
4. [File Structure](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#file-structure)
5. [Processing](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer#processing)

Introduction
============

The core classes of the [SPT](https://github.com/kerfoot/spt) toolbox, __Dbd__ and __DbdGroup__, create instances of native Slocum glider data files from one of 2 types of files:
+ __dba__: __dba__ data files are ascii data files decoded from the original binary data file and contain a header with file metadata.
+ __.m & .dat__: Pairs of segment data files used to facilitate the loading of the segment data using [Matlab](http://www.mathworks.com/products/matlab/).  The __.m__ file is a script file used to load the data stored in the __.dat__ sibling.  These file pairs are missing much of the metadata found in the __dbd__ header.

This document presents a thorough discussion of the Slocum glider native files formats and presents examples of the typical steps for renaming, decoding and merging them in preparation of downstream processing.  While either of the above formats may be used to create instances of the __Dbd__ and __DbdGroup__ classes, I recommend the single file __dba__ format as these files contain more extensive metadata records.

Background
==========

The Slocum glider is built with 2 processors.  The first processor, referred to as the __flight__ processor, is used for flight navigation and logging of all engineering sensor data..  The second processor, referred to as the __science__ processor, is used to control the science package instruments and log all scientific data sets.

The glider stores all sensor data in a set of [6]() files encoded using the dinkum binary data format.  This format consists of an ascii header followed by binary encoded data.  The official, detailed documentation on this format can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_doco/dbd_file_format.txt).  The six files can be further divided into 3 file pairs, listed [below]().  Each pair consists of a file used to store the glider's __flight__ data and a file used to store the __science__ datasets.  If you're interested in the detailed background on this, it can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_doco/science-datarate-cookbook.txt).

During a deployment, the __sbd__ or __tbd__ files are transferred to shore, where they are renamed, decoded and merged into a single file used for real-time data processing.  These file types typically contain a subset of the glider sensor data to allow for transfer of the files while minimizing the time the glider spends on the surface.  Once the glider is recovered, the remaining (__dbd__, __ebd__ and, optionally, the __mbd__ and __nbd__) files are transferred from the glider and provide a full record of the data set.

File Types
==========

The following is brief description of each of the __6__ file types created by a slocum glider during each __segment__ of a mission.  Glider __missions__ are composed of __segments__.  The glider uses an [8.3](http://en.wikipedia.org/wiki/8.3_filename) file naming scheme to store data files.  Individual data __segments__ are named according to the __mission__ number (first 4 digits) and __segment__ number (last 4 digits) of the __mission__, and are zero-based.  For example, the following file:

    04940000.sbd

is the first segment (0000) of the 495th (zero-based) mission.  The mission number ranges from 0000 – 9999 and is assigned on the day that the mission begins. This number is not incremented until a new mission is started. The segment number also ranges from 0000 – 9999 and is incremented each time a new segment begins.  These 8.3-named files are typically renamed once they are transferred to shore using a the __rename_dbd_files__ utility provide by TWRC.  The renamed file using a significantly more useful format, described below.

+ __dbd__: __dbd__ files contain the full-resolution sensor data gathered by the __flight__ controller.  The size of these files prohibits them from being transferred during a deployment, particuallarly if done over the Iridium satellite link.
+ __ebd__: __ebd__ files contain the full-resolution sensor data gathered by the __science__ controller.  As with the __dbd__ files, the size of these files prohibits real-time transfer to shore.
+ __sbd__: __sbd__ files contain a subset of the __dbd__ file contents, as configured by the sbdlist.dat.  An example of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/sbdlist.dat).  These files are configured to enable transfer of the files during the deployment regardless of the communication link.
+ __tbd__: __tbd__ files contains a subset of the __ebd__ file contents, as configured by the tbdlist.dat.  An exampel of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/tbdlist.dat).
+ __mbd__: __mbd__ files contain a subset of the __dbd__ file contents, as configured by the mbdlist.dat.  An example of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/mbdlist.dat).  These files are typically used to provide an adequate sampling of the flight data in the event that diagnosis of glider behavior is warranted during a deployment.  The files, while larger than the __sbd__ file, can be transferred from a deployed glider
+ __nbd__: __nbd__ files contain a subset of the __ebd__ file contents, as configured by the nbdlist.dat.  An example of this file can be found [here](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/persistor/config/nbdlist.dat).

File Structure
==============

Processing
==========

<b>IMPORTANT</b>: I've written a shell script that wraps the executables detailed below and greatly simplifies the file renamining, conversion and merging detailed below.  You can find it [here](https://github.com/kerfoot/slocum).  The following discussion is a thorough discussion of the tools that are provided by TWRC if you choose to go this route on your own.

The following utilities are provided by TWRC for renaming, decoding, filtering and merging binary data files to their ascii equivalents:

1. __rename_dbd_files__: renames to 8.3 filename to it's more informative format
2. __dbd2asc__: decodes the 8.3 binary filename (requires the correct ASCII sensor list header) to it's ascii equivalent.  Result is printed to STDOUT.
3. __dba_sensor_filter__: Takes the output of __dbd2asc__ and filters out any sensors not contained in the specified sensor list.  The sensor list is a list of whitespace delimited sensors to include.
4. __dba_merge__: Merges 2 segment file pairs (ie: __dbd__ & __ebd__ or __sbd__ & __tbd__) by timestamp (__m_present_time__ and __sci_m_present_time__).
5. __dba2_orig_matlab__: Takes the output of either __dbd2asc__ and __dbd_sensor_filter__ and writes a pair of files for importing into the Matlab programming environment.

Recent versions of these utilities are available from the secure [TWRC site](https://datahost.webbresearch.com/).  I also host recent version for [linux](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_exe/linux-bin/) and [windows](http://marine.rutgers.edu/~kerfoot/slocum/data/readme/wrc_exe/windoze-bin/) systems.

These utilities are developed as unix-style utilities that can accept the output (STDOUT) from one utility as the input (STDIN) to the subsequent utility.  Let's take a look at how the utilities are used to convert binary data files.  

### Renaming 8.3 Files

The following is an end to end example of renaming, decoding, merging and writing binary Slocum glider data file segment pairs to the merged ASCII equivalent.  I will also discuss the use of optional filters for modifying the contents of the resulting files and their final formats.

Assuming we have 2 files, 00500000.EBD and 00500000.DBD, the 8.3 binary files are renamed to their full filename equivalents as follows:

    kerfoot-lin: tmp > ~/bin/twrc/rename_dbd_files 00500000.[DE]BD
    ru28-2013-197-5-0.dbd
    ru28-2013-197-5-0.ebd

The file is renamed according to the following conventions:
+ __ru28__: name of the glider
+ __2013__: year the mission was started
+ __197__: julian day (zero-based) on which the mission was started
+ __5__: sequential mission number (zero-based) started on day 197
+ __0__: sequential segment number (zero-based) of the current mission number

The Dockserver application uses this utility internally to rename all files that have been completely transferred, but can also be used from the command line.

### Binary to ASCII Decoding

The next step in this process is to decode each binary file to ASCII and, optionally, filter out unwanted sensors.  For __dbd__ & __ebd__ pairs, sensor filtering is often used as the majority of sensors are of no use in scientific analysis.  This must be done a per file basis and is done differently depending on whether the full file ascii header, used in the decoding, is contained in the file.  The presence or absence of this header is controlled by the __u_dbd_sensor_list_xmit_control__ (__dbd__ files) and __u_sci_dbd_sensor_list_xmit_control__ sensors.

If the full ascii header is contained in the files, use the following to decode the ascii file and include all sensors in the file:

    kerfoot-lin: tmp > ~/bin/twrc/dbd2asc ru28-2013-197-5-0.dbd > ru28-2013-197-5-0.dba

An error will be returned if the full ASCII header was not contained in the file:

    kerfoot-lin: tmp > ~/bin/twrc/dbd2asc ru28-2013-197-5-0.dbd
    Error, ignoring: file:ru28-2013-197-5-0.dbd Can't open cache file ./cache/868d75a7.cac
    Nothing to process!

In this case, you can use the -c option with dbd2asc and specify the location of the header file:

    kerfoot-lin: tmp > ~/bin/twrc/dbd2asc -c /home/coolgroup/gliderData/glider_cache ru28-2013-197-5-0.dbd > ru28-2013-197-5-0.dba

Assuming the full header is in the original binary file, use of this option creates and write the header, for future use, in the specified directory.

The resulting ASCII file, __ru28-2013-197-5-0.dba__, contains all of the __flight__ controller sensors and is __6.7 Mb__.  We can remove the majority of the useless (at least for scientific analysis purposes) sensors by piping the output of __dbd2asc__ to __dba_sensor_filter__, along with the list of sensors to include, before redirecting to the filename.  Here's how:

    kerfoot-lin: tmp > ~/bin/twrc/dbd2asc -c /home/coolgroup/gliderData/glider_cache ru28-2013-197-5-0.dbd | ~/bin/twrc/dba_sensor_filter -f /home/coolgroup/auvs/auvMeta/standard_sensors.txt > ru28-2013-197-5-0.dba

where /home/coolgroup/auvs/auvMeta/standard_sensors.txt contains the following list of sensors (comments begin with #):

    # Always include this!
    m_present_time
    
    # Tells us if the glider thinks it's at the surface
    m_appear_to_be_at_surface
    
    # Steering parameters
    m_fin
    c_fin
    m_pitch
    c_pitch
    m_roll
    c_roll
    m_heading
    c_heading
    
    # Glider health
    m_coulomb_amphr
    m_battery
    m_vacuum
    
    # Iridium parameters
    m_iridium_call_num
    m_iridium_signal_strength
    m_iridium_redials
    
    # Depth parameters
    m_depth
    m_pressure
    m_altitude
    m_water_depth

    # Depth-averaged currents
    m_final_water_vx
    m_final_water_vy
    m_water_vx
    m_water_vy
    
    # GPS sensors
    c_wpt_lat
    c_wpt_lon
    m_gps_lat
    m_gps_lon
    m_lat
    m_lon
    m_gps_status
    m_gps_full_status
    
    # Science sensors
    sci_ctd41cp_timestamp
    sci_m_present_time
    m_science_clothesline_lag
    
    # CTD sensors
    sci_water_pressure
    sci_water_cond
    sci_water_temp
    
    # GliderDOS version
    x_software_ver

This results in a file containing all of the sensors listed above (non-existent sensors are ignored) and has a size of __210 Kb__.

After we've converted the corresponding __ebd__ file in the same manner:

    kerfoot-lin: tmp > ~/bin/twrc/dbd2asc -c /home/coolgroup/gliderData/glider_cache ru28-2013-197-5-0.ebd | ~/bin/twrc/dba_sensor_filter -f /home/coolgroup/auvs/auvMeta/standard_sensors.txt > ru28-2013-197-5-0.eba

### Merging Flight and Science File Pairs

We now need to merge the __dba__ & __eba__ pair into a single ASCII file using __dba_merge__:

    kerfoot-lin: tmp > ~/bin/twrc/dba_merge ru28-2013-197-5-0.dba ru28-2013-197-5-0.eba > ru28-2013-197-5-0.deba

This produces a single merged file, __ru28-2013-197-5-0.deba__, with a total file size of __914 Kb__.  This file is one of the 2 filetypes accepted by the __Dbd__ or __DbdGroup__ class:

    >> dbd = Dbd('ru28-2013-197-5-0.deba')

Producing the Matlab file pair discussed above is as easy as replacing the redirection with a pipe to __dba2_orig_matlab__:

    kerfoot-lin: tmp > ~/bin/twrc/dba_merge ru28-2013-197-5-0.dba ru28-2013-197-5-0.eba | ~/bin/twrc/dba2_orig_matlab 
    ru28_2013_197_5_0_sf_dbd.m

Here, 2 files are produced, __ru28_2013_197_5_0_sf_dbd.m__ and __ru28_2013_197_5_0_sf_dbd.dat__.  This is the other file type accepted by the __Dbd__ or __DbdGroup__ class, but remember to specify the .m file, not the .dat sibling:

    >> dbd = Dbd('ru28_2013_197_5_0_sf_dbd.m')

I recommend using the __ru28-2013-197-5-0.deba__ file when creating instances of the __Dbd__ or __DbdGroup__ classes, not the Matlab "equivalents" as the __ru28-2013-197-5-0.deba__ contains the default masterdata sensor units, while the Matlab files do not contain these units, so a default of __nodim__ is used.