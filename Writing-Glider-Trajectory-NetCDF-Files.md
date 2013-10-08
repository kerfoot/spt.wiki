> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Trajectory NetCDF Files**

Discussion and examples for preparing and writing glider [Trajectory NetCDF](https://github.com/IOOSProfilingGliders/Real-Time-File-Format?source=cr) files for submission to the United States National Glider Data Assembly Center using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox. 

###Background###
The __Dbd__ and __DbdGroup__ classes are the base classes used for loading and preparing glider datasets for export to [Trajectory NetCDF](https://github.com/IOOSProfilingGliders/Real-Time-File-Format?source=cr) files.  Routines for performing the export to __NetCDF__ are located here:

    ./slocum/matlab/spt/export/nc/IOOS/trajectory

This process involves the following steps, details of which will be discussed in below:

1. Create and instance of the __Dbd__ class for each new native Slocum glider data file (merged sbd/tbd files).
2. Perform sensor QA/QC checks on the raw data and, optionally, adding QC'd sensors to the __Dbd__ instance.
3. Add the __Dbd__ instance to an existing (or new) __DbdGroup__ instance.
4. Map the NetCDF [variables](https://github.com/IOOSProfilingGliders/Real-Time-File-Format/blob/master/examples/proposed_templates/glider_trajectory_uv_template_v.0.0.cdl) to the native __Dbd__ instance sensors.
5. Create an instance of the [GTrajectoryNc.m](https://github.com/kerfoot/spt/blob/master/classes/GTrajectoryNc.m) class.
6. Write the NetCDF file(s) using the __GTrajectoryNc.toNc__ method.

The [toolbox](http://github.com/kerfoot/spt) contains a script, __DbdGroup2TrajectoryNc.m__, which takes an instance of the __DbdGroup__ class as an input, and writes NetCDF files for all glider data segments contained in __DbdGroup.newSegments__ .  We'll walk through this script to see what's happening, but first we need to create the __DbdGroup__ instance from a list of raw data files.

###Creating a DbdGroup Instance###

Let's get a list of native Slocum glider files:
    >> pwd
    
    ans =
    
    /tmp/deployments/2013/ru28-391/ascii/queue
    
    >> ls -lh
    total 2.3M
    -rw-r--r-- 1 kerfoot scott 378K Sep 30 03:25 ru28_2013_272_1_0_sbd.dat
    -rw-r--r-- 1 kerfoot scott 396K Sep 30 14:55 ru28_2013_272_1_10_sbd.dat
    -rw-r--r-- 1 kerfoot scott 3.4K Sep 30 05:40 ru28_2013_272_1_1_sbd.dat
    -rw-r--r-- 1 kerfoot scott 368K Sep 30 05:40 ru28_2013_272_1_2_sbd.dat
    -rw-r--r-- 1 kerfoot scott 3.5K Sep 30 10:25 ru28_2013_272_1_3_sbd.dat
    -rw-r--r-- 1 kerfoot scott 377K Sep 30 10:25 ru28_2013_272_1_4_sbd.dat
    -rw-r--r-- 1 kerfoot scott 2.6K Sep 30 10:25 ru28_2013_272_1_5_sbd.dat
    -rw-r--r-- 1 kerfoot scott 378K Sep 30 10:25 ru28_2013_272_1_6_sbd.dat
    -rw-r--r-- 1 kerfoot scott 3.4K Sep 30 12:40 ru28_2013_272_1_7_sbd.dat
    -rw-r--r-- 1 kerfoot scott 387K Sep 30 12:40 ru28_2013_272_1_8_sbd.dat
    -rw-r--r-- 1 kerfoot scott 3.5K Sep 30 14:55 ru28_2013_272_1_9_sbd.dat
        
    >> dbds = listDbds('ext', 'dat')
    
    dbds = 
    
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_0_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_1_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_2_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_3_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_4_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_5_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_6_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_7_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_8_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_9_sbd.dat'
        '/tmp/deployments/2013/ru28-391/ascii/queue/ru28_2013_272_1_10_sbd.dat'

We can now use either [dbds2DbdGroup.m](https://github.com/kerfoot/spt/blob/master/proc/dbds2DbdGroup.m) or manually create an instance of the [DbdGroup](https://github.com/kerfoot/spt/blob/master/classes/%40DbdGroup/DbdGroup.m) class.  While manually creating an instance of the __DbdGroup__ class is perfectly acceptable, the function __dbds2DbdGroup.m__ has a number of options for customizing each instance of the [Dbd]() class before adding to the __DbdGroup__ class.  Here's how we create an instance of the __DbdGroup__ class manually:

    >> dgroup = DbdGroup(dbds)
    
    dgroup = 
    
    Properties:
                segments: {11x1 cell}
             sourceFiles: {11x1 cell}
                   bytes: [11x1 double]
                    rows: [11x1 double]
        timestampSensors: {11x1 cell}
            depthSensors: {11x1 cell}
              startTimes: {11x1 cell}
                endTimes: {11x1 cell}
           startDatenums: [11x1 double]
             endDatenums: [11x1 double]
                 sensors: {74x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [11x1 double]
                    dbds: [1x11 Dbd]
          hasBoundingGps: [11x1 logical]
             newSegments: {11x1 cell}
                 scratch: []
    
We've created an instance of the __DbdGroup__ class using the default timestamp and depth sensor selection for each __Dbd__ instance.

I typically create the __DbdGroup__ instance using __dbds2DbdGroup.m__, passing the following options:

    >> % Create an empty instance of the DbdGroup class
    >> dgroup = DbdGroup()

    dgroup = 
    
      Properties:
                segments: {}
             sourceFiles: {}
                   bytes: []
                    rows: []
        timestampSensors: {}
            depthSensors: {}
              startTimes: {}
                endTimes: {}
           startDatenums: []
             endDatenums: []
                 sensors: {}
             sensorUnits: [0x0 struct]
             numProfiles: []
                    dbds: []
          hasBoundingGps: []
             newSegments: {}
                 scratch: []

    >> dbds2DbdGroup(dbds,...
            dgroup,...
            'deletesource', false,...
            'timestampsensor', {'drv_sci_m_present_time', 'm_present_time'},...
            'depthsensor', {'drv_sci_water_pressure'},...
            'dbddir', '/tmp/deployments/2013/ru28-391/Dbd');
    
    >> dgroup
    
        dgroup = 
        
            Properties:
                segments: {11x1 cell}
             sourceFiles: {11x1 cell}
                   bytes: [11x1 double]
                    rows: [11x1 double]
        timestampSensors: {11x1 cell}
            depthSensors: {11x1 cell}
              startTimes: {11x1 cell}
                endTimes: {11x1 cell}
           startDatenums: [11x1 double]
             endDatenums: [11x1 double]
                 sensors: {83x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [11x1 double]
                    dbds: [1x11 Dbd]
          hasBoundingGps: [11x1 logical]
             newSegments: {11x1 cell}
                 scratch: []
