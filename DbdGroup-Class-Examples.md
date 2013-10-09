> [Wiki](https://github.com/kerfoot/spt/wiki) ▸ [Cookbook](https://github.com/kerfoot/spt/wiki/cookbook) ▸ **Creating and Working with DbdGroup Class Instances**

Discussion and examples of creating [DbdGroup](https://github.com/kerfoot/spt/wiki/API-Reference#classes) instances using the [Slocum Power Tools](https://github.com/kerfoot/spt) toolbox. 

###Creating a DbdGroup Instance###

Let's get a list of native Slocum glider files:

    >> pwd
    
    ans =
    
    /tmp/deployments/2013/ru29-374/ascii/sbd
    
    >> dbds = listDbds('ext', 'dat')
    
    dbds = 
    
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_0_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_1_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_4_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_5_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_6_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_7_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_8_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_9_sbd.dat'
        '/tmp/deployments/2013/ru29-374/ascii/sbd/ru29_2013_270_3_10_sbd.dat'
    
    >> 

There are 2 ways to create a new instance of the __DbdGroup__ class:

+ Using the [DbdGroup](https://github.com/kerfoot/spt/blob/master/classes/%40DbdGroup/DbdGroup.m) constructor
+ Creating and customizing a __DbdGroup__ instance using [dbds2DbdGroup](https://github.com/kerfoot/spt/wiki/API-Reference#classes)

While manually creating an instance of the __DbdGroup__ class is perfectly valid, the function [dbds2DbdGroup.m](https://github.com/kerfoot/spt/wiki/API-Reference#classes) has a number of options for customizing each instance of the [Dbd]() class before adding to the __DbdGroup__ class.  Let's see how to create an instance of the __DbdGroup__ class manually.  This is done by feeding the list of raw glider data files to the [DbdGroup](https://github.com/kerfoot/spt/blob/master/classes/%40DbdGroup/DbdGroup.m) contructor:

    >> dgroup = DbdGroup(dbds)
    
    dgroup = 
    
    Properties:
                segments: {9x1 cell}
             sourceFiles: {9x1 cell}
                   bytes: [9x1 double]
                    rows: [9x1 double]
        timestampSensors: {9x1 cell}
            depthSensors: {9x1 cell}
              startTimes: {9x1 cell}
                endTimes: {9x1 cell}
           startDatenums: [9x1 double]
             endDatenums: [9x1 double]
                 sensors: {76x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [9x1 double]
                    dbds: [1x9 Dbd]
          hasBoundingGps: [9x1 logical]
             newSegments: {9x1 cell}
                 scratch: []
    
We've created an instance of the __DbdGroup__ class that contains 10 __Dbd__ instances, one for each of the specified input files.  Default timestamp and depth sensors were selected for each __Dbd__ instance:

    >> dgroup.timestampSensors
    
    ans = 
    
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
        'drv_m_present_time_datenum'
    
    >> dgroup.depthSensors
    
    ans = 
    
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'
        'drv_m_pressure'

The selection of these default sensors is taken from the list of available sensors in __Dbd.dbdTimestampSensors__ and __Dbd.dbdDepthSensors__ .

I typically create the __DbdGroup__ instance using __dbds2DbdGroup.m__ .  This function is a wrapper around the __DbdGroup__ class and allows me to pass a number of options to be applied to each __Dbd__ instance as well as the resulting __DbdGroup__ instance.  

Here's how I normally call it:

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
            'timestampsensor', {'drv_sci_m_present_time', 'drv_m_present_time_datenum'},...
            'depthsensor', {'drv_sci_water_pressure', 'm_depth'},...
            'dbddir', '/tmp/deployments/2013/ru28-391/Dbd');
    
    >> dgroup
    
        dgroup = 
        
            Properties:
                segments: {9x1 cell}
             sourceFiles: {9x1 cell}
                   bytes: [9x1 double]
                    rows: [9x1 double]
        timestampSensors: {9x1 cell}
            depthSensors: {9x1 cell}
              startTimes: {9x1 cell}
                endTimes: {9x1 cell}
           startDatenums: [9x1 double]
             endDatenums: [9x1 double]
                 sensors: {85x1 cell}
             sensorUnits: [1x1 struct]
             numProfiles: [9x1 double]
                    dbds: [1x9 Dbd]
          hasBoundingGps: [9x1 logical]
             newSegments: {9x1 cell}
                 scratch: []

A complete write up on creating __DbdGroup__ instances using the dbds2DbdGroup function is available [here](https://github.com/kerfoot/spt/wiki/Creating-DbdGroup-Instances-using-dbds2DbdGroup), but I'll briefly explain the function arguments and options:

+ __dbds__ : cell array of native glider data files to process.
+ __dgroup__ : empty instance of the __DbdGroup__ to which the __Dbd__ instances will be added.
+ __'deletesource', false__ : set this option to false to prevent deletion of the original data files once each instance has been created.  Default is false.  Set to true to delete the files.
+ __'timestampsensor', {'drv_sci_m_present_time', 'drv_m_present_time_datenum'}__ : specify a cell array, in priority order, of the sensors to choose as the __Dbd.timestampSensor__ .  If the instance contains none of these sensors, a default is chosen.
+ __'depthsensor', {'drv_sci_water_pressure', 'm_depth'}__ : specify a cell array, in priority order, of the sensors to choose as the __Dbd.depthSensor__ .  If the instance contains none of these sensors, a default is chosen.
+ __'dbddir', '/tmp/deployments/2013/ru28-391/Dbd'__ : specifies an existing directory to save each __Dbd__ instance to.

####DbdGroup Class Properties####

Instances of the __DbdGroup__ class have many of the following [properties](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-properties) correspond to the properties of the [Dbd](https://github.com/kerfoot/spt/blob/master/classes/%40Dbd/Dbd.m) class, although many of them are plural (i.e.: DbdGroup.timestampSensors vs. Dbd.timestampSensor).  The following new properties are also available:

+ __dbds__ : array containing the individual __Dbd__ instances.  You may [access](https://github.com/kerfoot/spt/wiki/Dbd-Class-Examples#dbd-class-properties) the individual __Dbd__ instances by specifying an element index corresponding to the __Dbd__ instance.
+ __newSegments__ : cell array containing the list of new segments added to the __DbdGroup__ :

####DbdGroup Class Methods####

Instances of the __DbdGroup__ class have many of the same methods that are available in the __Dbd__ class, but operate on the entire data set:

+ __addSensor__ : add a new sensor to __all__ of the __Dbd__ instances contained in the __DbdGroup.dbds__ .  The length of the sensor data array must be equal to the sum of __DbdGroup.rows__ .
+ __deleteSensor__ : remove the sensor, if it exists, from each of the __Dbd__ instances.  
+ __toArray__
+ __toDbdStruct__
+ __toGrid2d__ 
+ __toGrid3d__
+ __toProfiles__
+ __toStruct__

__DbdGroup__ class instances also contain 2 additional methods for removing and adding new __Dbd__ instances:

+ __addDbd__ : adds the specified __Dbd__ instance to the group.  The segment name of the __Dbd__ instance is added to the __DbdGroup.newSegments__ property.
+ __removeDbd__ : removes the __Dbd__ instance, identified by __Dbd.segment__, from the __DbdGroup__ instances.  The segment name of the __Dbd__ instance is removed from the __DbdGroup.newSegments__ property, if it is found.
