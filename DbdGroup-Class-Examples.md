> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating and Working with DbdGroup Class Instances**

Discussion and examples of creating [DbdGroup](https://github.com/kerfoot/spt/wiki/API-Reference#classes) instances using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox. 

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

There are 2 ways to create a new instance of the __DbdGroup__ class:

+ Using the [DbdGroup](https://github.com/kerfoot/spt/blob/master/classes/%40DbdGroup/DbdGroup.m) constructor
+ Creating and customizing a __DbdGroup__ instance using [dbds2DbdGroup](https://github.com/kerfoot/spt/wiki/API-Reference#classes)

While manually creating an instance of the __DbdGroup__ class is perfectly acceptable, the function [dbds2DbdGroup.m](https://github.com/kerfoot/spt/wiki/API-Reference#classes) has a number of options for customizing each instance of the [Dbd]() class before adding to the __DbdGroup__ class.  Let's see how to create an instance of the __DbdGroup__ class manually:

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